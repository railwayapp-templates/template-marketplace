# Deploy Next.js Better Auth Prisma SaaS Starter Kit on Railway

Next.js starter with Better Auth, Prisma/Postgres and role-based dashboards

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextjs-better-auth-prisma-template)

## About

Next.js Better Auth Prisma SaaS Starter Kit is an open-source, production-ready starter for building SaaS products with Next.js 16, Better Auth, Prisma and PostgreSQL. It includes email and password login, Google OAuth, email verification, password reset, role-based access, admin and user dashboard layouts, a landing page, and a shadcn/ui interface on Base UI with Tailwind CSS 4, dark by default.

Deploying the template on Railway creates two services: the Next.js app and a PostgreSQL database. Railway builds the app with the Node.js and Bun versions set in `engines` in `package.json` (Node.js 26 or newer), generates the Prisma client and wires `DATABASE_URL` automatically. On every start the app applies pending database migrations, so the schema stays up to date. A built-in `/api/health` endpoint checks the database and serves as Railway's healthcheck, with automatic restarts on failure. You get a public HTTPS URL as soon as the first deploy finishes. After that, make sure your auth secret and public URL are set, add your Resend and Google credentials, then push to your repository to redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Next.js | [laguillo/nextjs-better-auth-prisma-template](https://github.com/laguillo/nextjs-better-auth-prisma-template) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | Next.js | production | Runtime environment. Keep as production for deployed instances. |
| `DATABASE_URL` | Next.js | - | PostgreSQL connection string used by Prisma. Reference the bundled Postgres service; do not change unless you use an external database. |
| `RESEND_API_KEY` | Next.js | (secret) | API key from Resend (resend.com). Required to send transactional emails such as invitations and password resets. |
| `BETTER_AUTH_URL` | Next.js | - |  Public base URL of the app, used by Better Auth to build callback and redirect links. Defaults to the Railway public domain. |
| `GOOGLE_CLIENT_ID` | Next.js | your-client-id | Optional. Google OAuth client ID, used for "Sign in with Google". Leave empty to disable Google login. |
| `EMAIL_SENDER_NAME` | Next.js | SaaS Template | Display name used as the sender of outgoing emails. |
| `BETTER_AUTH_SECRET` | Next.js | (secret) | Secret used by Better Auth to sign sessions and tokens. Generated automatically; keep it private and never reuse it across deployments. |
| `EMAIL_SENDER_ADDRESS` | Next.js | no-reply@yourdomain.com | Sender email address. Must be a domain verified in your Resend account. |
| `GOOGLE_CLIENT_SECRET` | Next.js | (secret) | Google OAuth client credentials |
| `NEXT_PUBLIC_BASE_URL` | Next.js | - | Public URL of the application. Defaults to the Railway public domain. |
| `POSTGRES_DB` | Postgres | railway | Name of the database created on first start. Leave empty to use the image default. |
| `DATABASE_URL` | Postgres | - | Full private connection string for the app, built from the variables above. The app's DATABASE_URL references this one. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name created on first start. Leave empty to use the image default. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated automatically as a random 32-character string. Keep it private. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Connection string through Railway's public TCP proxy, for connecting from outside Railway (for example with a database client). Not used by the app. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, CSS

[View on Railway →](https://railway.com/deploy/nextjs-better-auth-prisma-template)
