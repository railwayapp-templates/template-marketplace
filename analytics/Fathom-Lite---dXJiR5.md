# Deploy Fathom Lite on Railway

An open-source website analytics tool.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dXJiR5)

## About

Fathom Lite is an open-source, privacy-focused website analytics tool built with Go and Preact. It tracks page views, referrers, bounce rates and average session duration without collecting personally identifiable information. Its tracker sets a single first-party cookie, _fathom, which expires at midnight and records only which pages a visitor has seen and when, so Fathom can tell new visitors and sessions apart. It also respects the browser's Do Not Track setting.

Fathom Lite is a single Go binary served via Docker. It uses a SQLite database, so no external database is required. This Railway template deploys the official Docker image with SQLite on a persistent volume at `/data`, giving you a lightweight analytics dashboard reachable on a Railway-provided HTTPS domain immediately after deployment. On first launch, add a user account via the Railway shell, then create a site in the dashboard and paste the provided tracking snippet into your website.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| fathom-lite | `usefathom/fathom:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway routes traffic and healthchecks to. |
| `FATHOM_GZIP` | true | Compress HTTP responses. |
| `FATHOM_SECRET` | (secret) | Signs session cookies; generated at deploy. |
| `FATHOM_SERVER_ADDR` | :8080 | Address Fathom listens on. |
| `FATHOM_DATABASE_NAME` | /data/fathom.db | SQLite database on the persistent volume, so analytics survive redeploys. |
| `FATHOM_DATABASE_DRIVER` | sqlite3 | Database driver. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/dXJiR5)
