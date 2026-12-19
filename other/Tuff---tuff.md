# Deploy Tuff on Railway

Open-source project manager: tasks, docs, chat and files

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tuff)

## About

Tuff is an open-source project manager for teams and their AI agents. Tasks with boards and lists, documents, chat and files live together in projects, with realtime updates and an MCP server for agents. An alternative to Linear, ClickUp, Asana and Basecamp that you run yourself.

This template runs Tuff as two services from the same Docker image built from github.com/usetuff/tuff: **tuff**, the web app and API on a public address, and **worker**, which sends email, delivers webhooks and clears out deleted files. Postgres holds the data, with row-level security keeping workspaces apart, and a Railway Bucket holds uploaded files. Every secret is generated for your deploy, and the app migrates the database on each start. When the first deploy finishes, open the tuff service's Deploy Logs and find the line "Nobody owns this server yet": its link creates the owner account, once. Email can be set up on that first screen or later in the workspace settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| tuff | `ghcr.io/usetuff/tuff:1.10.0` | Web service |
| worker | `ghcr.io/usetuff/tuff:1.10.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | tuff | 8080 | Port the app listens on |
| `APP_URL` | tuff | - | The server's public address, used in links and email |
| `NODE_ENV` | tuff | production | Run in production mode |
| `JWT_SECRET` | tuff | (secret) | Generated key that signs sessions |
| `SETUP_TOKEN` | tuff | (secret) | Generated one-time token for the owner's setup link in the deploy log |
| `DATABASE_URL` | tuff | - | Postgres connection for migrations, as its owner |
| `ENCRYPTION_KEY` | tuff | - | Generated key that seals second factors and tokens at rest |
| `STORAGE_S3_KEY` | tuff | - | Bucket access key |
| `APP_DB_PASSWORD` | tuff | (secret) | Generated password for the app's database role |
| `DATABASE_URL_APP` | tuff | - | The app's connection, as a role that row-level security binds |
| `MIGRATE_ON_START` | tuff | 1 | Run database migrations on every start |
| `STORAGE_S3_BUCKET` | tuff | - | Bucket name for uploaded files |
| `STORAGE_S3_REGION` | tuff | - | Bucket region |
| `STORAGE_S3_SECRET` | tuff | (secret) | Bucket secret key |
| `WORKER_DB_PASSWORD` | tuff | (secret) | Generated password for the worker's database role |
| `DATABASE_URL_WORKER` | tuff | - | The worker's connection, as a role that row-level security binds |
| `STORAGE_S3_ENDPOINT` | tuff | - | Bucket endpoint for uploaded files |
| `SKIP_PRE_MIGRATION_BACKUP` | tuff | 1 | Railway's Postgres backups are the backup; no dump to the container's disk |
| `APP_URL` | worker | - | The server's public address, from the tuff service |
| `NODE_ENV` | worker | production | Run in production mode |
| `JWT_SECRET` | worker | (secret) | Session signing key, from the tuff service |
| `DATABASE_URL` | worker | - | Postgres connection, used to wait for the app's migrations |
| `ENCRYPTION_KEY` | worker | - | Key for sealed secrets, from the tuff service |
| `STORAGE_S3_KEY` | worker | - | Bucket access key, from the tuff service |
| `DATABASE_URL_APP` | worker | - | The app's database connection, from the tuff service |
| `STORAGE_S3_BUCKET` | worker | - | Bucket name, from the tuff service |
| `STORAGE_S3_REGION` | worker | - | Bucket region, from the tuff service |
| `STORAGE_S3_SECRET` | worker | (secret) | Bucket secret key, from the tuff service |
| `DATABASE_URL_WORKER` | worker | - | The worker's database connection, from the tuff service |
| `STORAGE_S3_ENDPOINT` | worker | - | Bucket endpoint, from the tuff service |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `node --conditions=compiled server/dist/worker.js`

**Category:** Other

[View on Railway →](https://railway.com/deploy/tuff)
