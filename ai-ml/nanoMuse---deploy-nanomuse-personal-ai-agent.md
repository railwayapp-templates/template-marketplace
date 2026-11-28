# Deploy nanoMuse on Railway

Self-hosted personal AI agent with memory, goals and a phone app

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-nanomuse-personal-ai-agent)

## About

This template deploys nanoMuse, a self-hosted personal AI agent with memory, goals and a credential vault, as independent community packaging of nano-muse/nanoMuse v1.0.9 (GPL-3.0-or-later, Copyright 2026 nanoMuse contributors). It is not affiliated with or endorsed by nanoMuse or Meta Platforms, Inc.

This template runs the unmodified upstream nanoMuse 1.0.9 server image, which is GPL-3.0-or-later open-source software, as one Railway service named nanomuse.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nanomuse | `ghcr.io/onepush-dev/nanomuse:1.0.9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NANOMUSE_SERVER_TOKEN` | (secret) | Generated access token for the web app and API; open https://your-domain/#token=NANOMUSE_SERVER_TOKEN once to pair a browser |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-nanomuse-personal-ai-agent)
