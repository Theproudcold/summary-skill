# summary-skill

一个通用的技术总结 Skill，用来把完成的技术工作整理成可长期复用的 Markdown 笔记。

![summary-skill overview](assets/readme-overview.svg)

## 适用场景

- 功能完成后写任务总结
- 整个项目阶段性复盘
- Bug 修复后沉淀排障经验
- 重构、测试、发布、技术决策记录
- 归档到项目目录、Obsidian 知识库，或全局归档目录

## 支持的平台

- Codex
- Claude Code
- OpenCode

## 目录结构

```text
summary-skill/
├── SKILL.md
├── README.md
├── agents/
│   └── openai.yaml
├── assets/
│   └── readme-overview.svg
└── references/
    ├── boundaries.md
    ├── boundaries.zh-CN.md
    ├── compatibility.md
    ├── language.md
    ├── language.zh-CN.md
    ├── obsidian.md
    ├── obsidian.zh-CN.md
    ├── routing.md
    ├── routing.zh-CN.md
    └── templates.md
```

## 如何触发

直接说：

- `帮我总结这次技术任务`
- `总结整个项目`
- `帮我把这个项目总结以及技术亮点整理到我的知识库里`
- `把这次修复整理成知识库笔记`
- `按 Obsidian 方式归档这次工作`

也可以在支持 Skill 选择器的平台里直接选择 `summary-skill`。

## 归档规则

如果你明确说“总结到知识库”或“写到 Obsidian”，会优先写入你的知识库，而不是默认写项目目录。

优先级如下：

1. 当前用户明确指定的目标
2. 用户要求知识库输出时的 Obsidian / 知识库配置
3. 项目配置：`.summary-skill.json`
4. 旧项目配置：`.codex/summary-skill.json`
5. 全局配置：`~/.config/summary-skill/config.json`
6. 旧 Codex 全局配置：`~/.codex/summary-skill/config.json`
7. 项目内默认归档
8. 全局 fallback 归档

项目内默认归档：

- `docs/tech-summaries/`
- 如果没有 `docs/`，则用 `tech-summaries/`

全局 fallback：

- `~/.local/share/summary-skill/<project-name>/`

如果你要求写知识库但还没配置知识库路径，AI 应该先搜索常见 Obsidian vault / 知识库位置；找不到再问路径。如果你选择跳过，才会写到全局 fallback，并说明原因。

## 自定义模板

可以让 AI 帮你追加模板，然后由 AI 在后续总结时自动选择最合适的模板。

模板优先级：

1. 项目模板：`.summary-skill/templates/`
2. 旧项目模板：`.codex/summary-skill/templates/`
3. 全局模板：`~/.config/summary-skill/templates/`
4. 旧全局模板：`~/.codex/summary-skill/templates/`
5. 内置模板：`references/templates.md`

你可以这样说：

- `给这个项目追加一个前端组件变更总结模板`
- `新增一个后端接口排障模板，作为全局模板`
- `这次总结用我项目里的 release 模板`

AI 会根据总结类型、范围、目标位置和你的明确要求选择模板。模板存在冲突时，优先选更具体的模板；实在影响结果才问你。

模板也可以声明语言：

```md
---
template_name: frontend-task-summary
summary_kind: task
scope: frontend
language: zh-CN
destination: project
---
```

默认规则是：你用中文工作，就输出中文标题和中文说明；代码标识符、命令、路径、日志、报错保持原样。

## 语言策略

语言优先级：

1. 当前用户明确要求
2. 项目或全局配置
3. 目标目录已有总结语言
4. Obsidian Vault 现有风格
5. 当前对话语言

支持 BCP-47 语言码，例如 `zh-CN`、`zh-TW`、`en`、`ja`、`ko`、`fr`、`de`、`es`、`pt-BR`，也支持 `bilingual` 和 `auto`。默认推荐 `auto`，别上来就锁死，锁死了后面跨项目就别扭。

多语言触发词也会尽量识别，例如：

- 中文：`总结`、`项目总结`、`技术亮点`、`整理到知识库`
- English: `summarize`, `project summary`, `technical highlights`, `knowledge base`
- Español: `resumir`, `resumen`, `base de conocimiento`
- Français: `résumer`, `résumé`, `synthèse`, `base de connaissances`
- Deutsch: `zusammenfassen`, `Zusammenfassung`, `Wissensdatenbank`
- 日本語：`要約`、`プロジェクト要約`、`ナレッジベース`

详细规则在 `references/language.md`。中文场景优先看 `references/language.zh-CN.md`，它专门处理简体、繁体、双语和技术名词保留。

## 边界设计

`summary-skill` 只负责总结相关决策：

- 识别总结意图
- 判断任务总结还是项目总结
- 选择归档位置
- 选择或创建模板
- 选择输出语言
- 防止覆盖旧总结
- 更新索引或 Obsidian MOC

它不负责：

- 改业务代码
- 代替测试工具给出虚假验证结果
- 复制 Obsidian Markdown 语法大全
- 直接管理 JSON Canvas 或 Obsidian Bases

这些边界写在 `references/boundaries.md`。中文用户的高频表达和默认判断写在 `references/boundaries.zh-CN.md`。说白了，就是别让一个 skill 又当产品经理又当后端又当知识库管理员，啥都管最后肯定乱套。

## 中文参考文件

当用户用中文工作，或明确要求中文知识库输出时，Skill 会优先读取对应的中文参考：

- `references/routing.zh-CN.md`：处理“我的知识库”“整理到知识库”“写到 Obsidian”等中文路由。
- `references/boundaries.zh-CN.md`：处理中文请求里的职责边界和默认判断。
- `references/language.zh-CN.md`：处理简体、繁体、双语、技术名词保留。
- `references/obsidian.zh-CN.md`：处理中文 Obsidian 笔记格式。

这里不是为了搞两套规则，而是把中文用户最容易踩坑的地方单独写清楚。否则 AI 一着急就把“我的知识库”理解成项目 `docs/`，那可真是精准跑偏。

## Obsidian 支持

如果你用 Obsidian，当用户配置了 vault 后，Skill 会尽量生成：

- YAML frontmatter
- wikilinks
- tags
- MOC 页面
- 可复用知识卡片

知识库组织方式由用户决定，常见选择有：

- PARA
- 主题分类
- 混合模式
- 自定义路径

本地也可以安装 [kepano/obsidian-skills](https://github.com/kepano/obsidian-skills)。其中 `obsidian-markdown` 负责 Obsidian Flavored Markdown 细节，`summary-skill` 负责总结范围、归档路径、模板选择和防覆盖。

中文知识库输出可参考 `references/obsidian.zh-CN.md`，里面约定了中文标题、frontmatter、wikilinks、callouts 和 MOC 写法。

## 兼容性说明

这个 Skill 采用通用 `SKILL.md` 格式，尽量兼容：

- Codex
- Claude Code
- OpenCode

Codex 额外带有 `agents/openai.yaml`，但不是核心依赖。

## 备注

本仓库同时包含：

- 给机器读的 Skill 规则
- 给人看的中文说明
- Obsidian 路由规则
- 模板与跨平台兼容说明

## 防止覆盖

如果同一个文件有前端和后端两段总结，不要覆盖旧总结。

- 优先生成两篇独立笔记
- 文件名加区分后缀，例如 `-frontend`、`-backend`
- 用 `SUMMARY_INDEX.md` 或 MOC 把相关笔记串起来
- 只有在用户明确要求“合并到同一篇”时，才读旧笔记后再合并
