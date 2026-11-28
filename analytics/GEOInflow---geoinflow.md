# Deploy GEOInflow on Railway

GEO analytics with AI crawler insights and demo data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/geoinflow)

## About

GEOInflow is a self-hosted web and AI crawler analytics platform derived from Umami and jointly published by 猎看科技 and 北京日报社智源GEO. It combines browser analytics, AI-search referrals, crawler evidence, content coverage, traffic quality, GEO reports, permissions, and a sanitized synthetic demo website in one deployable workspace.

Railway runs the application and PostgreSQL as Docker-image services on a private project network. The app is exposed through a Railway HTTPS domain, while PostgreSQL remains private and uses a persistent volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `xiaosong233/geoinflow-railway:latest` | Web service |
| postgres | `postgres:16-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | app | 3000 |
| `HOSTNAME` | app | 0.0.0.0 |
| `NODE_ENV` | app | production |
| `APP_SECRET` | app | (secret) |
| `ADMIN_PASSWORD` | app | (secret) |
| `ADMIN_USERNAME` | app | (secret) |
| `DEFAULT_LOCALE` | app | zh-CN |
| `API_KEY_ENABLED` | app | (secret) |
| `DISABLE_TELEMETRY` | app | 1 |
| `LIEKAN_AI_ENABLED` | app | false |
| `NEXT_TELEMETRY_DISABLED` | app | 1 |
| `POSTGRES_DB` | postgres | liekan |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/geoinflow)
