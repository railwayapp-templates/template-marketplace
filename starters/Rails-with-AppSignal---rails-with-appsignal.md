# Deploy Rails with AppSignal on Railway

Rails 8 and Postgres with AppSignal error and performance monitoring

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rails-with-appsignal)

## About

A Rails 8 starter app with Postgres and AppSignal monitoring already set up. Paste your AppSignal Push API key when you deploy, and errors and performance data from your app show up in AppSignal straight away. No extra config, no Redis, one database.

This template deploys a Rails 8.1 app on Ruby 4.0 next to a Railway Postgres database. The app builds from its Dockerfile and runs database migrations on every deploy. Solid Cache, Solid Queue and Solid Cable keep their tables in the same Postgres database, and background jobs run inside the web process, so one app service and one database are all you need. AppSignal is configured from environment variables and only reports from production once a Push API key is set. The home page shows whether AppSignal is active, and a test error route lets you check that errors reach your AppSignal app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-rails-starter | [appsignal/railway-rails-starter](https://github.com/appsignal/railway-rails-starter) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | railway-rails-starter | 8080 | Port the app listens on. Matches the service's public HTTP port. |
| `DATABASE_URL` | railway-rails-starter | - | Postgres connection string, provided by the Postgres service. |
| `SECRET_KEY_BASE` | railway-rails-starter | (secret) | Signs and encrypts cookies and sessions. Generated automatically. |
| `APPSIGNAL_PUSH_API_KEY` | railway-rails-starter | (secret) | Your AppSignal Push API key. Find it in AppSignal under App settings > Push & deploy. Free trial at appsignal.com. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** Ruby, HTML, Dockerfile, JavaScript, Shell, CSS

[View on Railway →](https://railway.com/deploy/rails-with-appsignal)
