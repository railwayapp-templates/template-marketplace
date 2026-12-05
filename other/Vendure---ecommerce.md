# Deploy Vendure on Railway

Headless ecommerce: admin dashboard, worker and Next.js storefront

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ecommerce)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ecommerce?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=vendure)

[Vendure](https://github.com/vendurehq/vendure) is an open-source headless commerce platform built with TypeScript, NestJS and GraphQL: a catalog with variants, facets and collections, stock, promotions, shipping, taxes, customers and orders, managed in its React Dashboard and sold through a GraphQL Shop API. This template runs Vendure 3.8.2 on Railway as a working shop: the server with the Dashboard, the background worker, Vendure's official Next.js storefront and Postgres, with demo products on the first boot.

This is a community template, not made or supported by Vendure GmbH.

Deploy, then give the first boot a minute or two: the Vendure service creates the tables and the demo shop before it answers, and the Worker and Storefront wait for it.

- **Dashboard:** open the Vendure service's domain at `/dashboard` and sign in as `superadmin` with the generated `SUPERADMIN_PASSWORD` from the service's Variables tab. Vendure's well-known default password is refused at boot.
- **Storefront:** the Storefront service's domain, with search, customer accounts, cart and checkout in English and German.
- **APIs:** `/shop-api` and `/admin-api` on the Vendure service, for your own storefront, app or integration.

**The demo data:** 54 products in 9 collections, with prices in US dollars. Set `VENDURE_SEED_DEMO=false` on the Vendure service before the first deploy to start without products; countries, taxes and shipping methods are still set up.

**Payments:** checkout works out of the box with Vendure's dummy payment method, which records a payment and charges nobody. Before you sell anything, replace it: Vendure's payments plugin covers Stripe, Mollie and Braintree, and adding a plugin means changing the code (see below).

**Email:** set `SMTP_HOST` and the other SMTP variables on the Vendure service and redeploy to send order and account emails. Until then nothing is sent, and customers can sign up without confirming their address. Setting `SMTP_HOST` turns that confirmation on.

**Adding plugins and custom fields:** Vendure is extended in code. Fork the [template source](https://github.com/two-workspaces/vendure), add your plugins to `src/vendure-config.ts` and a migration for schema changes, then point the Vendure and Worker services at your fork.

**Memory:** in testing the Vendure service used about 320 MB (354 MB at its peak, during the first boot), the Worker about 100 MB, the Storefront about 95 MB and Postgres about 75 MB, with every service capped at 0.5 GB. Give the Vendure service 1 GB or more for real traffic.

**Your data:** products, customers and orders are in the Postgres service's volume. Uploaded images are on the Vendure service's volume at `/app/static`. Redeploys keep both.

**Custom domains:** for the server, add the domain to the Vendure service (port 3000) and set its `VENDURE_URL`. For the shop, add it to the Storefront service (port 3001), then set `NEXT_PUBLIC_SITE_URL` there and `STOREFRONT_URL` on the Vendure service. Redeploy after changing them; no rebuild is needed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vendure | `ghcr.io/two-workspaces/vendure:8edf3af` | Web service |
| Storefront | `ghcr.io/two-workspaces/vendure-storefront:8edf3af` | Web service |
| Worker | `ghcr.io/two-workspaces/vendure:8edf3af` | Worker |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Vendure | 3000 | Port the Vendure APIs and Dashboard listen on. Leave it at 3000. |
| `SMTP_HOST` | Vendure | - | SMTP server for order and account emails. Empty: no email is sent and customers sign up without confirming their address. |
| `SMTP_PORT` | Vendure | 587 | SMTP port (465 uses TLS from the start) |
| `SMTP_USER` | Vendure | (secret) | SMTP user name |
| `EMAIL_FROM` | Vendure | - | Sender of the emails, for example Shop <shop@example.com> |
| `VENDURE_URL` | Vendure | - | Public address of this service, used in image links and emails. Set it to your custom domain when you add one. |
| `DATABASE_URL` | Vendure | - | Postgres on the private network |
| `VENDURE_ROLE` | Vendure | server | This service serves the APIs and the Dashboard; the Worker service runs background jobs. |
| `COOKIE_SECRET` | Vendure | (secret) | Signs session cookies. Generated; never share it. |
| `SMTP_PASSWORD` | Vendure | (secret) | SMTP password |
| `STOREFRONT_URL` | Vendure | - | Public address of the shop: allowed to call the APIs from a browser, and used in customer emails |
| `VENDURE_SEED_DEMO` | Vendure | true | Add Vendure's 54 demo products on the first boot. Set false before deploying for a shop without products. |
| `SUPERADMIN_PASSWORD` | Vendure | (secret) | Generated password of that administrator; copy it from here to sign in at /dashboard |
| `SUPERADMIN_USERNAME` | Vendure | (secret) | Dashboard login of the first administrator, created on the first boot |
| `VENDURE_DISABLE_TELEMETRY` | Vendure | true | Vendure's anonymous usage reports are off. Set false to send them. |
| `PORT` | Storefront | 3001 | Port the storefront listens on. Leave it at 3001. |
| `VENDURE_URL` | Storefront | - | Public address of the Vendure service; product images load from it |
| `NEXT_PUBLIC_SITE_URL` | Storefront | - | Public address of this shop. Set it to your custom domain when you add one. |
| `VENDURE_SHOP_API_URL` | Storefront | - | Vendure's Shop API on the private network |
| `NEXT_PUBLIC_SITE_NAME` | Storefront | Vendure Store | Shop name shown in page titles |
| `SMTP_HOST` | Worker | - | Same as the Vendure service |
| `SMTP_PORT` | Worker | - | Same as the Vendure service |
| `SMTP_USER` | Worker | (secret) | Same as the Vendure service |
| `EMAIL_FROM` | Worker | - | Same as the Vendure service |
| `VENDURE_URL` | Worker | - | Same as the Vendure service |
| `DATABASE_URL` | Worker | - | Same as the Vendure service |
| `VENDURE_ROLE` | Worker | worker | Runs background jobs for the Vendure service: search index, collections, emails |
| `COOKIE_SECRET` | Worker | (secret) | Same as the Vendure service |
| `SMTP_PASSWORD` | Worker | (secret) | Same as the Vendure service |
| `STOREFRONT_URL` | Worker | - | Same as the Vendure service |
| `SUPERADMIN_PASSWORD` | Worker | (secret) | Same as the Vendure service |
| `SUPERADMIN_USERNAME` | Worker | (secret) | Same as the Vendure service |
| `VENDURE_DISABLE_TELEMETRY` | Worker | - | Same as the Vendure service |
| `POSTGRES_DB` | Postgres | vendure | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/static`
- **Healthcheck:** `/vendure.svg`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ecommerce)
