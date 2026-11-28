# Deploy OpenCode WebUI Workspace | (Just Updated) AI Coding Agent in Browser, 1GB+ RAM on Railway

OpenCode AI coding agent in your browser: Python, Node, Go, Rust. 1GB+ RAM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-webui-workspace)

## About

OpenCode, the open-source AI coding agent, in your browser: a password-protected web UI plus a full dev box with Python, Node.js, Bun, Go and Rust, on a persistent volume. Bring your own model provider key (Anthropic, OpenAI, OpenRouter and the rest OpenCode supports).

The service serves the web UI and OpenCode's HTTP API on port 4096 behind HTTP basic auth. The username is `sloth`; the password is generated per deploy into `OPENCODE_SERVER_PASSWORD` (open the service's Variables tab to read it). Your projects live in `/home/opencode/workspace`, which is a Railway volume, so they survive redeploys and restarts.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (web UI and HTTP API)
- Private URL: `http://opencode.railway.internal:4096`
- Credentials: `OPENCODE_SERVER_USERNAME`, `OPENCODE_SERVER_PASSWORD`
- Auth: HTTP basic auth on every route, including health
- Health: `GET /global/health` returns 200 `{"healthy":true,...}` with basic auth
- Persistent path: `/home/opencode/workspace`

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opencode | `ghcr.io/bon5co/opencode-webui-workspace:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 4096 |
| `OPENCODE_SERVER_PASSWORD` | (secret) |
| `OPENCODE_SERVER_USERNAME` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/opencode/workspace`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/opencode-webui-workspace)
