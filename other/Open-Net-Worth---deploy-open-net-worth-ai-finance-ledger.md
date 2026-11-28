# Deploy Open Net Worth on Railway

Self-hosted AI net-worth ledger and personal finance agent.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-open-net-worth-ai-finance-ledger)

## About

This template deploys Open Net Worth, a self-hosted AI personal finance ledger, as a single Railway service with one persistent volume.

Open Net Worth is AGPL-3.0 open-source software. This template runs the unmodified upstream 0.1.43 release as one service. It is independent community packaging, not endorsed by the Open Net Worth project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-net-worth | `ghcr.io/onepush-dev/open-net-worth:0.1.43` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `AUTH_PASSWORD` | (secret) | Instance password, generated per deploy; seeds the login on first boot (change later in Settings > Security) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/onw`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-open-net-worth-ai-finance-ledger)
