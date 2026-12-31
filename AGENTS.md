# Documentation project instructions

## About this project

- Before a Mintlify task, run `mint instructions` (or `npx mint@latest instructions`)
- This is a documentation site built on [Mintlify](https://mintlify.com)
- Pages are MDX files with YAML frontmatter
- Configuration lives in `docs.json`
- Use the Mintlify MCP server, `https://mcp.mintlify.com`, to edit content and settings via MCP
- Use the Mintlify docs MCP server, `https://www.mintlify.com/docs/mcp`, to query information about using Mintlify via MCP

## Style preferences

- Use active voice and second person ("you")
- Keep sentences concise — one idea per sentence
- Use sentence case for headings
- Bold for UI elements: Click **Settings**
- Code formatting for file names, commands, paths, and code references

## Internationalization (i18n) rules

Every new documentation page or update **MUST** be translated into all supported Mintlify languages configured in `docs.json` (plus `ur/` and `gn/` on disk):

- **Active in `docs.json` (12 languages):** `pt-BR` (`pt-br/`), `en` (`en/`), `hi` (`hi/`), `pt-PT` (`pt-pt/`), `fr` (`fr/`), `it` (`it/`), `bn` (`bn/`), `ru` (`ru/`), `es-AR` (`es-ar/`), `de` (`de/`), `pl` (`pl/`), `uk` (`uk/`).
- **Translated on disk, awaiting Mintlify schema support (2 languages):** `ur/` (Urdu — RTL) and `gn/` (Guarani). These are **not** listed in `docs.json` because Mintlify's live JSON schema (`https://mintlify.com/docs.json`) currently rejects `ur` and `gn`.
- **Plain, natural native language:** Write simple, everyday, easy-to-understand text in each native language. Avoid unnecessary technical jargon.
  - Use authentic European Portuguese in `pt-pt/` (adapted from `pt-br/`).
  - Use authentic Argentine Spanish (*vos/voseo*) in `es-ar/`.
- **Do-not-translate glossary:** Keep natural AI and product terms in English/original: `Skills`, `MCP`, `API`, `CLI`, `prompt`, `token`, `webhook`, `OAuth`, `SDK`, `URL`, `Berga`, `Mexerica`, and proper brand/model names (`Claude`, `ChatGPT`, `GPT`, `Gemini`, `GitHub`, `Slack`, `Supabase`, `Vercel`, `Cloudflare`, `R2`, `AWS S3`, `Backblaze B2`, `Bunny`, `Mamute`, `WhatsApp`, `CarPlay`, `Skyberga`, `Chrome`, `iOS`, `Android`, etc.).
- **Agents and Conversations:** Translate "Agent/Agents" (formerly "Bot/Bots") and "Conversations" with the exact words the app uses in each language (`apps/desktop/src/i18n/locales/` in mexerica-power). Page addresses under `bots/`, commands and API names keep "bot". So do third-party names (Grok Bot, OpenBot) and the bots of Slack, Discord, Lark and meetings.
- **MDX & link integrity:** Preserve all YAML frontmatter keys (`title`, `sidebarTitle`, `description`), JSX components, code blocks, URLs, and image paths. Always **locale-prefix internal links** (for example, `/fr/quickstart`, `/hi/quickstart`, `/pt-pt/quickstart`, `/es-ar/quickstart`).
- **Keep `docs.json` in sync:** Whenever adding, removing, or renaming a page, update every language entry in `docs.json` `navigation.languages` with localized tab and group names.

