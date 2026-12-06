# Deploy MarginSwitch — Self-Hosted LLM Cost & Loop Guard Proxy on Railway

Self-hosted Go LLM reverse proxy with Stripe margin & loop guard.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/marginswitch-self-hosted-llm-cost-and-lo)

## About

MarginSwitch is a self-hosted, stateless Go reverse proxy built from scratch for flat-rate AI SaaS teams. Point `OPENAI_BASE_URL` or `ANTHROPIC_BASE_URL` at your own container and connect a read-only Stripe Restricted Key to link Stripe revenue directly to per-customer OpenAI, Anthropic, and Gemini token spend.

This template deploys the MarginSwitch Go proxy alongside an official Redis instance for fast shared state. MarginSwitch tracks real-time per-customer LLM margin in a 56.9ns 64-shard ledger, blocks past-due or canceled zombie accounts with HTTP 402, auto-downgrades over-budget heavy users (Opus to Haiku, GPT-5 to GPT-5 Mini) without HTTP 400 errors, and terminates runaway tool-calling agent loops via a 0-alloc 64-bit SimHash breaker. It starts free in Shadow Mode (`MS_SHADOW_MODE=1`) so you can observe per-customer margins safely before enforcing limits, and supports offline Ed25519 license keys with zero phone-home.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| marginswitch | [marginswitch/marginswitch](https://github.com/marginswitch/marginswitch) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | marginswitch | 8080 | HTTP listening port for the MarginSwitch reverse proxy (matches HTTP proxy port 8080) |
| `REDIS_URL` | marginswitch | - | Redis connection URL automatically linked from the template Redis service |
| `MS_PROXY_TOKEN` | marginswitch | (secret) | Auto-generated 32-byte bearer token for authenticating MarginSwitch proxy requests |
| `MS_SHADOW_MODE` | marginswitch | 1 | Set to 1 to start in free Shadow Mode (observe margins without blocking); set to 0 to enforce |
| `MS_TARGET_MARGIN` | marginswitch | 0.50 | Target minimum gross margin ratio (0.50 = 50%) before triggering auto-downgrade or enforcement |
| `SLACK_WEBHOOK_URL` | marginswitch | - | Optional Slack incoming webhook URL for daily margin reports and runaway loop alerts |
| `MS_OPENAI_UPSTREAM` | marginswitch | https://api.openai.com | Upstream OpenAI API base URL proxied by MarginSwitch |
| `MS_CHECKOUT_BASE_URL` | marginswitch | https://marginswitch.dev/upgrade | Checkout/upgrade URL returned to customers when blocked or upgrading plans |
| `MS_ANTHROPIC_UPSTREAM` | marginswitch | https://api.anthropic.com | Upstream Anthropic API base URL proxied by MarginSwitch |
| `STRIPE_RESTRICTED_KEY` | marginswitch | - | Optional read-only Stripe Restricted Key (rk_live_...) for linking Stripe revenue and blocking past-due/canceled zombie accounts |
| `MS_DAILY_REPORT_HOUR_UTC` | marginswitch | 13 | UTC hour (0-23) when MarginSwitch sends daily margin summary reports |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/marginswitch-self-hosted-llm-cost-and-lo)
