# Deploy Super Agent Party on Railway

Self-hosted AI agent & companion with MCP, RAG, tools and login gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/super-agent-party)

## About

[Super Agent Party](https://github.com/heshengtao/super-agent-party) is an all-in-one, self-hosted AI companion and agent platform: chat with any LLM, give agents tools (MCP servers, web search, code execution, knowledge bases/RAG), schedule autonomous tasks, run a Live2D/VRM desktop-pet style companion, and connect it to bots and streaming platforms.

This template deploys the official Docker setup, adapted for Railway:

| Service | Image | Purpose |
|---|---|---|
| **backend** | `ailm32442/super-agent-party` | The Super Agent Party app (port 3456, private only). Persistent volume at `/app/data` stores the SQLite DB, settings, knowledge bases and logs |
| **gateway** | `ailm32442/nginx-for-sap` | Public entry point: nginx + login/auth service with captcha. Persistent volume at `/data` keeps password changes |

The backend is **never exposed publicly** — every request goes through the authenticated gateway over Railway's private network.

**After deploy:**
1. Open the **gateway** domain.
2. Log in with username `admin` and the password from the gateway service's `INIT_PASS` variable (generated randomly for your deployment).
3. Change the password in the UI, then add your model provider (OpenAI, Anthropic, Gemini, DeepSeek, Ollama, any OpenAI-compatible API…) in Settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| backend | `ailm32442/super-agent-party:latest` | Database |
| gateway | `ailm32442/nginx-for-sap:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `INIT_USER` | (secret) |
| `JWT_SECRET` | (secret) |

## Configuration

- **Volume:** `/app/data`
- **Start command:** `/bin/sh -c "sed -i \"s/server backend:3456/server $BACKEND_HOST:3456/\" /etc/nginx/nginx.conf && exec /docker-entrypoint.sh /start.sh"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/super-agent-party)
