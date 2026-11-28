# Deploy LiteLLM Agent Control Plane on Railway

One control plane and UI for OpenCode, Hermes and Claude agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/litellm-agent-control-plane)

## About

[LiteLLM Agent Control Plane](https://github.com/LiteLLM-Labs/litellm-agent-control-plane) (LAP) is one place to create, run and manage AI agents across runtimes such as Claude Managed Agents, OpenCode, Hermes, OpenClaw, Deep Agents and the Cursor Agents API. It gives your team a single web UI and API for agents, persistent sessions, cron schedules, memory, MCP tools and an Anthropic/OpenAI compatible LLM gateway.

This template runs the control plane itself (web UI + API) backed by Postgres:

- **LiteLLM Agent Control Plane**: built from the official repository's Dockerfile (Rust server + Next.js UI), listening on port 4000 behind a public HTTPS domain, health check on `/health`.
- **Postgres**: Railway's standard Postgres service with a persistent volume. It stores agents, sessions, schedules and the encrypted provider and runtime credentials.
- **Generated secrets**: `LITELLM_MASTER_KEY` (admin login and API bearer key) and `LITELLM_SALT_KEY` (encrypts stored credentials).
- **Auth**: every API route requires the master key (`Authorization: Bearer` or `x-api-key`); the UI asks for it at sign-in.

**After deploy:**

1. Open the service's **Variables** tab and copy `LITELLM_MASTER_KEY`.
2. Open `https://YOUR-RAILWAY-DOMAIN` and sign in with that key.
3. Go to **Settings** and add your Anthropic API key (and any other providers). Runtimes such as Claude Agents read their credentials from Settings, not from environment variables.
4. To use self-hosted runtimes (OpenCode, Hermes, Deep Agents, OpenClaw), deploy them separately from the repo's `templates/` folder and register each one as a runtime in the UI (or with `POST /api/runtime-harnesses` using the master key).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiteLLM Agent Control Plane | [LiteLLM-Labs/litellm-agent-control-plane](https://github.com/LiteLLM-Labs/litellm-agent-control-plane) (branch: main) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | LiteLLM Agent Control Plane | 0.0.0.0 | Bind address. |
| `PORT` | LiteLLM Agent Control Plane | 4000 | Port the server listens on (domain targets 4000). |
| `LAP_CONFIG` | LiteLLM Agent Control Plane | {"model_list":[{"model_name":"anthropic/*","litellm_params":{"model":"anthropic/*","api_key":"os.environ/ANTHROPIC_API_KEY","api_base":"https://api.anthropic.com"}},{"model_name":"gpt-5.5","litellm_params":{"model":"openai/gpt-5.5","api_base":"https://api.openai.com"}}],"general_settings":{"master_key":"os.environ/LITELLM_MASTER_KEY","database_url":"os.environ/DATABASE_URL"}} | Gateway config (JSON, valid YAML) written to a file at boot. Every os.environ/NAME it uses must exist as a variable. |
| `DATABASE_URL` | LiteLLM Agent Control Plane | - | Postgres connection string (private network). |
| `LITELLM_SALT_KEY` | LiteLLM Agent Control Plane | - | Encrypts stored provider and runtime credentials. Never change after first use. |
| `ANTHROPIC_API_KEY` | LiteLLM Agent Control Plane | (secret) | Optional. Anthropic API key for the /v1/messages gateway; you can also add provider keys later in Settings. |
| `LITELLM_MASTER_KEY` | LiteLLM Agent Control Plane | - | Admin login key for the UI and Bearer key for the API. Generated. |
| `LITELLM_PUBLIC_BASE_URL` | LiteLLM Agent Control Plane | - | Public base URL used for MCP proxy links. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `sh -c 'export ANTHROPIC_API_KEY="${ANTHROPIC_API_KEY:-}"; printf "%s" "$LAP_CONFIG" > /app/railway.config.yaml && exec lite serve --config /app/railway.config.yaml'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Tags:** ai, agents, litellm, llm-gateway · **Languages:** Rust, TypeScript, Python, JavaScript, Shell, CSS, Dockerfile, HTML, RenderScript

[View on Railway →](https://railway.com/deploy/litellm-agent-control-plane)
