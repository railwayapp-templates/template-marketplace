# Deploy Deploy Caddy for Single Page Apps on Railway

Host React, Vue or Svelte single page apps with Caddy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-caddy-for-single-page-apps)

## About

This template serves your built React, Vue or Svelte app from /srv with try_files falling back to index.html, so a deep link like /settings/profile never 404s on refresh.

This template runs one Caddy service named `caddy` that serves your built React, Vue or Svelte app from `/srv`, filled from the repo `www/` folder.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| caddy | `ghcr.io/onepush-dev/caddy:2.11.7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | HTTP listen port. Railway injects this automatically. | HTTP listen port. Railway injects this automatically. |
| `UPSTREAM` | Optional reverse-proxy target as host:port. When empty, Caddy serves static files from /srv. | Optional reverse-proxy target as host:port. When empty, serves static files from /srv. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters

[View on Railway →](https://railway.com/deploy/deploy-caddy-for-single-page-apps)
