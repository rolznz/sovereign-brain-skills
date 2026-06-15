---
name: daily-thoughts
description: Capture the user's daily thoughts, mood, and what's on their mind. Use whenever the user shares a passing thought, reflection, how they're feeling, or what they're focused on today — a window into their current mental state. Saves one file per thought in the daily-thoughts/ folder.
metadata:
  author: rolznz
---

# Daily Thoughts

Capture the user's day-to-day thoughts and mental state, one file per thought, in the
`daily-thoughts/` folder of the brain.

## When to use

The user drops a thought, a mood, a worry, or what's on their mind. Keep it
lightweight — capture it, don't interrogate.

## Where to write

`daily-thoughts/YYYY-MM-DD-<slug>.md` (create the folder if missing). Date is today;
`<slug>` is a short kebab-case summary, e.g. `daily-thoughts/2026-06-15-feeling-stuck.md`.

## Format

```markdown
# <short title>

**Date:** YYYY-MM-DD

<the thought, a sentence or two — summarized, not transcribed>
```

- One thought per file. Keep it brief.
