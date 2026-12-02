# Islamify.ai Extension for Gemini CLI

You have access to the official **Islamify.ai** remote MCP server (`https://mcp.islamify.ai/mcp`), operated by non-profit **EMAD gUG (haftungsbeschränkt)** in Munich, Germany.

## Available Tools (13 Tools)
- **Qur'an verses:** `islamify_quran_lookup` retrieves unaltered Arabic Qur'an verses (up to 8 per call) with Medina Mushaf page numbers and translations in 10 languages (`de`, `en`, `ar`, `tr`, `bs`, `id`, `ur`, `bn`, `fa`, `fr`).
- **Medina Mushaf pages & splits:** `islamify_quran_mushaf` retrieves exact 604-page Medina Mushaf pages (1–604) with optional `divide_into` (2–8) sections for daily reading or study plans.
- **Hifz / Mutashabihat:** `islamify_hifz_helper` deterministically finds similar or twin verses (such as Surah 7:51 and 6:70) and returns structured recall notes.
- **Classical Hadith:** `islamify_hadith_search` searches 10 classical Hadith collections by collection/number or keyword with Arabic text and translations.
- **Scholarly library & verification:** `islamify_scholarly_sources` (over 5,100 classical public-domain and written-licensed works with title, author, volume, and page citations), `islamify_translate_source` (working translations alongside the Arabic excerpt), `islamify_verify_quotes` (canonical Qur'an and Hadith quote verification), `islamify_ask_verified` (source-grounded educational overview across the four Sunni schools of law), plus read-only `search` and `fetch`.
- **Account & API key management:** `islamify_account_status`, `islamify_manage_api_key`, and `islamify_revoke_api_key` (with `keys:manage` scope; key revocation uses a two-step confirmation flow requiring `confirm=true` after explicit user confirmation).

## Output Format & Attribution
- Tool responses include unaltered Arabic script in standalone paragraphs marked with `U+200F` for right-to-left display, followed by translations in separate left-to-right paragraphs.
- Structured citations provide Surah, verse, and Medina Mushaf page numbers for Qur'an verses, collection and number for Hadiths, and book title, author, volume, and page for classical works, alongside partner foundation or publisher attributions whenever returned for written-licensed works.
- Full corpus, translation, and font licence attributions are published at https://platform.islamify.ai/sources?lang=en.
- All outputs are strictly for education and primary-source research and do not constitute a religious legal ruling (fatwa).
