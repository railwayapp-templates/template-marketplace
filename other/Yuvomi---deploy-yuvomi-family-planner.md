# Deploy Yuvomi on Railway

Private family planner: tasks, calendar, meals, budget and lists

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-yuvomi-family-planner)

## About

This template deploys Yuvomi, an open-source, self-hosted family planner, as a single service with one persistent volume.

Yuvomi is an MIT-licensed family planner that bundles tasks, calendar, meals, shopping, budget and documents into one app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Yuvomi | `ghcr.io/onepush-dev/yuvomi:2.83.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BASE_URL` | - | Public URL of the app, used for links, password resets and calendar callbacks |
| `SESSION_SECRET` | (secret) | Generated secret that signs login sessions; required by Yuvomi |
| `DB_ENCRYPTION_KEY` | - | Generated SQLCipher key encrypting the database; keep it, the data cannot be opened without it |
| `YUVOMI_ADMIN_PASSWORD` | (secret) | Generated password for the first admin account (username admin), created on first boot |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-yuvomi-family-planner)
