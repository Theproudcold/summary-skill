# Summary Templates

Use these templates as starting points. Keep notes concise and delete sections that do not apply.

Default to Chinese headings when the user's working language is Chinese. Preserve code identifiers, commands, paths, package names, API names, logs, and error messages exactly.

## Custom Template Rules

Users can add custom templates. The agent should scan custom template directories before using built-in templates.

Default custom template directories:

- Project: `.summary-skill/templates/`
- Legacy project: `.codex/summary-skill/templates/`
- Global: `~/.config/summary-skill/templates/`
- Legacy global: `~/.codex/summary-skill/templates/`

Each custom template should start with a short selector block:

```md
---
template_name: frontend-task-summary
summary_kind: task
scope: frontend
language: zh-CN
destination: project
tags:
  - template/frontend
  - type/task-summary
---
```

Selection rules:

- Prefer exact `summary_kind` and `scope` matches.
- Prefer matching `language`; use `auto` only when the template is language-neutral.
- Prefer project templates over global templates.
- Prefer narrower templates over generic templates.
- If a user explicitly names a template, use that template.
- If no custom template fits, use the built-in template.
- Do not overwrite custom templates unless the user explicitly asks.

When the user asks to append a template, create a new Markdown file with a clear filename:

```text
<summary-kind>-<scope>-<short-purpose>.md
```

Example:

```text
task-frontend-component-change.md
debugging-backend-api-incident.md
knowledge-architecture-decision.md
```

## Task Summary

```md
---
type: task-summary
project: <project-name>
created: YYYY-MM-DD
summary_kind: task
language: zh-CN
scope: <frontend|backend|shared|project>
source_files:
  - <path-or-url>
tags:
  - type/task-summary
---

# <简短标题>

## 背景

<为什么做这次工作。>

## 完成内容

- <改了什么。>

## 技术决策

- <决策和原因。>

## 验证

- `<command>`: <result>

## 风险与后续

- <剩余风险或下一步。>

## 关联

- <提交、文件、项目笔记或 Obsidian wikilinks。>
```

## Project Summary

```md
---
type: project-summary
project: <project-name>
created: YYYY-MM-DD
summary_kind: project
language: zh-CN
scope: project
source_files:
  - <path-or-url>
tags:
  - type/project-summary
---

# <project-name> 项目总结

## 项目目标

<这个项目解决什么问题。>

## 仓库结构

<重要目录、入口、包、服务或模块。>

## 当前状态

<当前已经有什么，完成度如何。>

## 主要模块

- <模块>: <职责>

## 关键决策

- <决策>: <取舍或原因>

## 验证与质量

- <已通过或仍需执行的检查。>

## 未决风险

- <风险或未知点。>

## 可复用经验

- <可提炼成知识卡片的经验。>
```

## Knowledge Note

```md
---
type: knowledge-note
project: <project-name>
domain: <domain>
created: YYYY-MM-DD
language: zh-CN
source: <source-note-or-project>
status: distilled
tags:
  - type/knowledge-note
  - domain/<domain>
---

# <可复用经验标题>

## 核心原则

<用一两句话说明这条经验。>

## 适用场景

<什么情况下适用。>

## 做法

<步骤、检查清单或实现模式。>

## 示例

<来自项目的具体例子，必要时加链接。>

## 关联

- [[<related-note>]]
```

## Language Variants

If the target note should be English, translate headings but keep the same structure:

- `背景` -> `Context`
- `完成内容` -> `Completed Work`
- `技术决策` -> `Technical Decisions`
- `验证` -> `Verification`
- `风险与后续` -> `Risks And Follow-Ups`
- `关联` -> `Related`

If the user asks for bilingual output, keep headings in the primary language and add short bilingual explanations inside sections. Do not duplicate the entire note in two languages unless explicitly requested.

## SUMMARY_INDEX Entry

```md
| Date | Type | Title | Notes |
| --- | --- | --- | --- |
| YYYY-MM-DD | task | [title](./YYYY-MM-DD-title.md) | short note |
```

## Collision Rule

If the same source file or same day produces multiple summaries, do not overwrite the first note. Create sibling notes with a clear suffix and link them in the index.

```md
| YYYY-MM-DD | task | [title-frontend](./YYYY-MM-DD-title-frontend.md) | frontend summary |
| YYYY-MM-DD | task | [title-backend](./YYYY-MM-DD-title-backend.md) | backend summary |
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
