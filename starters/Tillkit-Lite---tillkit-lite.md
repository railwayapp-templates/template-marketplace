# Deploy Tillkit Lite on Railway

Free self-hosted online store: Stripe checkout, sales tax, admin

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tillkit-lite)

## About

Tillkit Lite is a free, self-hosted online store you own outright: storefront, cart, guest checkout, customer accounts, Stripe checkout (cards, Apple Pay, Google Pay), pay by invoice, sales tax at checkout and an admin for products and orders. Plain Node.js with one dependency, and no monthly platform fee.

This template deploys two services: the Tillkit Lite web store from its public GitHub repository, and a Postgres database it uses for products, orders, accounts and uploaded photos. You set an admin email and password at deploy; the admin account is created on first start. Add your Stripe secret key and webhook secret (test keys work), then point a Stripe webhook at /webhooks/stripe on your domain. Edit store.config.js in your copy of the repo for your name, theme, colors and policies, and push to redeploy. A small store fits Railway's Hobby plan.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| tillkit-lite | [storefront-kit/tillkit-lite](https://github.com/storefront-kit/tillkit-lite) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | tillkit-lite | 8080 | Port the store listens on. Leave as 8080. |
| `NODE_ENV` | tillkit-lite | production | Runs the store in production mode. Leave as production. |
| `SEED_DEMO` | tillkit-lite | true | true adds sample products so you can try the store; set false to start empty. |
| `PUBLIC_URL` | tillkit-lite | - | Your store's address. Defaults to the Railway domain; change it when you add your own domain. |
| `ADMIN_EMAIL` | tillkit-lite | - | Email for your admin login. The account is created the first time the store starts. |
| `DATABASE_URL` | tillkit-lite | - | Connects the store to the included Postgres database. Leave as is. |
| `ADMIN_PASSWORD` | tillkit-lite | (secret) | Password for your admin login. Use a long one. |
| `PAYMENT_PROVIDER` | tillkit-lite | stripe | Card processor: stripe (default) or manual for invoice-only. |
| `STRIPE_SECRET_KEY` | tillkit-lite | (secret) | Stripe secret key (sk_test_ to try it, sk_live_ to launch). Optional to start; needed for card payments. |
| `STRIPE_WEBHOOK_SECRET` | tillkit-lite | (secret) | Signing secret (whsec_) from a Stripe webhook pointed at /webhooks/stripe. Optional to start; needed for card payments. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript, CSS

[View on Railway →](https://railway.com/deploy/tillkit-lite)
