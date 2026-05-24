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

## Language Policy

Choose the note language before selecting or writing a template.

Language priority:

1. User's explicit request in the current message.
2. Project or global config `language.noteLanguage`.
3. Existing summaries in the target folder.
4. Obsidian vault language conventions.
5. User's conversation language.

Use Chinese headings and Chinese prose when the user works in Chinese. Keep code identifiers, commands, file paths, package names, API names, errors, logs, and commit hashes unchanged. For mixed Chinese/English projects, write explanations in Chinese and preserve technical nouns in their original form when translation would reduce precision.

Do not switch languages inside one note unless the user asks for bilingual output. If a custom template declares `language`, prefer templates matching the selected note language.

## Compatibility

This skill uses the shared `SKILL.md` pattern: a folder containing this file plus optional references. Do not rely on agent-specific frontmatter fields, shell injections, hooks, or tool names in the main workflow.

For install locations and platform notes for Codex, Claude Code, and OpenCode, read `references/compatibility.md`.

## Modes

Choose one mode before writing:

- **Task summary**: Use after a feature, bug fix, refactor, debugging session, test pass, implementation step, or technical decision is complete.
- **Project summary**: Use when the user asks to summarize the whole project, a milestone, release, sprint, recent work period, or current repository state. Inspect project structure, docs, configuration, major modules, recent commits when available, and existing summaries before writing.

If the mode is unclear, ask the user whether they want a task summary or project summary.

## Destination Priority

First honor explicit destination intent from the user's current message. If the user says "knowledge base", "知识库", "Obsidian", "vault", "MOC", or asks to publish reusable knowledge, route to the configured knowledge base or Obsidian vault before considering project-local archives.

Use destinations in this order:

1. Explicit user destination in the current request.
2. Obsidian or knowledge-base config when the user asks for knowledge-base output.
3. Project config: `.summary-skill.json`
4. Legacy project config: `.codex/summary-skill.json`
5. Global config: `~/.config/summary-skill/config.json`
6. Legacy Codex global config: `~/.codex/summary-skill/config.json`
7. Default project-local archive
8. Global fallback archive

Default project-local archive:

- Use `docs/tech-summaries/` when `docs/` exists or when creating project docs is appropriate.
- Use `tech-summaries/` when the project has no `docs/` directory.

Global fallback archive:

- Use `~/.local/share/summary-skill/<project-name>/` when the project should not be modified or no better destination exists.
- If an existing legacy Codex archive exists at `~/.codex/tech-summaries/<project-name>/`, keep using it unless the user asks to migrate.

## Obsidian Vault Mode

Use Obsidian mode when a config enables it or the user asks to write to an Obsidian vault or knowledge base.

When the user explicitly asks to summarize into the knowledge base, do not default to the project-local archive. If no knowledge-base path or Obsidian vault is configured, ask for the destination path. If the user wants to continue without setting it, use the global fallback archive and clearly state that no knowledge-base path was configured.

If the `obsidian-markdown` skill is available, use it for Obsidian-specific Markdown details such as properties, wikilinks, embeds, callouts, and note rendering conventions. Keep this skill responsible for summary scope, routing, template choice, and non-destructive writes.

Before writing to Obsidian, know these values:

- `vaultPath`
- organization style: `para`, `topic`, `hybrid`, or `custom`
- project records directory
- knowledge notes directory
- MOC directory, if enabled
- whether to use wikilinks, frontmatter, Dataview fields, and tags

If `vaultPath` is missing, ask the user for it. If organization style is missing, inspect the vault structure when possible and recommend a style, but let the user choose.

For Obsidian-specific routing and note conventions, read `references/obsidian.md`.
When the selected note language is Chinese, also read `references/obsidian.zh-CN.md`.

## Summary Types

Create only the useful outputs for the current run:

- **Project record**: Work context, changed areas, key decisions, tests or checks, risks, and follow-ups.
- **Knowledge note**: Reusable lesson, debugging pattern, architectural insight, tool workflow, or decision principle.
- **Index or MOC update**: Link new notes from `SUMMARY_INDEX.md` or an Obsidian MOC.

Do not create a knowledge note for routine implementation work with no reusable lesson. Noise is the enemy; do not build a Markdown junk drawer.

## Template Selection

Use templates as flexible starting points, not rigid forms.

Template priority:

1. Project custom templates: `.summary-skill/templates/`
2. Legacy project custom templates: `.codex/summary-skill/templates/`
3. Global custom templates: `~/.config/summary-skill/templates/`
4. Legacy Codex global templates: `~/.codex/summary-skill/templates/`
5. Built-in templates from `references/templates.md`

Before writing a summary, scan available custom templates when the directories exist. Choose the most suitable template based on:

- summary mode: task, project, knowledge note, decision, debugging, release, refactor
- scope: frontend, backend, API, UI, DevOps, architecture, shared
- language: zh-CN, en, bilingual, or auto
- destination: project archive, Obsidian vault, global fallback
- user's explicit instruction

If no custom template fits, use the built-in template and delete irrelevant sections. If multiple custom templates fit equally well, choose the narrower one. Ask the user only when the choice would materially change the output.

Users may ask the agent to append or create templates. When doing so:

- Add project-specific templates under `.summary-skill/templates/` unless the user asks for a global template.
- Add global templates under `~/.config/summary-skill/templates/`.
- Do not overwrite an existing template silently.
- Include short metadata at the top of each template so future agents can select it.
- Keep templates concise; do not turn them into policy documents.

## Non-Destructive Writes

Never overwrite an existing summary note unless the user explicitly asks to update that note.

If two summaries refer to the same file, project, or milestone but from different contexts:

- Create separate notes when the context differs meaningfully, such as frontend vs backend, API vs UI, or task vs project.
- Add a unique suffix to the filename when needed, such as `-frontend`, `-backend`, `-api`, `-ui`, or a short timestamp suffix.
- Keep a shared `SUMMARY_INDEX.md` or MOC as the place that links related notes together.
- If the user asks for a single merged note, read the existing note first and append or merge sections instead of replacing the whole file.

Treat summaries as append-only records by default. Overwrite only when the user explicitly wants a replacement.

## Workflow

1. Determine whether the user wants a task summary or project summary.
2. Scan before deciding: inspect available configs, existing summary folders, docs, project structure, recent commits, changed files, and Obsidian vault shape when relevant.
3. Resolve explicit destination intent first, especially knowledge-base or Obsidian requests, then apply the priority order.
4. If a note already exists for the same topic, decide whether to create a sibling note or merge into the existing note. Do not overwrite silently.
5. If needed, ask one concise question to resolve missing destination, Obsidian vault, organization style, or summary scope.
6. Decide whether the work contains reusable knowledge worth extracting.
7. Write the project record, knowledge note, and index or MOC updates that are actually useful.
8. Report the written paths and any skipped outputs with a short reason.

## File Naming

Use concise, stable Markdown filenames:

```text
YYYY-MM-DD-short-title.md
```

Use lowercase words separated by hyphens for English titles. For Chinese titles, keep a short readable title and avoid punctuation that is awkward in filenames.

When the same base title could collide, add a short disambiguator:

```text
YYYY-MM-DD-short-title-frontend.md
YYYY-MM-DD-short-title-backend.md
YYYY-MM-DD-short-title-api.md
```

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
    "writeKnowledgeNotes": "auto",
    "templateDirs": [
      ".summary-skill/templates",
      "~/.config/summary-skill/templates"
    ]
  },
  "language": {
    "noteLanguage": "auto",
    "headingStyle": "auto",
    "preserveTechnicalTerms": true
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
