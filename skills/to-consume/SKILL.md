---
name: to-consume
description: Maintain the user's queue of things to read, watch, or listen to — books, audiobooks, films, podcasts, talks, articles. Use whenever the user mentions something they want to read/watch/listen to, or gets a recommendation. Saves one file per item in the to-consume/ folder. (To record takeaways from something worth remembering, use takeaways.)
metadata:
  author: rolznz
---

# To Consume

Maintain the user's queue of things to read, watch, or listen to — one file per item —
in the `to-consume/` folder of the brain. A wishlist across all media; takeaways from
the standouts belong in `takeaways`.

## When to use

The user mentions something they want to read, watch, or listen to, or gets a
recommendation.

## Where to write

`to-consume/<slug>.md` (create the folder if missing). `<slug>` is a short kebab-case
version of the title, e.g. `to-consume/the-mom-test.md` or `to-consume/dune.md`.

## Format

```markdown
# [Name]

- **Type:** book / audiobook / film / podcast / talk / article / …
- **Author:** author / creator / director (optional)
- **Status:** queued / in progress / done
- **Why:** why it's on the list / who recommended it (optional)
```

## Rules

- Move **Status** along as the user goes.
- When finished: if it's worth remembering, capture its takeaways in `takeaways`, then
  remove it from the queue; otherwise just delete it.
