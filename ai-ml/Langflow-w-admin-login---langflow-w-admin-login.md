# Deploy Langflow (w/ admin login) on Railway

Langflow with admin login set on deploy, private Postgres and saved files.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langflow-w-admin-login)

## About

Langflow is a visual builder for AI agents and LLM workflows. Recent Langflow releases won't start without an admin password, so this template asks for your login on deploy, keeps your files on a volume and the database private.

![Langflow AI agent builder on Railway](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@3982efa6b1fa6fd3c098689ed1cad3e5beb4d772/langflow/banner.png)

You get Langflow 1.13.3, private Postgres, a volume for uploads and knowledge bases, and a per-deploy encryption key. Type the admin password (and optionally an OpenAI or Anthropic key), then log in at your Langflow URL as `admin` with that password. Public sign-up is off; the admin adds users.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Langflow | `langflowai/langflow:1.13.3` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `PORT` | Langflow | 7860 | - |
| `OPENAI_API_KEY` | Langflow | (secret) | Optional. Becomes the OPENAI_API_KEY global variable, so the starter flows run right away. Leave empty to add keys later in Settings, Global Variables. |
| `ANTHROPIC_API_KEY` | Langflow | (secret) | Optional. Becomes the ANTHROPIC_API_KEY global variable for Claude models. |
| `LANGFLOW_SUPERUSER` | Langflow | admin | Username of the first admin. You log in with it. |
| `LANGFLOW_AUTO_LOGIN` | Langflow | (secret) | - |
| `LANGFLOW_CONFIG_DIR` | Langflow | /app/data | - |
| `LANGFLOW_SECRET_KEY` | Langflow | (secret) | - |
| `LANGFLOW_ENABLE_SIGNUP` | Langflow | false | - |
| `LANGFLOW_NEW_USER_IS_ACTIVE` | Langflow | false | - |
| `LANGFLOW_SUPERUSER_PASSWORD` | Langflow | (secret) | Password of the first admin. You log in with it. Used once, when the admin is created: change it later in Langflow, not here. |
| `LANGFLOW_ENABLE_SUPERUSER_CLI` | Langflow | false | - |
| `LANGFLOW_DATABASE_CONNECTION_RETRY` | Langflow | true | - |
| `LANGFLOW_CUSTOM_COMPONENT_ADMIN_ONLY` | Langflow | true | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health_check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/langflow-w-admin-login)
