# Deploy Overlook on Railway

One-page homelab health dashboard behind a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-overlook-homelab-dashboard)

## About

Overlook is a one-page dashboard that shows whether your homelab is fine, reading the monitoring tools you already run.

Overlook is a self-hosted, MIT-licensed homelab dashboard that reads your monitoring tools without changing them.

Railway runs the container, health check, public URL and restarts. Overlook keeps no database and writes nothing to disk, so there is no volume to manage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| overlook | `ghcr.io/onepush-dev/overlook:0.5.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OVERLOOK_PASSWORD` | (secret) | Basic-auth password (user admin) protecting the dashboard, setup page and /mcp; generated per deploy. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-overlook-homelab-dashboard)
