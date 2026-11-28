# Deploy airdrop-tracker on Railway

Multi-wallet airdrop tracker with deadlines, tasks and alerts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/airdrop-tracker)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/template/i_Wrrx?utm_campaign=airdrop-tracker)

**Airdrop Tracker** is a multi-wallet airdrop tracker with alerts — track many
public wallet addresses, watch claim deadlines, manage tasks, and get alerts
when an airdrop becomes claimable. The interface is in Indonesian. One-click
deploy, no wallet connection, no seed phrase, no API key.

> ⚠️ The "Discover" catalog is a starter list of November 2026 airdrops
> (Aster, StandX, Grass, Predict.fun, Metric, Kalos, Fables, Doppler,
> Monolith, Zeru, Elysium — from Bitrue/Bittime & airdrops.io coverage).
> Dates and status can change — **always verify on the project's official
> links before claiming.**

Railway runs the tracker as a single Node.js service (Express, no native
modules, no build step). It binds `0.0.0.0` and reads `PORT` automatically.
Data is stored in a JSON file; attach a Railway Volume mounted at `/app/data`
and set `DATA_DIR=/app/data` so your wallets, projects, tasks and alerts
survive redeploys. A healthcheck on `/api/health` is configured in
`railway.json`. No environment variables are required.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| airdrop-tracker | [goldenpixels/airdrop-tracker](https://github.com/goldenpixels/airdrop-tracker) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_USER` | (secret) |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/airdrop-tracker)
