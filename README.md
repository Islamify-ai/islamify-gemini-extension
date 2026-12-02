# Islamify.ai — Official Gemini CLI Extension

Connect **Google Gemini CLI** directly to **Islamify.ai** (`https://mcp.islamify.ai/mcp`), operated by non-profit **EMAD gUG (haftungsbeschränkt)** in Munich, Germany, for original Arabic Qur'an verses, exact 604-page Medina Mushaf page splits, Hifz (Mutashabihat) twin-verse comparisons, 10 classical Hadith collections, quote verification, and over 5,100 classical and written-licensed Islamic scholarly works. With the optional `keys:manage` scope, it can also manage and revoke your Islamify.ai REST API keys (with two-step confirmation) and set spending caps.

## Install

```bash
gemini extensions install https://github.com/Islamify-ai/islamify-gemini-extension
```

Or connect the remote MCP server directly via Streamable HTTP (OAuth 2.1 + PKCE):

```bash
gemini mcp add --transport http islamify https://mcp.islamify.ai/mcp
```

## Capabilities (13 MCP Tools)
- **Qur'an & Medina Mushaf:** `islamify_quran_lookup` (original Arabic verses + translations in 10 languages: `de`, `en`, `ar`, `tr`, `bs`, `id`, `ur`, `bn`, `fa`, `fr`) and `islamify_quran_mushaf` (pages 1–604 with optional 2–8 section splits).
- **Hifz / Mutashabihat Helper:** `islamify_hifz_helper` for deterministic twin-verse comparisons and recall aids.
- **Classical Hadith & Quote Verification:** `islamify_hadith_search` across 10 classical collections, `islamify_verify_quotes`, and read-only `search` / `fetch`.
- **Classical Scholarly Works & Study:** `islamify_scholarly_sources`, `islamify_translate_source`, and `islamify_ask_verified` (educational primary-source synthesis, not a personal fatwa).
- **Account & Key Management:** `islamify_account_status`, `islamify_manage_api_key`, and `islamify_revoke_api_key`.

## Privacy & Data Handling
Operated on servers in **Germany** by EMAD gUG. Prompt texts and generated answers are **not** stored in usage telemetry logs, and AI-assisted inference runs strictly with **zero model training**. Retention periods: OAuth access tokens (`30 days`), refresh tokens (`up to 365 days of inactivity` or immediately revoked in Dashboard), technical call counts (`90 days`), and statutory billing records (`8 years`).

## Links & Contact
- Setup & Documentation: https://platform.islamify.ai/mcp-setup?lang=en
- Sources & License Register: https://platform.islamify.ai/sources?lang=en
- Privacy Policy: https://platform.islamify.ai/privacy?lang=en
- Terms of Use: https://platform.islamify.ai/terms?lang=en
- Support: help@islamify.ai · Privacy: datenschutz@islamify.ai
