# Deploy Shopware | (Just Updated) Open-Source Ecommerce Platform, Admin Login Ready, Sign-up Closed on Railway

Shopware 6 ecommerce platform: online store, admin, API, MySQL, Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/shopware-or-just-updated-open-source-eco)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the app secret, the instance ID, the database password and the Redis password are generated, the store is installed with an admin user and a storefront sales channel before the site is reachable, and the admin API refuses every request without a token. Shopware is an open-source ecommerce platform with a storefront, an admin panel and a REST API, the self-hosted alternative to Shopify and Magento with no per-order fee.

This template runs three services: **shopware**, the store (Shopware 6.7.16.1, the production template with the admin, the storefront and the deployment helper), public on port 8080 with a healthcheck at `/healthz` and a volume at `/data`; **database**, MySQL 8.4 with a volume at `/var/lib/mysql`; and **redis**, which holds sessions, locks and the cache and has a volume at `/data`. Each runs from a thin wrapper image over the pinned upstream image, pinned by tag and digest.

**What the wrapper fixes.** Upstream's Docker setup is a compose file with a separate web container, installer, message worker and scheduler, and a manual first-run installer. The wrapper puts nginx, PHP-FPM, the installer, the message worker and the scheduler in the one `shopware` service, because Railway allows one volume per service and the media folders must be shared. It applies what Railway needs: the generated secrets from template variables so they survive redeploys, `APP_URL` taken from the public domain so the storefront sales channel matches it, the forwarded-proto header trusted so the https domain is recognised behind Railway's edge, uploads and private files kept on the volume with the right owner, and a first install that creates the schema, the admin user and the storefront sales channel without opening the web installer. A public `/healthz` answers 200 only when the database answers and the admin user exists. First boot takes about two minutes. Redeploys keep the admin, the catalogue, the orders and the media.

**Using it.** Open the `shopware` domain for the storefront and `/admin` for the admin panel, and sign in as `admin` with `INSTALL_ADMIN_PASSWORD`. An agent requests a token from `/api/oauth/token` with the password grant and sends it as a bearer token to the Admin API. Email sending is off; the template sets no mail provider, so password resets and order mails need an SMTP service added in the admin. The store ships with no products and no payment provider, and the demo data is not installed.

**License.** Shopware is under the MIT License.

### Agent contract

- Public URL: the `APP_URL` variable of the `shopware` service (`https://` plus its Railway domain); the admin panel is at `/admin`, the Admin API under `/api`
- Private URL: `http://shopware.railway.internal:8080`
- Credentials: the variable `INSTALL_ADMIN_PASSWORD` on the `shopware` service (plain text), user name `admin`
- Auth: request a token with `POST /api/oauth/token` (JSON body `grant_type` password, `client_id` administration, `scopes` write, `username`, `password`) and send `Authorization: Bearer` plus the returned `access_token`; every `/api` route answers 401 without it
- Health: `GET /healthz` returns 200 without credentials once the store is installed (503 while installing)

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| shopware | `ghcr.io/bon5co/shopware-railway-app:6.7.16.1@sha256:dab8c43451f50a73cae29bc714a72a07208da6b2adbdae5a2e2df65ec8a3deb7` | Web service |
| redis | `ghcr.io/bon5co/shopware-railway-redis:6.7.16.1@sha256:776a4caf15cd0f5f031ee982212abdf58fbdb1ffb11fce263135e67307ec5447` | Database |
| database | `ghcr.io/bon5co/shopware-railway-db:6.7.16.1@sha256:9d5d980d52ee131eafc91b60a61a8c3d20e65b6db62e76a894827c1916bcce53` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `APP_SECRET` | shopware | (secret) |
| `MYSQL_PASSWORD` | shopware | (secret) |
| `REDIS_PASSWORD` | shopware | (secret) |
| `INSTALL_ADMIN_PASSWORD` | shopware | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `MYSQL_PASSWORD` | database | (secret) |
| `MYSQL_ROOT_PASSWORD` | database | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/shopware-or-just-updated-open-source-eco)
