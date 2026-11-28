# Deploy Hermes Agent on Railway

Deploy Hermes Agent: an open-source AI agent with dashboard and memory.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-13)

## About

Hermes Agent is an open-source AI agent from [Nous Research](https://nousresearch.com) that runs as a persistent service: a browser dashboard, long-term memory, skills, scheduled tasks, and messaging channels you can talk to from Telegram, Discord, Slack or WhatsApp. This template runs the official `nousresearch/hermes-agent` image with a volume attached, so the agent keeps its state across redeploys.

This template provisions a single Railway service from the official image, with s6 supervising the gateway so the agent restarts itself if a channel, tool or cron job crashes. A Railway volume is mounted at `/data`; Hermes stores everything it knows under `/data/.hermes` — config, sessions, memory, skills, profiles and channel credentials.

The dashboard is served on port `8080` behind a username and password, and the service exposes a healthcheck at `/api/status`. The image itself is stateless, so upgrading Hermes never touches your data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes-agent | [andreataglia/hermes-agent-railway-template](https://github.com/andreataglia/hermes-agent-railway-template) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |
| `ADMIN_USERNAME` | (secret) |

## Configuration

- **Start command:** `/usr/local/bin/hermes-railway-entrypoint gateway run`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hermes-agent-13)
