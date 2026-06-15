---
name: goals
description: Track the user's concrete, measurable goals across any domain — fitness ("100kg deadlift", "run 21km"), finance ("save $50k"), learning ("read 24 books"), career ("ship 4 projects"), etc. — with progress toward each. Use whenever the user names a specific target or logs progress toward one. Saves one file per goal in the goals/ folder. (For directional, qualitative north-stars use life-goals; for recurring check-ins use habit-tracker.)
metadata:
  author: rolznz
---

# Goals

Track the user's concrete, measurable targets, one file per goal, in the `goals/`
folder of the brain. Any domain — each goal has a target, a current value, and a dated
progress log so you can see the trend.

## When to use

The user names a specific, measurable target (a lift, a distance, an amount, a count) or
logs progress toward one. Directional, qualitative aspirations ("be financially
independent") belong in `life-goals`; recurring check-ins belong in `habit-tracker`.

## Where to write

`goals/<slug>.md` (create the folder if missing). `<slug>` is a short kebab-case
version of the goal, e.g. `goals/100kg-deadlift.md` or `goals/save-50k.md`.

## Format

```markdown
# [Goal]

- **Domain:** fitness / finance / learning / career / health / …
- **Target:** e.g. 100kg deadlift
- **Current:** e.g. 85kg
- **Status:** in progress / achieved
- **Target date:** YYYY-MM-DD (or N/A)

## Progress
- 2026-06-15 — <e.g. 85kg × 1>
```

## Rules

- Newest entry at the top of the progress log; use today's date.
- Update **Current** when the user hits a new milestone; flip **Status** to `achieved`
  when the target is met.
- Acknowledge milestones; flag stalls.
