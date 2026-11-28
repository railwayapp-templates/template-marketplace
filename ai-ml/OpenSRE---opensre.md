# Deploy OpenSRE on Railway

AI SRE agent for incident root cause analysis, via HTTP API or Telegram

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opensre)

## About

OpenSRE is an open-source AI SRE agent from Tracer. It investigates incidents, reads your observability stack (Grafana, Datadog, Honeycomb, Sentry, AWS, Kubernetes and more), and answers with a root cause. This template runs the OpenSRE gateway as one always-on service with a private HTTP prompt API, optional Telegram chat, and a persistent volume for sessions, memory and scheduled tasks.

The gateway is a long-running process: it serves the HTTP API, runs scheduled checks, and holds chat connections open. Locally that is a laptop that sleeps. On Railway it is one container with a volume at `/data`, a public HTTPS URL, and a bearer token generated for you at deploy time. The image bakes a pinned OpenSRE release (0.1.2026.11.19), so restarts do not re-download the binary or drift onto a newer build.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenSRE | `ghcr.io/hmseeb/opensre-railway:0.1.2026.11.19` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port the gateway's web app listens on. |
| `LLM_PROVIDER` | anthropic | anthropic, openai, openrouter, gemini, deepseek, groq, bedrock... Set the matching key below. |
| `OPENSRE_HOME` | /data/opensre | Where sessions, memory, scheduled tasks and the prompt log live. On the volume. |
| `OPENAI_API_KEY` | (secret) | OpenAI API key, used when LLM_PROVIDER=openai. |
| `ANTHROPIC_API_KEY` | (secret) | Anthropic API key, used when LLM_PROVIDER=anthropic. |
| `OPENROUTER_API_KEY` | (secret) | OpenRouter API key, used when LLM_PROVIDER=openrouter. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Optional. Chat with OpenSRE from Telegram. Bot token from @BotFather. |
| `TELEGRAM_ALLOWED_USERS` | - | Comma-separated Telegram user IDs allowed to DM the bot (get yours from @userinfobot). |
| `OPENSRE_GATEWAY_LISTENER_TOKEN` | (secret) | Bearer token for POST /alerts and /v1/prompt. Generated per deploy; copy it from Variables. |

## Configuration

- **Start command:** `/usr/local/bin/opensre-railway-entrypoint`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/opensre)
