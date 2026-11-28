# Deploy dossier on Railway

Private job search workspace with AI-tailored resumes and tracking

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dossier)

## About

Dossier is a self-hosted job search workspace for maintaining one career profile, generating tailored resumes and cover letters with AI, and tracking applications from draft to offer. It provides profile management, job discovery, document editing, PDF exports, optional integrations, and private PostgreSQL-backed storage for a single user.

Railway runs Dossier from its published versioned GHCR image, with PostgreSQL as a private dependency and a persistent volume for backups and generated files. The public Railway domain routes HTTPS traffic to the application on port 3000.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dossier | `ghcr.io/aientech/dossier:v1.9.2` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | dossier | 3000 |
| `DOSSIER_SECRET` | dossier | (secret) |
| `DOSSIER_DATA_DIR` | dossier | /data |
| `DOSSIER_PASSWORD` | dossier | (secret) |
| `DOSSIER_TELEMETRY` | dossier | off |
| `DOSSIER_BACKUP_RETENTION_DAYS` | dossier | 14 |
| `POSTGRES_DB` | Postgres | railway |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Start command:** `sh -c 'hash=$(printf "%s\n" "$DOSSIER_PASSWORD" | hash-password) && export DOSSIER_PASSWORD="$hash" && exec ./start.sh'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/dossier)
