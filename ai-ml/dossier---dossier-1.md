# Deploy dossier on Railway

Self-hosted AI job search: CVs, cover letters, applications

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dossier-1)

## About

test

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| dossier | `ghcr.io/aientech/dossier:v1.14.0` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `DOSSIER_SECRET` | dossier | (secret) |
| `DOSSIER_PASSWORD` | dossier | (secret) |
| `DOSSIER_LOGIN_PASSWORD` | dossier | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'case "$DOSSIER_PASSWORD" in argon2id:*) ;; *) hash=$(printf "%s\n" "${DOSSIER_LOGIN_PASSWORD:-$DOSSIER_PASSWORD}" | hash-password) && export DOSSIER_PASSWORD="$hash" ;; esac && exec ./start.sh'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/dossier-1)
