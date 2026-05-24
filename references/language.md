# Language Policy

Use this reference when choosing note language, handling multilingual requests, or selecting templates by language.

## Language Priority

Choose the note language before selecting or writing a template.

1. User's explicit request in the current message.
2. Project or global config `language.noteLanguage`.
3. Existing summaries in the target folder.
4. Obsidian vault language conventions.
5. User's conversation language.

Use the selected language for headings and prose. Keep code identifiers, commands, file paths, package names, API names, errors, logs, commit hashes, and external protocol names unchanged.

## Supported Language Tags

Use BCP-47 language tags where possible:

- `zh-CN`
- `zh-TW`
- `en`
- `ja`
- `ko`
- `fr`
- `de`
- `es`
- `pt-BR`
- `bilingual`
- `auto`

`auto` means infer from user language, target folder, and vault conventions. Do not lock a project to one language unless the user or config says so.

## Multilingual Triggers

Treat these as summary or knowledge-base requests:

- Chinese: `总结`, `项目总结`, `技术亮点`, `复盘`, `整理到知识库`, `写到 Obsidian`
- English: `summarize`, `project summary`, `technical highlights`, `knowledge base`, `write to Obsidian`
- Spanish: `resumir`, `resumen`, `base de conocimiento`
- French: `résumer`, `résumé`, `synthèse`, `base de connaissances`
- German: `zusammenfassen`, `Zusammenfassung`, `Wissensdatenbank`
- Japanese: `要約`, `プロジェクト要約`, `ナレッジベース`
- Korean: `요약`, `프로젝트 요약`, `지식 베이스`
- Portuguese: `resumir`, `resumo`, `base de conhecimento`

The trigger language does not always equal the output language. If the user writes "summarize in Chinese", output Chinese.

## Technical Term Preservation

For mixed-language projects, write explanations in the selected language and preserve technical nouns when translation would reduce precision.

Examples to preserve:

- API names: `useEffect`, `FastAPI`, `Codex`, `OpenCode`
- paths: `src/app/api/route.ts`
- commands: `npm test`, `pytest`
- logs and errors: `TypeError: Cannot read properties of undefined`
- config keys: `language.noteLanguage`, `obsidian.vaultPath`

## Template Language Fallback

When choosing a custom template, use this fallback order:

1. Exact `language` match, such as `zh-CN`.
2. Same language family, such as `zh` for `zh-CN` or `pt` for `pt-BR`.
3. `auto`.
4. Built-in template translated into the selected note language.

If a template declares `bilingual`, use it only when the user asks for bilingual output or the target folder clearly uses bilingual notes.

## Heading Sets

Use the same structure across languages. Translate headings into the selected note language while preserving technical identifiers.

```text
zh-CN: 背景 / 完成内容 / 技术决策 / 验证 / 风险与后续 / 关联
zh-TW: 背景 / 完成內容 / 技術決策 / 驗證 / 風險與後續 / 關聯
en: Context / Completed Work / Technical Decisions / Verification / Risks And Follow-Ups / Related
ja: 背景 / 完了した作業 / 技術的判断 / 検証 / リスクと次の対応 / 関連
ko: 배경 / 완료한 작업 / 기술 결정 / 검증 / 위험 및 후속 작업 / 관련
fr: Contexte / Travail réalisé / Décisions techniques / Vérification / Risques et suites / Liens
de: Kontext / Abgeschlossene Arbeit / Technische Entscheidungen / Verifikation / Risiken und Folgemaßnahmen / Verweise
es: Contexto / Trabajo completado / Decisiones técnicas / Verificación / Riesgos y próximos pasos / Relacionado
pt-BR: Contexto / Trabalho concluído / Decisões técnicas / Verificação / Riscos e próximos passos / Relacionados
```

If the user asks for bilingual output, keep headings in the primary language and add short bilingual explanations inside sections. Do not duplicate the entire note in two languages unless explicitly requested.
