# Deploy Flowise on Railway

Self-hosted drag-and-drop builder for LLM agents and RAG pipelines.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowise-llm-agent-and-rag-builder)

## About

**Flowise** is an open-source **drag-and-drop UI for building LLM-powered agents, RAG pipelines, and AI workflows** — no coding required. Connect **OpenAI**, **Anthropic**, **Ollama**, and 100+ integrations visually. A self-hosted alternative to **Zapier AI** and **Stack AI**, saving teams $50–200/month.

Flowise runs as a single container with embedded SQLite — no external database required. This Railway template provisions everything automatically with a **persistent volume** at `/root/.flowise` that stores all flows, credentials, API keys, and uploads across restarts and redeployments. For larger teams, PostgreSQL and Redis can be added. Railway charges ~$5–10/month flat based on compute — no per-run fees, no operation limits, no per-seat pricing.

| Platform | Flowise on Railway | Competitor |
|----------|-------------------|------------|
| Zapier AI | ~$5–10/month, no run limits | $19–69/month + per-task charges |
| Make.com | ~$5–10/month, unlimited ops | $9–29/month with strict caps |
| Stack AI | ~$5–10/month, open-source | $49–199/month, closed SaaS |
| Relevance AI | ~$5–10/month, any LLM | $19–199/month |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flowise-railway-template | [Amritasha/flowise-railway-template](https://github.com/Amritasha/flowise-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `APP_URL` | - | Public URL of this Flowise instance, used in invitation and password-reset links. |
| `LOG_PATH` | /home/node/.flowise/logs | Application logs. |
| `APIKEY_PATH` | /home/node/.flowise | Where API keys are stored. Keep on the volume. |
| `DATABASE_PATH` | /home/node/.flowise | Where the SQLite database lives. This is the volume mount, so your chatflows survive redeploys. |
| `SECRETKEY_PATH` | (secret) | Holds the encryption key that protects every saved credential. If this is lost, all stored credentials become unreadable — keep it on the volume. |
| `BLOB_STORAGE_PATH` | /home/node/.flowise/storage | Uploaded files used by document stores. |
| `NUMBER_OF_PROXIES` | 1 | Railway terminates TLS in front of the app; 1 makes rate limiting see real client IPs. |
| `DISABLE_FLOWISE_TELEMETRY` | true | Set to false to send anonymous usage data upstream. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.flowise`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/flowise-llm-agent-and-rag-builder)
