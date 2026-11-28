# Deploy Wealthfolio on Railway

Private investment and net-worth tracker with SQLite on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wealthfolio)

## About

Wealthfolio is an open-source, local-first personal finance app for tracking investments, net worth, spending and goals. Its self-hosted web mode serves a browser UI and a REST API backed by SQLite, so your financial records stay on infrastructure you control instead of a third-party service.

This template runs Wealthfolio 3.13.0 as one service built from a public GitHub repo that pins the official Docker image by digest. A Railway volume at `/data` keeps the SQLite profile databases, the encrypted secrets vault and add-ons across restarts and redeploys. Railway gives the app a public HTTPS domain and checks `/api/v1/healthz` before switching traffic. The template asks no questions at deploy time: it generates the login password and the encryption key, and a small entrypoint turns the password into the Argon2id hash Wealthfolio expects. Your login password is the `WF_ADMIN_PASSWORD` variable in the service's Variables tab.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Wealthfolio | [aalfath/wealthfolio-railway-template](https://github.com/aalfath/wealthfolio-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8088 | Port Wealthfolio listens on; Railway routes traffic and health checks to it. |
| `WF_SECRET_KEY` | (secret) | Generated 32-character key that encrypts stored secrets and signs sessions. Keep it stable. |
| `WF_ADMIN_PASSWORD` | (secret) | Generated login password, hashed with Argon2id at start. Change it and redeploy to change the password. |
| `WF_CORS_ALLOW_ORIGINS` | - | Browser origin allowed to call the API; add your custom domain here if you attach one. |

## Configuration

- **Healthcheck:** `/api/v1/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/wealthfolio)
