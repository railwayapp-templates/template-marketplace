# Deploy Tandoor Recipe Manager on Railway

Self-host Tandoor: recipes, URL import, meal plans, shopping lists.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tandoor-recipe-manager)

## About

Click the deploy button and Railway provisions both services — the Tandoor application (with its media volume) and PostgreSQL (with its data volume) — wires the database connection and a per-deployment SECRET_KEY automatically, and assigns a public domain. There is nothing to fill in: the deploy form has zero prompts. When the deploy finishes, open the domain and complete the two-field setup wizard (space name + admin password). Migrations run automatically on every boot, so upgrades are just a redeploy — but see the backup note below before upgrading.

Hosting Tandoor yourself means your recipes, photos, meal plans, and shopping lists live in your own PostgreSQL database and media volume — no third-party recipe SaaS, no ads, no lock-in. This template runs the official upstream image with a thin entrypoint wrapper that adapts it to Railway: it listens on Railway's assigned port, derives ALLOWED_HOSTS and CSRF_TRUSTED_ORIGINS from your domain (so logins and form submissions work out of the box), and lets the upstream boot script handle nginx, migrations, and static files exactly as upstream intended. The app is tuned for small instances: 2 gunicorn workers x 2 threads (about 600 MB RSS total; set GUNICORN_WORKERS=1 on the smallest plan if you like).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:16-alpine@sha256:aa6cb33cf4c19c765cefcf48d96176258800870a9a1e930ad126200f9d825139` | Database |
| recipes | [lNamelessl/tandoor-railway-template](https://github.com/lNamelessl/tandoor-railway-template) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `SECRET_KEY` | recipes | (secret) |
| `POSTGRES_PASSWORD` | recipes | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/recipes/mediafiles`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/tandoor-recipe-manager)
