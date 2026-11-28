# Deploy Deploy Limelit Open AI Visibility on Railway

Track how ChatGPT, Claude and Perplexity cite your brand

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-limelit-open-ai-visibility)

## About

Limelit Open is an open-source AI visibility tracker: one Go binary with SQLite, shipped on Railway with a login in front of the dashboard.

Limelit Open is an open-source AI visibility tracker released under Apache-2.0.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Limelit Open | `ghcr.io/onepush-dev/limelit-open:0.1.0-rc.14` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `LIMELIT_SECRET` | (secret) | Key that encrypts provider API keys saved in the dashboard; keep it unchanged |
| `LIMELIT_PASSWORD` | (secret) | Dashboard sign-in password (basic auth, username admin); generated per deploy |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-limelit-open-ai-visibility)
