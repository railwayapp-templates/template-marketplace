# Deploy MyHOT (AIHOT Fork) on Railway

Self-run AI news site that finds hot topics and writes a daily digest

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-aihot-ai-news-digest)

## About

This template deploys AIHOT, an open-source AI news site that finds hot topics across many sources and writes a daily digest, on your own Railway project.

AIHOT is MIT-licensed software that collects AI news from your chosen sources, scores and summarizes it, and publishes a site with a daily briefing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| aihot | `ghcr.io/onepush-dev/aihot:edfa18f` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | Postgres | - | Private connection string for the postgres database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated Postgres superuser password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public TCP-proxy connection string, for external tools. |
| `SITE_URL` | aihot | - | Public site URL used for links, RSS, share images and MCP. Defaults to the Railway domain. |
| `DATABASE_URL` | aihot | - | Postgres connection string, referenced from the Postgres service. |
| `ADMIN_PASSWORD` | aihot | (secret) | Password for the /admin dashboard. Auto-generated; copy it from Variables. |
| `SESSION_SECRET` | aihot | (secret) | Signs admin session cookies. Auto-generated secret. |
| `IMG_PROXY_SIGN_SECRET` | aihot | (secret) | Signs image-proxy URLs. Auto-generated secret. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-aihot-ai-news-digest)
