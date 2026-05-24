# Cross-Agent Compatibility

Use this reference when installing or adapting the skill for Codex, Claude Code, OpenCode, or another Agent Skills-compatible tool.

## 中文提示

这份文档主要说明“同一份 skill 怎么在不同平台上共用”。如果你只想快速安装或查看目录，优先看 [README.md](../README.md)。

## Portable Core

Keep `SKILL.md` portable:

- Use only `name` and `description` in frontmatter.
- Keep the skill folder name identical to `name`.
- Keep the name lowercase with single hyphen separators.
- Put detailed rules in `references/` and link them from `SKILL.md`.
- Avoid platform-specific hooks, inline shell expansion, tool allowlists, and custom frontmatter in the shared skill.

Platform-specific files are allowed when optional. For example, `agents/openai.yaml` is useful for Codex UI metadata but should not be required by the core workflow.

## Install Locations

### Codex

Common personal location:

```text
~/.codex/skills/summary-skill/SKILL.md
```

Some Codex environments also use:

```text
~/.agents/skills/summary-skill/SKILL.md
```

Keep `agents/openai.yaml` when using Codex UI metadata.

### Claude Code

Personal location:

```text
~/.claude/skills/summary-skill/SKILL.md
```

Project location:

```text
.claude/skills/summary-skill/SKILL.md
```

Do not add Claude-only frontmatter fields such as `allowed-tools`, `hooks`, or `disable-model-invocation` to the shared `SKILL.md` unless the skill is intentionally Claude-only.

### OpenCode

Personal location:

```text
~/.config/opencode/skill/summary-skill/SKILL.md
```

Project location:

```text
.opencode/skill/summary-skill/SKILL.md
```

OpenCode can also discover Claude-compatible locations:

```text
~/.claude/skills/summary-skill/SKILL.md
.claude/skills/summary-skill/SKILL.md
```

## Config Locations

Prefer neutral summary-skill config:

```text
.summary-skill.json
~/.config/summary-skill/config.json
```

Also support older or Codex-specific config if it already exists:

```text
.codex/summary-skill.json
~/.codex/summary-skill/config.json
```

When multiple configs exist, use the priority order in `SKILL.md` and mention which file won.

## Portability Checklist

- `SKILL.md` frontmatter has only `name` and `description`.
- The `description` starts with "Use when" and describes triggers, not the workflow.
- No platform-specific command syntax is required.
- References use relative paths.
- Generated notes are plain Markdown with optional Obsidian-compatible frontmatter and wikilinks.
- The skill can still work when `agents/openai.yaml` is ignored.
