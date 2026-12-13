# Deploy Laravel Rust Production Starter on Railway

Laravel Rust: web, queue worker, scheduler and Postgres wired in one click

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-rust-production-starter)

## About

Four services are provisioned in one Railway project:

- **web** builds the repository with a multi-stage Dockerfile: Node 24.24 runs `npm ci` and `npm run build`, Rust 1.100.1 compiles the dependencies and then one release binary, and an Alpine 3.24.4 runtime holds the binary, `public/`, `resources/`, `storage/` and `entrypoint.sh`. The base images are pinned by digest in the Dockerfile. The service has the public domain, the health check `up`, and a volume at `/app/storage`.
- **worker** and **scheduler** use the same build with the start commands `/app/entrypoint.sh worker` and `/app/entrypoint.sh scheduler`. They serve no HTTP route, so only **web** has a health check.
- **Postgres** runs Railway's PostgreSQL 18.7 image, pinned by digest to `sha256:503144c92a2c5787079f7052209391935ea773b679009a2486401dff8af9997b`, with a persistent volume. It has no public domain.

Only the web service runs migrations, and the other two wait until none are pending. `/up` answers before any middleware runs, so Railway's health check needs no session and works on any host. A redeploy applies only the migrations that have not run yet.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [lNamelessl/laravel-rust-railway-template](https://github.com/lNamelessl/laravel-rust-railway-template) | Web service |
| scheduler | [lNamelessl/laravel-rust-railway-template](https://github.com/lNamelessl/laravel-rust-railway-template) | Worker |
| worker | [lNamelessl/laravel-rust-railway-template](https://github.com/lNamelessl/laravel-rust-railway-template) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl@sha256:503144c92a2c5787079f7052209391935ea773b679009a2486401dff8af9997b` | Database |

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

**Category:** Starters · **Languages:** TypeScript, Rust, Shell, Dockerfile, JavaScript, HTML, CSS

[View on Railway →](https://railway.com/deploy/laravel-rust-production-starter)
