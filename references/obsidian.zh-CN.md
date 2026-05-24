# Obsidian 中文协作指南

当用户用中文工作，或明确要求中文知识库输出时，优先阅读这份参考。它补充 `references/obsidian.md`，不替代 `obsidian-markdown`。知识库路由和路径发现以 `references/routing.md` 为准。

## 职责边界

- `summary-skill` 负责：总结范围、归档位置、模板选择、知识卡片拆分、防覆盖。
- `obsidian-markdown` 负责：Obsidian Flavored Markdown 语法细节，例如 properties、wikilinks、embeds、callouts、注释和渲染约定。

不要把 `obsidian-markdown` 的大段内容复制进总结笔记。需要 Obsidian 语法细节时，调用或参考该 skill。

## “我的知识库”路径发现

当用户说“整理到我的知识库”“写到 Obsidian”“总结到知识库”，但没有配置路径时，不要直接写项目目录。

按 `references/routing.md` 的顺序先搜索配置、当前工作区、父目录和常见 Obsidian vault 位置。优先识别包含 `.obsidian/` 的目录。如果只有一个强候选，先让用户确认再写入；如果有多个候选，列出前三个让用户选。确认后可以询问是否保存到全局配置，后面别每次都问，怪烦人的。

## 中文知识库默认风格

- 标题用中文，除非项目或用户明确要求英文。
- 正文用中文解释，代码标识符、命令、路径、包名、API、日志、报错保持原文。
- frontmatter 的 key 保持英文，value 可以按上下文使用中文或英文。
- 标签尽量稳定，不要随手造一堆近义标签。
- 一篇知识卡片只讲一个可复用经验，别把会议纪要、流水账和教程揉成一坨。

## 推荐 Frontmatter

```yaml
---
type: knowledge-note
project: project-name
domain: ai-agent
language: zh-CN
created: YYYY-MM-DD
source: project-summary
status: distilled
tags:
  - type/knowledge-note
  - domain/ai-agent
---
```

## 推荐链接方式

内部笔记使用 wikilinks：

```md
关联项目：[[Projects/project-name/index|project-name]]
相关主题：[[AI Agent Skills]]、[[技术总结工作流]]
```

外部链接使用标准 Markdown：

```md
[Agent Skills](https://agentskills.io/)
```

## 推荐 Callout

只在能提升可读性时使用 callout，别满屏都是框，花里胡哨还抢正文。

```md
> [!tip]
> 如果用户明确说“总结到知识库”，优先写 Obsidian 或配置的知识库路径。
```

```md
> [!warning]
> 不要覆盖已有总结。同一文件的前端和后端总结应生成兄弟笔记。
```

## 中文 MOC 条目

```md
- [[2026-05-24-summary-skill-knowledge-routing]] - 明确“总结到知识库”时的路由优先级。
```

MOC 应该做导航，不要把每篇笔记的完整摘要都塞进去。塞多了就成目录界的乱炖，后面谁看谁脑瓜疼。
