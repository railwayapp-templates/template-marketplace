# Deploy doska on Railway

Markdown Kanban boards with live sync and an OAuth-protected MCP server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/doska)

## About

doska is a Markdown Kanban app that syncs boards across browser and desktop sessions. This template deploys doska v0.31.1 with PostgreSQL 17, persistent attachments and an OAuth-protected MCP endpoint.

The web service serves the app and forwards API, OAuth and MCP requests to the private doska server. PostgreSQL stores boards and accounts, and a separate volume stores uploaded files. The template generates the first administrator's password and the authentication secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [RockinPaul/doska_railway_template](https://github.com/RockinPaul/doska_railway_template) (root: /web) | Web service |
| server | [RockinPaul/doska_railway_template](https://github.com/RockinPaul/doska_railway_template) (root: /server) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17.12` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `AUTH_SECRET` | server | (secret) |
| `AUTH_PASSWORD` | server | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/version`
- **Volume:** `/data/files`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/doska)
