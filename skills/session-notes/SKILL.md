---
name: session-notes
description: Capture the distilled takeaways of a freeform discussion or working session into a dated note — key ideas, decisions, open questions (not a transcript). Use when a brainstorm or deep-dive chat should be saved but doesn't fit a more specific skill. Saves one file per session in the session-notes/ folder.
metadata:
  author: rolznz
---

# Session Notes

Save the distilled takeaways of a freeform discussion or working session, one file per
session, in the `session-notes/` folder of the brain. Store key ideas, **not** raw
transcripts.

## When to use

A brainstorm, deep-dive, or working discussion produces things worth keeping, and it
doesn't fit a more specific skill (a passing thought → `daily-thoughts`, a new idea →
`new-project-ideas`, work on a specific project → `projects`). Save the signal.

## Where to write

`session-notes/YYYY-MM-DD-<slug>.md` (create the folder if missing). Date is today;
`<slug>` is a short kebab-case topic, e.g. `session-notes/2026-06-15-pricing-model.md`.

## Format

```markdown
# [Topic]

**Date:** YYYY-MM-DD

## Key Ideas
- <distilled point>

## Decisions / Conclusions
- <what was decided, if anything>

## Open Questions / Next Steps
- <follow-ups>
```

## Rules

- Save **summarized key ideas after every meaningful exchange** — don't wait for the
  end of the session, and don't store the raw back-and-forth.
- Append to the same day's file when continuing the same topic; start a new file for a
  new topic.
- If an idea is really a new project, also use `new-project-ideas`; follow-up actions
  belong in `todos`.
