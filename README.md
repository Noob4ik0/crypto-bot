# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 36**

| Date | Headline |
|------|----------|
| 2026-12-16 | Gemini seeks $50M debt raise, flags potential Bitcoin sales… |
| 2026-12-16 | US Justice Department Hit by AI-Powered Hackers Exploiting Microsoft Flaw… |
| 2026-12-17 | Robinhood joins crypto firms seeking US national bank charters… |
| 2026-12-17 | SEC staff says certain DeFi lending activities don’t require registration… |
| 2026-12-17 | EU adopts 22nd Russia sanctions package targeting crypto firms… |

## Setup

```bash
pip install -r requirements.txt
cp .env.example .env  # fill in your keys
python bot_v2.py
```

## Environment variables

See `.env.example` for required keys:
- `FARCASTER_NEYNAR_API_KEY` — Neynar API key
- `FARCASTER_SIGNER_UUID` — Farcaster signer UUID
- `OPENROUTER_API_KEY` — OpenRouter API key (free tier works)

---
*README auto-updated: 2026-12-17 13:00 UTC*
