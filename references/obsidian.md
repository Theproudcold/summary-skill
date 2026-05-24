# Obsidian Routing

Use this reference when writing to an Obsidian vault or when the user asks for knowledge-base output. For destination priority, vault discovery, config shape, and write-collision rules, read `references/routing.md`.

## Explicit Knowledge-Base Requests

When the user says to summarize into the knowledge base, write to the configured vault or knowledge-base path first. Do not silently write only to the project-local archive.

If the knowledge-base path is missing:

1. Search likely local vault locations before asking.
2. Ask the user to confirm a single strong candidate or choose among multiple candidates.
3. If no candidate is found, ask the user for the vault or knowledge-base path.
4. If the user skips configuration, write to the global fallback archive.
5. State that the fallback was used because no knowledge-base path was configured.

Project-local summaries may still be created as secondary records only when the user asks for both or the config explicitly enables dual writing. `references/routing.md` is the source of truth for this priority order.

## Vault Discovery

Strong Obsidian vault signals:

- A directory contains `.obsidian/`.
- A directory contains both Markdown notes and folders such as `MOCs/`, `Knowledge/`, `Projects/`, `Areas/`, or `Resources/`.
- Existing summary-skill config points to the path.

Search common roots such as `~/Documents`, `~/Obsidian`, `~/Knowledge`, iCloud Obsidian documents, CloudStorage, Dropbox, OneDrive, and Google Drive. Prefer exact `.obsidian/` matches over folder-name guesses. See `references/routing.md` for the full search order.

## Peer Skill Integration

If `obsidian-markdown` from `kepano/obsidian-skills` is installed, use it as the source of truth for Obsidian Flavored Markdown syntax:

- properties/frontmatter
- wikilinks and aliases
- embeds
- callouts
- comments
- Obsidian-specific rendering conventions

This `summary-skill` still decides what to summarize, where to route notes, which template to use, and how to avoid overwrites. Do not duplicate large chunks of `obsidian-markdown`; delegate syntax details to it when available.

## Organization Styles

Let the user decide the vault organization. Recommend a style only when helpful.

### PARA

Use when the vault already follows PARA or the user chooses it.

Default routing:

- Project records: `Projects/<project-name>/`
- Durable topic notes: `Resources/<domain>/`
- Long-running responsibilities: `Areas/<area>/`
- Completed or inactive records: `Archives/`

### Topic-Based

Use when the vault is organized by technical domains.

Suggested domains:

- `Frontend`
- `Backend`
- `AI`
- `DevOps`
- `Architecture`
- `Debugging`
- `Tools`
- `Data`
- `Security`
- `Uncategorized`

### Hybrid

Recommend this when the user wants both project records and reusable technical knowledge.

Default routing:

- Project records: `Projects/<project-name>/`
- Knowledge notes: `Knowledge/<domain>/`
- MOCs: `MOCs/`

### Custom

Use the user's exact directories. Confirm before creating new top-level folders.

## Obsidian Note Conventions

Use YAML frontmatter unless disabled:

```yaml
---
type: knowledge-note
project: project-name
domain: ai-agent
created: YYYY-MM-DD
source: project-summary
status: distilled
tags:
  - type/knowledge-note
  - domain/ai-agent
---
```

Use wikilinks unless disabled:

```md
关联项目：[[Projects/project-name/index|project-name]]
相关主题：[[AI Agent Skills]]、[[Technical Summary Workflow]]
```

Prefer stable tags:

- `type/task-summary`
- `type/project-summary`
- `type/knowledge-note`
- `type/decision`
- `type/debugging`
- `type/refactor`
- `status/draft`
- `status/distilled`
- `domain/frontend`
- `domain/backend`
- `domain/ai-agent`
- `domain/devops`
- `domain/architecture`
- `domain/tools`

Avoid creating many near-duplicate tags. Use the closest stable tag and add detail in text.

## MOC Guidance

Create or update an MOC only when it helps navigation.

Useful MOCs:

- `MOCs/AI Agent Skills.md`
- `MOCs/Debugging Patterns.md`
- `MOCs/Architecture Decisions.md`
- `MOCs/Project Summaries.md`

MOC entry format:

```md
- [[note-title]] - one-line reason this note matters.
```

## Knowledge Note Criteria

Create a knowledge note only when at least one is true:

- The lesson applies to future projects.
- The debugging pattern is likely to recur.
- The implementation reveals a reusable architecture or workflow.
- The decision explains a trade-off worth remembering.
- The tool usage saves future time.

Skip knowledge notes for routine edits, obvious changes, or work that only matters inside the current project.
