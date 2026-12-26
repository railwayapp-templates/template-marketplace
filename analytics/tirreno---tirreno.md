# Deploy tirreno on Railway

Security analytics: user risk scores, account takeover, bots and fraud

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tirreno)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tirreno?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=tirreno)

[tirreno](https://github.com/tirrenotechnologies/tirreno) is an open-source security analytics app that watches what happens inside your product. Your backend sends it events such as sign-ins, page views and password changes, and tirreno gives every user a risk score, shows who looks like a stolen account, a bot or a fraudster, and keeps the timeline for you to review. This template runs the official image, pinned to v1.0.0-alpha, with Postgres.

- **The first account is yours.** tirreno's sign-up page is open to whoever finds it first. Here your account is created before the site opens, and sign-up is closed.
- **Rules that score from the first event.** tirreno starts with every rule switched off. This template turns on the account takeover set; `RULES_PRESET` picks another one.
- **Scheduled jobs included.** Scores are worked out every 5 minutes by the same service, and work cut off by a restart is picked up again.
- **Sign-in protection.** After ten wrong passwords an address waits ten minutes. The installer is removed from the image.
- **Your data stays with you.** Nothing is sent to tirreno's online services unless you add a paid enrichment key yourself.
- **A clear page instead of a crash loop.** If a variable is wrong, or Postgres doesn't answer, the domain says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.12-alpine` | Database |
| tirreno | `ghcr.io/two-workspaces/tirreno:ad42865` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | tirreno | Database name; leave as is. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network; leave as is. |
| `POSTGRES_USER` | Postgres | (secret) | Database user; leave as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `PORT` | tirreno | 8080 | Port the web server listens on; leave as is. |
| `SITE` | tirreno | - | Domain the console opens on, without https://. For a custom domain, enter it here; several are separated by commas. |
| `PEPPER` | tirreno | - | Generated secret mixed into every stored password. Keep a copy and never change it. |
| `ADMIN_EMAIL` | tirreno | admin@example.com | Email you sign in with. Set your own before deploying; read once, when the account is created. |
| `CRON_MINUTES` | tirreno | 5 | How often scores are worked out: every 1, 2, 5 or 10 minutes. |
| `DATABASE_URL` | tirreno | - | Postgres on the private network; leave as is. |
| `RULES_PRESET` | tirreno | account-takeover | Rules to start with: account-takeover, account-registration, api-protection, bot-detection, content-spam, credential-stuffing, fraud-prevention, insider-threat, multi-accounting, promo-abuse, or default (every rule off). Read once; change it later on the Rules page. |
| `ADMIN_PASSWORD` | tirreno | (secret) | Generated password for ADMIN_EMAIL. Changing it here and redeploying sets a new password and signs the account out. |
| `ALLOW_EMAIL_PHONE` | tirreno | false | true shows the pages for the emailAddress and phoneNumber your app sends. They are stored either way. |

## Configuration

- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=$(($(sed -n "s/^MemTotal: *\([0-9]*\).*/\1/p" /proc/meminfo) * 1024));; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c max_wal_size=256MB -c synchronous_commit=off'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/assets`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/tirreno)
