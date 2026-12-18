# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 35**

| Date | Headline |
|------|----------|
| 2026-12-17 | Ethereum Foundation Found a 'Much More Devastating Attack' on Bitcoin's Cryptogr… |
| 2026-12-17 | Crypto lobby resets Washington strategy as Democrats take Congress… |
| 2026-12-17 | North Korean hackers’ record $8B haul, AI IPOs could hit crypto: Asia Express… |
| 2026-12-18 | WisdomTree gets SEC staff no-action letter for tokenized ETF… |
| 2026-12-18 | Bitcoin developers unveil ‘Waystone’ to protect BTC from quantum theft… |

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
*README auto-updated: 2026-12-18 13:00 UTC*
