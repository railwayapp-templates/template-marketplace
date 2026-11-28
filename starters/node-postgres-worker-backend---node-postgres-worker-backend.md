# Deploy node-postgres-worker-backend on Railway

Deploy and Host a Node.js API, Postgres, and continuous worker with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/node-postgres-worker-backend)

## About

Deploy a Node.js API, a continuously running background worker, and Postgres together. Submit a report, get its ID immediately, and retrieve the completed result after the worker processes it.

This starter deploys three services from [the supporting repository](https://github.com/WillRaphaelson/node-postgres-worker-backend):

- API: Express on Node.js 22, `npm start`, a public HTTPS domain on port 3000, and a `/healthz` deployment health check.
- Worker: `npm run worker`, continuously polling Postgres without a public domain.
- Postgres: private database connection and persistent volume.

API and worker use service references for DATABASE_URL. The API generates an API_TOKEN; retrieve it from the API service's Variables tab after deployment. The API runs `npm run migrate` before deploying, and the worker waits for the schema. Serverless sleeping is disabled for the application services.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker | [WillRaphaelson/node-postgres-worker-backend](https://github.com/WillRaphaelson/node-postgres-worker-backend) | Worker |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| api | [WillRaphaelson/node-postgres-worker-backend](https://github.com/WillRaphaelson/node-postgres-worker-backend) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `NODE_ENV` | worker | production |
| `POSTGRES_DB` | postgres | railway |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `PORT` | api | 3000 |
| `NODE_ENV` | api | production |
| `API_TOKEN` | api | (secret) |

## Configuration

- **Start command:** `npm run worker`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `npm start`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** JavaScript, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/node-postgres-worker-backend)
