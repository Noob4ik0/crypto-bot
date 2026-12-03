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
| 2026-12-03 | ApeCoin drops 18% after exploiter turns 1 APE into $9.9M… |
| 2026-12-03 | Brazil probes former economy minister over alleged crypto Ponzi scheme: Report… |
| 2026-12-03 | Trump Media gave its bitcoin lender the right to sell coins backing a $200 milli… |
| 2026-12-03 | The U.S. just issued an AI security warning that could put bitcoin’s math to the… |
| 2026-12-03 | Live updates: Bitcoin nosedives below $53,000 as U.S. issues quantum warning… |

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
*README auto-updated: 2026-12-03 13:00 UTC*
