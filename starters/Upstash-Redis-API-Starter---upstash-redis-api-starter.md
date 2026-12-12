# Deploy Upstash Redis API Starter on Railway

Upstash Redis on a Hono API: cache-aside, sessions and rate limiting.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/upstash-redis-api-starter)

## About

A small Hono API on Node.js that shows three everyday Redis patterns with Upstash Redis: cache-aside on a slow upstream, cookie sessions stored in Redis, and per-IP rate limiting with `@upstash/ratelimit`. Open `/` to try each feature and see the response headers.

The template deploys one Node.js service from the `examples/railway-redis-api-starter` folder of [upstash/examples](https://github.com/upstash/examples). Railway builds it with Railpack, starts it with `npm start` and checks `/health` before it goes live. All state lives in Upstash Redis over HTTP, so the service stays stateless: you can redeploy or add replicas without losing cache entries or sessions, and there are no connection pools to manage. The rate limiter reads the client IP from the `X-Real-IP` header that Railway sets.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis API Starter | [upstash/examples](https://github.com/upstash/examples) (root: /examples/railway-redis-api-starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the app listens on. Matches the public domain's target port. |
| `KEY_PREFIX` | starter | Prefix for every Redis key the app writes. Change it to share one database between several apps. |
| `UPSTASH_REDIS_REST_URL` | - | REST URL of your Upstash Redis database. Create a free database at console.upstash.com and copy it from the REST API section. |
| `UPSTASH_REDIS_REST_TOKEN` | (secret) | REST token of the same Upstash Redis database, from the REST API section of its page on console.upstash.com. |

## Configuration

- **Start command:** `npm start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, JavaScript

[View on Railway →](https://railway.com/deploy/upstash-redis-api-starter)
