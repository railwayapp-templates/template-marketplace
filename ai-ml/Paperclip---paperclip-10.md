# Deploy Paperclip on Railway

Self-hosted control center for running AI agents like a team.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-10)

## About

Paperclip is an open-source, self-hosted AI agent workspace and orchestration server that brings together a web dashboard, plugin runtime, runner daemon, and embedded database in a single deployable instance. It gives you full control over your agent configurations, API credentials, execution history, and persistent workspace data.

Hosting Paperclip on Railway deploys the production container with the built-in web UI (`SERVE_UI=true`) exposed on port `3100`, backed by a persistent volume mounted at `/paperclip`. On first boot, Paperclip automatically initializes its embedded PostgreSQL cluster inside `/paperclip/instances/default/db` and runs pending migrations—no external database service is required to get started. The template pre-configures `PAPERCLIP_PUBLIC_URL`, `PAPERCLIP_ALLOWED_HOSTNAMES`, and a securely generated `BETTER_AUTH_SECRET` via Railway's environment variables so authenticated mode works cleanly behind your generated Railway domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| paperclip | `ghcr.io/paperclipai/paperclip:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | 0.0.0.0 | - |
| `PORT` | 3100 | - |
| `SERVE_UI` | true | - |
| `GEMINI_SANDBOX` | false | - |
| `PAPERCLIP_HOME` | /paperclip | - |
| `PAPERCLIP_CONFIG` | /paperclip/instances/default/config.json | - |
| `BETTER_AUTH_SECRET` | (secret) | - |
| `PAPERCLIP_PUBLIC_URL` | - | - |
| `PAPERCLIP_INSTANCE_ID` | default | - |
| `OPENCODE_ALLOW_ALL_MODELS` | true | - |
| `PAPERCLIP_DEPLOYMENT_MODE` | authenticated | - |
| `PAPERCLIP_ALLOWED_HOSTNAMES` | - | - |
| `PAPERCLIP_DEPLOYMENT_EXPOSURE` | private | - |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paperclip-10)
