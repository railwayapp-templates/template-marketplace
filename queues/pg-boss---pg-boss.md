# Deploy pg-boss on Railway

Postgres job queue worker plus the official monitoring dashboard.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pg-boss)

## About

pg-boss is an open source job queue for Node.js built on PostgreSQL. It runs background jobs, retries, delayed tasks, and recurring schedules using the database you already have, with no Redis or separate message broker. Because jobs live in Postgres, you can enqueue them in the same transaction as your data.

Hosting pg-boss means running a Node.js worker connected to a PostgreSQL database. On first start, pg-boss creates its own schema and tables, then processes jobs from your queues. This template runs the worker and the official monitoring dashboard together in one lightweight service, protected by basic auth, alongside a Railway Postgres database connected over the private network. Other services can enqueue jobs by connecting to the same database. Replace the example worker in `src/index.js` with your own queues and handlers, then scale up with more resources or more workers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Job Queue | [isaiahleckie/pg-boss-railway-template](https://github.com/isaiahleckie/pg-boss-railway-template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | The port that the dashboard listens on |
| `DATABASE_URL` | - | Reference to the Postgres service's private-network URL |
| `PGBOSS_SCHEMA` | pgboss | The database schema to be used for the job queue tables |
| `PGBOSS_DASHBOARD_SITE_URL` | - | The public url of the dashboard |
| `PGBOSS_DASHBOARD_AUTH_PASSWORD` | (secret) | Password you wish to use to login to the dashboard |
| `PGBOSS_DASHBOARD_AUTH_USERNAME` | (secret) | Username used to log into the dashboard |

## Configuration

- **Start command:** `node src/index.js`
- **Networking:** Public domain with automatic HTTPS

**Category:** Queues · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/pg-boss)
