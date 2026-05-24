# Routing And Write Safety

Use this reference when deciding where to write summaries, how to find a knowledge base, or how to avoid overwriting existing notes.

## Destination Priority

First honor explicit destination intent from the user's current message.

If the user says "knowledge base", "知识库", "我的知识库", "整理到知识库", "Obsidian", "vault", "MOC", or asks to publish reusable knowledge, route to the configured knowledge base or Obsidian vault before considering project-local archives.

Use destinations in this order:

1. Explicit user destination in the current request.
2. Obsidian or knowledge-base config when the user asks for knowledge-base output.
3. Project config: `.summary-skill.json`
4. Legacy project config: `.codex/summary-skill.json`
5. Global config: `~/.config/summary-skill/config.json`
6. Legacy Codex global config: `~/.codex/summary-skill/config.json`
7. Default project-local archive.
8. Global fallback archive.

Project-local summaries may still be created as secondary records only when the user asks for both outputs or config explicitly enables dual writing.

## Knowledge Base Discovery

When the user says "my knowledge base", "我的知识库", "整理到知识库", or "写到 Obsidian" and no configured path is found, discover likely destinations before asking.

Search in this order:

1. Config files: `.summary-skill.json`, `.codex/summary-skill.json`, `~/.config/summary-skill/config.json`, `~/.codex/summary-skill/config.json`.
2. Current workspace and parent folders for `.obsidian/`.
3. Common vault locations:
   - `~/Documents`
   - `~/Obsidian`
   - `~/Knowledge`
   - `~/Library/Mobile Documents/iCloud~md~obsidian/Documents`
   - `~/Library/CloudStorage`
   - `~/Dropbox`
   - `~/OneDrive`
   - `~/Google Drive`
4. Directories containing `.obsidian/`, `MOCs/`, `Knowledge/`, `Projects/`, or many Markdown notes.

Prefer exact `.obsidian/` matches over folder-name guesses.

If exactly one strong candidate is found, ask for quick confirmation before writing. If multiple candidates are found, list the top 3 with short reasons and ask the user to choose. After the user confirms, offer to save it to `~/.config/summary-skill/config.json`.

## Obsidian Vault Mode

Use Obsidian mode when a config enables it or the user asks to write to an Obsidian vault or knowledge base.

Before writing to Obsidian, know these values when possible:

- `vaultPath`
- organization style: `para`, `topic`, `hybrid`, or `custom`
- project records directory
- knowledge notes directory
- MOC directory, if enabled
- whether to use wikilinks, frontmatter, Dataview fields, and tags

If `vaultPath` is missing, discover candidates before asking. If organization style is missing, inspect the vault structure when possible and recommend a style, but let the user choose.

For Obsidian-specific note syntax, use `obsidian-markdown` when available. This skill still decides summary scope, routing, template choice, and non-destructive writes.

## Non-Destructive Writes

Never overwrite an existing summary note unless the user explicitly asks to update that note.

If two summaries refer to the same file, project, or milestone but from different contexts:

- Create separate notes when the context differs meaningfully, such as frontend vs backend, API vs UI, or task vs project.
- Add a unique suffix to the filename when needed, such as `-frontend`, `-backend`, `-api`, `-ui`, or a short timestamp suffix.
- Keep a shared `SUMMARY_INDEX.md` or MOC as the place that links related notes together.
- If the user asks for a single merged note, read the existing note first and append or merge sections instead of replacing the whole file.

Treat summaries as append-only records by default. Overwrite only when the user explicitly wants a replacement.

## Config Shape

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
