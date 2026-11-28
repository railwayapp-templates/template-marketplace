# Deploy Listmonk on Railway

Self-hosted newsletter & mailing list manager — own your data.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/listmonk-2)

## About

Listmonk is a self-hosted newsletter and mailing list manager: a single Go binary backed by Postgres that handles subscribers, segmentation, campaigns, templates, opt-in and bounce processing. It replaces Mailchimp, Sendinblue or ConvertKit for teams who would rather own their subscriber list than rent it, and it stays fast at list sizes where hosted tools start charging by the thousand.

Listmonk needs two things: a Postgres database and somewhere to run the binary. This template provisions both and wires them together, so the database credentials are generated at deploy time and passed to the app as Railway variable references rather than typed into a config file.

Listmonk does not send mail itself. It hands messages to an SMTP provider you configure in the admin UI after first login — Amazon SES, Postmark, SendGrid, Mailgun, Resend or your own relay. That separation is deliberate: it keeps deliverability and reputation with a provider built for it, and keeps your subscriber data on infrastructure you control. Budget a few minutes after deploy for SMTP credentials, a sending domain, and SPF and DKIM records.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| listmonk | [Amritasha/listmonk](https://github.com/Amritasha/listmonk) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | listmonk | 9000 | - |
| `LISTMONK_SECRET` | listmonk | (secret) | Run "openssl rand -hex 16" to get key |
| `LISTMONK_ADMIN_USER` | listmonk | (secret) | - |
| `LISTMONK_ADMIN_PASSWORD` | listmonk | (secret) | Admin pwd |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/listmonk/uploads`

**Category:** Automation · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/listmonk-2)
