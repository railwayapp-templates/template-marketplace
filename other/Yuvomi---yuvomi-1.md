# Deploy Yuvomi on Railway

Self-hosted family planner: tasks, calendar, budget, meals, shopping

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yuvomi-1)

## About

[Yuvomi](https://github.com/ulsklyc/yuvomi) is a self-hosted family planner in one installable web app: shared tasks, calendar, budget, meal plans, shopping lists and health tools.

This template runs the official `ghcr.io/ulsklyc/yuvomi:latest` image with a persistent volume at `/data` holding the SQLite database, encrypted at rest with a generated `DB_ENCRYPTION_KEY`. `SESSION_SECRET` is generated too. Keep both variables: the encryption key cannot be recovered if lost. Open the URL right after the deploy and create the admin account first; family members then join through invite links.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Yuvomi | `ghcr.io/ulsklyc/yuvomi:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `SESSION_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/yuvomi-1)
