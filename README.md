# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 46**

| Date | Headline |
|------|----------|
| 2026-12-10 | Coinbase sets January deadline for Bitcoin quantum security upgrades… |
| 2026-12-11 | US regulators push ahead with crypto rules before Democrats take control… |
| 2026-12-11 | Ethereum weighs greater power for large validators to counter quantum threats… |
| 2026-12-11 | The Bitcoin Senator's Final Crypto Bill Takes On the Quantum Fork Threat… |
| 2026-12-11 | Blockchain.com among first crypto exchanges registered by Nigerian SEC… |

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
*README auto-updated: 2026-12-11 13:00 UTC*
