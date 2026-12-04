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
| 2026-12-04 | Anthropic, Google, Microsoft join US push for post-quantum cryptography… |
| 2026-12-04 | Satoshi-Era Bitcoin Stirs: Oldest-Ever Dormant Coins Move as Market Panics… |
| 2026-12-04 | Japan's Metaplanet may sell $400 million bitcoin, abandons 100,000 BTC target… |
| 2026-12-04 | Bitcoin Crashes to Two-Year Low: It’s Not Just AI and Quantum Fears… |
| 2026-12-04 | Morning Minute: Bitcoin Plummets as The NSA Warns Post-Quantum Crypto Needed Now… |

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
*README auto-updated: 2026-12-04 13:00 UTC*
