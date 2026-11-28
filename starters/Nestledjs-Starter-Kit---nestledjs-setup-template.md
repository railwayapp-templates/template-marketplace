# Deploy Nestled.js Starter Kit on Railway

Production infrastructure for Nestled.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nestledjs-setup-template)

## About

Nestled.js is a production-ready NestJS + React starter template with authentication, organizations/teams, RBAC, Stripe billing, an admin panel, and a fully generated GraphQL SDK. It gives you a clean foundation so you only build your custom features.

This template deploys four services: a PostgreSQL 18 database, Redis 8, a NestJS GraphQL API, and a React web app. Database migrations run automatically before each API deploy, and the Prisma client and both apps are built for you.

You'll need to set environment variables for your URLs, cookie domain and email, and optionally for OAuth providers (Google, GitHub), Stripe billing, and file storage (ImageKit, S3, Cloudinary). If your API and web app are on different subdomains (for example api.myapp.com and app.myapp.com), set `API_COOKIE_DOMAIN` to `.myapp.com` on both the api and web services, so signing out clears the session everywhere.

The first user to register automatically becomes the super admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres 18 | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis 8.2 | `redis:8.2` | Database |
| api | [nestledjs/nestled-template](https://github.com/nestledjs/nestled-template) | Web service |
| web | [nestledjs/nestled-template](https://github.com/nestledjs/nestled-template) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres 18 | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres 18 | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres 18 | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres 18 | (secret) | Password to connect to DB |
| `REDISHOST` | Redis 8.2 | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis 8.2 | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis 8.2 | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis 8.2 | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis 8.2 | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis 8.2 | (secret) | Randomly generated password for authenticating with Redis |
| `HOST` | api | 0.0.0.0 | Don't touch this. |
| `APP_URL` | api | - | https://api.myapp.com | The public URL where your API is hosted. Railway provides this after deployment. |
| `APP_NAME` | api | - | Your application's display name. Shown in emails, 2FA authenticator apps, and browser titles. |
| `NODE_ENV` | api | production | Leave on production unless you clone a staging site and want different settings there. |
| `SITE_URL` | api | - | https://myapp.com | The public URL of your frontend application. Used for generating links in emails and redirects. |
| `APP_EMAIL` | api | - | hello@myapp.com | The "From" address for all outgoing emails. This is what users see as the sender. |
| `REDIS_URL` | api | - | Redis URL |
| `JWT_SECRET` | api | (secret) | We autogenerate a strong secret for you. |
| `DATABASE_URL` | api | - | Database URL for internal connection |
| `EMAIL_PROVIDER` | api | - |  Which email service to use. Options: sendgrid, smtp, mailgun, mock. Use mock for development/testing. Defaults to smtp. |
| `MAILGUN_DOMAIN` | api | - | mg.myapp.com | Your Mailgun sending domain. Must be verified in Mailgun. Only if you sent mailer to 'mailgun'. |
| `ALLOWED_ORIGINS` | api | - | CORS allowed origins. Your frontend URL(s). Comma-separate multiple origins: https://myapp.com,https://admin.myapp.com,https://www.myapp.com |
| `MAILGUN_API_KEY` | api | (secret) | key-xxx... | Your Mailgun API key. Get this from Mailgun Dashboard → API Keys.  Only if you set mailer to 'mailgun'. |
| `APP_ADMIN_EMAILS` | api | - | admin@company.com | Comma-separated list of admin email addresses. Receives contact form submissions and system notifications. |
| `SENDGRID_API_KEY` | api | (secret) | SG.xxx... | Your SendGrid API key. Get this from SendGrid Dashboard → Settings → API Keys. Only if you chose 'sendgrid' as your mailer. |
| `API_COOKIE_DOMAIN` | api | - | .myapp.com | Auto-detected | Cookie domain for authentication. Set this if your API and frontend are on different subdomains (e.g., api.myapp.com and app.myapp.com). The leading dot allows sharing across subdomains. |
| `APP_SUPPORT_EMAIL` | api | - | support@myapp.com | The "Reply-To" address for emails. Also used in some default 'Need Help?' links. |
| `LOG_PRISMA_QUERIES` | api | false |  true to print every SQL query and its parameters to the API logs. Debugging only: it's very noisy and logs query values. Default false. |
| `RAILPACK_BUILD_CMD` | api | npm run build:api | Set build command. |
| `COUNT_PRISMA_QUERIES` | api | false | true to count database queries per request, to spot N+1 problems. Lighter than logging every query, but still for debugging. Default false. |
| `LOG_QUERY_COMPLEXITY` | api | false | true to log the complexity score of GraphQL operations above LOG_QUERY_COMPLEXITY_THRESHOLD, to help tune the limit. Default false. |
| `QUERY_COMPLEXITY_LIMIT` | api | 15000 | Maximum complexity score a GraphQL operation may have; heavier operations are rejected. Protects the API from expensive queries. Defaul 15000. |
| `LOG_QUERY_COMPLEXITY_THRESHOLD` | api | 5000 | When LOG_QUERY_COMPLEXITY is on, only operations scoring at least this much are logged. Default 5000. |
| `QUERY_COMPLEXITY_VERBOSE_ERRORS` | api | false |  true to include the operation's score and the limit in the error a client gets when it's rejected. Useful in development; keep false in production so the limit isn't exposed. Default false. |
| `PORT` | web | 3000 | Don't touch this. |
| `VITE_API_URL` | web | - | Your api url - https://api.yourdomain.com |
| `API_COOKIE_DOMAIN` | web | - | Synchronized cookie domain to the API so that logout handles cookies across browser and server. |
| `RAILPACK_BUILD_CMD` | web |  npm run build:web | Build command |
| `VITE_GTM_TRACKING_ID` | web | - | Google Tag Manager ID if you have one |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `npm run start:api`
- **Healthcheck:** `/api/uptime`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `npm run start:web`
- **Healthcheck:** `/`

**Category:** Starters · **Languages:** TypeScript, JavaScript, Shell, PLpgSQL, Python, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/nestledjs-setup-template)
