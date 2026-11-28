# Deploy Hermes on Railway

Self-host an AI agent with persistent memory. No per-call fees. [Nov'26]

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-self-hosted-ai-agent-with-persist)

## About

![Hermes AI Agent dashboard](https://res.cloudinary.com/asset-cloudinary/image/upload/v1777189955/c6e0f435-b614-4c09-b71e-ebdf42f172c3.png)

Hermes is an open-source AI agent framework with persistent memory, multi-step tool use, and
a fully LLM-agnostic design — connect OpenAI, Anthropic, Groq, Ollama, or any OpenAI-compatible
endpoint without changing a line of agent logic. This template deploys Hermes as a
production-ready agent service on Railway in under 5 minutes, with PostgreSQL-backed memory
and Redis session handling pre-configured out of the box.

Self-host for ~$5–10/month flat — bring your own LLM key and pay only for the tokens you use,
with every conversation and memory stored on infrastructure you own.

---

Running a production AI agent requires a persistent runtime with database-backed memory,
secure credential management for LLM API keys, and a public HTTPS endpoint for integrations
and webhooks. Without a managed host, you're configuring Docker, inter-service networking,
SSL, and environment variables manually.

Railway provisions all of it automatically. Hermes runs as an always-on agent service —
persistent memory, secret management, and HTTPS handled out of the box. The agent's memory
and session state survive every redeploy.

Typical cost: **~$5–10/month** on Railway's Hobby plan for the full three-service stack.
The OpenAI Assistants API charges per tool call and per session-second on top of token costs.
Hermes gives you unlimited agent sessions at flat compute pricing — you pay only your own
LLM token usage.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hermes Agent | [sahilrupani/hermes-agent-on-railway](https://github.com/sahilrupani/hermes-agent-on-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9119 | Port the Hermes web dashboard listens on; the public domain routes here. Keep it at 9119. |
| `ADMIN_PASSWORD` | (secret) | Password for the Hermes dashboard. Use a long random value, since the dashboard can hold API keys. |
| `ADMIN_USERNAME` | (secret) | Username you choose for signing in to the Hermes dashboard. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hermes-self-hosted-ai-agent-with-persist)
