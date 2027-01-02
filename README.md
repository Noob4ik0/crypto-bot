# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 32**

| Date | Headline |
|------|----------|
| 2026-12-31 | A serial hacker? Bittensor attacker’s wallets linked to 19 incidents… |
| 2026-12-31 | Ethereum researcher urges privacy protocol withdrawals, warns $500M at risk… |
| 2027-01-01 | Relay halts services as 2027 kicks off with suspected $11M exploit… |
| 2027-01-01 | US Bitcoin ETFs post first annual net outflows as investors pull $7.3B… |
| 2027-01-01 | WisdomTree gets SEC staff no-action letter for tokenized ETF… |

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
*README auto-updated: 2027-01-02 13:00 UTC*
