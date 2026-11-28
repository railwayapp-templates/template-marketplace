# Deploy Langflow · Quick Start on Railway

Visual builder for AI agents and RAG. Postgres, login required

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-quick-start)

## About

Langflow is an open-source (MIT) visual builder for AI agents, RAG pipelines and LLM workflows. You drag components onto a canvas (models, prompts, tools, vector stores, MCP servers), test them in the playground, and serve every flow as an API endpoint or MCP tool. It works with OpenAI, Anthropic, Google, Ollama, OpenRouter and most other model providers.

This template deploys the latest official Langflow image with Railway Postgres. Unlike a default Langflow install, it is locked down from the first request:

- **Login required.** Auto-login is off. The admin account is created from `LANGFLOW_SUPERUSER` and a randomly generated `LANGFLOW_SUPERUSER_PASSWORD` (see the langflow service's Variables tab). There is no shared default password.
- **Sign-ups need approval.** New accounts are created inactive and can't log in until the admin activates them under Admin Page.
- **Postgres, not SQLite.** Flows, users, API keys and message history live in Railway Postgres over the private network, so they survive redeploys and upgrades.
- **Encrypted credentials.** `LANGFLOW_SECRET_KEY` is generated per deploy and encrypts the API keys you save in Langflow.
- **Persistent config.** Langflow's config directory (cache, uploaded files, logs) is on a Railway volume at `/app/langflow`.

### Getting started

1. Deploy, then wait for the langflow service to turn green (the first boot takes a minute or two).
2. Open the langflow service's public URL.
3. Log in as `admin` with the `LANGFLOW_SUPERUSER_PASSWORD` value from the Variables tab.
4. Create a flow from a starter template, open **Settings → Global Variables** and add your model provider key (for example `OPENAI_API_KEY`).
5. Run the flow in the playground. Then use **Share → API access** to call it from your app, or **Settings → Langflow API Keys** to create a key for the `x-api-key` header.

To invite teammates, have them sign up and then activate their accounts from the Admin Page.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| langflow | `langflowai/langflow:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | langflow | 7860 | Port Langflow listens on |
| `DO_NOT_TRACK` | langflow | True | - |
| `LANGFLOW_HOST` | langflow | 0.0.0.0 | - |
| `LANGFLOW_PORT` | langflow | 7860 | - |
| `LANGFLOW_LOG_LEVEL` | langflow | info | - |
| `LANGFLOW_SUPERUSER` | langflow | admin | Admin username |
| `LANGFLOW_AUTO_LOGIN` | langflow | (secret) | Requires a login instead of opening the editor to anyone with the URL |
| `LANGFLOW_CONFIG_DIR` | langflow | /app/langflow | - |
| `LANGFLOW_SECRET_KEY` | langflow | (secret) | Encrypts stored credentials and API keys. Keep it unchanged after the first deploy |
| `LANGFLOW_NEW_USER_IS_ACTIVE` | langflow | False | New sign-ups wait for admin approval before they can log in |
| `LANGFLOW_SUPERUSER_PASSWORD` | langflow | (secret) | Generated admin password. Copy it from here after deploying |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/langflow`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-quick-start)
