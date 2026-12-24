# Deploy HeyAlgo AI Signal Worker on Railway

Zero-dependency MIT AI search, Exa diff & OpenAI signal worker.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/heyalgo-ai-signal-worker)

## About

Self-hosted, MIT-licensed, zero-dependency Node 20+ HTTP worker for reproducible AI web search, temporal Snapshot diffing, and OpenAI Responses API (/v1/responses) structured signal synthesis. Built on algominds-ai/heyalgo-cli (v0.4.0), it exposes a live status dashboard at /, a /health check endpoint, and fail-closed Bearer-authenticated /api/* endpoints.

Deploying HeyAlgo AI Signal Worker runs a lightweight Node 20+ container built directly from the repository Dockerfile with zero runtime npm dependencies. On startup, Railway auto-generates HEYALGO_SERVER_TOKEN via ${{secret(32)}} to secure POST /api/* routes, routes public HTTP traffic to port 8080, and monitors /health for readiness. You only need to provide your EXA_API_KEY to start running live search, snapshot, and signal endpoints, while optionally connecting OpenAI, Upstash Redis, Neon Serverless Postgres, and Sentry via environment variables without rebuilding the container.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| heyalgo-signal-worker | [algominds-ai/heyalgo-cli](https://github.com/algominds-ai/heyalgo-cli) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `EXA_API_KEY` | (secret) | Your Exa API key from dashboard.exa.ai/api-keys |
| `OPENAI_API_KEY` | (secret) | Optional OpenAI API key for /v1/responses Structured Outputs on /api/analyze |
| `NEON_DATABASE_URL` | - | Optional Neon Serverless Postgres URL for run persistence |
| `HEYALGO_SENTRY_DSN` | - | Optional Sentry DSN for scrubbed error envelopes |
| `HEYALGO_SERVER_TOKEN` | (secret) | Auto-generated Bearer token securing POST /api/* endpoints |
| `UPSTASH_REDIS_REST_URL` | - | Optional Upstash Redis REST URL for response caching |
| `UPSTASH_REDIS_REST_TOKEN` | (secret) | Optional Upstash Redis REST token |
| `HEYALGO_HIDE_HEALTH_DETAILS` | false | Set true to hide integration flags on unauthenticated /health |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/heyalgo-ai-signal-worker)
