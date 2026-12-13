# Deploy Kalshi AI Trading Bot on Railway

A Kalshi trading bot with a risk governor. Dry run by default.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kalshi-ai-trading-bot)

## About

Kalshi AI Trading Bot is an open-source bot for Kalshi prediction markets. It runs one governed cycle a day: a price snapshot, a risk check, then a NO-side strategy behind order guards. It places no orders until you set KALSHI_DAILY_MODE to live. With no keys it runs a demo on generated markets.

This template builds the repo's Dockerfile as one background worker with a volume at /app/data. The volume holds the risk governor's state (peak equity, day-start equity) and the daily price snapshots, so a restart doesn't forget a drawdown. You supply two secrets: your Kalshi API key ID and the text of your private key file. Both stay in your Railway project; nothing is sent to the template author. Leave them empty on the first deploy and the worker runs the no-keys demo and exits, so you can read the logs before you connect an account. There is no web server and no public port.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kalshi-ai-trading-bot | [ryanfrigo/kalshi-ai-trading-bot](https://github.com/ryanfrigo/kalshi-ai-trading-bot) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `KALSHI_API_KEY` | (secret) | Your Kalshi API key ID (Kalshi > Account > API keys). Leave empty to run the no-keys demo. |
| `KALSHI_DAILY_MODE` | dry | dry places no orders. Set to live to trade real money. |
| `KALSHI_PRIVATE_KEY` | - | The full text of your Kalshi private key file, including the BEGIN and END lines. It stays in your Railway project. |
| `BOT_INTERVAL_SECONDS` | 86400 | Seconds between cycles. 86400 is once a day. |

## Configuration

- **Volume:** `/app/data`

**Category:** Bots · **Languages:** Python, Shell

[View on Railway →](https://railway.com/deploy/kalshi-ai-trading-bot)
