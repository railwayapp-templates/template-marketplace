# Deploy Spree on Railway

Open-source ecommerce: admin dashboard, APIs and Next.js storefront

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/spree-ecommerce)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/spree-ecommerce?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=spree)

[Spree](https://github.com/spree/spree) is an open-source ecommerce platform on Ruby on Rails: products and variants, stock, promotions, markets and currencies, shipping, customers, orders and wholesale, managed in its dashboard and sold through REST APIs. This template runs Spree 6.0.7 on Railway as a working shop: the server with the dashboard and background jobs, Spree's official Next.js storefront and Postgres, with sample products on the first boot.

This is a community template, not made or supported by the Spree authors.

Deploy, then give the first boot a minute or two: the Spree service creates the database and the demo shop before it answers, and the storefront waits for it. Product images are resized in the background for about ten minutes after that.

- **Dashboard:** open the Spree service's domain at `/dashboard` and sign in with `ADMIN_EMAIL` (set it to your email before deploying) and the generated `ADMIN_PASSWORD`, both on the service's Variables tab.
- **Storefront:** the Storefront service's domain, with search, customer accounts, cart and one-page checkout.
- **APIs:** the Store API and Admin API under `/api/v3` on the Spree service.

**Memory:** the Spree service needs 1 GB (Railway's Free plan stops at 0.5 GB; there it shows a page saying so instead of crashing). In testing at 1 GB it used about 500 to 600 MB, with a peak of about 710 MB while resizing images. The storefront used about 115 MB and Postgres about 105 MB.

**The demo data:** 38 products with images, sample customers and two orders. Spree's sample wholesale customer normally has the password `spree123`; here it gets a random one nobody knows. Set `SPREE_SEED_DEMO=false` on the Spree service before the first deploy to start empty.

**Payments:** the demo shop offers "Check", an offline method that charges nobody, so you can place test orders. Before you sell anything, hide it in the dashboard and add a real provider. Stripe is bundled: add it in the dashboard, and set `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` on the Storefront service. With `SPREE_SEED_DEMO=false` the shop starts without a payment method.

**Email:** set `SMTP_HOST` and the other SMTP variables on the Spree service for the emails Spree sends itself. Order emails in the storefront's design are sent by the storefront through Resend, from a webhook you create in the dashboard: see the [storefront's README](https://github.com/spree/storefront).

**Your data:** products, customers and orders are in the Postgres service's volume. Images and files are on the Spree service's volume at `/rails/storage`. Redeploys keep both. Keep the three `ACTIVE_RECORD_ENCRYPTION_` variables as they are: without them, encrypted settings can't be read.

**Custom domains:** for the server, add the domain to the Spree service (port 3000) and set its `SPREE_HOST` to the domain without `https://`. For the shop, add it to the Storefront service (port 3001), set `NEXT_PUBLIC_SITE_URL` there, and add the address to the allowed origins in the dashboard.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Spree | `ghcr.io/two-workspaces/spree:e3576c0` | Web service |
| Storefront | `ghcr.io/two-workspaces/spree-storefront:e3576c0` | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Spree | 3000 | Port Spree listens on. Leave it at 3000. |
| `SMTP_HOST` | Spree | - | SMTP server for the emails Spree sends. Empty: none are sent. |
| `SMTP_PORT` | Spree | 587 | SMTP port |
| `SPREE_HOST` | Spree | - | Public host of this service, without https://. Set it to your custom domain when you add one. |
| `ADMIN_EMAIL` | Spree | admin@example.com | Email of the first administrator, created on the first boot. Change it to yours before deploying. |
| `DATABASE_URL` | Spree | - | Postgres on the private network |
| `SMTP_PASSWORD` | Spree | (secret) | SMTP password |
| `SMTP_USERNAME` | Spree | (secret) | SMTP user name |
| `STORE_COUNTRY` | Spree | US | Country the shop sells from (ISO code), used on the first boot for its warehouse and delivery zones |
| `ADMIN_PASSWORD` | Spree | (secret) | Generated admin password; copy it from here to sign in at /dashboard. Only used on the first boot. |
| `JWT_SECRET_KEY` | Spree | (secret) | Signs API logins. Generated; never share it. |
| `STOREFRONT_URL` | Spree | - | Public address of the shop, allowed to call the API. Used on the first boot. |
| `SECRET_KEY_BASE` | Spree | (secret) | Signs sessions. Generated; never share it. |
| `SPREE_SEED_DEMO` | Spree | true | Add Spree's sample products on the first boot. Set false before deploying for an empty shop. |
| `SMTP_FROM_ADDRESS` | Spree | - | Sender address of those emails |
| `SPREE_PUBLISHABLE_KEY` | Spree | - | Generated public API key, shared with the Storefront |
| `SPREE_TELEMETRY_DISABLED` | Spree | 1 | Spree's usage reports are off. Empty it to send them. |
| `ACTIVE_RECORD_ENCRYPTION_PRIMARY_KEY` | Spree | - | Encrypts secrets in the database. Never change it once the shop is set up. |
| `ACTIVE_RECORD_ENCRYPTION_DETERMINISTIC_KEY` | Spree | - | Encrypts searchable secrets. Never change it once the shop is set up. |
| `ACTIVE_RECORD_ENCRYPTION_KEY_DERIVATION_SALT` | Spree | - | Salt for those keys. Never change it once the shop is set up. |
| `PORT` | Storefront | 3001 | Port the storefront listens on. Leave it at 3001. |
| `SPREE_HOST` | Storefront | - | Public host of the Spree service; product images load from it |
| `SPREE_API_URL` | Storefront | - | Spree on the private network |
| `NEXT_PUBLIC_SITE_URL` | Storefront | - | Public address of this shop. Set it to your custom domain when you add one. |
| `SPREE_PUBLISHABLE_KEY` | Storefront | - | Same key as the Spree service |
| `NEXT_PUBLIC_PAYPAL_CLIENT_ID` | Storefront | - | PayPal client ID, once you add PayPal in the dashboard |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Storefront | - | Stripe publishable key, once you add Stripe in the dashboard |
| `POSTGRES_DB` | Postgres | spree | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`
- **Healthcheck:** `/robots.txt`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/spree-ecommerce)
