# Deploy PerkRadar on Railway

Self-hosted deal and freebie feed aggregator with search and filters

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-perkradar-deal-board)

## About

This template runs PerkRadar, an open-source deal and freebie feed aggregator, as one Railway service with a persistent SQLite volume. The interface and most sources are in Chinese. This is independent community packaging, not affiliated with or endorsed by the upstream authors.

This template runs upstream PerkRadar, an MIT-licensed deal and freebie feed aggregator, as one Railway service with a /data volume holding a single SQLite file, deals.db.

Railway handles the container build, public HTTPS domain, environment variables and volume mount, while you keep the data and access token.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| perkradar | `ghcr.io/onepush-dev/perkradar:92c68cb` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PERKRADAR_ACCESS_TOKEN` | (secret) | Generated 48-character shared access token. Paste it on /login (8-hour session) or send it as an Authorization Bearer token from scripts. Change it and redeploy to sign out every session. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-perkradar-deal-board)
