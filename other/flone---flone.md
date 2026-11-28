# Deploy flone on Railway

Self-hosted Kanban for teams, with a built-in MCP server for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flone)

## About

Flone is a small, open-source Kanban board for teams. Organizations hold projects, projects hold boards, and tickets carry Markdown, comments, @mentions, image attachments, reminders and recurring schedules. It also ships an MCP server, so Claude, Cursor or any MCP client can read and update your boards through the same permission checks as the web app.

Flone is one Next.js app and one PostgreSQL database. The app builds from the repository's Dockerfile and applies database migrations on every start, so there is no separate migration step. A small cron service calls the app every five minutes to send reminders and create recurring tickets. Email is required, because new accounts confirm their address before signing in: point it at any SMTP server, or set a Resend API key. Image attachments are optional and work with any private S3-compatible bucket.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| flone | [vedus-in/flone](https://github.com/vedus-in/flone) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| cron | [vedus-in/flone](https://github.com/vedus-in/flone) (root: services/cron) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `APP_URL` | flone | - | Public URL of this app, used in every emailed link. Set automatically from the Railway domain. |
| `SMTP_HOST` | flone | - | Your SMTP server, e.g. smtp.gmail.com. Required: new users must confirm their email to sign in. |
| `SMTP_PORT` | flone | 587 | 587 for STARTTLS (default) or 465 for TLS. |
| `SMTP_USER` | flone | (secret) | SMTP username. Leave empty only for a relay that needs no login. |
| `EMAIL_FROM` | flone | - | Sender address for emails, e.g. Flone no-reply@yourdomain.com. Your mail provider must allow it. |
| `CRON_SECRET` | flone | (secret) | Secret that protects the reminders endpoint. Generated automatically. |
| `DATABASE_URL` | flone | - | Postgres connection string. Set automatically, leave as is. |
| `SMTP_PASSWORD` | flone | (secret) | SMTP password or app password. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `APP_URL` | cron | - | The app's public URL. Linked to the flone service, leave as is. |
| `CRON_SECRET` | cron | (secret) | Must match the app's secret. Linked to the flone service, leave as is. |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** TypeScript, CSS, JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/flone)
