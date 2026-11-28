# Deploy Bitcoin Lightning checkout (Express + Postgres) on Railway

An Express shop that takes Bitcoin over Lightning, into your own wallet.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bitcoin-lightning-checkout-express-postg)

## About

A one-product shop on Express and Postgres that takes Bitcoin payments over Lightning, paid straight into your own wallet. It is built with [OpenReceive](https://openreceive.org), open-source checkout code: orders and payment attempts live in the Postgres database this template creates, and no payment processor sits between the buyer and your wallet.

The template runs two services: the Express shop and a Postgres database. The shop creates its tables on first start, serves the store and the checkout, and settles payments during normal requests, so there is no worker process to run. You need one value to deploy: a receive-only NWC code from your Lightning wallet (it can create invoices but never spend), pasted as `NWC_URI`. Optional swaps let customers pay with USDT, USDC, SOL and ETH instead: add `LSC_URI_PRIMARY`, and the swap provider you configure converts each payment to BTC over Lightning, into the same wallet. Available assets and networks depend on the provider.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| shop | [OpenReceive/openreceive](https://github.com/OpenReceive/openreceive) (branch: master) (root: /examples/express-postgres-starter) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | shop | 8080 | The port the shop listens on; the public domain points here. |
| `NWC_URI` | shop | - | A receive-only NWC code from your Lightning wallet (it can create invoices but never spend): https://openreceive.org/get_a_nwc_code_to_receive_payments |
| `DATABASE_URL` | shop | - | The Postgres database this template creates, where orders and payment attempts live. |
| `LSC_URI_PRIMARY` | shop | - | Optional. A swap provider code (LSC) so customers can pay with USDT, USDC, SOL or ETH; the provider settles to you as BTC over Lightning: https://openreceive.org/set_up_swap_provider |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, PHP, Python, C#, Ruby, Shell, Blade, HTML, Dockerfile, Vue, Svelte, CSS, Twig, Astro, Handlebars

[View on Railway →](https://railway.com/deploy/bitcoin-lightning-checkout-express-postg)
