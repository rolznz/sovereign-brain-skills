---
name: project-history
description: Record the user's past or completed projects with quick metrics to spot patterns in what works. Use whenever the user mentions a project they finished, shelved, paused, or abandoned, or wants to reflect on past work, wins, and losses. Saves one file per past project in the project-history/ folder.
metadata:
  author: rolznz
---

# Project History

Track past projects, one file per project, in the `project-history/` folder of the
brain. Quick metrics so patterns in what works (and what doesn't) become visible.

## When to use

The user talks about a project that's done, shelved, or paused — or wants to log their
track record. Capture the outcome and the one-line lesson.

## Where to write

`project-history/<slug>.md` (create the folder if missing). `<slug>` is a short
kebab-case version of the project name, e.g. `project-history/newsletter-saas.md`.

## Format

```markdown
# [Project Name]

- **Year:** YYYY (or a range, e.g. 2023–2024)
- **Duration:** Days/Weeks/Months
- **Status:** Active/Shelved
- **Gain:** Amount earned (or $0), or can be non-monetary
- **Loss:** Time/money spent (or N/A for successful projects)
- **Why Shelved:** Reason it was abandoned or paused (or N/A for active projects)
- **Learning:** One sentence takeaway
```

- Ask for any missing details, but don't block — record what's known.
- The **Learning** line is the point. Always capture it.
