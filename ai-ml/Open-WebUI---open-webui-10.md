# Deploy Open WebUI on Railway

Open WebUI chat for any LLM API, admin set at deploy, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-webui-10)

## About

Open WebUI is an open-source, ChatGPT-style interface for large language models. It works with OpenAI and any OpenAI-compatible API (OpenRouter, Groq, LiteLLM and others) as well as Ollama, and adds chat history, document chat (RAG), web search, tools, image generation and multiple users with roles.

Open WebUI is a Python web app that stores users, chats and settings in a database and keeps uploaded files, the document index and the embedding model on disk. In production it needs PostgreSQL, a persistent volume, a fixed secret key so logins survive restarts, and an admin account that only you control: on a fresh install, the first person to sign up becomes the admin.

This template creates the admin account at deploy with your email and a generated password, turns public sign-up off, and runs Open WebUI with PostgreSQL over Railway's private network, a volume for files and a pinned, tested version.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-webui | `ghcr.io/open-webui/open-webui:v0.13.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | open-webui | 8080 | Port Open WebUI listens on |
| `DATA_DIR` | open-webui | /app/backend/data | Uploaded files, document index and cache, on the volume |
| `WEBUI_URL` | open-webui | - | Public URL of this service (auto-configured) |
| `DATABASE_URL` | open-webui | - | Postgres over the private network (auto-configured) |
| `DO_NOT_TRACK` | open-webui | true | Turn off usage analytics |
| `OPENAI_API_KEY` | open-webui | (secret) | Optional. API key for the provider above. Used on the first start only; later, add connections in Admin Settings |
| `WEBUI_ADMIN_NAME` | open-webui | Admin | Admin display name |
| `WEBUI_SECRET_KEY` | open-webui | (secret) | Signs logins (generated). Without it, Open WebUI makes a new key on every redeploy and logs everyone out |
| `ENABLE_OLLAMA_API` | open-webui | false | Ollama connection. Off, because no Ollama runs in this project; turn on and set OLLAMA_BASE_URL if you have one |
| `WEBUI_ADMIN_EMAIL` | open-webui | admin@example.com | Email of the admin account, created on first start. You log in with it; change it to your own before deploying |
| `SCARF_NO_ANALYTICS` | open-webui | true | Turn off usage analytics |
| `OPENAI_API_BASE_URL` | open-webui | https://api.openai.com/v1 | OpenAI-compatible API URL (OpenRouter, LiteLLM, Groq, ...). Used on the first start only; later, change connections in Admin Settings |
| `ANONYMIZED_TELEMETRY` | open-webui | false | Turn off anonymous telemetry of the vector store |
| `WEBUI_ADMIN_PASSWORD` | open-webui | (secret) | Admin password (generated). Read it here after deploy |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-webui-10)
