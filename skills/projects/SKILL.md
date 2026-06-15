---
name: projects
description: Organize and maintain notes for the user's current, active projects. Use whenever the user starts a new project, works on an existing one, or wants to record progress, notes, tasks, or decisions tied to a specific project they're actively building. Saves one file per project in the projects/ folder.
metadata:
  author: rolznz
---

# Projects

Keep notes for the user's **current, active** projects, one file per project, in the
`projects/` folder of the brain. This is the living log for committed-but-small work —
distinct from `new-project-ideas` (the idea/evaluation) and `project-history` (finished
or shelved).

## When to use

The user starts a project, works on one, or wants to capture progress, notes, tasks, or
decisions for a specific active project.

## Where to write

`projects/<slug>.md` (create the folder if missing). `<slug>` is a short kebab-case
project name, e.g. `projects/sovereign-brain.md`. One file per project.

Once a project outgrows a single note (real code, many files), it should graduate to
its own **dedicated directory** outside the brain — that's beyond this skill's scope.

## Format

A project file is freeform but should usually open with:

```markdown
# [Project Name]

- **Status:** Active
- **Started:** YYYY-MM-DD

## Goal
- <what success looks like>

## Notes / Progress
- <dated notes, newest at top>

## Open Tasks
- [ ] <task>
```

## Rules

- Keep one source of truth per project; don't scatter the same project across files.
- When a project ends, summarize it into the `project-history` skill and remove or
  archive its active notes.
