# What Happens to a Cron Job When Your InstaBox Sandbox Pauses — and How to Catch the Missed Runs

*A reproducible walkthrough, plus notes from running a real sandbox on a daily pause schedule.*

## The question

InstaBox sandboxes pause. On the free tier this happens by design:

- **Idle pause:** about 30 minutes without activity suspends the sandbox; it wakes on demand, with no cooldown.
- **Continuous-run limit:** after a long uninterrupted run (the limit starts around 120 minutes and extends up to 480 minutes), the sandbox is force-paused and a cooldown applies before it can resume. Cooldowns grow with repeated forced pauses.
- **Manual pause:** you can suspend and resume yourself through the dashboard or API. A manual pause also resets the continuous-run clock — useful if you would rather pause on your own schedule than hit the forced limit.

So what happens to a scheduled job — a cron entry, a periodic script — while the sandbox is suspended? Does it run late, run in a burst on wake, or not run at all? And afterwards, how do you tell which runs you missed?

Short answer: **the job simply does not run while the sandbox is paused, and cron does not catch up on wake.** The runs scheduled during the pause are skipped, silently. The good news is that detecting and handling the gap is easy once you design for it. Below is a 35-minute experiment anyone can reproduce - and the logs below are from a real run of it on 2026-12-23, followed by the pattern I use in production.

## The experiment

You need: one InstaBox sandbox (any tier), SSH or terminal access, and about 35 minutes. Total cost: nothing beyond the sandbox itself.

### Step 1 — A heartbeat job

Inside the sandbox, create a tiny script that appends a timestamp to a log:

```bash
mkdir -p ~/pause-demo
cat > ~/pause-demo/heartbeat.sh << 'EOS'
#!/bin/bash
echo "$(date -u +%Y-%m-%dT%H:%M:%SZ) heartbeat" >> ~/pause-demo/heartbeat.log
EOS
chmod +x ~/pause-demo/heartbeat.sh
```

Schedule it every 5 minutes with cron:

```bash
( crontab -l 2>/dev/null; echo "*/5 * * * * $HOME/pause-demo/heartbeat.sh" ) | crontab -
crontab -l
```

### Step 2 — Baseline (10 minutes)

Leave the sandbox running for ~10 minutes. Then check the log:

```bash
cat ~/pause-demo/heartbeat.log
```

One line every 5 minutes. From the real run (first line written manually to verify the script, then cron takes over):

```
2026-12-23T02:56:56Z heartbeat
2026-12-23T03:00:01Z heartbeat
2026-12-23T03:05:01Z heartbeat
```

(Real log, 2026-12-23. Seconds vary; cron fires within the scheduled minute.)

### Step 3 — Pause for ~16 minutes

Suspend the sandbox from the InstaBox dashboard (or via the API `POST /v1/machines/{id}/suspend`). Note the time. Wait ~16 minutes — long enough to cover three scheduled runs. Then resume it (`POST /v1/machines/{id}/resume`, or the dashboard button) and wait for the next scheduled tick.

### Step 4 — Read the gap

```bash
cat ~/pause-demo/heartbeat.log
```

The real result — this is the whole point of the demo:

```
2026-12-23T02:56:56Z heartbeat
2026-12-23T03:00:01Z heartbeat
2026-12-23T03:05:01Z heartbeat
2026-12-23T03:25:01Z heartbeat
```

In this run the sandbox was suspended at 03:06 UTC and resumed at 03:22 UTC. The 03:10, 03:15 and 03:20 runs **never happened**. There is no burst of three catch-up lines on wake - the next line is simply the next scheduled tick at 03:25 - and no error anywhere. The only evidence is the gap between consecutive timestamps.

Two things worth verifying while you are here:

- **State survives.** The log file, the crontab and your files are exactly as you left them. A pause is a freeze, not a reset.
- **The clock is honest.** Timestamps after resume are real wall-clock time, so gap arithmetic works.

### Step 5 — Detect missed runs automatically

A gap check is a few lines of shell. This prints any interval longer than 6 minutes (5-minute schedule + 1 minute of slack):

```bash
awk '
  NR>1 {
    cmd = "date -u -d \"" prev "\" +%s"; cmd | getline t1; close(cmd)
    cmd = "date -u -d \"" $1 "\" +%s";  cmd | getline t2; close(cmd)
    gap = t2 - t1
    if (gap > 360) printf "MISSED ~%d run(s): %s -> %s (gap %ds)\n", gap/300 - 1, prev, $1, gap
  }
  { prev = $1 }
' ~/pause-demo/heartbeat.log
```

Real output for the run above:

```
MISSED ~3 run(s): 2026-12-23T03:05:01Z -> 2026-12-23T03:25:01Z (gap 1200s)
```

### Step 6 — Handle the miss: make the job idempotent and self-healing

Detection is only half the job. The robust pattern is to stop thinking in "runs" and start thinking in "state":

1. **Record progress, not just activity.** Have the job write what it has processed (a watermark: last date, last ID, last offset) to a small state file.
2. **On each run, process everything since the watermark**, not just "the last 10 minutes". If three runs were skipped, the next run simply covers a 20-minute window instead of 5.
3. **Make re-processing safe (idempotent).** If a run is repeated or overlaps, the result should be the same — upsert by ID, write to date-stamped files, or check-before-insert. Then a catch-up run can never corrupt anything.
4. **Alert only on real trouble.** A gap by itself is normal on a pausing sandbox. Alert when the gap exceeds what your schedule intends (see below), not on every pause.

With that design, a pause costs you latency, never data.

## What runs on this box — an agent workstation, and how each job survives the pause

The experiment above is a toy. The real sandbox is something else: **a 24/7 agent workstation.** InstaBox exists to make running agents easier, and that is exactly how this box is used - an agent runtime lives on it, and the agent operates pipelines, a model gateway, a radar, and publishing services from it. On an agent workstation, the pause is not a limitation to complain about; it is a first-class runtime concern the agent itself has to handle: missed-run detection, watermarks, idempotency, and planned pause windows. Here is what runs there, ordered by the value each piece creates, and what the nightly pause (21:15-06:00 local time, plus a brief midday pause) does to it.

### 0. The agent runtime itself (OpenClaw)

An OpenClaw agent runs resident on the box: it executes scheduled tasks, pushes messages, and operates everything below. This is the frame the rest hangs on - the box is not a cheap VPS that happens to run scripts, it is where the agent lives and works.

- **During the pause:** the agent sleeps with the box. Scheduled agent tasks inside the pause window do not fire, and there is no catch-up burst on wake - the heartbeat experiment, but for agent turns.
- **Missed-run check:** the agent's first job on wake is reconciliation: which scheduled tasks were due during the window, which outputs are missing, which are merely late? Timestamped logs and dated output files make that a mechanical check, not guesswork.
- **Catch-up:** tasks are written to be re-runnable. A missed agent task is re-issued with its original date/window parameters, and idempotent outputs mean the re-run cannot double-send or double-write.


### 1. A job-listing screening pipeline for a real job seeker

Every weekday this pipeline fetches and verifies **thousands of job listings** across multiple cities and produces a single result file that a job seeker actually works from. It is the most valuable thing on the box: a missed day is a day of openings they never see.

- **During the pause:** nothing runs overnight, by design. The fetch is scheduled inside waking hours, and the result file is checked for in an afternoon window with retries (15:00, 15:30, 16:00, 16:30).
- **Missed-run check:** the checker asks "has today's result file arrived, and does it verify (row count, unique URLs, no empty fields, checksum match)?" before it judges connectivity at all. During a planned pause, silence is expected, not an outage; a missing file after the window is the real alarm.
- **Catch-up:** verification is idempotent - re-checking or re-sending the same dated file is harmless, so a late run simply delivers late.

### 2. An LLM gateway for coding and writing tools

A LiteLLM gateway on the box unifies several model providers behind one OpenAI-compatible endpoint, used daily by coding assistants and writing tools. One endpoint, one key, many models - including free tiers that would otherwise each need their own client wiring.

- **During the pause:** the gateway is simply unavailable overnight. Clients fail fast and work resumes in the morning; nothing queues.
- **Missed-run check:** there is nothing to miss - requests are interactive, not scheduled. The design rule is the opposite of keep-alive: accept the nightly downtime window and schedule heavy batch work inside waking hours.
- **Catch-up:** none needed. State (routing config, usage accounting) lives on the persistent disk and survives every pause untouched.

### 3. A freebie/deal radar with a daily digest

Every 2 hours the box polls deal sources, an AI pass reviews the candidates, and a digest goes out daily at 08:30. The value is timeliness: good freebies expire fast, and nobody wants to watch feeds all day.

- **During the pause:** the overnight 2-hourly rounds are skipped - exactly the heartbeat gap from the experiment, at production scale.
- **Missed-run check / catch-up:** the 08:30 digest does not ask "what arrived in the last 2 hours?" but "what arrived since the last digest?" - a watermark. Overnight misses become a slightly longer morning digest instead of lost deals. Dedup by item ID makes overlapping windows safe.

### 4. A draft-publishing service for a public account

A small service pushes prepared articles into a publishing platform's draft box via its official API, so writing done elsewhere lands ready-to-review.

- **During the pause:** pushes wait. Drafts are not time-critical, so this is pure latency.
- **Missed-run check / catch-up:** each draft carries a stable ID; on wake, pending items are pushed once, and re-pushing the same ID is a no-op rather than a duplicate.

### 5. A weekly GitHub AI project digest

Once a week the box compiles a shortlist of new AI projects worth a look. Low urgency, but a nice compounding habit: ten projects a week, every week.

- **During the pause:** the weekly slot sits inside waking hours, so pauses rarely touch it.
- **Missed-run check / catch-up:** the digest is keyed by week and keeps a sent-list; if a week is ever skipped, the next run covers a two-week window and the sent-list prevents repeats.

### 6. Observability: a health monitor for the whole workstation

A small monitor watches service health on the box - ping pipelines, endpoint checks, status history. For an agent workstation this is the reliability layer: the agent (and I) can tell "planned pause" apart from "something is actually broken."

- **During the pause:** the monitor pauses too, so its history has the same nightly gap as everything else. That gap is expected and labeled by the schedule, not treated as downtime.
- **Missed-run check:** on wake, the monitor's first checks re-establish ground truth - which services came back, which did not - instead of assuming the pre-pause state still holds.
- **Catch-up:** health history is append-only with timestamps; the pause window shows up as an honest gap in the graph, which is exactly what you want when reviewing an incident later.

### The operating pattern behind all of it

- **Planned pauses.** The sandbox is suspended every night and briefly at midday, using the official suspend/resume API from an external scheduler. Pausing on my own schedule resets the continuous-run clock, so I never hit the forced-pause limit or its escalating cooldowns.
- **Wake, don't keep alive.** A small external checker wakes the sandbox if it is suspended during waking hours - and does nothing at all while it is running. No keep-alive tricks; the pause model is a feature (it is why the free tier can exist), and everything above works with it, not against it.
- **Cooldown awareness.** The resume logic checks the machine's `cooldownUntil` field before asking to resume, and waits instead of hammering the API. If you ever do hit a forced pause, this is the difference between a clean recovery and a retry storm.

The mental model that makes all of this simple: **treat the sandbox like a laptop that closes its lid at night.** Your cron jobs are not broken when the lid is closed; they are just not running. Design them to notice the gap and catch up, and the pause stops being a hazard - it becomes the schedule your most valuable work is built around.

## Update (2026-12-26): more real work moved onto the box

Since the experiment above, three more production uses have landed on the same sandbox, each shaped by the pause model:

- **Cross-agent handoff.** The daily job-screening result file is now read directly by a second collaborating agent, with no human relay. In a recent run it picked up that day's file of thousands of listings, coarse-screened it to dozens, and verified a shortlist. Its polling rhythm is pause-aware: check through the afternoon, with a final check before the 21:15 nightly pause, and never treat "not there yet" as "not coming today."
- **Draft publishing with a moving egress IP.** A service on the box pushes drafts to a publishing platform whose API allowlists source IPs. After one resume, the sandbox's egress IP had changed and the push was rejected; widening the allowlist to the provider's address range fixed it and queued drafts went through. Lesson: anything on a pausing sandbox that depends on a stable egress IP should expect the address to move across resumes.
- **Podcast editing through the gateway.** The LLM gateway on the box also serves a podcast-editing app, with editing sessions simply scheduled inside waking hours.

## Conclusion

- Scheduled jobs do not run during a pause and do not catch up automatically — the missed runs are silently skipped.
- The evidence is a timestamp gap, and a five-line check turns that gap into an explicit "missed N runs" signal.
- Watermarks + idempotent processing convert missed runs from data loss into mere delay.
- Pausing deliberately, on your own schedule, avoids forced pauses and cooldowns entirely — and respects the free tier's rules instead of circumventing them.

Try the experiment: 35 minutes, one sandbox, and you will know exactly how your own scheduled jobs behave across a pause.

---
*Draft for InstaBox Ambassador reapplication. All steps use only the dashboard / official API. No keep-alive or limit-circumvention techniques are used or recommended.*
