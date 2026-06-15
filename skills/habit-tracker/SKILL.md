---
name: habit-tracker
description: Track the user's habits and daily check-ins, with streaks to keep momentum visible. Use whenever the user wants to start tracking a habit, log that they did (or skipped) one today, or check how a habit or streak is going. Saves one file per habit in the habit-tracker/ folder.
metadata:
  author: rolznz
---

# Habit Tracker

Track habits, one file per habit, in the `habit-tracker/` folder of the brain. Keep it
minimal — the goal is momentum, not bookkeeping.

## When to use

The user wants to start a habit, log that they did one today, mark a miss, or check
their streak.

## Where to write

`habit-tracker/<slug>.md` (create the folder if missing). `<slug>` is a short
kebab-case version of the habit name, e.g. `habit-tracker/morning-run.md`.

## Format

```markdown
# [Habit Name]

- **Cadence:** daily / weekly / 3× a week
- **Started:** YYYY-MM-DD
- **Current streak:** 4

## Log
- 2026-06-15 ✅
- 2026-06-14 ✅
- 2026-06-13 ❌ (missed)
```

- Use today's date. Newest check-in at the top of the log.
- Recompute **Current streak** on each check-in: a ✅ extends it, a miss resets to 0.
- Don't nag; surface a broken streak plainly.
