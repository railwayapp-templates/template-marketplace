# Deploy Cachet – Open Source Status Page on Railway

Open source status page. Communicate downtime & build user trust.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cachet-1)

## About

Cachet is the leading open-source status page system trusted by 15,000+ GitHub stars and used by organizations like Boeing, Siemens, Ubuntu, and Michelin. Deploy your own self-hosted, branded status page in one click on Railway — no DevOps expertise required.

**Own your incident communication. No SaaS fees. No vendor lock-in.**

When something goes wrong, your users shouldn't find out from Twitter. Cachet gives you a public-facing status page where visitors check service health in real time, and a secure admin dashboard where your team manages incidents, components, and metrics. Built on Laravel and Vue 3 — fast, maintainable, and production-ready out of the box.

This Railway template deploys Cachet with a pre-configured PostgreSQL database, automated TLS, and a public HTTPS URL ready the moment deployment completes. The first visit launches Cachet's built-in setup wizard — name your status page, set your timezone, create your admin account. No CLI access, no config files, no DevOps knowledge required.

Your data stays on your own Railway infrastructure. You pay for compute and database usage only — a typical Cachet deployment runs under $5/month on Railway. Commercial alternatives like Atlassian Statuspage start at $29/month and scale to $1,499/month for enterprise plans.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Cachet | `cachethq/docker` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | Cachet | 8000 | Port Cachet listens on inside the container; the Railway domain points here. Leave it at 8000. |
| `APP_ENV` | Cachet | production | Runtime environment for Cachet; keep it as production. |
| `APP_KEY` | Cachet | - | Random secret generated at deploy for Cachet. Keep it private and don't change it once in use. |
| `APP_LOG` | Cachet | errorlog | Where Cachet writes logs; errorlog sends them to Railway's log view. |
| `APP_URL` | Cachet | - | Public HTTPS address of Cachet, built from the Railway domain. Change it if you add a custom domain. |
| `DB_HOST` | Cachet | - | Private address of the Postgres service, filled in automatically. |
| `DB_PORT` | Cachet | - | Postgres port from the Postgres service, filled in automatically. |
| `APP_DEBUG` | Cachet | false | Detailed error pages. Keep false on a public status page. |
| `DB_DRIVER` | Cachet | pgsql | Database type Cachet talks to; pgsql for the bundled Postgres. |
| `DB_PREFIX` | Cachet | chq_ | Prefix added to every Cachet table name in the database. |
| `MAIL_HOST` | Cachet | - | Optional: hostname of your SMTP provider, for outgoing email. |
| `MAIL_NAME` | Cachet | Cachet | Name shown as the sender of outgoing email (default Cachet). |
| `MAIL_PORT` | Cachet | 587 | SMTP port of your mail provider (default 587). |
| `DB_DATABASE` | Cachet | - | Postgres database name from the Postgres service, filled in automatically. |
| `DB_PASSWORD` | Cachet | (secret) | Postgres password from the Postgres service, filled in automatically. |
| `DB_USERNAME` | Cachet | (secret) | Postgres user from the Postgres service, filled in automatically. |
| `MAIL_DRIVER` | Cachet | smtp | How Cachet sends subscriber emails; smtp uses the mail settings below. |
| `CACHET_EMOJI` | Cachet | false | Turns emoji shortcodes in incident text on or off. |
| `CACHE_DRIVER` | Cachet | apc | Where Cachet caches data; apc keeps it in memory, so no Redis is needed. |
| `MAIL_ADDRESS` | Cachet | - | Optional: address that outgoing email is sent from. |
| `QUEUE_DRIVER` | Cachet | database | Where background jobs wait to run; database uses Postgres. |
| `CACHET_BEACON` | Cachet | false | Anonymous usage pings to the Cachet project. Off by default. |
| `MAIL_PASSWORD` | Cachet | (secret) | Optional: password or API key for your SMTP provider. |
| `MAIL_USERNAME` | Cachet | (secret) | Optional: login name for your SMTP provider. |
| `SESSION_DRIVER` | Cachet | apc | Where login sessions are stored; apc keeps them in memory. |
| `MAIL_ENCRYPTION` | Cachet | tls | How the SMTP connection is secured (currently tls). |
| `TRUSTED_PROXIES` | Cachet | * | Trusts Railway's proxy so Cachet sees real visitor addresses and HTTPS. |
| `PHP_MAX_CHILDREN` | Cachet | 5 | Most PHP worker processes at once. Raise it for busy status pages. |
| `SESSION_SECURE_COOKIE` | Cachet | true | Sends session cookies over HTTPS only. Keep true on Railway. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/cachet-1)
