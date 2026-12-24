# Deploy Hermes Agent Secure Starter on Railway

Unofficial Hermes Agent: pinned, password-locked, secrets generated

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-secure-starter)

## About

Hermes Agent 1.0.8 is an open-source, self-improving AI agent with a web dashboard, tools, memory and skills. This is an unofficial community template. It is not made, endorsed or supported by Nous Research.

This template runs one service: the official `nousresearch/hermes-agent:v1.0.8` image (about 1.4 GB), started through the image's own entrypoint with `gateway run`. The web dashboard is on the public domain and is locked behind a username and password. Your config, keys, sessions, skills and memory live on a persistent volume at `/opt/data`, so they survive redeploys and updates. Every variable already has a value and every secret is generated when you deploy, so there is nothing to fill in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hermes Agent | `nousresearch/hermes-agent:v1.0.8` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) |

## Configuration

- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh gateway run`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-secure-starter)
