# Deploy Hermoso on Railway

Open-source AI marketing platform: make ads, post and run campaigns via MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermoso)

## About

Hermoso is an open-source (Apache-2.0) AI marketing platform. It researches competitors' ads, makes image and video ads, posts and schedules to social channels, sends email and SMS, and manages ad campaigns on the main ad networks. You drive it from an MCP client such as Claude, ChatGPT or Cursor, or from its HTTP agent endpoint.

Hermoso runs as one Node.js container that includes ffmpeg and Chromium for video and HTML ad rendering. This template builds it from the public GitHub repository, exposes the server on port 3000 with a health check at /health, and keeps its SQLite job queue, generated files and access token on a Railway volume mounted at /data. A bearer token for /mcp and /api and an encryption key for stored credentials are generated for you. Add a HERMOSO_API_KEY for hosted image, video and voice generation, or your own model keys as variables. There is no web dashboard: connect an MCP client to https:///mcp.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermoso | `ghcr.io/hermoso-ai/hermoso:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | The port the Hermoso server listens on (the public domain points here). |
| `TRUST_PROXY` | 1 | Trust X-Forwarded-For from Railway's proxy, so the free tools' rate limits see real client addresses. |
| `LAUNCH_BUILDER` | off | Keeps the local-only Launch chat builder (port 5173) off; on Railway you build sites through the launch_* MCP tools instead. |
| `HERMOSO_API_KEY` | (secret) | Optional. A Hermoso API key for hosted image, video and voice generation. Leave empty and add your own model keys later (see .env.example in the repo). |
| `HERMOSO_PUBLIC_URL` | - | The public origin of this server, used for signed file links and webhook URLs. Set from the Railway domain. |
| `HERMOSO_SECRET_KEY` | (secret) | Encrypts the connector credentials stored in /data. Generated once; keep it if you move the volume. |
| `HERMOSO_SERVER_TOKEN` | (secret) | Bearer token for /mcp and /api. Copy it from this variable to connect Claude, ChatGPT, Cursor or any MCP client. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermoso)
