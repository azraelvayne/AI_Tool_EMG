# Project memory

## Product intent & audience

- Multi-language AI tool directory site (English + Traditional Chinese), with a password-protected admin backend (管理後台) — the site owner is the sole admin, no multi-user needs.
- Feature in progress: AI-assisted content authoring and translation in the admin panel, admin-only, unreachable when logged out.
- Content types per tool: short intro, detailed description, three style variants (百科式/指南式/策略式), inspiration points/insights, use cases.

## Brand personality & voice

- Owner communicates in Traditional Chinese; site copy is English with a Traditional Chinese translation layer.
- Admin copy uses 「更新」 wording for editing; success shows 「已更新○○」.

## Visual design & UX direction

- Admin form: tool name, URL, descriptions, style variants, use cases, category tags stored as selectable candidates.
- Frontend language switcher (EN ↔ zh-TW); translated content lives in a dedicated translations table.
- AI UX pattern: generate/translate → preview in form → editable → save; regenerate option if unsatisfied.
- One-click translation button (中↔英) fills the other language's fields.

## Decisions, constraints & rationale

- AI generates content in the language of the admin UI at the moment of generation; the other language is filled via the one-click translation feature. Generated/translated content lands in the corresponding language's fields.
- 「更新」 = overwrite the existing record: editing an existing tool always updates that single record, never creates duplicates.
- AI API key stored server-side via a backend proxy/forwarding endpoint and site secrets; never exposed to the browser. Once set via the secrets panel, it takes effect without redeploy.
- Explained to owner: Bolt's built-in AI builds the site but isn't callable by the site at runtime; the site needs its own AI key.
- Infra: Supabase-style DB with a translations table; admin already supports add/edit of tools.

## Open questions & assumptions

- Waiting on the owner to find their AI API key and confirm the provider (OpenAI / Anthropic / Google).
- Assumption: translation targets are the fields already present in the translations table (intro, descriptions, style content, use cases).
- Assumption: the admin UI language is what determines AI generation language — confirmed by owner ("以介面當時是中文或英文來決定").