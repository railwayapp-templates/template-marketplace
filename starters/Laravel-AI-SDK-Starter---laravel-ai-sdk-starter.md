# Deploy Laravel AI SDK Starter on Railway

Laravel 13 starter with the AI SDK, Postgres and healthcheck

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-ai-sdk-starter)

## About

Laravel AI SDK Starter is a Laravel 13 starter that wires the AI SDK into a working demo agent, backed by Postgres and a /api/health healthcheck. Set one provider key — OpenAI, Anthropic, or Gemini — and the demo calls a real model; without a key it still runs and shows the fallback behaviour.

Deploying this template on Railway provisions two services: the Laravel app from its Dockerfile and a Postgres 18 database with pgvector 0.8.7 and a persistent volume. The app reads DATABASE_URL from Postgres, uses an APP_KEY generated at deploy time, and exposes a public domain with a healthcheck at /api/health. No extra infrastructure is needed — add a provider key, deploy, and visit the app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | [AdeelAhmedKhan/laravel-ai-sdk-starter-railway](https://github.com/AdeelAhmedKhan/laravel-ai-sdk-starter-railway) (root: docker/postgres) | Database |
| app | [AdeelAhmedKhan/laravel-ai-sdk-starter-railway](https://github.com/AdeelAhmedKhan/laravel-ai-sdk-starter-railway) | Web service |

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

**Category:** Starters · **Languages:** PHP, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/laravel-ai-sdk-starter)
