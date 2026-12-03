# Deploy HedgeDoc on Railway

Real-time collaborative Markdown notes, slides and uploads

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hedgedoc-2)

## About

[![Deploy on Railway](https://railway.app/button.svg)](https://railway.com/deploy/hedgedoc-2?utm_campaign=hedgedoc)

![HedgeDoc feature demonstration page](https://raw.githubusercontent.com/INAPP-Mobile/hedgedoc/main/assets/hedgedoc-features.png)

HedgeDoc is a real-time, collaborative Markdown editor — the self-hosted HackMD successor. Write notes together with live cursors, preview Markdown as you type, present any note as slides, and upload images. This template ships HedgeDoc 1.12.3 pinned by digest with a PostgreSQL companion, so the deploy form has one field: the session secret.

One click deploys HedgeDoc with a PostgreSQL 16 companion. The first boot wires the database, derives the public URL from the live domain, and lands on the HedgeDoc landing page — register the first account in the UI and start writing. Notes default to private; per-note permissions are changeable in the UI. Railway's injected `PORT` is honored on every boot, and the public URL is derived from the live domain.

What gets deployed:

- **hedgedoc** — HedgeDoc 1.12.3 (Node 24) with an uploads volume at `/hedgedoc/public/uploads`
- **postgres** — PostgreSQL 16 companion with a persistent volume at `/var/lib/postgresql/data`
- **First account** — register in the UI (local auth, no email verification); the first account is the instance admin

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hedgedoc | [INAPP-Mobile/hedgedoc](https://github.com/INAPP-Mobile/hedgedoc) | Web service |
| postgres | [INAPP-Mobile/hedgedoc](https://github.com/INAPP-Mobile/hedgedoc) (root: postgres) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `HD_SESSION_SECRET` | hedgedoc | (secret) |
| `POSTGRES_PASSWORD` | hedgedoc | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/hedgedoc/public/uploads`
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/hedgedoc-2)
