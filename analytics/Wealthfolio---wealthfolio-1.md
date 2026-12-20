# Deploy Wealthfolio on Railway

Private portfolio tracker , pre-configured for one-click deployment.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wealthfolio-1)

## About

Wealthfolio is a private, open-source investment portfolio and wealth tracker designed to help you monitor your net worth, track holdings, analyze performance, and manage financial goals without handing over your data to third-party cloud platforms. Running it in self-hosted mode gives you full ownership of your financial records in a clean web interface accessible from anywhere.

Hosting Wealthfolio on Railway uses the official multi-arch Docker image (`wealthfolio/wealthfolio:latest`) paired with a persistent volume mounted at `/data`. This volume safely stores your SQLite database (`wealthfolio.db`), profile registry (`profiles.json`), and encrypted API credentials (`secrets.json`). To keep the container running smoothly on Railway, this template sets `RAILWAY_RUN_UID=0` to avoid volume permission errors, configures `WF_LISTEN_ADDR=0.0.0.0:8088`, binds `WF_CORS_ALLOW_ORIGINS` dynamically to your Railway domain, and enables a healthcheck on `/`. Before the app can start, you only need to supply a 32-byte Base64 encryption key (`WF_SECRET_KEY`) and an Argon2id login password hash (`WF_AUTH_PASSWORD_HASH`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wealthfolio | `ghcr.io/wealthfolio/wealthfolio:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8088 | Port |
| `WF_DB_PATH` | /data/wealthfolio.db | DB Path |
| `WF_SECRET_KEY` | (secret) | Generate 32-byte Base64 key via "openssl rand -base64 32" |
| `WF_LISTEN_ADDR` | 0.0.0.0:8088 | - |
| `WF_AUTH_PASSWORD_HASH` | (secret) | Argon2id PHC string via "printf 'password' | argon2 salt16chars -id -e" |
| `WF_CORS_ALLOW_ORIGINS` | - | CORS |
| `WF_AUTH_TOKEN_TTL_MINUTES` | (secret) | TTL |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/wealthfolio-1)
