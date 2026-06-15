---
name: upcoming-events
description: Track the user's upcoming events — conferences, meetups, appointments, anything with a date. Use whenever the user mentions an event they plan to attend or a dated commitment. Saves one file per event in the upcoming-events/ folder. (For undated action items, use the todos skill.)
metadata:
  author: rolznz
---

# Upcoming Events

Track the user's dated events — conferences, meetups, appointments — one file per
event, in the `upcoming-events/` folder of the brain.

## When to use

The user mentions an event or dated commitment they plan to attend. Undated action
items belong in the `todos` skill instead.

## Where to write

`upcoming-events/YYYY-MM-DD-<slug>.md` (create the folder if missing). Date is the
**event date** so files sort chronologically; `<slug>` is a short kebab-case name,
e.g. `upcoming-events/2026-09-12-bitcoin-conf.md`.

## Format

```markdown
# [Event Name]

- **Date:** YYYY-MM-DD (or a range)
- **Location:** Where
- **Notes:** Why you're going / who you'll meet / prep
```

## Rules

- Once an event has passed, delete its file (or, if it's worth remembering, capture the
  takeaways in a `takeaways` entry).
- For a multi-day event, use the start date in the filename.
