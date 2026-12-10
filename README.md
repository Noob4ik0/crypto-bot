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
| 2026-12-10 | Ethereum Foundation Enters 'War Mode' Against Quantum Threat, Eyes Early 2027 Up… |
| 2026-12-10 | Solana Recruits Coinbase, Mastercard and Stripe for a 60-Member Quantum Defense … |
| 2026-12-10 | Hong Kong passes crypto tax break, courting funds and family offices… |
| 2026-12-10 | Fed Raises Interest Rates by 25 Basis Points as Bitcoin Again Trades Above $50K… |
| 2026-12-10 | Morning Minute: Labor Department Opens the 401(k) Door to Crypto… |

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
*README auto-updated: 2026-12-10 13:00 UTC*
