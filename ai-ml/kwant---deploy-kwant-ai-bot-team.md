# Deploy kwant on Railway

Self-hosted team of AI bots that hand off and verify work

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-kwant-ai-bot-team)

## About

Deploy kwant on Railway in one click for a self-hosted team of AI bots that share chats, hand off work and verify results.

kwant is open source under AGPL-3.0, so chats, bots and data live on your own volume in your Railway project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| browser | `ghcr.io/onepush-dev/kwant-browser:0.7.6` | Worker |
| kwnt | `ghcr.io/onepush-dev/kwant:0.7.6` | Web service |
| laya | `ghcr.io/onepush-dev/kwant-laya:0.4.8` | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `LAYA_URL` | - | Private URL of the Laya model-router service that picks model and effort for auto bots |
| `KWNT_API_TOKEN` | (secret) | Sign-in/API token (48 chars, generated per deploy); paste it on the sign-in screen or send as Authorization: Bearer |
| `KWNT_ALLOWED_ORIGINS` | - | HTTPS address kwant answers at (Railway domain); add custom domains comma-separated |
| `KWNT_BROWSER_CDP_URL` | - | Private CDP URL of the bots' headless Chromium service |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-kwant-ai-bot-team)
