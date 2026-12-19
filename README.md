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
| 2026-12-18 | Aave weighs $53M treasury contribution to clear Kelp debt on Ethereum… |
| 2026-12-18 | North Korean Hackers Posed as Crypto Firm 'CITA Lab' to Target DevOps Staff: FBI… |
| 2026-12-18 | Coinbase Drops Identity Verification Provider After Customer Data Breach… |
| 2026-12-18 | Bittensor upgrades to quantum-resistant signatures with emergency ‘kill switch’… |
| 2026-12-19 | Crypto Thefts Topped a Record $10 Billion in 2026—With North Korea Behind Most o… |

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
*README auto-updated: 2026-12-19 13:00 UTC*
