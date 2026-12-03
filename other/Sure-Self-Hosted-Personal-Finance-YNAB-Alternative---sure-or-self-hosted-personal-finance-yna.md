# Deploy Sure | Self-Hosted Personal Finance (YNAB Alternative) on Railway

Maybe fork: budgets, net worth, bank sync. Self-hosted Monarch alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sure-or-self-hosted-personal-finance-yna)

## About

Sure is an open-source personal finance app, the community fork of Maybe. Track bank accounts, budgets, investments and net worth in one dashboard, import CSVs and statements, and sync banks. It is a self-hosted alternative to Mint, YNAB and Monarch Money, so your financial data stays on a server you control.

![The Sure dashboard: cashflow, net worth, spending and the AI assistant](https://raw.githubusercontent.com/we-promise/sure/5f31a17f585705d471ca35e683414aeb46d28ba1/docs/screenshots/dashboard-dark.webp)

This template runs the official Sure image with Postgres and Redis on Railway's private network, each with its own volume.

Out of the box, a new Sure install lets anyone who opens it sign up. This template closes signup from the first boot and creates your account from `ADMIN_EMAIL` and a generated password, so a stranger can't claim your instance.

After deploying:

1. Open the Sure service's public URL.
2. Log in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the service's Variables tab.
3. Fill in your name, country and currency.
4. Add an account by hand, import a CSV, or connect a bank under Settings → Bank sync.

A GitHub Action checks for new stable Sure releases every day and smoke-tests each one before it reaches you. Railway then shows an update notice in your project, and you apply it when it suits you. Your volumes are kept.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Sure | [railhost/sure-railway](https://github.com/railhost/sure-railway) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DB_HOST` | Sure | - | Postgres host on the private network. |
| `DB_PORT` | Sure | - | Postgres port. |
| `REDIS_URL` | Sure | - | Redis for background jobs. |
| `APP_DOMAIN` | Sure | - | Public domain used in links in emails. Set it to your own domain if you add one. |
| `ADMIN_EMAIL` | Sure | - | Email for the first user. Sure creates this user on the first boot; signup is closed. |
| `POSTGRES_DB` | Sure | - | Postgres database. |
| `POSTGRES_USER` | Sure | (secret) | Postgres user. |
| `ADMIN_PASSWORD` | Sure | (secret) | Password for the first user. Change it at /password/edit after you log in. |
| `SECRET_KEY_BASE` | Sure | (secret) | Signs sessions and derives the keys that encrypt saved bank credentials. Never change it. |
| `POSTGRES_PASSWORD` | Sure | (secret) | Postgres password. |
| `OPENAI_ACCESS_TOKEN` | Sure | (secret) | Optional. An OpenAI API key turns on the AI chat and automatic categories. You pay OpenAI for use. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`

**Category:** Other · **Languages:** Shell, Dockerfile, Ruby

[View on Railway →](https://railway.com/deploy/sure-or-self-hosted-personal-finance-yna)
