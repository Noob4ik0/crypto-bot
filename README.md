# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 41**

| Date | Headline |
|------|----------|
| 2026-12-14 | AI Hackers Exploit Microsoft Flaw to Breach NASA, US Government Agencies… |
| 2026-12-14 | US regulator kicks off stablecoin licensing under new federal rules… |
| 2026-12-15 | Coalition of 24 US states sue to block CFTC’s new prediction market rule… |
| 2026-12-15 | US states sue to block CFTC’s new prediction market rule… |
| 2026-12-15 | Crypto hackers shatter theft records with $9.6B haul in 2026: CertiK… |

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
*README auto-updated: 2026-12-15 13:00 UTC*
