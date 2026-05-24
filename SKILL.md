---
name: summary-skill
description: Use when the user asks to summarize completed technical work, project status, milestones, releases, debugging sessions, refactors, implementations, test results, technical decisions, or to publish durable notes into a project archive, Obsidian vault, or knowledge base. Also use for multilingual requests such as 总结, 项目总结, 技术亮点, 复盘, 整理到知识库, 写到 Obsidian, resumen, resumir, résumé, synthèse, Zusammenfassung, technische Highlights, and ナレッジベース.
---

# Technical Summary Skill

Use this skill to turn completed technical work into useful Markdown records. Favor concise, durable notes over transcript-style logs.

## Core Rules

- Reply in the user's language unless the user asks otherwise.
- Preserve code identifiers, commands, paths, logs, and error messages exactly.
- Keep the skill portable across Codex, Claude Code, OpenCode, and other Agent Skills-compatible tools.
- Summarize only meaningful technical completion points unless the user explicitly asks for a summary.
- Support both task-level and project-level summaries.
- Prefer existing project, vault, and template conventions before introducing new folders.
- Ask only when required; reuse project or global configuration when available.
- Do not force an Obsidian organization method. Recommend defaults, but let the user choose.
- Treat summaries as append-only records by default. Do not overwrite existing notes silently.

## Reference Map

Read only the reference files needed for the current request:

- Ambiguous ownership, unsupported requests, overwrite safety, or peer-skill handoff: `references/boundaries.md`; for Chinese users also read `references/boundaries.zh-CN.md`.
- Note language, multilingual triggers, translated headings, or template language fallback: `references/language.md`; for Chinese users also read `references/language.zh-CN.md`.
- Knowledge-base routing, Obsidian destination discovery, config shape, or collision handling: `references/routing.md`; for Chinese knowledge-base requests also read `references/routing.zh-CN.md`.
- Obsidian-specific routing and note conventions: `references/obsidian.md`
- Chinese Obsidian output conventions: `references/obsidian.zh-CN.md`
- Custom and built-in templates: `references/templates.md`
- Codex, Claude Code, and OpenCode install notes: `references/compatibility.md`

When the user works in Chinese or asks for Chinese knowledge-base output, prefer the corresponding `*.zh-CN.md` reference when it exists.

## Compatibility

This skill uses the shared `SKILL.md` pattern: a folder containing this file plus optional references. Do not rely on agent-specific frontmatter fields, shell injections, hooks, or tool names in the main workflow.

## Modes

Choose one mode before writing:

- **Task summary**: Use after a feature, bug fix, refactor, debugging session, test pass, implementation step, or technical decision is complete.
- **Project summary**: Use when the user asks to summarize the whole project, a milestone, release, sprint, recent work period, or current repository state. Inspect project structure, docs, configuration, major modules, recent commits when available, and existing summaries before writing.

If the mode is unclear and the output would differ materially, ask whether the user wants a task summary or project summary.

## Workflow

1. Determine whether the user wants a task summary or project summary.
2. Choose the note language. Read `references/language.md` for multilingual or template-language decisions.
3. Resolve the destination. For knowledge-base, Obsidian, or "my vault" requests, read `references/routing.md` before considering project-local archives.
4. Scan before deciding: inspect configs, existing summary folders, docs, project structure, recent commits, changed files, and Obsidian vault shape when relevant.
5. Select the most suitable custom or built-in template. Read `references/templates.md` when templates matter.
6. If a note already exists for the same topic, create a sibling note or merge by appending only when the user asked for one combined note.
7. Decide whether the work contains reusable knowledge worth extracting.
8. Write only useful outputs: project record, knowledge note, and index or MOC updates.
9. Report the written paths and any skipped outputs with a short reason.

## Destination Defaults

Honor explicit destination intent first. If the user says "knowledge base", "知识库", "我的知识库", "整理到知识库", "Obsidian", "vault", or "MOC", route to the configured knowledge base or discovered Obsidian vault before using a project-local archive.

Default project-local archive:

- `docs/tech-summaries/` when `docs/` exists or project docs are appropriate.
- `tech-summaries/` when the project has no `docs/` directory.

Global fallback archive:

- `~/.local/share/summary-skill/<project-name>/`
- Existing legacy archive `~/.codex/tech-summaries/<project-name>/` may continue to be used unless the user asks to migrate.

## Summary Types

Create only the useful outputs for the current run:

- **Project record**: Work context, changed areas, key decisions, tests or checks, risks, and follow-ups.
- **Knowledge note**: Reusable lesson, debugging pattern, architectural insight, tool workflow, or decision principle.
- **Index or MOC update**: Link new notes from `SUMMARY_INDEX.md` or an Obsidian MOC.

Do not create a knowledge note for routine implementation work with no reusable lesson. Noise is the enemy; do not build a Markdown junk drawer.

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

Do not create or overwrite config files unless the user approves or the task explicitly asks to initialize configuration.
