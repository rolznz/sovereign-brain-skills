---
name: takeaways
description: Capture the user's key takeaways and insights from anything worth remembering — a book, audiobook, article, podcast, talk, film, tool, event, conversation, or personal experience. Use when the user shares a lesson learned, an insight that stuck, or what they got out of something. Saves one file per source in the takeaways/ folder.
metadata:
  author: rolznz
---

# Takeaways

Capture the distilled insights the user wants to keep — one file per source — in the
`takeaways/` folder of the brain. Source-agnostic: the point is the **insight**, not the
medium it came from.

## When to use

The user shares a lesson learned, an insight that stuck, or what they got out of a book,
talk, event, conversation, or experience. (For the distilled output of a working or
brainstorm *session*, use `session-notes` instead.)

## Where to write

`takeaways/<slug>.md` (create the folder if missing). `<slug>` is a short kebab-case
name for the source, e.g. `takeaways/the-mom-test.md` or `takeaways/bitcoin-conf-2026.md`.

## Format

```markdown
# [Title / what it was]

- **Source:** book / audiobook / article / podcast / talk / film / tool / event / conversation / experience / …
- **Context:** one line — what it was / why it mattered (optional)
- **Rating:** ⭐⭐⭐⭐⭐ (optional, for things you'd recommend)

## Key Takeaways
- <the insight that stuck>
```

## Rules

- Keep takeaways to what genuinely changed the user's thinking — not a summary.
- If it came off the `to-consume` queue, capture it here and remove the queue entry.
