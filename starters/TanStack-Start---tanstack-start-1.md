# Deploy TanStack Start on Railway

TanStack Start with Postgres, Drizzle and Better Auth, ready to deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tanstack-start-1)

## About

A production-ready TanStack Start app with Postgres, Drizzle and Better Auth. It comes with an admin created from two variables on first start,
migrations that run before each deploy, a health check, light and dark themes, and a small CRM (contacts, companies,
deals) as a worked example you can keep or delete.

TanStack Start is a full-stack React framework built on TanStack Router and Vite. This template runs it as a Node 24
server (Nitro) next to a Railway Postgres database on the private network. Every deploy first runs the Drizzle
migrations, and a new version only gets traffic once `/api/health` confirms the database answers. If a migration
fails, the deploy stops and the running version keeps serving.

![Dashboard](https://raw.githubusercontent.com/TriptoAfsin/tanstack-start-railway/main/docs/screenshots/dashboard-dark.png)

![Contacts](https://raw.githubusercontent.com/TriptoAfsin/tanstack-start-railway/main/docs/screenshots/contacts-light.png)

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [TriptoAfsin/tanstack-start-railway](https://github.com/TriptoAfsin/tanstack-start-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ADMIN_EMAIL` | web | - | Your email. You sign in with it as the admin; the password is the ADMIN_PASSWORD variable. |
| `DATABASE_URL` | web | - | Connection string of the Postgres service. Leave as is. |
| `ADMIN_PASSWORD` | web | (secret) | Password of the first admin, generated for you. Copy it from here to sign in. |
| `BETTER_AUTH_URL` | web | - | Public URL of the app. Better Auth only accepts sign-ins from this address. |
| `BETTER_AUTH_SECRET` | web | (secret) |  Signs session cookies, generated for you. Changing it signs everyone out. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - |  URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) |  User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) |  Password to connect to DB |

## Configuration

- **Start command:** `node .output/server/index.mjs`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/tanstack-start-1)
