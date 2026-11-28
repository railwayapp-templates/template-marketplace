# Deploy Agency Orchestrator AI Team on Railway

One sentence in, full plan out: multi-agent AI team with 270+ roles

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agency-orchestrator-ai-team)

## About

[Agency Orchestrator](https://github.com/jnMetaCode/agency-orchestrator) turns **one sentence into a full plan**: it auto-assembles a team from 270+ expert AI roles (CEO, CTO, PM, designer, marketer, engineer…), runs them as a multi-agent workflow, asks for your sign-off on big decisions, and delivers against acceptance criteria. Workflows are zero-code YAML, and the **Web Studio** lets you run, review and share everything from the browser.

This template runs the official `ghcr.io/jnmetacode/agency-orchestrator` image (`ao web` Studio, port 8088) with:

- a persistent volume at `/data` for provider settings, workflows and run outputs
- **`AO_WEB_TOKEN`** — a randomly generated access token; every `/api/*` call requires it, so your saved provider keys can't be used by strangers
- **`AO_ALLOWED_HOSTS`** set to your Railway domain (Studio rejects unknown Host headers to prevent DNS-rebinding attacks)

**After deploy:**
1. Copy `AO_WEB_TOKEN` from the service's *Variables* tab.
2. Open `https://YOUR-RAILWAY-DOMAIN/?token=YOUR_TOKEN` once — the token is stored in that browser tab and removed from the address bar.
3. Add an LLM provider in **Providers** (DeepSeek recommended; OpenAI, Claude, Gemini, Kimi, GLM, Qwen, xAI, OpenRouter and any OpenAI-compatible API are supported).
4. Type one sentence describing your goal and let the AI team work.

If you attach a custom domain, add it to `AO_ALLOWED_HOSTS` (comma-separated).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agency-orchestrator | `ghcr.io/jnmetacode/agency-orchestrator:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AO_WEB_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agency-orchestrator-ai-team)
