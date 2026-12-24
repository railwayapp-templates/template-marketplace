# Deploy crypto exchange on Railway

A full-stack crypto exchange. CLOB + frontend + market-making bots.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/exchange)

## About

A production-ready cryptocurrency exchange with real-time order matching, WebSocket
market data feeds, and automated market-making bots. Trade BTC/USDC perpetuals and
prediction markets with instant execution and live price discovery.

https://github.com/trevortrinh/exchange

Deploying this exchange sets up a complete trading infrastructure: a Rust-based
matching engine with WebSocket support, Next.js trading interface with TradingView
charts, PostgreSQL for order storage, ClickHouse for analytics, and automated
market-making bots. The bots immediately connect to Hyperliquid to mirror real BTC
prices and provide liquidity. No manual configuration needed—after deployment, visit
the frontend URL and start trading instantly. The backend exposes a REST API with
OpenAPI documentation, WebSocket feeds for real-time updates, and supports custom
trading strategies through the API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Clickhouse | [trevortrinh/exchange](https://github.com/trevortrinh/exchange) | Database |
| bots | [trevortrinh/exchange](https://github.com/trevortrinh/exchange) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| frontend | [trevortrinh/exchange](https://github.com/trevortrinh/exchange) | Web service |
| backend | [trevortrinh/exchange](https://github.com/trevortrinh/exchange) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Clickhouse | 8123 | ClickHouse's HTTP port. Railway health-checks this port. |
| `CH_URL` | Clickhouse | - | ClickHouse's address on the private network. |
| `CLICKHOUSE_DB` | Clickhouse | exchange | The database ClickHouse creates on first start. |
| `CLICKHOUSE_USER` | Clickhouse | (secret) | The user the backend connects as. |
| `CLICKHOUSE_PASSWORD` | Clickhouse | (secret) | ClickHouse password. Generated at deploy. |
| `EXCHANGE_URL` | bots | - | The backend's address on the private network. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `NEXT_PUBLIC_WS_URL` | frontend | - | The backend's public websocket URL. |
| `NEXT_PUBLIC_API_URL` | frontend | - | The backend's public URL. |
| `NEXT_PUBLIC_ORGANIZATION_ID` | frontend | 54a235ad-a33c-4ecc-99b6-6f4778fecad0 | Turnkey organization ID, used for wallet sign-in. |
| `NEXT_PUBLIC_AUTH_PROXY_CONFIG_ID` | frontend | 54893238-9f1a-492e-89ea-9ff50bfb48db | Turnkey auth proxy config ID, used for wallet sign-in. |
| `HOST` | backend | 0.0.0.0 | The address the backend listens on. |
| `PORT` | backend | 8080 | The port the backend listens on. Railway health-checks this port. |
| `CH_URL` | backend | - | ClickHouse address on the private network. |
| `PG_URL` | backend | - | Postgres connection URL. |
| `CH_USER` | backend | (secret) | ClickHouse user. |
| `CH_PASSWORD` | backend | (secret) | ClickHouse password. |
| `BACKEND_DOMAIN` | backend | - | The backend's public domain, used by the frontend. |
| `PRIVATE_DOMAIN` | backend | - | The backend's private network domain. |

## Configuration

- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`

**Category:** Other · **Languages:** Rust, TypeScript, Python, CSS, Dockerfile, Shell, Just, JavaScript

[View on Railway →](https://railway.com/deploy/exchange)
