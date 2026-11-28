# Deploy Norish on Railway

Self-hosted recipe app: import, meal plans, shared grocery lists

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-norish-family-recipe-app)

## About

This template deploys Norish, a self-hosted family recipe app, as independent community packaging of norish-recipes/norish v0.27.0-beta (AGPL-3.0). The upstream app is beta. It is not affiliated with or endorsed by Norish.

This template runs the unmodified upstream images for Norish v0.27.0-beta, which is beta software, with Postgres for recipes and accounts, Valkey for realtime events, and Obscura for headless-browser recipe rendering.

Railway handles provisioning, the private network between services, generated passwords and tokens, and the public domain on port 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| norish | `norishapp/norish:v0.27.0-beta` | Web service |
| postgres | `postgres:17-alpine` | Database |
| obscura | `norishapp/obscura:0.2.7-norish.1` | Worker |
| valkey | `valkey/valkey:9-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `AUTH_URL` | norish | - | Public HTTPS address of Norish (used for sign-in redirects and links); follows the Railway domain |
| `MASTER_KEY` | norish | - | Generated base64 key (32 bytes) that derives Norish's auth, encryption and HMAC keys; keep it stable or stored secrets become unreadable |
| `VALKEY_URL` | norish | - | Valkey connection string with the generated password, used for realtime events and job queues |
| `DATABASE_URL` | norish | - | Postgres connection string built from the postgres service's private domain and password |
| `OBSCURA_ENDPOINT` | norish | - | Private WebSocket address of the Obscura headless browser used to render recipe pages for URL import |
| `OBSCURA_CDP_TOKEN` | norish | (secret) | Shared token Norish sends to Obscura; references the obscura service's token |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated password of the postgres superuser; shared with norish through DATABASE_URL |
| `OBSCURA_CDP_TOKEN` | obscura | (secret) | Generated token a client must present to drive the headless browser; shared with norish |
| `VALKEY_PASSWORD` | valkey | (secret) | Generated password required by Valkey (set through its start command); shared with norish through VALKEY_URL |

## Configuration

- **Healthcheck:** `/api/v1/health/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/uploads`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `sh -c 'exec valkey-server --requirepass "$VALKEY_PASSWORD" --appendonly yes --dir /data --bind "* -::*"'`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-norish-family-recipe-app)
