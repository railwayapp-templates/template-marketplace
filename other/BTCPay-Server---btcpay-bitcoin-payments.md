# Deploy BTCPay Server on Railway

Accept Bitcoin payments in your own store with no fees or middleman.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/btcpay-bitcoin-payments)

## About

![BTCPay Server logo](https://github.com/btcpayserver.png)

BTCPay Server is a free, open source **Bitcoin payment processor** that you host yourself. Customers pay invoices straight to your own wallet, with no payment company in the middle, no processing fees from BTCPay and no account that can be frozen. It offers invoices, a point of sale app, crowdfunding pages, payment requests and pay buttons, plus plugins for WooCommerce, Shopify and other stores, and a full API. BTCPay Server is MIT licensed with about 7,900 GitHub stars; this template runs BTCPay 2.4.3 with NBXplorer 2.6.11, Bitcoin Core 31.1 and PostgreSQL 18, all connected over Railway's private network. **Out of the box it runs on regtest, a private test chain**, so you can try the full payment flow in minutes without real money, then connect your own Bitcoin node for live payments. Card processors typically take around 2.9% plus a fixed fee per payment, and hosted crypto processors often take about 1% (approximate). BTCPay on Railway costs about $10–20/month.

---

Running your own payment processor means the money goes straight to you and nobody can block payments, take a cut or demand identity paperwork for your customers.

**No fees and no middleman.** BTCPay charges nothing. Payments go directly to your wallet, and you pay only network fees and hosting.

**Your keys, your coins.** Connect a hardware wallet or extended public key. BTCPay generates a fresh address for every invoice without holding your private keys.

**Invoices and checkout.** A clean checkout page with QR codes, exchange-rate conversion from many currencies and automatic payment detection.

**Built-in apps.** Point of sale for shops, crowdfunding pages, payment requests and simple pay buttons for any website.

**E-commerce plugins.** Connect WooCommerce, Shopify and other platforms, or use the Greenfield API in your own app.

**Multiple stores and users.** Run several stores from one server and give staff limited roles.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| bitcoind | [gridalpha/btcpay-server-railway](https://github.com/gridalpha/btcpay-server-railway) (root: bitcoind) | Database |
| nbxplorer | [gridalpha/btcpay-server-railway](https://github.com/gridalpha/btcpay-server-railway) (root: nbxplorer) | Database |
| btcpayserver | [gridalpha/btcpay-server-railway](https://github.com/gridalpha/btcpay-server-railway) (root: btcpayserver) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password |
| `PORT` | bitcoind | 8000 | Serves the JSON health endpoint |
| `BITCOIN_PRUNE` | bitcoind | 550 | MB of blocks kept on the volume |
| `BITCOIN_DBCACHE` | bitcoind | 512 | UTXO cache in MB |
| `BITCOIN_NETWORK` | bitcoind | regtest | Private chain; mainnet needs a bigger volume |
| `BITCOIN_RPC_URL` | bitcoind | http://bitcoind.railway.internal:43782/ | Read by nbxplorer |
| `BITCOIN_P2P_PORT` | bitcoind | 39388 | Peer-to-peer port |
| `BITCOIN_RPC_PORT` | bitcoind | 43782 | JSON-RPC port |
| `BITCOIN_RPC_USER` | bitcoind | (secret) | RPC account NBXplorer uses |
| `BITCOIN_MAXMEMPOOL` | bitcoind | 300 | Mempool ceiling in MB |
| `BITCOIN_FALLBACKFEE` | bitcoind | 0.0002 | BTC/kvB where fee estimation has no data |
| `BITCOIN_P2P_ENDPOINT` | bitcoind | bitcoind.railway.internal:39388 | Read by nbxplorer |
| `BITCOIN_RPC_PASSWORD` | bitcoind | (secret) | RPC password; rpcauth is derived at boot |
| `PORT` | nbxplorer | 32838 | HTTP listening port |
| `NBXPLORER_DB` | nbxplorer | nbxplorerregtest | NBXplorer's database, created at boot |
| `NBXPLORER_URL` | nbxplorer | http://nbxplorer.railway.internal:32838/ | Read by btcpayserver |
| `NBXPLORER_PORT` | nbxplorer | 32838 | Same port, read by NBXplorer itself |
| `BITCOIN_NETWORK` | nbxplorer | regtest | Must match bitcoind |
| `BITCOIN_RPC_USER` | nbxplorer | (secret) | Bitcoin Core RPC user |
| `NBXPLORER_BTCRPCURL` | nbxplorer | - | Bitcoin Core JSON-RPC endpoint |
| `BITCOIN_RPC_PASSWORD` | nbxplorer | (secret) | Bitcoin Core RPC password |
| `NBXPLORER_BTCNODEENDPOINT` | nbxplorer | - | Bitcoin Core P2P endpoint |
| `PORT` | btcpayserver | 8080 | HTTP listening port |
| `BTCPAY_DB` | btcpayserver | btcpayserverregtest | BTCPay's own database, created at boot |
| `NBXPLORER_DB` | btcpayserver | - | NBXplorer's database, for reporting |
| `BITCOIN_NETWORK` | btcpayserver | regtest | Chain all three services run on |
| `BTCPAY_CHEATMODE` | btcpayserver | true | Mine/pay controls in the UI; ignored on mainnet |
| `BTCPAY_ADMIN_EMAIL` | btcpayserver | admin@example.dev | First server admin, created at boot |
| `BTCPAY_ADMIN_PASSWORD` | btcpayserver | (secret) | First server admin password |
| `BTCPAY_BTCEXPLORERURL` | btcpayserver | - | Private NBXplorer endpoint |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Volume:** `/data`
- **Healthcheck:** `/v1/cryptos/btc/status`
- **Volume:** `/datadir`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/btcpay-bitcoin-payments)
