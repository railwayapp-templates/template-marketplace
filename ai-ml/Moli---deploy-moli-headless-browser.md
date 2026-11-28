# Deploy Moli on Railway

Lightweight Rust headless browser for AI agents over CDP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-moli-headless-browser)

## About

This template deploys Moli, an open-source Rust headless browser for AI agents, behind a secret token path exposing its CDP endpoint over HTTPS.

This template runs one Moli service on Railway, built from the community-maintained onepush-dev/moli:1.1.22 image. Inside the container, Moli listens on internal port 9223 and nginx serves public port 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Moli | `ghcr.io/onepush-dev/moli:1.1.22` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MOLI_TOKEN` | (secret) | Generated secret path segment guarding the browser endpoint; rotate it to revoke access. |
| `MOLI_CDP_URL` | - | Full secret endpoint (https://<domain>/t/<token>) to paste into Playwright, Puppeteer or WebDriver clients. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-moli-headless-browser)
