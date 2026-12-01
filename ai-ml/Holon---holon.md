# Deploy Holon on Railway

Self-hosted always-on Holon agent runtime with persistent storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/holon)

## About

Holon is a self-hosted, always-on AI agent runtime. This template deploys the pinned stable image `ghcr.io/holon-run/holon:0.62.0`, keeps runtime state and the agent workspace on a Railway volume, and generates a control token per deployment.

The template runs one Railway service from the published Holon container image. Railway provides the public HTTPS domain, injects `PORT`, and mounts a persistent volume at `/var/lib/holon`. The service starts in browser-first bootstrap mode so you can configure a model provider at `/settings` before any agent task runs.

The control API is protected by a generated `HOLON_CONTROL_TOKEN`. `GET /api` without a bearer token returns `401`; authenticated clients send `Authorization: Bearer `.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| holon | `ghcr.io/holon-run/holon:0.62.0` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `HOLON_CONTROL_TOKEN` | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export HOLON_WORKSPACE_DIR=/var/lib/holon/workspace; exec holon serve'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/holon`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/holon)
