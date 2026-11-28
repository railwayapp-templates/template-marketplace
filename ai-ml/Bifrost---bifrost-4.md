# Deploy Bifrost on Railway

OpenAI-compatible AI gateway with failover, caching and a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bifrost-4)

## About

[Bifrost](https://github.com/maximhq/bifrost) is a high-performance AI gateway. It exposes one OpenAI-compatible API in front of 20+ providers (OpenAI, Anthropic, AWS Bedrock, Google Vertex, Groq, Ollama and more) and adds automatic failover, load balancing, semantic caching, virtual keys and budgets, with a web UI for configuration and analytics.

This template runs the official `maximhq/bifrost:latest` image on port 8080 with a persistent volume at `/app/data` for its config and log databases. The template generates a random `BIFROST_SETUP_TOKEN` and `BIFROST_ENCRYPTION_KEY` (both in the service Variables tab). Until the first admin account exists, every API call must carry the setup token, so a stranger cannot claim your gateway: open the URL, create your admin account (enter the setup token if the UI asks for it), then add your provider API keys in the UI. Provider keys are stored encrypted with the generated encryption key; do not change that variable afterwards.

Inference endpoints require authentication by default once the admin account exists; use a virtual key or the admin credentials for your clients.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Bifrost | `maximhq/bifrost:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `BIFROST_SETUP_TOKEN` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/bifrost-4)
