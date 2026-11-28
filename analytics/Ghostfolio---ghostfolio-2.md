# Deploy Ghostfolio on Railway

Self-hosted Ghostfolio: track stocks, ETFs and crypto wealth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ghostfolio-2)

## About

Ghostfolio is an open-source wealth management platform for tracking stocks, ETFs, cryptocurrencies, bonds, and cash across every broker and exchange in one private dashboard — net worth, performance attribution, dividends, and risk, with your transaction history staying in your own database. With 50,000+ stars and a release cadence of several versions a month, it is the maintained, self-hosted alternative to Sharesight and Mint.

What gets deployed:

- **ghostfolio** — Angular client + NestJS API in one container (port 3333); runs Prisma migrations on every boot
- **postgres** — PostgreSQL 16 companion, data on a Railway volume
- **redis** — Redis 8 companion, response cache + BullMQ job queues for market-data refreshes

The deploy form has two generated fields — an access-token salt and a JWT secret — and nothing else to fill in. On first visit, click Get Started, save the one-time security token, and you are the admin; close public sign-ups afterwards in Settings → Self-Hosting.

Three services from the official image (ghostfolio/ghostfolio v3.100.0, pinned by digest, AGPL-3.0). Railway's injected `PORT` is honored natively — the app binds `0.0.0.0:$PORT` on every boot. The public URL is derived from the live domain at boot, and the healthcheck is `/api/v1/health` (unauthenticated, 200 when Postgres and Redis are both healthy). All persistent state lives in Postgres; the app service is stateless, so holdings, accounts, and transactions survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ghostfolio | [INAPP-Mobile/ghostfolio](https://github.com/INAPP-Mobile/ghostfolio) | Web service |
| postgres | [INAPP-Mobile/ghostfolio](https://github.com/INAPP-Mobile/ghostfolio) (root: postgres) | Database |
| redis | [INAPP-Mobile/ghostfolio](https://github.com/INAPP-Mobile/ghostfolio) (root: redis) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `JWT_SECRET_KEY` | ghostfolio | (secret) |
| `ACCESS_TOKEN_SALT` | ghostfolio | (secret) |
| `POSTGRES_PASSWORD` | ghostfolio | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/ghostfolio-2)
