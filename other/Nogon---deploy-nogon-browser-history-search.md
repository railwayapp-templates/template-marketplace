# Deploy Nogon on Railway

Private full-text search engine for your own browsing history

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-nogon-browser-history-search)

## About

This template deploys Nogon, a self-hosted full-text search engine for your own browsing history, as independent community packaging of asciimoo/nogon v0.22.0 (AGPL-3.0). It is not affiliated with or endorsed by Nogon.

This template runs the upstream Nogon release v0.22.0 as a single service named nogon, built from the unmodified upstream ghcr.io/asciimoo/nogon:v0.22.0-root image.

Railway handles the HTTPS domain, the container build, the /health check with a 300 second timeout, and a restart policy of Always.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nogon | `ghcr.io/onepush-dev/nogon:v0.22.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NOGON__SERVER__BASE_URL` | - | Public HTTPS address of the instance; follows the Railway domain |
| `NOGON__APP__ACCESS_TOKEN` | (secret) | Generated access token you enter in the web UI and browser extension to sign in; read it from the service variables |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/hister/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-nogon-browser-history-search)
