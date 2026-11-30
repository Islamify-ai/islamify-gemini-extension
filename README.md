# Islamify.ai — Official Gemini CLI Extension

Connect Google Gemini CLI directly to **Islamify.ai** (operated by non-profit EMAD gUG, Munich) for verified Qur'an verses, exact Medina Mushaf pages, deterministic Hifz twin-verse checks, 10 classical Hadith collections, and 4,900+ scholarly works.

## Install

```bash
gemini extensions install https://github.com/Islamify-ai/islamify-gemini-extension
```

Or connect the remote MCP server directly:

```bash
gemini mcp add --transport http islamify https://mcp.islamify.ai/mcp
```

## Features
- **Unaltered Qur'an (Tanzil CC BY 3.0)** + translations in 10 languages (`de, en, ar, tr, bs, id, ur, bn, fa, fr`)
- **Medina Mushaf (604 pages)** with exact page boundaries and optional quarter splits
- **Hifz / Mutashabihat Helper** for twin-verse memorization (e.g. `7:51` vs `6:70`)
- **10 Classical Hadith Collections** + deterministic quote verification
- **4,900+ Public-Domain & Written-Licensed Scholarly Works** with volume/page references
- **25 free lookups/day**, shared Islamify.ai subscription support, or optional prepaid credit (Stripe/PayPal)

## Links
- Setup & Docs: https://platform.islamify.ai/mcp-setup
- Privacy Policy: https://platform.islamify.ai/privacy
- Terms of Use: https://platform.islamify.ai/terms
- Support: help@islamify.ai
