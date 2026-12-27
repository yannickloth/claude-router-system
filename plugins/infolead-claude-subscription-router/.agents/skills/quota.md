---
name: quota
description: Legacy name for a local queue/capacity status view — local ranks are free and single-slot sequential (no subscription quota)
model: proxy/08-l-warrant-officer
tools: Bash, Read
---

# Local Capacity and Queue Status (legacy `/quota` alias)

Local ranks are free and single-slot sequential. There is no subscription quota,
daily reset, or paid-token budget to report. This skill name is kept as a legacy
alias and now reports the local work queue and scheduling status.

## Usage

```bash
/quota              # Show local queue status and tonight's schedule
/quota forecast     # Show queued work by scheduled slot
/quota history      # Show recent completed work
```

## What to report

- No quota limits or resets: `proxy/08-l-warrant-officer` and
  `proxy/11-l-lieutenant` are free local ranks, executed one request at a time.
- Queued overnight work from the temporal scheduler queue file
  (`$HOME/.claude/infolead-claude-subscription-router/state/temporal-work-queue.json`),
  if present: item count, priority, estimated duration, and scheduled start.
- Reminder that local agents must run sequentially; paid ranks are explicit
  escalation only.

## Legacy note

The old Haiku/Sonnet/Opus quota display and `implementation/quota_tracker.py`
workflow are retired and must not be invoked. Do not treat legacy `quota` fields
in queue files as billing limits; they are retained only for schema compatibility.
