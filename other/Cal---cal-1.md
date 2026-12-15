# Deploy Cal on Railway

Scheduling infrastructure for absolutely everyone

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cal-1)

## About

Cal.com (formerly Calendso) is the open-source Calendly successor. Scheduling infrastructure for absolutely everyone. You are in charge of your own data, workflow, and appearance.

Calendly and other scheduling tools are awesome. They made our lives massively easier. We're using them for business meetings, seminars, yoga classes, and even calls with our families. However, most tools are very limited in terms of control and customization. That's where Cal.com comes in. Self-hosted or hosted by us. White-label by design. API-driven and ready to be deployed on your own domain. Full control of your events and data.

Cal.com runs as a Next.js application with a database backend, requiring calendar integration management, email notification systems, and webhook handling for appointment workflows. You'll need to manage OAuth credentials for calendar providers, configure SMTP settings for notifications, and handle timezone calculations across users.

![Cal.com Logo](https://user-images.githubusercontent.com/8019099/210054112-5955e812-a76e-4160-9ddd-58f2c72f1cce.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:16-alpine` | Database |
| Cal | `calcom/cal.com` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `PGHOST_PRIVATE` | Postgres | - | Private host |
| `PGPORT_PRIVATE` | Postgres | 5432 | Private port |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private database URL |
| `PORT` | Cal | 3000 | Port the Cal web server listens on |
| `DATABASE_URL` | Cal | - | Database URL |
| `NEXTAUTH_URL` | Cal | - | Public URL |
| `DATABASE_HOST` | Cal | - | Variable used by wait-for-it.sh |
| `NEXTAUTH_SECRET` | Cal | (secret) | Secret key |
| `DATABASE_DIRECT_URL` | Cal | - | Database URL |
| `GOOGLE_LOGIN_ENABLED` | Cal | (secret) | Set to false to configure the Google integration as an internal app so no one else can login to your instance |
| `NEXT_PUBLIC_APP_NAME` | Cal | Cal.com | Change your Brand |
| `GOOGLE_API_CREDENTIALS` | Cal | (secret) | Needed to enable Google Calendar integration and Login with Google |
| `NEXT_PUBLIC_WEBAPP_URL` | Cal | - | Public URL |
| `CALENDSO_ENCRYPTION_KEY` | Cal | - | Application Key for symmetric encryption and decryption |
| `NEXT_PUBLIC_WEBSITE_URL` | Cal | - | Website URL |
| `NEXT_PUBLIC_DISABLE_SIGNUP` | Cal | false | Set this to true in to disable new signups |
| `NPM_CONFIG_UPDATE_NOTIFIER` | Cal | false | Disable npm update notifications |

## Configuration

- **Start command:** `/bin/sh -c "unset PGPORT; exec docker-entrypoint.sh postgres --port=${PGPORT_PRIVATE}"`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/logo`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/cal-1)
