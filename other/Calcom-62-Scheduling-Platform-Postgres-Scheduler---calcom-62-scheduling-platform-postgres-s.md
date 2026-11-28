# Deploy Cal.com 6.2 Scheduling Platform (Postgres, Scheduler) on Railway

Open-source Calendly alternative with booking reminders and an admin login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calcom-62-scheduling-platform-postgres-s)

## About

Cal.com is open-source scheduling software: share booking links, connect calendars and video apps, and let people pick a time that works. This template runs Cal.com 6.2 with PostgreSQL 18 and a small scheduler service for reminders and background tasks, and creates your admin account before the site goes online.

Cal.com is a large Next.js application backed by PostgreSQL. On start it rewrites its public URL into the built app, applies database migrations and seeds the app store. Booking e-mails, webhooks and reminders are queued in the database and processed when Cal.com's cron endpoints are called; on Vercel or GitHub Actions upstream does this with scheduled jobs.

This template adds a Scheduler service that calls those endpoints over Railway's private network, so the queue runs without outside services. A start script waits for Postgres, retries migrations and creates the first admin through Cal.com's own setup endpoint on a localhost-only server, so the setup page is never open to the public. Public sign-up is off by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Scheduler | [baranberkay96/calcom-railway](https://github.com/baranberkay96/calcom-railway) (branch: main) (root: /services/scheduler) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Calcom | [baranberkay96/calcom-railway](https://github.com/baranberkay96/calcom-railway) (branch: main) (root: /services/calcom) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CRON_SECRET` | Scheduler | (secret) | Reference to Cal.com's CRON_SECRET. |
| `CRON_API_KEY` | Scheduler | (secret) | Reference to Cal.com's CRON_API_KEY. |
| `CALCOM_INTERNAL_URL` | Scheduler | - | Cal.com on the private network. |
| `SCHEDULER_START_DELAY` | Scheduler | 120 | Seconds to wait after start before the first call. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Cal.com. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Calcom | 3000 | Port of the Cal.com web app (public domain target and healthcheck). |
| `EMAIL_FROM` | Calcom | - | Optional sender address for booking e-mails, e.g. bookings@example.com. |
| `CRON_SECRET` | Calcom | (secret) | Bearer secret the Scheduler uses for the background task queue. |
| `CRON_API_KEY` | Calcom | (secret) | Key the Scheduler uses for reminder and webhook cron endpoints. |
| `DATABASE_URL` | Calcom | - | PostgreSQL connection over the private network. Migrations run on start. |
| `NEXTAUTH_URL` | Calcom | - | Sign-in callback URL; keep it equal to NEXT_PUBLIC_WEBAPP_URL. |
| `CAL_ADMIN_NAME` | Calcom | Administrator | Full name of the first admin (3+ characters). |
| `RESEND_API_KEY` | Calcom | (secret) | Optional Resend API key: sends booking e-mails over HTTPS (works on every Railway plan). |
| `CAL_ADMIN_EMAIL` | Calcom | admin@example.com | E-mail (login) of the first admin, created on the first start before the site opens. |
| `EMAIL_FROM_NAME` | Calcom | Cal.com | Sender name for e-mails. |
| `NEXTAUTH_SECRET` | Calcom | (secret) | Signs sessions. Keep it stable; changing it signs everyone out. |
| `EMAIL_SERVER_HOST` | Calcom | - | Optional SMTP server instead of Resend (outbound SMTP needs Railway Pro). |
| `EMAIL_SERVER_PORT` | Calcom | - | Optional SMTP port, e.g. 587. |
| `EMAIL_SERVER_USER` | Calcom | (secret) | Optional SMTP user. |
| `CAL_ADMIN_PASSWORD` | Calcom | (secret) | Password of the first admin: 15+ characters with upper- and lower-case letters and a digit (Cal.com's admin rule). Generated; read it here to log in. |
| `CAL_ADMIN_USERNAME` | Calcom | (secret) | Username of the first admin (public booking links use it). |
| `DATABASE_DIRECT_URL` | Calcom | - | Direct PostgreSQL connection for migrations. |
| `EMAIL_SERVER_PASSWORD` | Calcom | (secret) | Optional SMTP password. |
| `NEXT_PUBLIC_WEBAPP_URL` | Calcom | - | Public URL of Cal.com; replaced into the built app at start. Change it when you add a custom domain. |
| `CALENDSO_ENCRYPTION_KEY` | Calcom | - | 32-character AES key that encrypts stored app credentials. Never change it after setup. |
| `CAL_ADMIN_RESET_PASSWORD` | Calcom | (secret) | true = on the next start, set the password of CAL_ADMIN_EMAIL to CAL_ADMIN_PASSWORD. Set back to false afterwards. |
| `CALCOM_TELEMETRY_DISABLED` | Calcom | 1 | Turn off Cal.com's anonymous usage telemetry. |
| `NEXT_PUBLIC_DISABLE_SIGNUP` | Calcom | true | true = no public sign-up page; the admin adds users. Set to false to let anyone register. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/auth/login`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** calcom, cal.com, scheduling, calendly-alternative, booking · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/calcom-62-scheduling-platform-postgres-s)
