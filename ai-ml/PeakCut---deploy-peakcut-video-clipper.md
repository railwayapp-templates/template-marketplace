# Deploy PeakCut on Railway

Self-hosted AI clipper turning long videos into captioned shorts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-peakcut-video-clipper)

## About

This template deploys PeakCut, an MIT-licensed, self-hosted AI video clipper, as a public web service with a private Postgres database.

This template runs PeakCut, an MIT-licensed open-source AI video clipper, as two Railway services: the app and a private Postgres database.

This is independent community packaging of haziqahmedqasmi/PeakCut at commit b3e403e. It is not affiliated with or endorsed by PeakCut. YouTube, Instagram and TikTok are named only to describe sources and optional posting.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| peakcut | `ghcr.io/onepush-dev/peakcut:b3e403e` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DATABASE_URL` | peakcut | - | Postgres connection string for accounts and jobs (from the Postgres service) |
| `PEAKCUT_PUBLIC_URL` | peakcut | - | Public URL used in links, OAuth redirects and emails |
| `PEAKCUT_ADMIN_PASSWORD` | peakcut | (secret) | Password for the owner account admin@peakcut.local, created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string for the postgres database |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated superuser password for the database |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-peakcut-video-clipper)
