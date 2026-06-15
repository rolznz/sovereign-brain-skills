---
name: todos
description: Track the user's action items and recurring tasks. Use whenever the user mentions something they need to do, a task, a deadline, or a recurring reminder — or asks what's on their plate. Saves one file per task in the todos/ folder. (For dated events like conferences or meetups, use the upcoming-events skill.)
metadata:
  author: rolznz
---

# Todos

Track the user's action items and recurring tasks, one file per task, in the `todos/`
folder of the brain. To show what's on their plate, read the folder.

## When to use

The user mentions a task they need to do, a deadline, or a recurring reminder. Add,
update, or clear tasks. Dated events (conferences, meetups) belong in the
`upcoming-events` skill instead.

## Where to write

`todos/<slug>.md` (create the folder if missing). `<slug>` is a short kebab-case
version of the task, e.g. `todos/back-up-to-pen-drive.md`.

## Format

```markdown
# <task>

- **Type:** action / recurring
- **Due:** YYYY-MM-DD (or N/A)
- **Notes:** <anything relevant>
```

## Rules

- **When a task is done, delete its file** — don't keep it. Nothing is worth keeping
  unless the user explicitly says so.
- For **recurring** tasks, when acknowledged/completed, roll the **Due** date forward
  (e.g. +7 days) instead of deleting.
- Keep each file tight. These are working notes, not an archive.
