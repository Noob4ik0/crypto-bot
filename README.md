# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 25**

| Date | Headline |
|------|----------|
| 2026-12-30 | Polygon’s $1T stablecoin year follows shift toward payments… |
| 2026-12-30 | Solana lender Save to shut down after exploit, citing AI security risks… |
| 2026-12-30 | Coinbase confirms $87.5M loss from Christmas Day exploit… |
| 2026-12-30 | FBI Investigates Hack That Stole Code From Google’s Most Powerful AI Model… |
| 2026-12-30 | Bittensor stops producing blocks amid suspected crypto exploit… |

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
*README auto-updated: 2026-12-30 13:00 UTC*
