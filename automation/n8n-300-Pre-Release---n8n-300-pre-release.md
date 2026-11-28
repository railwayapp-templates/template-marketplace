# Deploy n8n 3.0.0 (Pre Release) on Railway

n8n 3.0.0 workflow automation with PostgreSQL and daily backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-300-pre-release)

## About

Deploy **n8n 3.0.0 (Pre Release)** on Railway with PostgreSQL, persistent storage, and daily backups for both. This template provides an environment for exploring the upcoming major version, testing workflows, and checking compatibility with existing integrations while helping protect your database and application data with daily backups.

n8n is a workflow automation platform that connects applications, APIs, and services through visual workflows. This Railway template combines the n8n 3.0.0 pre-release build with PostgreSQL, persistent storage for n8n configuration and binary data, and daily backups for both the database and application volume. The HTTP proxy exposes the n8n editor on port `5678`, while Railway's public domain is used to configure webhook URLs. Execution-data pruning is enabled to limit retained execution records, and filesystem-based binary data storage uses the persistent volume. As a pre-release version, this template is intended for development, compatibility checks, and experimentation rather than critical production workloads.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n 3.0.0 | `n8nio/n8n:3.0.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | n8n 3.0.0 | 5678 | Port |
| `DB_TYPE` | n8n 3.0.0 | postgresdb | Databse variant |
| `N8N_PROXY_HOPS` | n8n 3.0.0 | 1 | Proxy number |
| `N8N_TRUST_PROXY` | n8n 3.0.0 | true | Required for routing through proxy |
| `N8N_USER_FOLDER` | n8n 3.0.0 | /home/node | Set root folder |
| `N8N_WEBHOOK_URL` | n8n 3.0.0 | - | API Url |
| `DB_POSTGRESDB_HOST` | n8n 3.0.0 | - | Postgres Domain |
| `DB_POSTGRESDB_PORT` | n8n 3.0.0 | - | Postgres Port |
| `DB_POSTGRESDB_USER` | n8n 3.0.0 | (secret) | Postgres User |
| `N8N_ENCRYPTION_KEY` | n8n 3.0.0 | - | Encryption key |
| `EXECUTIONS_DATA_PRUNE` | n8n 3.0.0 | true | Delete data of past executions on a rolling basis |
| `DB_POSTGRESDB_DATABASE` | n8n 3.0.0 | - | Postgres Database |
| `DB_POSTGRESDB_PASSWORD` | n8n 3.0.0 | (secret) | Postgres Password |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n 3.0.0 | filesystem | Default binary data mode |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n 3.0.0 | 200 | Max executions before date prune |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n 3.0.0 | false | Enforce file permissions |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-300-pre-release)
