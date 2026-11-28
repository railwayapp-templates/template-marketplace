# Deploy LiteLLM | LLM Router and AI Gateway for 100+ APIs on Railway

One OpenAI-style API for every LLM, with keys, budgets and spend logs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/router)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/router?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=router)

[LiteLLM](https://www.litellm.ai/) is an open source AI gateway. It puts OpenAI, Anthropic, Gemini, OpenRouter and 100+ other model providers behind one OpenAI-compatible API, with virtual keys, budgets and spend tracking. Your apps talk to one URL and never hold a provider key.

Two services: **LiteLLM** and **Postgres**, which keeps models, keys and spend logs on a volume.

- **Paste a key and start calling.** Add a provider key when you deploy, and every model from that provider works straight away, as `openai/‹model›` or `anthropic/‹model›`. No setup in the admin UI. You can still add more models there.
- **The domain opens the admin UI.** Upstream shows its API docs at the root, so the login page is easy to miss. The docs move to `/docs`.
- **Request logs get cleaned up.** Logs older than 30 days are deleted once a day, so they don't slowly fill the database. Change it with `SPEND_LOGS_RETENTION`.
- **No Redis to pay for.** One LiteLLM instance doesn't need it. Add Redis only when you run more than one.
- **A pinned version.** A redeploy never pulls an untested release.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LiteLLM | [two-workspaces/litellm-server](https://github.com/two-workspaces/litellm-server) | Web service |
| Postgres | `postgres:18.7-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | LiteLLM | 4000 | Port LiteLLM listens on, leave as is |
| `DOCS_URL` | LiteLLM | /docs | API docs move here, so the domain opens the admin UI |
| `DATABASE_URL` | LiteLLM | - | Models, virtual keys and spend logs |
| `GEMINI_API_KEY` | LiteLLM | (secret) | Optional. Call models as gemini/<model> with no setup |
| `OPENAI_API_KEY` | LiteLLM | (secret) | Optional. Call models as openai/<model> with no setup |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts provider keys stored in the database. Back it up and never change it |
| `ANTHROPIC_API_KEY` | LiteLLM | (secret) | Optional. Call models as anthropic/<model> with no setup |
| `ROOT_REDIRECT_URL` | LiteLLM | /ui | Where the domain's root goes |
| `STORE_MODEL_IN_DB` | LiteLLM | True | Add and edit models in the admin UI |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Admin API key, and the password for the admin UI at /ui (username admin) |
| `OPENROUTER_API_KEY` | LiteLLM | (secret) | Optional. Call models as openrouter/<model> with no setup |
| `SPEND_LOGS_RETENTION` | LiteLLM | 30d | Delete request logs older than this. Clear it to keep them forever |
| `POSTGRES_DB` | Postgres | litellm | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/health/liveliness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/router)
