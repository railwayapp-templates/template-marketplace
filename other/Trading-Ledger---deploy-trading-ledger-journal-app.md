# Deploy Trading Ledger on Railway

Self-hosted trading journal: broker sync, imports, P&L analytics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-trading-ledger-journal-app)

## About

Trading Ledger is a self-hosted trading journal you deploy to Railway in one click, with SQLite on a persistent volume and a generated login password.

Trading Ledger is an independent community packaging of the MIT-licensed LuxAlgo Trade Journal at commit 834e7b6, built on LuxAlgo's Trade Journal and not affiliated with or endorsed by LuxAlgo Global, LLC.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| trading-ledger | `ghcr.io/onepush-dev/trading-ledger:834e7b6` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `JOURNAL_SECRET` | (secret) | Stable key source for encrypting broker, market-data and AI credentials at rest, generated per deploy. Do not change it after saving credentials. |
| `JOURNAL_PASSWORD` | (secret) | Password for the journal's login page, generated per deploy. Copy it from this service's Variables tab. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-trading-ledger-journal-app)
