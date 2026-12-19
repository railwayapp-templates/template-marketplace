# Deploy Laravel AI SDK Starter on Railway

Laravel 13 + AI SDK [Dec '26] | PHP 8.5 + PostgreSQL 19 (pgvector)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-ai-sdk-sta-1)

## About

Deploy a **Laravel 13** app with Laravel's first-party **AI SDK** (`laravel/ai`) on Railway in one click: PHP 8.5, PostgreSQL 19 with pgvector, a healthcheck that reports real database status, and a demo agent endpoint. Zero required input at deploy. Add one provider key when you are ready and the demo calls a real model.

| | |
|---|---|
| Laravel | 13.40.0 |
| AI SDK | laravel/ai 1.3.0 |
| PHP | 8.5.14 (digest pinned in the image) |
| Database | PostgreSQL 19.0 + pgvector 1.0.0, extension already created |
| App image | Prebuilt `ghcr.io/ninja-templates/laravel-ai-sdk-starter`, no build wait |
| Healthcheck | `/api/health` with real DB status |

Two services. The **app** runs a prebuilt image: php-fpm + nginx on Alpine, non-root, security headers on every response, migrations run at start. It refuses to boot without an `APP_KEY`, and the template generates one at deploy time. The **Postgres** service runs PostgreSQL 19 with pgvector 1.0.0 and TLS on by default, on a persistent volume, reachable only over private networking. `CREATE EXTENSION vector` is already run, so vector columns work out of the box for embeddings.

The demo agent declares no provider on purpose. The controller tries OpenAI, Anthropic, Gemini, DeepSeek, Groq, xAI, Mistral, then OpenRouter, and uses the first key you set. With no key, `GET /api/ai/demo` reports `configured: false` and names the variable to set. It never returns a canned AI answer.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/ninja-templates/postgres-19-pgvector:19.0@sha256:6a4aecbad0834ef33510bffa72f6b17cf0d0da610285393942ab62e3b50e463d` | Database |
| app | `ghcr.io/ninja-templates/laravel-ai-sdk-starter:13.40.0@sha256:b70649357772ae2714ab7b677988e2fb2180b6aab79dad9d080ff74a6831f367` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PG_SSL` | Postgres | on | Enable SSL for Postgres connections. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `APP_KEY` | app | - | Laravel encryption key. Generated at deploy time — never ship a real value in this repo. |
| `APP_URL` | app | - | Public URL of the deployed app (the Railway domain, once generated). |
| `DATABASE_URL` | app | - | Connection string for the Postgres service in this template. |
| `DB_CONNECTION` | app | pgsql | Database driver. pgsql on Railway; sqlite only for local parity testing. |
| `GEMINI_API_KEY` | app | (secret) | Optional. Google Gemini key for the demo agent (tried after Anthropic). |
| `OPENAI_API_KEY` | app | (secret) | Optional. Set ONE provider key to make the demo call a real model. OpenAI is tried first. |
| `ANTHROPIC_API_KEY` | app | (secret) | Optional. Anthropic key for the demo agent (tried after OpenAI). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters

[View on Railway →](https://railway.com/deploy/laravel-ai-sdk-sta-1)
