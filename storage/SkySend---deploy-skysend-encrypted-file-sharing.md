# Deploy SkySend on Railway

Zero-knowledge encrypted file and note sharing, Send-style

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-skysend-encrypted-file-sharing)

## About

This template deploys SkySend, a self-hosted zero-knowledge tool for encrypted file and note sharing with expiring links, as independent community packaging of Skyfay/SkySend v3.3.0 (AGPL-3.0). It is not affiliated with or endorsed by SkySend or Mozilla.

SkySend is open-source software licensed under AGPL-3.0, and this template runs an unmodified upstream image of it on Railway.

The template deploys one skysend service on port 8080, with a persistent volume and a health check at /api/health.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| skysend | `ghcr.io/onepush-dev/skysend:v3.3.0` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `BASE_URL` | Public HTTPS address of SkySend; used for CORS and in every generated share link. Follows the Railway domain; change it if you add a custom domain |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/deploy-skysend-encrypted-file-sharing)
