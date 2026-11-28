# Deploy OrcaRouter Lite on Railway

Self-hosted OpenAI-compatible LLM router with auto model picking, BYOK

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/orcarouter-lite)

## About

[OrcaRouter Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) is a self-hosted, OpenAI-compatible LLM router. Bring your own provider keys (OpenAI, Anthropic, Google, Groq, Together, Fireworks, xAI, DeepSeek), send `model="auto"` and it picks the cheapest model that meets the request's needs (tools, vision, JSON mode). It also speaks the Anthropic and Gemini APIs, streams, and ships a dashboard for providers, keys, routing and savings.

This template builds the official `Dockerfile` from the repository and runs a single service:
- SQLite on a persistent volume at `/data`, so providers, keys and settings survive redeploys
- `CREDENTIAL_ENCRYPTION_KEY` and `API_KEY_PEPPER` generated per deployment, so provider keys stored in the dashboard are encrypted with your own key (never the built-in development key)
- a healthcheck on `/health`; the dashboard API and `/v1` require the gateway API key

**After deploy:**
1. Open the service's Deploy Logs and copy the API key from the line `orcarouter-lite ready. API key: sk-orca-...`.
2. Open the service domain and sign in to the dashboard with that key.
3. Add your provider keys in the dashboard (stored encrypted), or set them as service variables (`OPENAI_API_KEY`, `ANTHROPIC_API_KEY`, `GOOGLE_API_KEY`, ...).
4. Point any OpenAI SDK at `https://YOUR-RAILWAY-DOMAIN/v1` with the `sk-orca-...` key and `model="auto"`.

Keep `CREDENTIAL_ENCRYPTION_KEY` unchanged after the first deploy: rotating it without the documented migrate step makes stored provider keys undecryptable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| orcarouter | [Continuum-AI-Corp/OrcaRouter-Lite](https://github.com/Continuum-AI-Corp/OrcaRouter-Lite) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port the server listens on. |
| `DATABASE_URL` | sqlite+aiosqlite:////data/orca.db | SQLite database URL on the volume. |
| `API_KEY_PEPPER` | (secret) | Pepper for hashing gateway API keys. Generated. |
| `CREDENTIAL_ENCRYPTION_KEY` | (secret) | Encrypts provider keys stored via the dashboard. Generated; keep it stable. |

## Configuration

- **Start command:** `python scripts/start.py`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, JavaScript, HTML, CSS, Shell, Dockerfile, TypeScript

[View on Railway →](https://railway.com/deploy/orcarouter-lite)
