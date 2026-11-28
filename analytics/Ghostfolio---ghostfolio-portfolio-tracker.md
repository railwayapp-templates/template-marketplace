# Deploy Ghostfolio on Railway

Self-hosted Ghostfolio: track stocks, ETFs and crypto in one private app.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ghostfolio-portfolio-tracker)

## About

![Ghostfolio on a phone, showing portfolio performance](https://raw.githubusercontent.com/ghostfolio/ghostfolio/main/apps/client/src/assets/images/screenshot.png)

Ghostfolio is the open-source wealth management app with **9,500+ GitHub stars** for tracking stocks, ETFs, crypto and cash across all your brokers in one dashboard. It shows performance with dividends, allocation, risk checks and net worth, without handing your holdings to a finance company. This template self-hosts Ghostfolio on Railway with Postgres and Redis, generated secrets and HTTPS. Sharesight charges $18/month for unlimited holdings, and its free plan stops at 10. Self-hosted Ghostfolio tracks unlimited holdings and accounts for about $5–10/month, and your financial data stays in your own database.

---

Most portfolio trackers want your brokerage logins, sell your data, or charge more as your number of holdings grows. Ghostfolio takes a different approach: you add transactions yourself (or import them from CSV or JSON), and it pulls prices from public market data sources such as Yahoo Finance and CoinGecko. You get a clear, private view of your whole portfolio across brokers, currencies and asset classes.

Running it yourself means a Node.js app, Postgres with Prisma migrations, Redis for caching, secure secrets and HTTPS. On Railway, all of that is ready with one click. Migrations run when the app starts, Postgres and Redis keep their data on volumes, and the app sits behind automatic HTTPS, so you can use it from your phone as an installed app.

**Save your security token.** By default, Ghostfolio signs you in with a **security token** instead of an email and password. When you click **Get Started**, Ghostfolio shows your token once. Store it in a password manager: it's the only way back into the account. The first account created becomes the admin.

Typical cost: **~$5–10/month** on Railway for Ghostfolio, Postgres and Redis, with unlimited portfolios and holdings. Sharesight Standard costs $18/month billed yearly, or $24 monthly.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Ghostfolio | `ghostfolio/ghostfolio:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Internal Redis service hostname |
| `REDISPORT` | Redis | 6379 | Redis server listening port |
| `REDISUSER` | Redis | default | Redis default authentication user |
| `REDIS_URL` | Redis | - | Internal Redis connection string |
| `REDISPASSWORD` | Redis | (secret) | Redis password environment reference |
| `REDIS_PASSWORD` | Redis | (secret) | Password for Redis authentication |
| `REDIS_PUBLIC_URL` | Redis | - | Public Redis connection URL |
| `POSTGRES_DB` | Postgres | railway | Initial database created on startup |
| `DATABASE_URL` | Postgres | - | Internal Postgres connection string |
| `POSTGRES_USER` | Postgres | (secret) | Default database superuser name |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres database user password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public Postgres connection string |
| `HOST` | Ghostfolio | 0.0.0.0 | Bind address |
| `PORT` | Ghostfolio | 3333 | App listening port |
| `REDIS_DB` | Ghostfolio | 0 | Redis DB index |
| `ROOT_URL` | Ghostfolio | - | Public app URL for emails/OIDC |
| `REDIS_HOST` | Ghostfolio | - | Internal Redis hostname |
| `REDIS_PORT` | Ghostfolio | - | Redis port |
| `POSTGRES_DB` | Ghostfolio | - | DB name reused by app bootstrap |
| `DATABASE_URL` | Ghostfolio | - | Prisma Postgres connection string |
| `POSTGRES_USER` | Ghostfolio | (secret) | DB user reused by app bootstrap |
| `JWT_SECRET_KEY` | Ghostfolio | (secret) | JWT signing secret |
| `REDIS_PASSWORD` | Ghostfolio | (secret) | Redis auth password |
| `ACCESS_TOKEN_SALT` | Ghostfolio | (secret) | Salt for API access tokens |
| `POSTGRES_PASSWORD` | Ghostfolio | (secret) | DB password reused by app bootstrap |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/ghostfolio-portfolio-tracker)
