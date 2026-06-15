---
name: life-goals
description: Capture and track the user's directional life goals — the big, qualitative north-stars they want to achieve over years or a lifetime (e.g. "be financially independent", "be a present parent"). Use whenever the user names a long-term ambition or something they want to become. Saves one file per goal in the life-goals/ folder. (For concrete, measurable targets like "100kg deadlift" or "save $50k" use the goals skill.)
metadata:
  author: rolznz
---

# Life Goals

Capture the user's big-picture goals, one file per goal, in the `life-goals/` folder of
the brain. These are the north stars the day-to-day work should ladder up to.

## When to use

The user names a long-term, directional ambition or something they want to become.
Capture it, and connect day-to-day projects and todos back to it where relevant. A
concrete, measurable target ("save $50k", "run 21km") belongs in the `goals` skill.

## Where to write

`life-goals/<slug>.md` (create the folder if missing). `<slug>` is a short kebab-case
version of the goal, e.g. `life-goals/financial-independence.md`.

## Format

```markdown
# [Goal]

- **Timeframe:** e.g. 1 year / 5 years / lifetime
- **Why:** what it means to the user
- **Status:** not started / in progress / done

## Milestones
- [ ] <key checkpoint>
```

## Rules

- If a goal is vague or unrealistic, say so and help sharpen it.
- Tie progress back here — note when a project or habit moves a goal forward.
