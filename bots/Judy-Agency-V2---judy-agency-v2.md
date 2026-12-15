# Deploy Judy Agency V2 on Railway

Your own self-hosted Kalshi model-edge trading bot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/judy-agency-v2)

## About

Judy Agency V2 is a self-hosted, non-custodial trading bot for Kalshi's 15-minute crypto markets. Deploy it on Railway in a couple of minutes, plug in your personal signal token, and it runs continuously in a safe dry-run mode out of the box. It reads a server-side fair-value model and acts on the model-vs-market edge, buying the model's side on a live-uncertain window and holding to settlement.

The bot is a lightweight Python worker — no database or external services to manage. Railway builds it from the repo and keeps it running. It polls a read-only signal endpoint and, when configured for live trading, places orders on your own Kalshi account using your API key. Your funds and keys never leave your environment. It stays in dry-run (no orders) until you set MEB_EXEC_LIVE=1, and includes position sizing, a book-depth cap, and a daily loss circuit breaker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Judy Agency V2 | [yakyak-boxbox/model-edge-bot](https://github.com/yakyak-boxbox/model-edge-bot) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MEB_FRAC` | 0.10 |  Fraction of bankroll staked per trade (0.10 = 10%). |
| `MEB_ASSETS` | BTC,XRP,NEAR,DOGE,BNB,SOL | Markets to trade (comma-separated). Leave as the proven set. |
| `SIGNAL_URL` | https://app.judyscabinet.com | Judy's Cabinet signal server — leave as the default. |
| `MEB_MIN_DIV` | 0.08 | How picky the bot is. 0.08 = balanced (default); 0.10 = conservative (fewer, stronger trades). |
| `MEB_BANKROLL` | 100 | Your bankroll in USD; each trade risks a % of this. |
| `SIGNAL_TOKEN` | (secret) | Your personal token from app.judyscabinet.com/edge-setup. |
| `MEB_EXEC_LIVE` | 0 |  0 = safe dry-run (no orders); set 1 to trade real money. |
| `KALSHI_API_KEY_ID` | (secret) | Your Kalshi API key ID — only needed to go live. |
| `KALSHI_PRIVATE_KEY_PEM` | - | Your Kalshi RSA private key (full PEM text) — only needed to go live. |

**Category:** Bots · **Languages:** Python, Procfile

[View on Railway →](https://railway.com/deploy/judy-agency-v2)
