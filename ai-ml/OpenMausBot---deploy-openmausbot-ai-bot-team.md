# Deploy OpenMausBot on Railway

Open-source AI bot team on Claude Code and Codex, browser per bot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-openmausbot-ai-bot-team)

## About

OpenMausBot is an open-source team of AI bots you chat with like contacts, each with its own model, computer and connected apps.

This template runs one OpenMausBot service built on the onepush-dev image over the official upstream release.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenMausBot | `ghcr.io/onepush-dev/openmausbot:0.1.136` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OMB_PUBLIC_URL` | - | Public HTTPS address used in pairing links; defaults to this service's Railway domain |
| `OMB_ADMIN_PASSWORD` | (secret) | Generated password (user admin) for /_railway/pair, which mints a one-time pairing link for a new browser; never passed to the server or bots |
| `OMB_WEBHOOK_PUBLIC_URL` | - | Base URL printed for incoming webhook URLs (/hooks/...); defaults to this service's Railway domain |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-openmausbot-ai-bot-team)
