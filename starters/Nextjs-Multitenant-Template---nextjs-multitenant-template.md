# Deploy Nextjs-Multitenant-Template on Railway

Multi-tenant SaaS starter for Next.js with Better Auth, Prisma and RBAC.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextjs-multitenant-template)

## About

Nextjs-Multitenant-Template is a production-ready multi-tenant SaaS starter built with Next.js. It ships with Better Auth for sign-in, Prisma with PostgreSQL for data, and shadcn/ui for the interface. Each organization gets its own space at `/tenant/[slug]` or its own subdomain, with role-based access (owner and member) and email invitations already in place.

This template deploys the Next.js app and a PostgreSQL database as two services in one Railway project. The app connects to the database over Railway's private network, and `DATABASE_URL` is wired to the bundled Postgres service automatically. After the first deploy, run `bunx prisma migrate deploy` once to create the schema. Then add the environment variables that Railway asks for: `RESEND_API_KEY` for transactional email, and optionally `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` for Google sign-in. `BETTER_AUTH_SECRET` is generated for you. The app uses your Railway public domain by default, so you can deploy without a custom domain. Add a custom domain later if you want tenant subdomains such as `acme.yourdomain.com`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Frontend-Multitenancy | [laguillo/nextjs-multitenant](https://github.com/laguillo/nextjs-multitenant) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Superuser name created on first start. |
| `DATABASE_URL` | Postgres | - | Connection string through Railway's public TCP proxy, for external clients. Not used by the app. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser password, generated automatically as a random 32-character string. Keep it private. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Full private connection string, built from the variables above. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Number of days the auto-generated SSL certificate is valid. Leave empty to use the image default. |
| `NODE_ENV` | Frontend-Multitenancy | production | Runtime environment. Keep as production for deployed instances. |
| `DATABASE_URL` | Frontend-Multitenancy | - | PostgreSQL connection string used by Prisma. Reference the bundled Postgres service; do not change unless you use an external database. |
| `RESEND_API_KEY` | Frontend-Multitenancy | (secret) | API key from Resend (resend.com). Required to send transactional emails such as invitations and password resets. |
| `BETTER_AUTH_URL` | Frontend-Multitenancy | - | Public base URL of the app, used by Better Auth to build callback and redirect links. Defaults to the Railway public domain. |
| `EMAIL_SENDER_NAME` | Frontend-Multitenancy | info | Display name used as the sender of outgoing emails. |
| `BETTER_AUTH_SECRET` | Frontend-Multitenancy | (secret) | Secret used by Better Auth to sign sessions and tokens. Generated automatically; keep it private and never reuse it across deployments. |
| `NEXT_PUBLIC_APP_URL` | Frontend-Multitenancy | - | Public URL of the application. Defaults to the Railway public domain. |
| `EMAIL_SENDER_ADDRESS` | Frontend-Multitenancy | info@multitenant.com | Display name used as the sender of outgoing emails. |
| `NEXT_PUBLIC_APP_NAME` | Frontend-Multitenancy | Multi tenant | Application name shown in the UI and emails. |
| `NEXT_PUBLIC_ROOT_DOMAIN` | Frontend-Multitenancy | - | Root domain used for tenant subdomains (for example example.com). Leave as the Railway domain if you have not set up a custom domain. |
| `BETTER_AUTH_TRUSTED_ORIGINS` | Frontend-Multitenancy | - | Comma-separated list of origins allowed to call the auth API. Set to the app domain, and add your tenant subdomain pattern if you use one. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/nextjs-multitenant-template)
