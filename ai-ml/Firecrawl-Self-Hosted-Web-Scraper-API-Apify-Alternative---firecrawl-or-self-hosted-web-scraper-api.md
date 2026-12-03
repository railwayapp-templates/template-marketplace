# Deploy Firecrawl | Self-Hosted Web Scraper API (Apify Alternative) on Railway

Self-hosted web scraper API: crawl sites to LLM-ready markdown. Key-locked

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firecrawl-or-self-hosted-web-scraper-api)

## About

Firecrawl is an open-source web scraper and crawler API that turns any website into clean markdown or structured data for LLMs and AI agents. Scrape a page, crawl a whole site or map its links through the same API and SDKs as Firecrawl's cloud. It is a self-hosted alternative to Apify and Scrapy, with no per-page credits.

![What Firecrawl does: scrape, crawl, map and extract to LLM-ready markdown](https://raw.githubusercontent.com/firecrawl/firecrawl/6e271214211ef7a9f248f64326ee169475955d79/img/open-source-cloud.png)

This template runs Firecrawl's official API image with everything it needs: a Playwright browser service for pages that need JavaScript, Postgres for the job queue, Redis and RabbitMQ. Only the API has a public domain.

Self-hosted Firecrawl has no auth of its own, so anyone who finds the URL could use it. This template puts a small gate in front of the API that rejects every request without the generated `FIRECRAWL_API_KEY`.

After deploying:

1. Copy `FIRECRAWL_API_KEY` from the Firecrawl service's Variables tab.
2. Point any Firecrawl SDK at your domain, or send `Authorization: Bearer ` to `/v2/scrape`.
3. Watch jobs at `/admin//queues`.

A GitHub Action checks for new Firecrawl production builds every day and smoke-tests each one before it reaches you. Railway then shows an update notice, and you apply it when it suits you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Playwright | [railhost/firecrawl-railway](https://github.com/railhost/firecrawl-railway) (branch: main) (root: playwright) | Worker |
| RabbitMQ | `rabbitmq:4.2` | Database |
| Postgres | [railhost/firecrawl-railway](https://github.com/railhost/firecrawl-railway) (branch: main) (root: postgres) | Database |
| Firecrawl | [railhost/firecrawl-railway](https://github.com/railhost/firecrawl-railway) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `RABBITMQ_URL` | RabbitMQ | - | Connection string on the private network |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | RabbitMQ password |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | RabbitMQ user |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDIS_URL` | Firecrawl | - | Redis for crawl state and job queues. |
| `BULL_AUTH_KEY` | Firecrawl | (secret) | Opens the job queue dashboard at /admin/<key>/queues. |
| `OPENAI_API_KEY` | Firecrawl | (secret) | Optional. Turns on JSON extraction, summaries and /extract. You pay OpenAI for use. |
| `NUQ_DATABASE_URL` | Firecrawl | - | Job queue database. |
| `NUQ_RABBITMQ_URL` | Firecrawl | - | RabbitMQ for extract jobs. |
| `FIRECRAWL_API_KEY` | Firecrawl | (secret) | Your API key. Send it as 'Authorization: Bearer <key>'; SDKs take it as apiKey. Requests without it get 401. |
| `REDIS_RATE_LIMIT_URL` | Firecrawl | - | Redis for rate limits. |
| `NUQ_DATABASE_URL_LISTEN` | Firecrawl | - | Job queue database, for change notifications. |
| `PLAYWRIGHT_MICROSERVICE_URL` | Firecrawl | - | Headless browser service on the private network. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health/liveness`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Shell, Dockerfile, JavaScript

[View on Railway →](https://railway.com/deploy/firecrawl-or-self-hosted-web-scraper-api)
