# 中文知识库路由与写入安全

当用户用中文说“我的知识库、整理到知识库、写到 Obsidian、归档到笔记、技术亮点沉淀”时，优先阅读这份参考。它补充 `references/routing.md`。

## 中文请求的路由优先级

如果用户明确说：

- `知识库`
- `我的知识库`
- `整理到知识库`
- `写到 Obsidian`
- `归档到笔记`
- `形成知识卡片`
- `技术亮点沉淀`

优先写入配置的知识库或 Obsidian vault。不要在没查找、没确认的情况下直接写项目目录。这个坑前面已经踩过了，再踩就有点离谱。

路由顺序：

1. 用户当前消息明确指定的路径或目标。
2. 知识库或 Obsidian 配置。
3. 项目配置：`.summary-skill.json`
4. 旧项目配置：`.codex/summary-skill.json`
5. 全局配置：`~/.config/summary-skill/config.json`
6. 旧 Codex 全局配置：`~/.codex/summary-skill/config.json`
7. 项目内默认归档。
8. 全局 fallback 归档。

## 找不到知识库路径时

不要马上问“你的知识库在哪”。先自己找：

1. 查配置文件：`.summary-skill.json`、`.codex/summary-skill.json`、`~/.config/summary-skill/config.json`、`~/.codex/summary-skill/config.json`。
2. 查当前项目和父目录是否有 `.obsidian/`。
3. 查常见位置：
   - `~/Documents`
   - `~/Obsidian`
   - `~/Knowledge`
   - `~/Library/Mobile Documents/iCloud~md~obsidian/Documents`
   - `~/Library/CloudStorage`
   - `~/Dropbox`
   - `~/OneDrive`
   - `~/Google Drive`
4. 识别含有 `.obsidian/`、`MOCs/`、`Knowledge/`、`Projects/`、大量 Markdown 笔记的目录。

如果只有一个强候选，先让用户确认再写。如果有多个候选，列前三个并说明理由，让用户选。确认后可以问一句是否保存到 `~/.config/summary-skill/config.json`，以后少折腾。

## 中文 Obsidian 默认路由

如果用户没有指定组织方式，先观察 vault：

- 已有 `Projects/`、`Areas/`、`Resources/`、`Archives/`：倾向 PARA。
- 已有 `Frontend/`、`Backend/`、`AI/`、`DevOps/`：倾向主题分类。
- 同时有项目记录和知识主题：推荐混合模式。
- 用户给了明确目录：按用户目录走。

混合模式的默认建议：

- 项目记录：`Projects/<project-name>/`
- 可复用知识：`Knowledge/<domain>/`
- MOC：`MOCs/`

不要未经确认创建一堆新的顶层目录。知识库不是施工现场，别上来就开挖。

## 防覆盖策略

默认把总结当作追加记录，而不是可随便覆盖的临时文件。

同一个文件或同一个项目可以有多篇不同上下文的总结：

```text
YYYY-MM-DD-short-title-frontend.md
YYYY-MM-DD-short-title-backend.md
YYYY-MM-DD-short-title-api.md
YYYY-MM-DD-short-title-debugging.md
```

如果用户说“合并到原来的那篇”，先读取旧笔记，再追加或合并章节。不要直接重写整篇。

## 写入前检查

写入前确认：

- 目标目录存在，或创建该目录是安全且符合配置的。
- 文件名不会覆盖已有文件。
- 如果需要写 MOC 或 `SUMMARY_INDEX.md`，只追加新链接或更新对应条目。
- 如果验证结果不确定，正文中明确写“不确定”或“未运行”。

## 全局 fallback

只有在找不到知识库路径、用户也不想配置时，才用：

```text
~/.local/share/summary-skill/<project-name>/
```

如果存在旧路径：

```text
~/.codex/tech-summaries/<project-name>/
```

可以继续使用，除非用户要求迁移。
