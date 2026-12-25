# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 29**

| Date | Headline |
|------|----------|
| 2026-12-23 | Ethereum devs back PQ Orbit for post-quantum consensus upgrade… |
| 2026-12-23 | Zelenskyy signs law regulating Ukraine’s crypto market, taxing profits… |
| 2026-12-24 | Russia’s largest bank Sberbank rolls out crypto trading… |
| 2026-12-25 | WisdomTree gets SEC staff no-action letter for tokenized ETF… |
| 2026-12-25 | Bitcoin ETFs draw $282M on Christmas Eve, reversing weekly outflows… |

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
*README auto-updated: 2026-12-25 13:00 UTC*
