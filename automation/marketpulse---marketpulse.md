# Deploy marketpulse on Railway

Self-hosted stock & crypto alert hub with Postgres, RSI & webhooks.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/marketpulse)

## About

MarketPulse is a self-hosted stock, ETF, and crypto price alert hub with a built-in dark web dashboard, PostgreSQL persistence, RSI(14) technical monitoring, and instant notifications to Discord, Slack, Telegram, or any webhook.

Hosting MarketPulse on Railway gives you an always-on market watcher backed by a managed PostgreSQL database. It runs a lightweight FastAPI server with an embedded async background scheduler that fetches live quotes from public market feeds (Yahoo Finance with CoinGecko fallback for crypto), evaluates price, 24h percentage change, and RSI(14) rules, stores alert history, and delivers notifications with configurable cooldown windows. No external API keys or Redis workers are required to boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| marketpulse | `ghcr.io/amar94keer-pixel/marketpulse:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_USER` | (secret) |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/marketpulse)
