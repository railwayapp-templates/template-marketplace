# Deploy Snitch on Railway

Track every buy and sell of the Solana wallets you watch

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/snitch)

## About

Snitch tells you when the whales move. Add any Solana wallets in its web UI and it catches every buy and sell they make, on any venue, including ones that didn't exist when it was written. Each trade is saved to Postgres, shown live, and optionally pushed to Telegram or a webhook. It holds no keys and never sends a transaction.

Snitch is a single small service, a static Rust binary with the web UI built in, plus a Postgres database. The template wires them together: the database URL is referenced automatically, and a login password and session key are generated for you at deploy time. It uses the public Solana endpoints by default, so it works without any Solana account. After deploying, open the Snitch service's Variables tab, copy `API_TOKEN`, and log in with it at the service's public URL. Wallets, Telegram, webhooks and every other setting are then managed from Snitch's own Settings page, and each change applies within seconds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| snitch | `ghcr.io/ksrichard/snitch:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `RUST_LOG` | snitch | snitch=info | # Log level. snitch=debug for more detail. |
| `API_TOKEN` | snitch | (secret) | Signs login sessions. Generated for you. Change it to log every browser out. |
| `JWT_SECRET` | snitch | (secret) | Solana RPC endpoint. The public one works out of the box; a paid one (Helius, QuickNode, Triton) misses fewer trades. Also editable in Snitch's Settings. |
| `DATABASE_URL` | snitch | - | The Postgres database. Leave as the reference. |
| `MIN_TRADE_SOL` | snitch | 0.01 | Show each token's USD price on alerts. |
| `SOLANA_WS_URL` | snitch | wss://api.mainnet-beta.solana.com | Ignore trades smaller than this many SOL. |
| `SOLANA_RPC_URL` | snitch | https://api.mainnet-beta.solana.com | Solana websocket endpoint, matching the RPC URL. |
| `POSITIONS_ENABLED` | snitch | false | Log level. snitch=debug for more detail. |
| `CONFLUENCE_ENABLED` | snitch | false | Wallets needed for a confluence alert. |
| `MIN_AGGREGATED_SOL` | snitch | 5 | Alert when several wallets move the same way on one token. |
| `RESOLVE_USD_PRICES` | snitch | true | Fold a wallet's rapid trades into one alert. |
| `AGGREGATION_ENABLED` | snitch | false | How long a burst of trades is gathered, in seconds. |
| `CONFLUENCE_MIN_WALLETS` | snitch | 3 | How close together their trades must be, in minutes. |
| `AGGREGATION_WINDOW_SECS` | snitch | 120 | A gathered burst alerts only at this many SOL. |
| `CONFLUENCE_WINDOW_MINUTES` | snitch | 30 | Show what each sale made against the buys Snitch saw. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/snitch)
