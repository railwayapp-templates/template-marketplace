# Deploy Discourse on Railway

Discourse forum with the admin ready on boot, no mail server needed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discourse-community)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/discourse-community?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=discourse-community)

[Discourse](https://www.discourse.org/) is the open-source community forum: threaded discussions with live updates, trust levels that hand moderation to your regulars, chat, search, single sign-on, and hundreds of plugins and themes. This template runs Discourse's own image on the ESR (extended support) release and creates your admin account on first boot, so you can log in without setting up email first.

The stack is three services: Discourse, Postgres and Redis.

- **The official image, on the stable line.** Discourse's web-only image runs nginx, the Rails server and the Sidekiq background workers in one service. It's pinned to the ESR release, which gets security fixes for a year without feature churn.
- **Admin ready on boot.** The first boot migrates the database and creates an admin from your email and a generated password. No confirmation email, no mock mail server: three services, not four.
- **Upgrades that migrate themselves.** Every boot runs Discourse's migrations and asset build before serving, so bumping the image tag is the whole upgrade.
- **Private by default.** Only nginx has a public address. Postgres and Redis are on the private network, and both require a password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.10.2-alpine` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Discourse | `ghcr.io/two-workspaces/discourse:6c7beb5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |
| `POSTGRES_DB` | Postgres | discourse | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Discourse | 80 | Port nginx listens on in front of Discourse - leave as is |
| `DISCOURSE_DB_HOST` | Discourse | - | Postgres host - private network, leave as is |
| `DISCOURSE_DB_NAME` | Discourse | - | Postgres database - leave as is |
| `DISCOURSE_DB_PORT` | Discourse | 5432 | Postgres port |
| `DISCOURSE_HOSTNAME` | Discourse | - | Domain used in links and emails - set it to your custom domain when you add one |
| `DISCOURSE_SMTP_PORT` | Discourse | 587 | SMTP port |
| `DISCOURSE_REDIS_HOST` | Discourse | - | Redis host - private network, leave as is |
| `DISCOURSE_REDIS_PORT` | Discourse | 6379 | Redis port |
| `DISCOURSE_ADMIN_EMAIL` | Discourse | - | Your email - the admin login, created on first boot |
| `DISCOURSE_DB_PASSWORD` | Discourse | (secret) | Postgres password - leave as is |
| `DISCOURSE_DB_USERNAME` | Discourse | (secret) | Postgres user - leave as is |
| `DISCOURSE_SMTP_ADDRESS` | Discourse | - | SMTP server for sign-up and notification emails (outbound SMTP needs Railway Pro) |
| `DISCOURSE_SMTP_PASSWORD` | Discourse | (secret) | SMTP password |
| `DISCOURSE_ADMIN_PASSWORD` | Discourse | (secret) | Admin password, set on first boot only - copy it from here to log in, then change it in Discourse |
| `DISCOURSE_REDIS_PASSWORD` | Discourse | (secret) | Redis password - leave as is |
| `DISCOURSE_SMTP_USER_NAME` | Discourse | - | SMTP user |
| `DISCOURSE_DEVELOPER_EMAILS` | Discourse | - | Emails that are always admins - leave as is |
| `DISCOURSE_NOTIFICATION_EMAIL` | Discourse | - | From address for emails, e.g. noreply@example.com |

## Configuration

- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no"`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/srv/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/shared`

**Category:** Other

[View on Railway →](https://railway.com/deploy/discourse-community)
