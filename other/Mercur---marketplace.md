# Deploy Mercur on Railway

Multi-vendor marketplace on Medusa: admin, seller panel and storefront

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/marketplace)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/marketplace?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mercur)

[Mercur](https://github.com/mercurjs/mercur) is an open-source multi-vendor marketplace platform built on Medusa, a self-hosted alternative to Mirakl or Sharetribe. Sellers sign up, list offers and manage their orders in their own vendor panel; you run the marketplace from the admin panel, approve sellers and set commissions; customers buy from many sellers in one cart on the storefront. This template runs Mercur 2.4.1 on Railway as the full stack Mercur's own installer sets up: the backend with both panels, a background worker, the Next.js storefront, Postgres and Redis, with a demo marketplace seeded on the first boot.

This is a community template, not made or supported by the Mercur authors.

Deploy, then give the first boot two or three minutes: the Mercur service migrates the database and seeds the demo marketplace before it answers, and the storefront waits for it.

- **Admin panel:** open the Mercur service's domain at `/dashboard` and sign in with `MEDUSA_ADMIN_EMAIL` (set it to your email before deploying) and the generated `MEDUSA_ADMIN_PASSWORD`, both on the Mercur service's Variables tab.
- **Vendor panel:** the same domain at `/seller`. The demo sellers (`seller@mercur.dev` is the first) sign in with the generated `MERCUR_SEED_SELLER_PASSWORD`. New sellers register there themselves, and you approve them in the admin panel.
- **Storefront:** the Storefront service's domain. It shows the demo sellers' shoes, with cart and checkout.

**Why the passwords are generated:** Mercur's demo seed signs every seller in with the password `supersecret`. On a public address that is a login anyone could guess, so this template seeds them with a password generated for your deploy instead. The admin account is created from your variables too.

**The demo data:** three sellers, 12 products and 244 offers in seven EU countries (euro prices), so the storefront has something to show. To start empty, set `MERCUR_SEED_DEMO=false` on the Mercur service before the first deploy; then create a region, a sales channel and a publishable API key in the admin panel, and put the key in the storefront's `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY`.

**Payments and email:** checkout works with Medusa's built-in manual payment out of the box. For card payments and seller payouts, Mercur supports Stripe Connect: see Mercur's documentation for the backend variables, and set the storefront's `NEXT_PUBLIC_STRIPE_KEY`. Mercur sends no email until you add an email provider such as Resend.

**Memory:** idle in testing, the Mercur service used about 270 MB, the Worker about 210 MB and the Storefront about 150 MB, so each fits a 0.5 GB service; give the Mercur service 1 GB or more for real traffic.

**Your data:** orders, sellers and products are in the Postgres service's volume. Uploaded product images are on the Mercur service's volume at `/app/static`. Redis keeps running workflows and the event queue on its own volume. Redeploys keep all three.

**Custom domains:** for the backend, add the domain to the Mercur service (port 9000) and set `MERCUR_BACKEND_URL=https://api.example.com`; the panels pick it up on the next start. For the shop, add it to the Storefront service (port 8000), set its `NEXT_PUBLIC_BASE_URL`, and add the address to the Mercur service's `STORE_CORS`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mercur | `ghcr.io/two-workspaces/mercur:2e82eb6` | Web service |
| Worker | `ghcr.io/two-workspaces/mercur:2e82eb6` | Worker |
| Postgres | `postgres:17.12-alpine` | Database |
| Storefront | `ghcr.io/two-workspaces/mercur-storefront:2e82eb6` | Web service |
| Redis | `redis:8.12.0-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Mercur | 9000 | Port the Mercur API and panels listen on. Leave it at 9000. |
| `REDIS_URL` | Mercur | - | Redis on the private network: events, workflows, locks and cache shared with the Worker |
| `JWT_SECRET` | Mercur | (secret) | Signs login tokens. Generated; never share it. |
| `STORE_CORS` | Mercur | - | Storefront address allowed to call the store API. Add your custom domain here, comma-separated. |
| `DATABASE_URL` | Mercur | - | Postgres on the private network |
| `COOKIE_SECRET` | Mercur | (secret) | Signs session cookies. Generated; never share it. |
| `MERCUR_SEED_DEMO` | Mercur | true | Seed the demo marketplace on the first boot: regions, a sales channel, the storefront's API key and three sellers with products. Set false for an empty store (then create a publishable API key yourself). |
| `MEDUSA_ADMIN_EMAIL` | Mercur | admin@example.com | Email of the marketplace admin, created on the first boot. Change it to yours before deploying. |
| `MEDUSA_WORKER_MODE` | Mercur | server | This service serves the API and the panels; the Worker service runs background jobs. |
| `MERCUR_BACKEND_URL` | Mercur | - | Public address of this service, written into the admin and vendor panels on every start. Set it to your custom domain when you add one. |
| `MEDUSA_ADMIN_PASSWORD` | Mercur | (secret) | Generated admin password; copy it from here to sign in at /dashboard. Only used on the first boot. |
| `STOREFRONT_REVALIDATE_URL` | Mercur | - | The storefront's cache refresh hook, called when products or offers change |
| `MERCUR_SEED_SELLER_PASSWORD` | Mercur | (secret) | Generated password of the demo sellers (seller@mercur.dev and the others) in the vendor panel at /seller. Only used when seeding. |
| `STOREFRONT_REVALIDATE_SECRET` | Mercur | (secret) | Shared with the storefront so only this backend can refresh its cache |
| `PORT` | Worker | 9000 | Internal port. Leave it at 9000. |
| `REDIS_URL` | Worker | - | Same Redis as the Mercur service |
| `JWT_SECRET` | Worker | (secret) | Same as the Mercur service |
| `STORE_CORS` | Worker | - | Same as the Mercur service |
| `DATABASE_URL` | Worker | - | Same database as the Mercur service |
| `COOKIE_SECRET` | Worker | (secret) | Same as the Mercur service |
| `MEDUSA_WORKER_MODE` | Worker | worker | Runs subscribers, scheduled jobs and workflow steps for the Mercur service. |
| `MERCUR_BACKEND_URL` | Worker | - | Same public address as the Mercur service (used in links in emails) |
| `STOREFRONT_REVALIDATE_URL` | Worker | - | Same as the Mercur service |
| `STOREFRONT_REVALIDATE_SECRET` | Worker | (secret) | Same as the Mercur service |
| `POSTGRES_DB` | Postgres | mercur | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |
| `PORT` | Storefront | 8000 | Port the storefront listens on. Leave it at 8000. |
| `DATABASE_URL` | Storefront | - | Read once at boot to find the publishable API key |
| `REVALIDATE_SECRET` | Storefront | (secret) | Lets the backend refresh this storefront's cache when products change |
| `MEDUSA_BACKEND_URL` | Storefront | - | Public address of the Mercur backend (product images are loaded from it) |
| `NEXT_PUBLIC_BASE_URL` | Storefront | - | Public address of this storefront. Set it to your custom domain when you add one. |
| `NEXT_PUBLIC_SITE_NAME` | Storefront | Mercur Marketplace | Shop name shown in titles and the header |
| `NEXT_PUBLIC_STRIPE_KEY` | Storefront | - | Stripe publishable key, if you add Stripe payments to the backend |
| `NEXT_PUBLIC_SITE_DESCRIPTION` | Storefront | A multi-vendor marketplace | Shop description for search engines |
| `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` | Storefront | - | Leave empty to use the key the demo seed creates (read from the database). Set it to use another publishable key from the admin panel. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/static`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/robots.txt`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory-policy noeviction --appendonly yes --dir /data"`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/marketplace)
