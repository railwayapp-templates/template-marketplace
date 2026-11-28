# Deploy Excaliself on Railway

Self-hosted Excalidraw+ alternative: live collab, comments, folders, SSO, MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/excaliself)

## About

Excaliself is a self-hosted alternative to Excalidraw+ for teams, built on the Excalidraw canvas. It adds live collaboration, comments pinned to shapes, a shared team space, folders, search, a team library, single sign-on, and an MCP server, so AI clients like Claude can find, read, and draw diagrams. Every drawing, image, and account is stored in your own Postgres database, not in a third-party cloud.

Excaliself is one Node.js app and one PostgreSQL database. This template runs the prebuilt image `ghcr.io/maciekzygmunt/excaliself:latest` next to a Railway Postgres service, and connects them over the private network. It generates the auth secret, sets the public URL from the service's Railway domain, and checks `/api/health` before a deploy goes live. The app applies database migrations when it starts. After the deploy, open the domain to create the admin account, then invite your team from Settings. To upgrade, click the image update button in the service settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| excaliself | `ghcr.io/maciekzygmunt/excaliself:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | excaliself | 3000 | Port the app listens on. Keep 3000. |
| `BASE_URL` | excaliself | - | Public URL users open. Sign-in refuses other origins. |
| `DATABASE_URL` | excaliself | - | Connection to the Postgres service, over the private network. |
| `BETTER_AUTH_SECRET` | excaliself | (secret) | Auth signing secret. Generated for each deploy. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/excaliself)
