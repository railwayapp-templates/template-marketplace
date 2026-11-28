# Deploy Claude Code Router on Railway

CCR model gateway: route Claude Code and Codex to any LLM provider. Web UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/claude-code-router)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/claude-code-router?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=claude-code-router)

[Claude Code Router](https://github.com/musistudio/claude-code-router) (CCR) is an open-source model gateway for coding agents. Point Claude Code, Codex, OpenCode or any OpenAI- or Anthropic-compatible client at it, and it sends each request to the provider and model you choose: OpenRouter, DeepSeek, Gemini, OpenAI, Anthropic or your own endpoint. This template runs it as one always-on service with a browser management UI, so every machine and teammate shares the same routing, keys and logs.

One service, one volume. The image is built from Claude Code Router's own Docker setup: Nginx serves the management UI and the gateway on a single port, and the CCR server runs behind it. Providers, routing rules, client API keys, usage and request logs live in SQLite files on a volume at `/data`, so they survive redeploys. The management UI is protected by a generated token, and gateway requests need a client key you create in the UI. Your provider credentials stay on your own Railway service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| claude-code-router | `ghcr.io/two-workspaces/claude-code-router:357bb4c` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the management UI and the gateway. Do not change. |
| `CCR_WEB_AUTH_TOKEN` | (secret) | Management token. Open `https://<your-domain>/?ccr_web_token=<this value>` to manage the router. Anyone with it controls your providers and keys, so keep it secret. |
| `CCR_PUBLIC_BASE_URL` | - | The public address the router tells clients to use. Change it only if you add a custom domain. |

## Configuration

- **Healthcheck:** `/pages/home/index.html`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/claude-code-router)
