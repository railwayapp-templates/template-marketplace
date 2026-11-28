# Deploy Watch Dog on Railway

Self-hosted error tracking, performance monitoring and session replay.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/watch-dog)

## About

Watchdog is a self-hosted error tracking and monitoring tool. It catches errors from your web, Node, React and mobile apps (React Native and Expo), tracks performance and custom metrics, and records session replays so you can see what users did before something broke. Alerts go to Slack, Discord, Telegram or email.

Watchdog deploys as two services: the Watchdog app and a PostgreSQL database. The app is built from a Dockerfile and serves both the dashboard and the API on one public domain, so there is nothing separate to wire up. Database migrations run automatically on every start. A secret key and a setup token are generated for you at deploy time. Open the generated domain, enter the setup token, create the owner account, and add two-step verification. Then create a project and copy its DSN into your app's SDK.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| watchdog | [Yassinos-coder/watchdog](https://github.com/Yassinos-coder/watchdog) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | watchdog | 3000 | Do not change |
| `SETUP_TOKEN` | watchdog | (secret) | Required. Generated token you enter once on first visit to create the owner account. |
| `TRUST_PROXY` | watchdog | 1 | Required. Tells Watchdog it runs behind Railway's proxy so it sees real client IPs. Leave as is. |
| `DATABASE_URL` | watchdog | - | Required. Connection string for the PostgreSQL database. Filled in automatically. |
| `WATCHDOG_SECRET_KEY` | watchdog | (secret) | Required. Generated key that encrypts stored alert credentials. Back it up, because saved credentials cannot be recovered without it. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Observability · **Languages:** TypeScript, Python, JavaScript, CSS, Dockerfile, HTML, Shell

[View on Railway →](https://railway.com/deploy/watch-dog)
