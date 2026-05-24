# Boundaries

Use this reference when a summary request is ambiguous, overlaps with another skill, or may cause destructive writes.

## This Skill Owns

- Intent detection for technical summaries, retrospectives, project summaries, and knowledge-base publication.
- Summary scope: task, project, release, debugging, refactor, decision, or knowledge note.
- Destination routing: project archive, global archive, configured knowledge base, or Obsidian vault.
- Template selection and lightweight template creation.
- Language selection for headings and prose.
- Non-destructive write behavior, filename collision handling, and index or MOC linking.

## This Skill Does Not Own

- Implementing product features, fixing bugs, or changing source code unrelated to the summary request.
- Running full project test plans unless needed to verify the summary facts.
- Obsidian Flavored Markdown syntax details; use `obsidian-markdown` when available.
- Obsidian CLI operations; use `obsidian-cli` when direct vault automation is required.
- JSON Canvas creation; use `json-canvas` for `.canvas` files.
- Obsidian Bases creation; use `obsidian-bases` for `.base` files.
- General long-form documentation that is not a technical completion record or reusable knowledge note.

## Ambiguity Rules

Ask one concise question only when the answer changes the destination, overwrite behavior, or output type.

Do not ask when the intent is clear enough from context. For example:

- "总结到我的知识库" means knowledge-base routing first.
- "总结整个项目" means project summary.
- "把这次修复复盘一下" means task or debugging summary.
- "提炼技术亮点" means include reusable decisions, architecture, and implementation highlights.

If the user gives a vague request and a safe default exists, proceed with the safe default and state it briefly.

## Safety Boundaries

- Never overwrite an existing note unless the user explicitly asks for replacement.
- Never delete old summaries during cleanup unless the user explicitly asks.
- Never invent verification results. If tests or commands were not run, say so in the summary.
- Never claim a knowledge-base path is configured unless it was found in config, discovered locally, or confirmed by the user.
- Never create large new vault structures without confirmation. Creating a note in an existing configured directory is fine.

## Peer Skill Handoff

When another installed skill is more specialized, use it for that narrow layer and keep this skill responsible for summary decisions.

Recommended handoffs:

- `obsidian-markdown`: frontmatter, wikilinks, embeds, callouts, comments, Obsidian rendering details.
- `obsidian-cli`: reading, creating, searching, or managing Obsidian vault notes through CLI commands.
- `json-canvas`: visual maps, `.canvas` files, and Obsidian Canvas graphs.
- `obsidian-bases`: `.base` files, table views, card views, formulas, and filters.

Do not duplicate those skills' detailed instructions here. Duplication gets stale; stale rules坑起人来可是一坑一个准。
