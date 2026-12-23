# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 37**

| Date | Headline |
|------|----------|
| 2026-12-23 | Crypto exchange Paribu halts withdrawals after hot wallet incident… |
| 2026-12-23 | Galaxy Digital Must Pay BitGo $100M for Scrapping $1.2B Crypto Merger, Judge Rul… |
| 2026-12-23 | Ukraine’s parliament approves bill to regulate and tax crypto assets… |
| 2026-12-23 | Crypto exchange Paribu to cover losses after hot wallet theft… |
| 2026-12-23 | Nvidia agrees to $290 million settlement in shareholder suit over crypto mining… |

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
*README auto-updated: 2026-12-23 13:00 UTC*
