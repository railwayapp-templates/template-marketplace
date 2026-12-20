# Deploy Huginn on Railway

IFTTT alternative: agents watch the web and act for you, with Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/huginn-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/huginn-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=huginn-server)

[Huginn](https://github.com/huginn/huginn) is a system for building agents that do small online jobs for you: watch a page or feed, wait for a webhook, filter and reshape what arrives, and pass it on to another service. It is an open-source, self-hosted alternative to IFTTT and Zapier. This template runs the official Huginn v2026.11.30 image with its own Postgres, starts the background worker that agents need to run on schedule, creates your administrator account, and closes sign-up to strangers.

**Sign in.** Wait for the first deploy, open the Huginn service's domain and sign in with `SEED_USERNAME` (`admin`) and the generated `SEED_PASSWORD` from the service's **Variables** tab. Change the password in Huginn under **Account**. If you forget it, set a new `SEED_PASSWORD` in Railway: the administrator gets it at the next start.

**Your first agents.** Huginn creates a small example scenario (a weather digest and an XKCD watcher). The weather agent needs a free API key and does nothing without one. Delete the examples whenever you like. **New Agent** explains every type next to its form, and **Dry Run** tries an agent without saving anything.

**Webhooks.** A Webhook Agent's page shows its address, `https://your-domain/users/1/web_requests/…/your-secret`. Anyone who knows the address can send to it, so use a long secret.

**Other users.** Someone can sign up only with your `INVITATION_CODE`. Each user sees only their own agents, events and credentials. Set `SKIP_INVITATION_CODE=true` to let anyone sign up; that lets strangers run agents on your bill.

**Email.** Email Agents need an SMTP server: set `SMTP_SERVER`, `SMTP_PORT`, `SMTP_USER_NAME`, `SMTP_PASSWORD` and `EMAIL_FROM_ADDRESS`, and `SMTP_SSL=true` with `SMTP_ENABLE_STARTTLS_AUTO=false` for port 465. Railway opens outbound SMTP on the Pro plan and above only. Without it, an Email Agent says so in its log. On any plan, a Post Agent can call your mail provider's HTTP API instead, and the Slack, Telegram and Pushover agents work as usual.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Huginn | [two-workspaces/huginn-server](https://github.com/two-workspaces/huginn-server) | Web service |
| Postgres | `postgres:18.7-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Huginn | 8080 | Port the web app listens on; leave it at 8080. |
| `DOMAIN` | Huginn | - | Host name people and webhooks use, without https://. Change it when you add a custom domain. |
| `TIMEZONE` | Huginn | UTC | Time zone for agent schedules like 9am, for example Europe/Berlin or America/New_York. |
| `SEED_EMAIL` | Huginn | admin@example.com | Email address of the administrator; Email Agents write to it by default. |
| `DATABASE_URL` | Huginn | - | Connection to the bundled Postgres; leave as is. |
| `SEED_PASSWORD` | Huginn | (secret) | Password of the administrator. Change it here later to reset a forgotten one. |
| `SEED_USERNAME` | Huginn | (secret) | Username of the administrator, created on the first boot. |
| `INVITATION_CODE` | Huginn | - | Code a new user must type to sign up. Share it only with people you trust. |
| `APP_SECRET_TOKEN` | Huginn | (secret) | Generated key that signs sessions. A new value only signs everyone out. |
| `ENABLE_SMOKESCREEN` | Huginn | true | Keeps agents' web requests away from private addresses. For one exception add ALLOWED_PRIVATE_HOSTS (README). |
| `POSTGRES_DB` | Postgres | huginn | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Ruby, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/huginn-server)
