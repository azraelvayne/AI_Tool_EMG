# Project memory

## Product intent & audience

- Multi-language AI tool directory site (English + Traditional Chinese), with an admin backend ("管理後台") for managing tool entries.
- Admin backend is password-protected; the site owner is the sole admin — no multi-user needs.
- New feature direction: AI-assisted content authoring and translation in the admin panel, used only by the owner.

## Brand personality & voice

- Content types for each tool: short intro, detailed description, three style variants (encyclopedic 百科式, guide 指南式, strategic 策略式), and inspiration points/insights.
- Owner communicates in Traditional Chinese; site copy is English with a Traditional Chinese translation layer.

## Visual design & UX direction

- Admin form supports tool name, URL, descriptions, style variants, use cases, and category tags (purpose, functional role, etc.) — tags stored as selectable candidates.
- Site has a frontend language switcher (EN ↔ zh-TW); translated content lives in a dedicated translations table.
- UX pattern adopted for AI: generate/translate → preview in form → editable → save; regenerate option on dissatisfaction.

## Decisions, constraints & rationale

- AI writes and translates tool content, not for public visitors — admin-only, feature must be unreachable when logged out.
- AI API key stored server-side via a backend "proxy/forwarding" endpoint and site secrets; never exposed to the browser.
- Save behavior defaults to 「更新」: editing an existing tool always updates that record, never creates duplicates; button/confirm/success copy uses 更新 wording.
- Existing infra: Supabase-style DB with a translations table; admin already supports add/edit of tools but previously with manual entry only.

## Open questions & assumptions

- Which AI provider to use (OpenAI / Anthropic / Google) and whether the owner has an API key or needs onboarding — unanswered.
- Interpretation of 「預設更新」 assumed as "editing an existing tool always updates, no duplicate creation" — awaiting confirmation.
- Whether AI should generate English + Traditional Chinese in one pass, or English first with translation on demand — unanswered.
- Assumption: translation targets are the fields already present in the translations table (intro, descriptions, style content, use cases).