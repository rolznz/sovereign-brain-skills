---
name: decisions
description: Log decisions the user has made — the call, the reasoning at the time, and (later) how it turned out. Use whenever the user makes a meaningful decision worth remembering or revisiting. Saves one file per decision in the decisions/ folder. (For decisions not yet made, use the open-decisions skill.)
metadata:
  author: rolznz
---

# Decisions

Log decisions the user has made, one file per decision, in the `decisions/` folder of
the brain. Dated, so you can revisit what you knew at the time.

## When to use

The user makes a meaningful decision worth remembering or revisiting later.

## Where to write

`decisions/YYYY-MM-DD-<slug>.md` (create the folder if missing). Date is when the
decision was made; `<slug>` is a short kebab-case summary, e.g.
`decisions/2026-06-15-self-host-not-cloud.md`.

## Format

```markdown
# [Decision]

**Date:** YYYY-MM-DD

- **Decision:** what was chosen
- **Why:** the reasoning at the time
- **Alternatives considered:** what was rejected, and why

## Outcome
- <filled in later: how it played out>
```

## Rules

- Capture the reasoning **at the time** — that's what makes it useful to revisit.
- Come back later and fill in **Outcome** to learn from how the call aged.
