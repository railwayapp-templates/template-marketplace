# Deploy Hyperswitch on Railway

Open-source payments switch: one API for Stripe, Adyen, PayPal, 100+ more

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hyperswitch-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hyperswitch-server)

[Hyperswitch](https://github.com/juspay/hyperswitch) is an open-source payments switch from Juspay: one API and one dashboard in front of Stripe, Adyen, PayPal, Checkout.com, Braintree and 100+ other processors, with smart routing between them, retries, refunds, payouts, saved cards, fraud checks and webhooks. It is licensed Apache-2.0. This template runs Hyperswitch v1.131.0 on Railway: the payments API, the Control Center dashboard, Postgres and Redis, with the admin ready on the first boot and self sign-up closed.

This is a community template, not made or supported by Juspay.

Before deploying, set `ADMIN_EMAIL` on the Hyperswitch service to your email. Deploy, wait for the green checks (the first boot runs the database migrations and creates the admin, a minute or two), and open the **Dashboard** service's Railway domain. Sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD`, both on the Hyperswitch service's Variables tab. The Dashboard offers to set up two-factor sign-in; do it, or skip it for now.

**Why the admin is created for you and sign-up is off:** Hyperswitch lets anyone who opens the dashboard sign up and get their own merchant account. The template creates your admin through a router that only listens inside the container, then starts the public one with sign-up refused by the API (not just hidden). Invite teammates from the Dashboard under Users; set `ALLOW_SIGNUP=true` only if you really want open registration.

**Trying a payment without a processor account:** in the Dashboard open Connectors > Payment Processors, turn on test processors and connect one of Hyperswitch's dummy processors (for example the Stripe or PayPal dummy, `stripe_test` / `paypal_test` in the API). Then create an API key under Developers > API Keys and send a payment:

```
curl https://‹your-api-domain›/payments \
  -H "api-key: ‹your API key›" -H "Content-Type: application/json" \
  -d '{"amount": 6540, "currency": "USD", "confirm": true, "capture_method": "automatic",
       "payment_method": "card", "payment_method_type": "credit",
       "payment_method_data": {"card": {"card_number": "4242424242424242", "card_exp_month": "10",
         "card_exp_year": "30", "card_holder_name": "Test", "card_cvc": "123"}}}'
```

For real money, connect your processor with its live credentials instead; Hyperswitch passes the card data through to it.

**Two addresses:** the **Hyperswitch** service is the payments API your backend and the Web SDK call (`https://‹api-domain›/payments`, `/refunds`, …, plus `/health`), and the **Dashboard** service is the Control Center for people. Your backend authenticates with a merchant API key in the `api-key` header. `ADMIN_API_KEY` is the separate key for Hyperswitch's admin API (creating merchant accounts by API, sent as `Authorization: admin-api-key=‹key›`), so keep it out of client code.

**Your data:** merchants, connectors, payments, refunds and users are in the Postgres service, on its volume; Redis holds caches and short-lived locks; uploaded dispute evidence and themes are on the Hyperswitch service's small volume. Redeploys keep them. Migrations of the running release apply on every start, so an upgrade migrates the database by itself.

**Keep the keys:** `MASTER_ENC_KEY`, `API_KEY_HASH_KEY` and `USER_AUTH_ENCRYPTION_KEY` are generated once. Merchant data, API keys and sign-in settings are encrypted or hashed with them, so the service refuses to start (and says why) if one of them changes after the first boot. Back them up together with the database.

**Custom domains:** add them under each service's Settings > Networking, then set `PUBLIC_URL` on the Hyperswitch service and `default__endpoints__api_url` on the Dashboard to the API's domain, and `CONTROL_CENTER_URL` to the Dashboard's.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12.0-alpine` | Database |
| Dashboard | `juspaydotin/hyperswitch-control-center:v1.40.0` | Web service |
| Hyperswitch | [two-workspaces/hyperswitch](https://github.com/two-workspaces/hyperswitch) | Web service |
| Postgres | `postgres:17.12-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password |
| `PORT` | Dashboard | 9000 | Port the Control Center listens on (fixed by upstream); Railway's healthcheck and domain use it. |
| `default__features__email` | Dashboard | false | Email flows (magic links, invites by email) need Hyperswitch's email build; leave false. |
| `default__endpoints__api_url` | Dashboard | - | Address of the Hyperswitch API the browser talks to. Set it to the API's custom domain when you add one. |
| `default__endpoints__sdk_url` | Dashboard | - | Optional: URL of a hosted Hyperswitch Web SDK (HyperLoader.js) for the Dashboard's test checkout. |
| `default__features__signup_disabled` | Dashboard | true | Hides the sign-up link. The API refuses sign-ups anyway unless ALLOW_SIGNUP=true on the Hyperswitch service. |
| `default__features__forgot_password_disabled` | Dashboard | (secret) | Hides 'forgot password': this build sends no email. |
| `LOG_LEVEL` | Hyperswitch | WARN | Log level: ERROR, WARN, INFO or DEBUG (DEBUG is very chatty). |
| `JWT_SECRET` | Hyperswitch | (secret) | Signs Dashboard sign-in tokens. Generated. |
| `PUBLIC_URL` | Hyperswitch | - | Address of this API service, used in redirect and webhook links. Set it to your custom domain when you add one. |
| `REDIS_HOST` | Hyperswitch | - | Redis over the private network; leave as is. |
| `REDIS_PORT` | Hyperswitch | 6379 | Redis port; leave as is. |
| `ADMIN_EMAIL` | Hyperswitch | admin@example.com | Email of the Dashboard admin, created on the first boot. Change it to yours before deploying: you sign in with it. |
| `ALLOW_SIGNUP` | Hyperswitch | false | true lets anyone who opens the Dashboard create their own account and merchant. Leave false and invite teammates from the Dashboard. |
| `ADMIN_API_KEY` | Hyperswitch | (secret) | Key for Hyperswitch's admin API (api-key header): creates merchant accounts and more. Generated; keep it secret. |
| `ADMIN_PASSWORD` | Hyperswitch | (secret) | Password of the Dashboard admin, set on the first boot (12+ characters with upper, lower, digit and symbol). Generated; read it here to sign in. |
| `MASTER_ENC_KEY` | Hyperswitch | - | 32-byte hex key that encrypts merchant data. Generated; never change it once you have data. |
| `REDIS_PASSWORD` | Hyperswitch | (secret) | Redis password; leave as is. |
| `ROUTER_WORKERS` | Hyperswitch | 2 | HTTP worker threads. Raise it with more CPU and traffic. |
| `API_KEY_HASH_KEY` | Hyperswitch | (secret) | 32-byte hex key used to hash merchant API keys. Generated; changing it invalidates every API key. |
| `CONTROL_CENTER_URL` | Hyperswitch | - | Address of the Dashboard service, used in links the API sends. |
| `USER_AUTH_ENCRYPTION_KEY` | Hyperswitch | - | 32-byte hex key that encrypts sign-in method settings (SSO). Generated; never change it once set. |
| `POSTGRES_DB` | Postgres | hyperswitch_db | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Start command:** `/bin/sh -c "chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/local/bin/files`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Dockerfile, Perl

[View on Railway →](https://railway.com/deploy/hyperswitch-server)
