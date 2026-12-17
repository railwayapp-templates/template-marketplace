# Deploy Hermes Agent with LiteLLM Gateway on Railway

Hermes Agent with a LiteLLM gateway for model routing and budgets

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-with-litellm-gateway)

## About

Hermes Agent is the open-source, self-improving AI agent from Nous Research. This template runs it next to a LiteLLM gateway and PostgreSQL, so every model call the agent makes goes through one OpenAI-compatible endpoint where you manage providers, virtual keys, spend limits and usage logs.

The template deploys three services. Hermes Agent runs the gateway process and its web dashboard on port 9119, protected by basic auth with a generated password, and keeps its config, memory, skills and sessions on a persistent volume at /opt/data. LiteLLM runs the proxy and admin UI on port 4000 with a generated master key and salt key, and stores models, keys and spend in PostgreSQL. On first boot Hermes writes a config that points at LiteLLM over Railway private networking, so the agent never needs a provider key of its own. After deploying, open the LiteLLM UI, add a provider and create a model named main, then sign in to the Hermes dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| LiteLLM | `ghcr.io/berriai/litellm:main-stable` | Web service |
| Hermes Agent | `nousresearch/hermes-agent:v2026.8.18` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | LiteLLM | 4000 | Port LiteLLM listens on. Matches the public HTTP proxy port; leave at 4000. |
| `DATABASE_URL` | LiteLLM | - | Postgres connection string LiteLLM uses to store models, virtual keys and spend. Wired to the Postgres service. |
| `LITELLM_SALT_KEY` | LiteLLM | - | Generated key that encrypts provider credentials stored in the database. Do not change it after first deploy. |
| `STORE_MODEL_IN_DB` | LiteLLM | True | Lets you add and edit models from the LiteLLM admin UI instead of a config file. |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Generated admin key for the LiteLLM API and admin UI login. Hermes uses it to call the gateway. |
| `PORT` | Hermes Agent | 9119 | Port Railway routes public traffic to. Keep equal to HERMES_DASHBOARD_PORT. |
| `API_SERVER_KEY` | Hermes Agent | - | Generated bearer key for the Hermes OpenAI-compatible API server. |
| `LITELLM_API_KEY` | Hermes Agent | (secret) | Key Hermes sends to the LiteLLM gateway. Wired to the LiteLLM master key. |
| `HERMES_DASHBOARD` | Hermes Agent | 1 | Set to 1 to start the Hermes web dashboard alongside the gateway. |
| `LITELLM_BASE_URL` | Hermes Agent | - | Private-network URL of the LiteLLM gateway that Hermes sends all model calls to. |
| `HERMES_DEFAULT_MODEL` | Hermes Agent | main | Model name Hermes requests. Must match a model you create in the LiteLLM UI; default is main. |
| `HERMES_DASHBOARD_HOST` | Hermes Agent | 0.0.0.0 | Interface the dashboard binds to. 0.0.0.0 makes it reachable through the Railway domain. |
| `HERMES_DASHBOARD_PORT` | Hermes Agent | 9119 | Port the Hermes dashboard listens on. Matches the public HTTP proxy port. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | Hermes Agent | (secret) | Generated secret that signs dashboard login sessions. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | Hermes Agent | (secret) | Generated password for signing in to the Hermes dashboard. Copy it from here after deploy. |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | Hermes Agent | (secret) | Username for signing in to the Hermes dashboard. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health/liveliness`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'if [ ! -f /opt/data/config.yaml ]; then mkdir -p /opt/data && printf "model:\n  default: %s\n  provider: custom\n  base_url: %s\n  key_env: LITELLM_API_KEY\n" "$HERMES_DEFAULT_MODEL" "$LITELLM_BASE_URL" > /opt/data/config.yaml; fi; exec /opt/hermes/docker/entrypoint-dispatch.sh gateway run'`
- **Healthcheck:** `/api/health`
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-with-litellm-gateway)
