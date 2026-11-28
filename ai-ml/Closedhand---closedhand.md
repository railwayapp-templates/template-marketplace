# Deploy Closedhand on Railway

A personal AI assistant you actually own, in your own Railway account.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/closedhand)

## About

A personal AI assistant you actually own. It lives in your chat apps and works with anything you connect. Closedhand is free and open source, and everything it keeps stays in this project in your own Railway account.

This sets up the web app, the bot, Closedhand's sandbox computer and a Postgres database, each with its own storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| db | `pgvector/pgvector:pg16` | Database |
| webapp | `ghcr.io/closedhand/closedhand-webapp:latest` | Web service |
| sandbox | `ghcr.io/closedhand/closedhand-sandbox:latest` | Database |
| bot | `ghcr.io/closedhand/closedhand-bot:latest` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_DB` | db | closedhand |
| `POSTGRES_USER` | db | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |
| `PORT` | webapp | 3000 |
| `DB_DRIVER` | webapp | pg |
| `STORAGE_DIR` | webapp | /data/storage |
| `COOKIE_SECRET` | webapp | (secret) |
| `SANDBOX_TOKEN` | webapp | (secret) |
| `STORAGE_DRIVER` | webapp | pg |
| `WS_AUTH_SECRET` | webapp | (secret) |
| `TOKEN_ENCRYPTION_KEY` | webapp | (secret) |
| `PORT` | sandbox | 8080 |
| `USER_ID` | sandbox | admin |
| `SANDBOX_TOKEN` | sandbox | (secret) |
| `PORT` | bot | 3000 |
| `DB_DRIVER` | bot | pg |
| `STORAGE_DIR` | bot | /data/storage |
| `COOKIE_SECRET` | bot | (secret) |
| `SANDBOX_TOKEN` | bot | (secret) |
| `STORAGE_DRIVER` | bot | pg |
| `WS_AUTH_SECRET` | bot | (secret) |
| `TOKEN_ENCRYPTION_KEY` | bot | (secret) |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c log_connections=on -c log_disconnections=on`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/storage`
- **Volume:** `/workspace`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/closedhand)
