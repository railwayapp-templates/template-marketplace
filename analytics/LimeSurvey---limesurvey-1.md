# Deploy LimeSurvey on Railway

Self-hosted surveys with branching logic and statistics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/limesurvey-1)

## About

LimeSurvey is a free, open-source survey platform — a self-hosted
alternative to SurveyMonkey, Typeform, and Qualtrics. Deploy it on Railway
in one click: the app plus a PostgreSQL 16 companion, persistent volumes
for uploads and the database, and a zero-field deploy form. The admin
account is created automatically on first boot — sign in with username
`admin` and the generated password.

Hosting LimeSurvey on Railway means a PHP + Apache app service talking to
a PostgreSQL 16 companion over the private network, with the database on
a persistent volume and survey uploads plus the generated encryption
config on an app volume. The wrapper waits for the database, generates
its configuration from the environment, and runs LimeSurvey's own CLI
installer on first boot only — creating the schema and the admin account
— so redeploys and restarts never wipe or re-install anything. The public
URL is derived at boot from the live Railway domain, so survey links and
invitations always carry the correct address. Railway terminates TLS at
the edge; the app's plain HTTP listener serves the full UI and API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | [INAPP-Mobile/limesurvey](https://github.com/INAPP-Mobile/limesurvey) (root: postgres) | Database |
| limesurvey | [INAPP-Mobile/limesurvey](https://github.com/INAPP-Mobile/limesurvey) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `DB_PASSWORD` | limesurvey | (secret) |
| `ADMIN_PASSWORD` | limesurvey | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/limesurvey-1)
