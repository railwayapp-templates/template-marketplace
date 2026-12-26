# Deploy VxPipe on Railway

Deploy and host open-source voice agents for phone and browser calls.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vxpipe)

## About

[VxPipe](https://vxpipe.com) is an open-source voice agent platform for building and running AI-powered phone and browser conversations.

Railway connects VxPipe to its database and storage, sets up HTTPS and generates installation secrets.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| VxPipe | `ghcr.io/vxpipe/vxpipe:0.8.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | VxPipe | 4000 |
| `SECRET_KEY_BASE` | VxPipe | (secret) |
| `VXPIPE_PROXY_MODE` | VxPipe | managed |
| `VXPIPE_SETUP_TOKEN` | VxPipe | (secret) |
| `VXPIPE_S3_URL_STYLE` | VxPipe | virtual |
| `AWS_SECRET_ACCESS_KEY` | VxPipe | (secret) |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/vxpipe)
