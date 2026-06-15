# Sovereign Brain Skills

Optional skills for the [Sovereign Brain](https://github.com/rolznz/sovereign-brain) —
a local, private second brain. Each skill teaches your agent a structured workflow
and where to save it inside your brain folder.

## Install

From inside your brain folder:

```sh
npx skills add rolznz/sovereign-brain-skills
```

This installs all the skills below. Your agent activates each one automatically when
the conversation matches its description — no manual wiring.

## Skills

| Skill | What it does | Writes to |
|-------|--------------|-----------|
| [`daily-thoughts`](skills/daily-thoughts/SKILL.md) | Capture daily thoughts, mood, what's on your mind | `daily-thoughts/YYYY-MM-DD-<slug>.md` |
| [`session-notes`](skills/session-notes/SKILL.md) | Distill freeform discussions into dated notes (key ideas, not transcripts) | `session-notes/YYYY-MM-DD-<slug>.md` |
| [`upcoming-events`](skills/upcoming-events/SKILL.md) | Track dated events — conferences, meetups, appointments | `upcoming-events/YYYY-MM-DD-<slug>.md` |
| [`decisions`](skills/decisions/SKILL.md) | Log decisions made — the call, reasoning, outcome | `decisions/YYYY-MM-DD-<slug>.md` |
| [`todos`](skills/todos/SKILL.md) | Track action items and recurring tasks | `todos/<slug>.md` |
| [`open-decisions`](skills/open-decisions/SKILL.md) | Track decisions not yet made + why they matter | `open-decisions/<slug>.md` |
| [`new-project-ideas`](skills/new-project-ideas/SKILL.md) | Capture new project/business ideas, structured | `new-project-ideas/<slug>.md` |
| [`projects`](skills/projects/SKILL.md) | Notes for current, active projects | `projects/<slug>.md` |
| [`project-history`](skills/project-history/SKILL.md) | Record past/shelved projects with quick metrics | `project-history/<slug>.md` |
| [`people`](skills/people/SKILL.md) | People to collaborate with — opportunity + next step | `people/<slug>.md` |
| [`habit-tracker`](skills/habit-tracker/SKILL.md) | Track habits and check-ins with streaks | `habit-tracker/<slug>.md` |
| [`goals`](skills/goals/SKILL.md) | Track measurable targets (any domain) + progress | `goals/<slug>.md` |
| [`life-goals`](skills/life-goals/SKILL.md) | Capture directional long-term north-stars + milestones | `life-goals/<slug>.md` |
| [`time-wasters`](skills/time-wasters/SKILL.md) | Known distractions + the rule to curb them | `time-wasters/<slug>.md` |
| [`to-consume`](skills/to-consume/SKILL.md) | Queue of things to read / watch / listen to | `to-consume/<slug>.md` |
| [`takeaways`](skills/takeaways/SKILL.md) | Key insights from anything — books, talks, events, experiences | `takeaways/<slug>.md` |

All paths are relative to your brain folder — the folders appear there as you use the
skills, so the whole folder stays your single, backup-able brain.

## Conventions

Every skill follows the same rules, so the brain stays predictable:

- **Folder name === skill name.** A skill named `x-y` writes into `x-y/`.
- **One file per entry.**
- **Dates in filenames:** time-stamped entries (a thought, a session, an event) are
  `YYYY-MM-DD-<slug>.md` so they sort chronologically. Named entities (an idea, a
  project, a habit, a goal, a book) are `<slug>.md`.
- **`<slug>`** is always a short, kebab-case summary of the entry.

## Layout

```
skills/
  <skill-name>/SKILL.md   # name + description frontmatter, then the workflow
```

## License

The Unlicense — released into the public domain.
