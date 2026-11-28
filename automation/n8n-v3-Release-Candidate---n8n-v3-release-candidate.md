# Deploy n8n v3 Release Candidate on Railway

n8n V3 RC workflow automation with PostgreSQL and daily backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-v3-release-candidate)

## About

Deploy **n8n v3 Release Candidate** on Railway with PostgreSQL, persistent storage, and daily backups for both. Using the `n8nio/n8n:v3-rc` image, this template lets you explore the upcoming major release, test workflows, and evaluate compatibility while keeping your database and application data backed up.

n8n is a workflow automation platform that connects applications, APIs, and services through visual workflows. This Railway template deploys the v3 release candidate alongside PostgreSQL, with persistent storage for n8n configuration and binary data. Railway's public domain is used to configure webhook URLs, and the HTTP proxy exposes n8n on port `5678`. Execution-data pruning is enabled to limit retained execution records, while filesystem-based binary data storage keeps binary data on the persistent volume. Daily backups are configured for both PostgreSQL and the n8n volume, helping protect workflow records, configuration, and stored data. As a release candidate, this template is best suited to testing, development, and compatibility checks rather than critical production workloads.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n v3 rc | `n8nio/n8n:v3-rc` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | n8n v3 rc | 5678 | Port |
| `DB_TYPE` | n8n v3 rc | postgresdb | Databse variant |
| `N8N_PROXY_HOPS` | n8n v3 rc | 1 | Proxy number |
| `N8N_TRUST_PROXY` | n8n v3 rc | true | Required for routing through proxy |
| `N8N_USER_FOLDER` | n8n v3 rc | /home/node | Set root folder |
| `N8N_WEBHOOK_URL` | n8n v3 rc | - | API Url |
| `DB_POSTGRESDB_HOST` | n8n v3 rc | - | Postgres Domain |
| `DB_POSTGRESDB_PORT` | n8n v3 rc | - | Postgres Port |
| `DB_POSTGRESDB_USER` | n8n v3 rc | (secret) | Postgres User |
| `N8N_ENCRYPTION_KEY` | n8n v3 rc | - | Encryption key |
| `EXECUTIONS_DATA_PRUNE` | n8n v3 rc | true | Delete data of past executions on a rolling basis |
| `DB_POSTGRESDB_DATABASE` | n8n v3 rc | - | Postgres Database |
| `DB_POSTGRESDB_PASSWORD` | n8n v3 rc | (secret) | Postgres Password |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n v3 rc | filesystem | Default binary data mode |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n v3 rc | 200 | Max executions before date prune |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n v3 rc | false | Enforce file permissions |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-v3-release-candidate)
