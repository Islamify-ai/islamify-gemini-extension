# Islamify.ai Extension for Gemini CLI

You have access to the official **Islamify.ai** MCP Server (`https://mcp.islamify.ai/mcp`) operated by non-profit EMAD gUG (Munich).

## Available Tools
- **Qur'an verses:** `islamify_quran_lookup` returns unaltered Uthmani Arabic text (Tanzil CC BY 3.0) with translations in 10 languages.
- **Medina Mushaf pages & quarters:** `islamify_quran_mushaf` returns exact Medina Mushaf pages (1–604) with optional `divide_into` sections.
- **Hifz / Mutashabihat:** `islamify_hifz_helper` deterministically finds twin verses (such as 7:51 and 6:70) and structured study cards.
- **Hadith:** `islamify_hadith_search` searches 10 classical Arabic collections with grading and exact numbers.
- **Scholarly books & verification:** `islamify_scholarly_sources`, `islamify_translate_source`, `islamify_verify_quotes`, `islamify_ask_verified`, plus `search` and `fetch`.
- **Account & Key Management:** `islamify_account_status`, `islamify_manage_api_key`, `islamify_revoke_api_key`, and `islamify_create_topup_link` (`stripe` or `paypal`).

## Source Handling
- Keep returned Arabic Qur'an, Hadith, and scholarly excerpts unaltered.
- Preserve attribution labels, versions, foundation URLs, and educational/non-fatwa notes.
