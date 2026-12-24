# Deploy LiteLLM AI Gateway on Railway

LiteLLM AI gateway: one API for 100+ LLMs, with virtual keys and budgets.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/litellm-ai-gateway-2)

## About

LiteLLM is an open-source AI gateway. It puts one API in front of 100+ LLM providers, and lets you control which models each key can call and how much it can spend.

This template runs the official LiteLLM image with a Postgres database, connected over Railway's private network. All keys and passwords are generated for you. It needs a plan with more than 1 GB of memory: LiteLLM peaks at about 1.45 GB while starting and settles at about 1.05 GB.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiteLLM | `ghcr.io/berriai/litellm:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | LiteLLM | 4000 | Port LiteLLM listens on. |
| `DATABASE_URL` | LiteLLM | - | Postgres connection over the private network. |
| `LITELLM_MODE` | LiteLLM | PRODUCTION | Stops LiteLLM from loading settings from a local .env file. |
| `LITELLM_CONFIG` | LiteLLM | general_settings: {disable_env_credential_login: false, trusted_proxy_ranges: ["100.64.0.0/10"]} | LiteLLM config in YAML, written to a file at startup. |
| `PROXY_BASE_URL` | LiteLLM | - | Public URL, used in invitation and login links. |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts saved provider keys. Never change it after adding a model. |
| `STORE_MODEL_IN_DB` | LiteLLM | True | Lets you add models from the dashboard. |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Admin API key, and the dashboard password for the first login. |
| `POSTGRES_DB` | Postgres | railway | Database created on first start. |
| `DATABASE_URL` | Postgres | - | Connection URL for other services in the project. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the Postgres user. |

## Configuration

- **Start command:** `sh -c 'printf "%s\n" "$LITELLM_CONFIG" > /tmp/config.yaml && exec litellm --config /tmp/config.yaml --port "$PORT"'`
- **Healthcheck:** `/health/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/litellm-ai-gateway-2)
