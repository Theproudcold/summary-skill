# Summary Templates

Use these templates as starting points. Keep notes concise and delete sections that do not apply.

## Task Summary

```md
---
type: task-summary
project: <project-name>
created: YYYY-MM-DD
summary_kind: task
tags:
  - type/task-summary
---

# <short title>

## Context

<Why this work was done.>

## Completed Work

- <What changed.>

## Technical Decisions

- <Decision and reason.>

## Verification

- `<command>`: <result>

## Risks And Follow-Ups

- <Remaining risk or next step.>

## Related

- <Links to commits, files, project notes, or Obsidian wikilinks.>
```

## Project Summary

```md
---
type: project-summary
project: <project-name>
created: YYYY-MM-DD
summary_kind: project
tags:
  - type/project-summary
---

# <project-name> Project Summary

## Purpose

<What this project is for.>

## Repository Shape

<Important directories, entry points, packages, services, or modules.>

## Current State

<What exists now and how complete it is.>

## Main Components

- <Component>: <responsibility>

## Key Decisions

- <Decision>: <trade-off or reason>

## Verification And Quality

- <Checks that passed or still need to run.>

## Open Risks

- <Risk or unknown.>

## Reusable Lessons

- <Potential knowledge note candidates.>
```

## Knowledge Note

```md
---
type: knowledge-note
project: <project-name>
domain: <domain>
created: YYYY-MM-DD
source: <source-note-or-project>
status: distilled
tags:
  - type/knowledge-note
  - domain/<domain>
---

# <reusable lesson title>

## Principle

<The reusable lesson in one or two sentences.>

## When To Use

<Signals that this applies.>

## Pattern

<Steps, checklist, or implementation pattern.>

## Example

<Concrete example from the project, with links when useful.>

## Related

- [[<related-note>]]
```

## SUMMARY_INDEX Entry

```md
| Date | Type | Title | Notes |
| --- | --- | --- | --- |
| YYYY-MM-DD | task | [title](./YYYY-MM-DD-title.md) | short note |
```

## Decision Table

Use this table before creating outputs:

```md
| Signal | Write project record | Write knowledge note | Update MOC |
| --- | --- | --- | --- |
| Routine implementation | yes | no | no |
| Bug fix with reusable diagnosis pattern | yes | yes | maybe |
| Architecture or trade-off decision | yes | yes | yes |
| Whole-project summary | yes | maybe | yes |
| Test-only cleanup with no broader lesson | yes | no | no |
```
