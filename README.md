# CryptoBot v2

Crypto news monitor that automatically posts important news to Farcaster.

AI scores each headline 1–10. Only scores ≥ 7 get published.

## How it works

1. Checks 7 RSS feeds every 30 minutes (CoinDesk, CoinTelegraph, Decrypt, TheBlock, Blockworks, Messari, DLNews)
2. Filters by crypto keywords
3. AI rates importance 1–10 via OpenRouter
4. Posts to Farcaster with relevant hashtags if score ≥ 7

## 📊 Activity (last 7 days)

**Posts published: 47**

| Date | Headline |
|------|----------|
| 2026-12-01 | French bank’s $133M hack tops November crypto-linked thefts: PeckShield… |
| 2026-12-02 | Fed’s Bowman warns stablecoin rules may miss GENIUS Act start date… |
| 2026-12-02 | Binance Kept an Executive Who Moved Money Linked to Drug Traffickers for Over a … |
| 2026-12-02 | Binance serves North Korean hackers a court order via 23,444 tiny bitcoin paymen… |
| 2026-12-02 | Bitcoin ETF outflow streak nears record as holders face 25% losses… |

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
*README auto-updated: 2026-12-02 13:00 UTC*
