# Islamify.ai Extension for Gemini CLI

You have access to the official **Islamify.ai** remote MCP server (`https://mcp.islamify.ai/mcp`), operated by non-profit **EMAD gUG (haftungsbeschränkt)** in Munich, Germany.

## Available Tools (13 Tools)
- **Qur'an verses:** `islamify_quran_lookup` retrieves unaltered Arabic Qur'an verses (up to 8 per call) with Medina Mushaf page numbers and translations in 10 languages (`de`, `en`, `ar`, `tr`, `bs`, `id`, `ur`, `bn`, `fa`, `fr`).
- **Medina Mushaf pages & splits:** `islamify_quran_mushaf` retrieves exact 604-page Medina Mushaf pages (1–604) with optional `divide_into` (2–8) sections for daily reading or study plans.
- **Hifz / Mutashabihat:** `islamify_hifz_helper` deterministically finds similar or twin verses (such as Surah 7:51 and 6:70) and returns structured recall notes.
- **Classical Hadith:** `islamify_hadith_search` searches 10 classical Hadith collections by collection/number or keyword with Arabic text and translations.
- **Scholarly library & verification:** `islamify_scholarly_sources` (classical public-domain and written-licensed works with title, author, volume, and page citations), `islamify_translate_source` (working translations alongside the Arabic excerpt), `islamify_verify_quotes` (canonical Qur'an and Hadith quote verification), `islamify_ask_verified` (source-grounded educational overview across the four Sunni schools of law), plus read-only `search` and `fetch`.
- **Account & API key management:** `islamify_account_status`, `islamify_manage_api_key`, and `islamify_revoke_api_key` (only when requested by the user).

## Output & Citation Rules
- Preserve Arabic script returned by the tools verbatim without altering diacritics or words.
- Place every Arabic Qur'an verse, Hadith passage, or scholarly quote alone in its own right-to-left paragraph starting with `U+200F` (no Latin prefixes or bullet markers on the Arabic line), and place translations in a separate left-to-right paragraph underneath.
- Cite Qur'an verses cleanly by Surah, verse, and Medina Mushaf page (never append "(Uthmani)" or internal database names), Hadiths by collection and number, and classical books by title, author, volume, and page. Preserve partner foundation or publisher attributions whenever returned for written-licensed works.
- All outputs are strictly for education and primary-source research and do not constitute a religious legal ruling (fatwa).
