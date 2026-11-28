# Deploy Octopus LLM API Gateway on Railway

Self-hosted LLM API gateway: one endpoint for OpenAI, Claude, Gemini & more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/octopus-llm-api-gateway)

## About

[Octopus](https://github.com/bestruirui/octopus) is a lightweight, self-hosted LLM API aggregation gateway. Plug in multiple provider channels (OpenAI, Anthropic, Gemini, DeepSeek, OpenRouter, any OpenAI-compatible endpoint) and expose a single, unified API with automatic failover, protocol conversion and cost analytics — all managed from a clean web dashboard.

This template runs the official `bestrui/octopus` image as a single service with a persistent volume mounted at `/app/data` (SQLite database + auto-generated `config.json`). A public HTTPS domain is generated automatically and a healthcheck guards zero-downtime redeploys. No external database is required.

**After deploy:**
1. Open the generated domain.
2. Log in with the default credentials **`admin` / `admin`** and **change the password immediately** in Settings.
3. Add your provider channels (API keys), create groups, and generate API keys for your clients.
4. Point any OpenAI- or Anthropic-compatible client at `https://YOUR-RAILWAY-DOMAIN/v1`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Octopus | `bestrui/octopus:latest` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/octopus-llm-api-gateway)
