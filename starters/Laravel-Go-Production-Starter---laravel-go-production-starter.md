# Deploy Laravel Go Production Starter on Railway

Laravel for Go in one click: web, queue worker, scheduler and Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-go-production-starter)

## About

Four services are provisioned in one Railway project:

- **web** builds the repository with a multi-stage Dockerfile: Node 22.23.5 runs `npm ci` and `npm run build`, Go 1.27.4 compiles one static binary, and an Alpine 3.24.4 runtime holds the binary, `public/`, `storage/` and `entrypoint.sh`. The base images are pinned by digest in the Dockerfile. The service has the public domain, the health check `up`, and a volume at `/app/storage`.
- **worker** and **scheduler** use the same build with the start commands `/app/entrypoint.sh worker` and `/app/entrypoint.sh scheduler`.
- **Postgres** runs Railway's PostgreSQL 18.7 image with TLS, pinned by digest to `sha256:30211510960bf1d7cf027579847a8c3f5fe55f8a95c1728c4e571561f6976780`, with a persistent volume. It has no public domain.

Only the web service runs migrations. The other two wait until none are pending, so a fresh deployment never reads a table that does not exist yet. `/up` answers before any middleware runs, so Railway's health check needs no session and works on any host. A redeploy applies only the migrations that have not run yet.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [lNamelessl/laravel-go-railway-template](https://github.com/lNamelessl/laravel-go-railway-template) | Web service |
| scheduler | [lNamelessl/laravel-go-railway-template](https://github.com/lNamelessl/laravel-go-railway-template) | Worker |
| worker | [lNamelessl/laravel-go-railway-template](https://github.com/lNamelessl/laravel-go-railway-template) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl@sha256:30211510960bf1d7cf027579847a8c3f5fe55f8a95c1728c4e571561f6976780` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Start command:** `/app/entrypoint.sh web`
- **Healthcheck:** `up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **Start command:** `/app/entrypoint.sh scheduler`
- **Start command:** `/app/entrypoint.sh worker`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Languages:** Go, TypeScript, Shell, WGSL, Dockerfile, HTML, CSS

[View on Railway →](https://railway.com/deploy/laravel-go-production-starter)
