# Deploy Freebie Radar CN Deals on Railway

Chinese-language freebie radar with 100+ sources and optional AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-freebie-radar-cn-deals)

## About

Freebie Radar CN Deals is an independent community packaging of the MIT-licensed ZiChuanLan/freebie-radar at commit 9de586d, deployed as one Railway service.

Freebie Radar is MIT-licensed software by its upstream author, and this template runs an independent community packaging of commit 9de586d.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| freebie-radar | `ghcr.io/onepush-dev/freebie-radar:9de586d` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ADMIN_TOKEN` | (secret) | Generated admin password for sources, AI engine, push and blocklist settings |
| `PUBLIC_BASE_URL` | - | Public URL of this deployment, used in RSS, digests and push links |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-freebie-radar-cn-deals)
