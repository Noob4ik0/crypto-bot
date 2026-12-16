# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 39**

| Date | Headline |
|------|----------|
| 2026-12-15 | Ethereum tests faster staking exits as $2B in ETH awaits withdrawal… |
| 2026-12-15 | Bitcoin dormant for 15 years moves at record pace: Galaxy… |
| 2026-12-16 | WisdomTree secures SEC relief for tokenized ETF shares… |
| 2026-12-16 | The SEC Just Cleared the Way for WisdomTree to Put ETF Shares Directly Onchain… |
| 2026-12-16 | ZKsync votes to end mandatory tokenholder approval for protocol upgrades… |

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
*README auto-updated: 2026-12-16 13:00 UTC*
