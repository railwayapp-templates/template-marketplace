# Deploy m7gtw on Railway

Self-hosted AI gateway: one API for many LLM providers, with a console

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/m7gtw)

## About

m7gtw is a self-hosted AI gateway written in Go, with its own console. Your apps call one OpenAI-compatible API (also Responses, Anthropic Messages and Gemini), and the gateway routes each request to the provider you choose, with budgets, rate limits, guardrails, evaluations and traces.

This template runs the published m7gtw image next to a Railway PostgreSQL database. Railway generates every secret, including a one-use setup token: open the console at your Railway address, paste the setup token from the gateway service's Variables tab and choose a name, and the gateway creates the first administrator. No credential is prepared on your machine.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gateway | `ghcr.io/m7gtw/gateway:0.1.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | gateway | 8080 | Port the gateway listens on. Keep 8080. |
| `OPENAI_API_KEY` | gateway | (secret) | Your OpenAI key. Optional: leave empty and add providers in the console later. |
| `GATEWAY_SETUP_TOKEN` | gateway | (secret) | One-use secret the console asks for on its first visit to create the administrator. Generated. |
| `GATEWAY_DATABASE_URL` | gateway | - | Connection to the template's PostgreSQL. Set automatically. |
| `GATEWAY_UI_SESSION_KEY` | gateway | - | Signs console sessions. Generated; do not change. |
| `GATEWAY_PROVIDER_ENCRYPTION_KEY` | gateway | - | Encrypts provider keys saved in the console. Generated; never change it after deploy. |
| `GATEWAY_ADMIN_ALLOW_INSECURE_HTTP` | gateway | false | Keep false: console cookies require HTTPS. |
| `POSTGRES_DB` | Postgres | railway | Database password. Set from POSTGRES_PASSWORD. |
| `DATABASE_URL` | Postgres | - | Connection string the gateway reads. Set automatically. |
| `POSTGRES_USER` | Postgres | (secret) | Database user created at first start. Keep postgres. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated; do not change after deploy. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/m7gtw)
