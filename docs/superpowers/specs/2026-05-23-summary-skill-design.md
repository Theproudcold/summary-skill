# Summary Skill Design

## Goal

Create a reusable Agent Skills-compatible skill for Codex, Claude Code, OpenCode, and similar tools that summarizes completed technical work into durable Markdown notes. The skill supports task-level summaries, user-triggered whole-project summaries, project-local archives, optional Obsidian vault publishing, and a global fallback archive.

## Modes

The skill supports two primary modes:

- Task summary: Use after a feature, bug fix, refactor, debugging session, test pass, or similar technical unit is complete.
- Project summary: Use when the user explicitly asks to summarize the whole project, a release, a milestone, or a longer development period.

The skill should not write a summary for casual chat, planning-only work, or exploratory discussion unless the user explicitly requests it.

## Archive Destinations

Use this priority order:

1. Project configuration from `.summary-skill.json`
2. Legacy project configuration from `.codex/summary-skill.json`
3. Global configuration from `~/.config/summary-skill/config.json`
4. Legacy Codex global configuration from `~/.codex/summary-skill/config.json`
5. Default project-local archive
6. Global fallback archive

Default project-local archive:

- Prefer `docs/tech-summaries/`
- If `docs/` does not exist, use `tech-summaries/`

Global fallback archive:

- `~/.local/share/summary-skill/<project-name>/`

## Obsidian Support

When Obsidian mode is enabled, publish durable knowledge notes to the configured vault. The user chooses the organization style; the skill may recommend but must not force one.

Supported organization styles:

- PARA: `Projects / Areas / Resources / Archives`
- Topic-based: technical domains such as `Frontend`, `Backend`, `AI`, `DevOps`, and `Tools`
- Hybrid: project records under `Projects`, reusable knowledge under `Knowledge`
- Custom: user-provided directories for project records, knowledge notes, MOCs, and templates

Obsidian notes should use:

- YAML frontmatter
- Wikilinks
- Stable tags
- MOC pages when useful
- Atomic knowledge notes when a reusable lesson exists

## Output Types

Each summary run may create:

- Project record: contextual implementation notes, changed areas, tests, decisions, risks, and follow-ups.
- Knowledge note: reusable technical lesson, debugging pattern, architectural decision, workflow insight, or tool usage note.
- Index update: add links to `SUMMARY_INDEX.md` or an Obsidian MOC when appropriate.

Do not create a knowledge note when there is no reusable insight. Avoid turning routine implementation details into knowledge-base noise.

## User Interaction

Ask only when needed:

- First Obsidian setup and vault path are missing.
- Organization style is unknown and cannot be inferred.
- Multiple archive destinations are plausible.
- The summary node is unclear.
- The user asks to override defaults.

Once configured, reuse defaults and avoid asking repetitive questions.

## Configuration

Project-level config:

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

Global config uses the same shape at:

```text
~/.config/summary-skill/config.json
```

Legacy Codex config at `~/.codex/summary-skill/config.json` remains supported when it already exists.

## Cross-Agent Compatibility

Use only `name` and `description` in shared `SKILL.md` frontmatter. Keep platform-specific metadata optional. `agents/openai.yaml` may exist for Codex UI metadata, but Claude Code and OpenCode must be able to ignore it without losing core behavior.

## Testing And Validation

Validate the skill by checking:

- `SKILL.md` has only required frontmatter fields.
- `agents/openai.yaml` follows the expected interface format.
- Reference files are discoverable from `SKILL.md`.
- The workflow covers task-level and project-level summary requests.
- Obsidian behavior remains configurable instead of hard-coded.
- The shared skill remains usable in Codex, Claude Code, and OpenCode without platform-specific frontmatter.
