# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 48**

| Date | Headline |
|------|----------|
| 2026-12-01 | Mercado Bitcoin restores more trading services after $49M hack… |
| 2026-12-01 | SpaceX-Tesla Merger Is Getting Closer—And With It, a $1.8 Billion Bitcoin Pile… |
| 2026-12-01 | Ukraine’s parliament approves bill to regulate and tax crypto assets… |
| 2026-12-01 | Trump Media borrows $450M against Bitcoin to repay convertible debt… |
| 2026-12-01 | Russia blocks crypto purchases by investors from 'unfriendly' countries for six … |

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
*README auto-updated: 2026-12-01 13:00 UTC*
