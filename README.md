# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 43**

| Date | Headline |
|------|----------|
| 2026-12-09 | SEC proposes broker-dealer overhaul to bring crypto, securities under one roof… |
| 2026-12-09 | The Fed Will Decide on Interest Rates Tomorrow: Here’s What to Expect… |
| 2026-12-09 | Bitcoin Holders Are $177 Billion Underwater, the Largest Paper Loss in History… |
| 2026-12-09 | Bitcoin ETFs draw $632M after six weeks of $7.8B in outflows… |
| 2026-12-09 | Ethereum Foundation declares ‘war mode’ to fast-track quantum security… |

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
*README auto-updated: 2026-12-09 13:00 UTC*
