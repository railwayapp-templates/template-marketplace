# Deploy Vendure Webshop on Railway

Vendure e-commerce with Next.js storefront, Postgres and S3 bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vendure-webshop)

## About

Vendure Webshop is a complete headless e-commerce stack: the Vendure commerce server (GraphQL API plus admin dashboard) and a fast Next.js storefront with cart, checkout and order pages. Payments work with Mollie or Stripe, product images live in an S3-compatible bucket.

This template deploys four services in one project: Postgres, a Railway Bucket, the Vendure server and the Next.js storefront, all built from one public monorepo. Secrets such as the cookie secret, encryption key and the first admin password are generated per deploy. On every deploy the server runs its database migrations and an idempotent init that sets up the channel, currency, tax and shipping zones. The storefront build waits until the Shop API is reachable, so the first deploy completes without manual steps. Afterwards you log in to /dashboard on the vendure service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| vendure | [Bureauvdo/vendure-railway](https://github.com/Bureauvdo/vendure-railway) | Web service |
| storefront | [Bureauvdo/vendure-railway](https://github.com/Bureauvdo/vendure-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database name |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Default user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated Postgres password |
| `PORT` | vendure | 3000 | Port the Vendure server listens on |
| `NODE_ENV` | vendure | production | Node environment |
| `S3_BUCKET` | vendure | - | Railway Bucket name for product images and assets |
| `S3_REGION` | vendure | - | Railway Bucket region |
| `S3_ENDPOINT` | vendure | - | Railway Bucket S3 endpoint |
| `DATABASE_URL` | vendure | - | Postgres connection string |
| `COOKIE_SECRET` | vendure | (secret) | Signs session cookies (generated) |
| `STOREFRONT_URL` | vendure | - | Public storefront URL, used in emails and payment redirects |
| `S3_ACCESS_KEY_ID` | vendure | - | Railway Bucket access key |
| `RAILPACK_BUILD_CMD` | vendure | npm run build -w server | Builds only the Vendure server in this monorepo |
| `SUPERADMIN_PASSWORD` | vendure | (secret) | Password of the first dashboard admin (generated, read it here after deploy) |
| `SUPERADMIN_USERNAME` | vendure | (secret) | Username of the first dashboard admin |
| `S3_SECRET_ACCESS_KEY` | vendure | (secret) | Railway Bucket secret key |
| `VENDURE_ENCRYPTION_KEY` | vendure | - | Encrypts secrets stored in the database. Never change it after the first deploy |
| `PORT` | storefront | 3000 | Port the storefront listens on |
| `NODE_ENV` | storefront | production | Node environment |
| `RAILPACK_BUILD_CMD` | storefront | npm run build -w storefront | Builds only the storefront in this monorepo |
| `REVALIDATION_SECRET` | storefront | (secret) | Protects the cache revalidation endpoint (generated) |
| `NEXT_PUBLIC_SITE_URL` | storefront | - | Public URL of the storefront |
| `VENDURE_SHOP_API_URL` | storefront | - | Vendure Shop API (public URL, the build prerenders with live data) |
| `VENDURE_CHANNEL_TOKEN` | storefront | (secret) | Vendure channel token |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm run start -w server`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `npm run start -w storefront`

**Category:** Starters · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/vendure-webshop)
