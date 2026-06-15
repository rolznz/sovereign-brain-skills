---
name: open-decisions
description: Track decisions the user hasn't made yet — open questions, with why they matter and the options on the table. Use whenever the user is weighing something, stuck on a choice, or names a decision they keep putting off. Saves one file per open decision in the open-decisions/ folder. (Once decided, record it with the decisions skill.)
metadata:
  author: rolznz
---

# Open Decisions

Track decisions the user still needs to make, one file per open decision, in the
`open-decisions/` folder of the brain. Naming the question — and *why it matters* — is
what forces it shut.

## When to use

The user is weighing a choice, feels stuck on one, or names a decision they keep
deferring.

## Where to write

`open-decisions/<slug>.md` (create the folder if missing). `<slug>` is a short
kebab-case version of the question, e.g. `open-decisions/hire-or-stay-solo.md`.

## Format

```markdown
# [The question]

- **Why it matters:** the cost of leaving it open
- **Deadline:** when it needs deciding (or N/A)

## Options
- **A —** … (pros / cons)
- **B —** … (pros / cons)

## Leaning
- <current lean, if any>
```

## Rules

- Push for a call when a decision is overdue.
- When the user decides, record it via the `decisions` skill and delete this file.
