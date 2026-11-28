# Deploy Hob on Railway

Self-hosted AI assistant that runs background jobs and agents.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-hob-personal-ai-assistant)

## About

Hob is an open-source, self-hosted personal assistant you chat with in one web app, which hands larger jobs to background work on your server. It is single-user, and its interface is Chinese-only upstream.

Hob is an MIT-licensed, single-user, self-hosted assistant reached through one web chat, with larger work running as background jobs in its container. The upstream interface is Chinese-only.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hob | `ghcr.io/onepush-dev/hob:1.5.0-r3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOB_PASSWORD` | (secret) | Web sign-in password, generated per deploy; Hob hashes it into /data on first start (later edits have no effect). |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-hob-personal-ai-assistant)
