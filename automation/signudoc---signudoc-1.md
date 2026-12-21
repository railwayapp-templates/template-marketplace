# Deploy signudoc on Railway

PDF e-signatures with sealed copies and audit trails

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/signudoc-1)

## About

SignuDoc is an open-source, self-hosted e-signature platform for PDF workflows. Upload a document, place signature fields, send secure signing links, and track completion in a browser. Completed files include a tamper-evident audit trail and PDF seal, giving organizations control of their documents, database, storage, and deployment.

Railway runs SignuDoc as a Docker image with persistent volumes for local PDF files and PostgreSQL data. The public Railway domain provides HTTPS access, while private service networking keeps database traffic inside the project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| signudoc | `xiaosong233/signudoc-railway:latest` | Web service |
| postgres | `postgres:17.7` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | signudoc | 3000 |
| `HOSTNAME` | signudoc | 0.0.0.0 |
| `SETUP_TOKEN` | signudoc | (secret) |
| `STORAGE_DRIVER` | signudoc | local |
| `STORAGE_LOCAL_DIR` | signudoc | /data |
| `BETTER_AUTH_SECRET` | signudoc | (secret) |
| `POSTGRES_DB` | postgres | signudoc |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/signudoc-1)
