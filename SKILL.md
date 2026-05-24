---
name: summary-skill
description: Use when the user asks to summarize completed technical work, project status, milestones, releases, debugging sessions, refactors, implementations, test results, technical decisions, or to publish durable notes into a project archive, Obsidian vault, or knowledge base.
---

# Technical Summary Skill

Use this skill to turn completed technical work into useful Markdown records. Favor concise, durable notes over transcript-style logs.

## Core Rules

- Reply in the user's language unless the user asks otherwise.
- Preserve code identifiers, commands, paths, logs, and error messages exactly.
- Keep the core skill portable across Codex, Claude Code, OpenCode, and other Agent Skills-compatible tools.
- Summarize only meaningful technical completion points unless the user explicitly asks for a summary.
- Support both task-level and project-level summaries.
- Prefer existing project conventions before introducing new folders.
- Ask only when required; reuse project or global configuration when available.
- Do not force an Obsidian organization method. Recommend defaults, but let the user choose.

## Compatibility

This skill uses the shared `SKILL.md` pattern: a folder containing this file plus optional references. Do not rely on agent-specific frontmatter fields, shell injections, hooks, or tool names in the main workflow.

For install locations and platform notes for Codex, Claude Code, and OpenCode, read `references/compatibility.md`.

## Modes

Choose one mode before writing:

- **Task summary**: Use after a feature, bug fix, refactor, debugging session, test pass, implementation step, or technical decision is complete.
- **Project summary**: Use when the user asks to summarize the whole project, a milestone, release, sprint, recent work period, or current repository state. Inspect project structure, docs, configuration, major modules, recent commits when available, and existing summaries before writing.

If the mode is unclear, ask the user whether they want a task summary or project summary.

## Destination Priority

Use destinations in this order:

1. Project config: `.summary-skill.json`
2. Legacy project config: `.codex/summary-skill.json`
3. Global config: `~/.config/summary-skill/config.json`
4. Legacy Codex global config: `~/.codex/summary-skill/config.json`
5. Default project-local archive
6. Global fallback archive

Default project-local archive:

- Use `docs/tech-summaries/` when `docs/` exists or when creating project docs is appropriate.
- Use `tech-summaries/` when the project has no `docs/` directory.

Global fallback archive:

- Use `~/.local/share/summary-skill/<project-name>/` when the project should not be modified or no better destination exists.
- If an existing legacy Codex archive exists at `~/.codex/tech-summaries/<project-name>/`, keep using it unless the user asks to migrate.

## Obsidian Vault Mode

Use Obsidian mode when a config enables it or the user asks to write to an Obsidian vault or knowledge base.

Before writing to Obsidian, know these values:

- `vaultPath`
- organization style: `para`, `topic`, `hybrid`, or `custom`
- project records directory
- knowledge notes directory
- MOC directory, if enabled
- whether to use wikilinks, frontmatter, Dataview fields, and tags

If `vaultPath` is missing, ask the user for it. If organization style is missing, inspect the vault structure when possible and recommend a style, but let the user choose.

For Obsidian-specific routing and note conventions, read `references/obsidian.md`.

## Summary Types

Create only the useful outputs for the current run:

- **Project record**: Work context, changed areas, key decisions, tests or checks, risks, and follow-ups.
- **Knowledge note**: Reusable lesson, debugging pattern, architectural insight, tool workflow, or decision principle.
- **Index or MOC update**: Link new notes from `SUMMARY_INDEX.md` or an Obsidian MOC.

Do not create a knowledge note for routine implementation work with no reusable lesson. Noise is the enemy; do not build a Markdown junk drawer.

## Workflow

1. Determine whether the user wants a task summary or project summary.
2. Scan before deciding: inspect available configs, existing summary folders, docs, project structure, recent commits, changed files, and Obsidian vault shape when relevant.
3. Resolve destination configuration using the priority order.
4. If needed, ask one concise question to resolve missing destination, Obsidian vault, organization style, or summary scope.
5. Decide whether the work contains reusable knowledge worth extracting.
6. Write the project record, knowledge note, and index or MOC updates that are actually useful.
7. Report the written paths and any skipped outputs with a short reason.

## File Naming

Use concise, stable Markdown filenames:

```text
YYYY-MM-DD-short-title.md
```

Use lowercase words separated by hyphens for English titles. For Chinese titles, keep a short readable title and avoid punctuation that is awkward in filenames.

Maintain a project index when writing project-local summaries:

```text
SUMMARY_INDEX.md
```

For reusable templates, read `references/templates.md`.

## Configuration Shape

Project config and global config use the same shape:

```json
{
  "archive": {
    "projectDir": "docs/tech-summaries",
    "writeProjectSummary": true,
    "writeKnowledgeNotes": "auto"
  },
  "obsidian": {
    "enabled": true,
    "vaultPath": "/path/to/vault",
    "organization": "hybrid",
    "projectDir": "Projects",
    "knowledgeDir": "Knowledge",
    "mocDir": "MOCs",
    "useWikilinks": true,
    "useFrontmatter": true,
    "useDataviewFields": true
  }
}
```

Do not create or overwrite config files unless the user approves or the task explicitly asks to initialize configuration.
