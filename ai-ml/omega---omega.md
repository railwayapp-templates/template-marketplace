# Deploy omega on Railway

Deploy and Host Omega with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omega)

## About

Omega is an open-source TypeScript framework from Future AGI for long-running, proactive agent teams. This template runs Omega Studio, the web app and HTTP API for building, running and inspecting agents, with the bundled support-desk sample project.

The template deploys one service from the official `ghcr.io/future-agi/omega-studio` image. It runs `omega serve --studio` on port 4110 behind a Railway domain, and stores runs, checkpoints and tool output in a volume mounted at `/data`. Railway generates a random 43-character bearer token in `OMEGA_SERVE_TOKEN` at deploy time. The Studio page loads without it, but every API call needs it.

When you deploy, fill in at least one optional model provider key so the agents can answer: `OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, or `FUTUREAGI_API_KEY`. Optionally pin the model with `OMEGA_MODEL`, for example `openai:gpt-4o-mini`. You can also add or change these later in the service's **Variables** tab.

After deploying:

1. Open the service's **Variables** tab and copy `OMEGA_SERVE_TOKEN`.
2. Open the service's public URL and paste the token when Studio asks for it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| omega-studio | `ghcr.io/future-agi/omega-studio:1.6.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | - | Port Studio listens on (4110). Used by the domain and health check. |
| `OMEGA_MODEL` | - | Optional model as <vendor>:<model>, e.g. openai:gpt-4o-mini. Defaults to the first provider key set. |
| `GEMINI_API_KEY` | (secret) | Google Gemini API key. Set at least one model provider key. |
| `OPENAI_API_KEY` | (secret) | OpenAI API key. Set at least one model provider key. |
| `ANTHROPIC_API_KEY` | (secret) | Anthropic API key. Set at least one model provider key. |
| `FUTUREAGI_API_KEY` | (secret) | Future AGI gateway key: one key for many providers. |
| `OMEGA_SERVE_TOKEN` | (secret) | Bearer token for Studio and the API. Copy it from Variables after deploy and paste it into Studio. |
| `OPENROUTER_API_KEY` | (secret) | OpenRouter API key. Set at least one model provider key. |
| `OMEGA_SERVE_PUBLIC_ORIGIN` | - | Public URL advertised in A2A agent cards. |

## Configuration

- **Start command:** `node -- /app/packages/cli/dist/index.js serve --project /app/project --host 0.0.0.0 --port 4110 --store /data/studio.sqlite --studio`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/omega)
