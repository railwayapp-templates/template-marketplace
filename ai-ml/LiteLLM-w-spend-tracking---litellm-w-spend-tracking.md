# Deploy LiteLLM (w/ spend tracking) on Railway

LiteLLM gateway with virtual keys, budgets, spend tracking and admin login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/litellm-w-spend-tracking)

## About

LiteLLM puts one OpenAI-compatible API in front of 100+ LLM providers. This template saves virtual keys, budgets and spend in Postgres, and you sign in with the password you choose on the deploy form.

![LiteLLM: one API for 100+ LLMs, with spend tracking](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@0ecd7f580babe9d4cd72f46101518539d6eb3eca/litellm/banner.png)

You get LiteLLM 1.111.0 and a private Postgres, with the master key and encryption key generated per deploy. Open your LiteLLM URL at `/ui` and sign in as `admin`. Add a model with your provider key, then create a virtual key for each app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiteLLM | `ghcr.io/berriai/litellm:v1.111.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | LiteLLM | 4000 | - |
| `UI_PASSWORD` | LiteLLM | (secret) | Choose your password for the LiteLLM admin UI. You sign in at /ui as admin. Use 12 characters or more. |
| `UI_USERNAME` | LiteLLM | (secret) | - |
| `LITELLM_MODE` | LiteLLM | PRODUCTION | - |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts the provider keys saved in Postgres. Never change it, or saved provider keys stop working. |
| `STORE_MODEL_IN_DB` | LiteLLM | True | - |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Admin API key, generated for you. Apps should use virtual keys made in the admin UI instead. |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |

## Configuration

- **Healthcheck:** `/health/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/litellm-w-spend-tracking)
