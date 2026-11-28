# Deploy OpenZeppelin Relayer (AWS KMS) on Railway

OpenZeppelin Relayer with Redis, signing with your own AWS KMS key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openzeppelin-relayer-aws-kms)

## About

OpenZeppelin Relayer is open-source software (AGPL-3.0) that sends blockchain transactions for your backend: it assigns nonces, prices gas, resubmits stuck transactions and tracks confirmations. This template runs it with Redis and signs with your own AWS KMS key, so the private key stays in AWS and never reaches the server.

This is not an official OpenZeppelin template. Nonceworks publishes and maintains it, and Nonceworks is not affiliated with OpenZeppelin.

The template deploys two services. **Relayer** runs the official `openzeppelin/openzeppelin-relayer` image, version 1.9.0, pinned by digest. **Redis** 8.2 (official image, pinned by digest) stores the relayer's signers, transactions and nonce counters on a volume, so they are kept across restarts and redeploys; the signer, notification and API key records in it are encrypted with a key generated at deploy. The two talk over Railway's private network. The relayer's `config.json` is built from template variables and written to a file when the container starts, so no custom image is needed. The API gets a public HTTPS domain and requires a generated API key on every call except the health and readiness checks.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Relayer | `openzeppelin/openzeppelin-relayer:v1.9.0@sha256:3ceb3986c636cd41c8eadc685a50c8e3df643206f039485694e41c6922d47fae` | Web service |
| Redis | `redis:8.2.10-bookworm@sha256:e5f23377739f95a2f530b9c99f93accb4f634577f09d00a7d8e0638f2fdf69e0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | Relayer | :: | Bind address. :: listens on IPv6 and IPv4, so private networking works in every Railway environment. |
| `PORT` | Relayer | 8080 | Port the relayer API listens on. Railway uses it for the health check and the public domain. |
| `API_KEY` | Relayer | (secret) | Bearer token for every relayer API call except /api/v1/health and /api/v1/ready. Generated at deploy (64 hex characters; the relayer needs at least 32). |
| `RPC_URL` | Relayer | https://sepolia.base.org | HTTPS RPC endpoint for the chain. The default is Base Sepolia's public endpoint; use your own provider URL for production. |
| `APP_PORT` | Relayer | - | Relayer API port, read by the relayer. Follows PORT. |
| `CHAIN_ID` | Relayer | 84532 | EVM chain id. The default is Base Sepolia (84532). |
| `LOG_LEVEL` | Relayer | warn | Log level: error, warn (the default), info, debug or trace. |
| `REDIS_URL` | Relayer | - | Redis connection over Railway private networking. Points at the Redis service in this template. |
| `AWS_REGION` | Relayer | - | Region of your AWS KMS key, for example us-east-1. |
| `CONFIG_DIR` | Relayer | /tmp/relayer-config | Directory the start command writes config.json into (from RELAYER_CONFIG_JSON) and the relayer reads it from. Must be writable by the image's non-root user. |
| `IS_TESTNET` | Relayer | true | true for a test network, false for mainnet. |
| `RELAYER_ID` | Relayer | kms-relayer | Relayer id used in API paths: /api/v1/relayers/<RELAYER_ID>/transactions. |
| `METRICS_PORT` | Relayer | 8081 | Port for Prometheus metrics when METRICS_ENABLED is true. Not given a public domain. |
| `NETWORK_NAME` | Relayer | base-sepolia | A name for the chain, used inside the config. Any short slug. |
| `NATIVE_SYMBOL` | Relayer | ETH | Symbol of the chain's gas token. |
| `AWS_KMS_KEY_ID` | Relayer | - | Your KMS key: key id, key ARN, alias or alias ARN. Asymmetric, usage Sign and verify, key spec ECC_SECG_P256K1. |
| `METRICS_ENABLED` | Relayer | false | Set true to serve Prometheus metrics on METRICS_PORT, reachable only over the private network. |
| `AWS_ACCESS_KEY_ID` | Relayer | - | Access key of an IAM identity allowed only kms:GetPublicKey and kms:Sign on that one key. |
| `RELAYER_CONFIG_JSON` | Relayer | - | The relayer's config.json, built from the variables above. Edit it directly to add relayers, networks, policies or a webhook notification. See RESET_STORAGE_ON_START before changing it on a running deployment. |
| `WEBHOOK_SIGNING_KEY` | Relayer | - | HMAC key for webhook notifications, used only if you add a notification to RELAYER_CONFIG_JSON. Generated at deploy. |
| `AVERAGE_BLOCKTIME_MS` | Relayer | 2000 | Average block time of the chain in milliseconds. |
| `AWS_SECRET_ACCESS_KEY` | Relayer | (secret) | Secret for AWS_ACCESS_KEY_ID. After the first deploy, seal it on the Relayer's Variables tab (the variable's 3-dot menu, Seal), so Railway passes it to the relayer but never shows it again. |
| `REQUIRED_CONFIRMATIONS` | Relayer | 1 | Blocks to wait before a transaction counts as confirmed. |
| `RESET_STORAGE_ON_START` | Relayer | false | Leave false. With Redis storage the relayer reads RELAYER_CONFIG_JSON only into empty storage. Set true for one deploy to load a changed config; that start drops stored transactions and nonce counters, so do it only with nothing in flight. |
| `STORAGE_ENCRYPTION_KEY` | Relayer | - | Base64 32-byte key that encrypts the signer, notification and API key records the relayer keeps in Redis. Generated at deploy. Never change it after the first start, or those records cannot be read. |
| `REPOSITORY_STORAGE_TYPE` | Relayer | redis | Keep relayers, signers, transactions and nonce counters in Redis, so they survive restarts and redeploys. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated at deploy. The relayer reads it through REDIS_URL. |

## Configuration

- **Start command:** `/bin/sh -c 'sleep 15 && mkdir -p $CONFIG_DIR && printenv RELAYER_CONFIG_JSON > $CONFIG_DIR/config.json && exec /app/openzeppelin-relayer'`
- **Healthcheck:** `/api/v1/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'mkdir -p /data/redis && chown redis:redis /data/redis && cd /data/redis && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --save 60 1 --dir /data/redis'`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/openzeppelin-relayer-aws-kms)
