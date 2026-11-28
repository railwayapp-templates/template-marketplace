# Deploy AnythingMCP on Railway

Open-source MCP gateway: 700+ connectors and any API as MCP tools

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anythingmcp-1)

## About

[AnythingMCP](https://anythingmcp.com) is an open-source MCP gateway. It connects Claude, ChatGPT, Copilot and Cursor to 700+ business systems (SAP Business One, Odoo, DATEV, Shopify, HubSpot, SQL databases) and turns any REST/OpenAPI, SOAP, GraphQL or OData API into MCP tools without writing code.

This template runs the official `helpcodeai/anythingmcp` image (dashboard and API in one container) next to a PostgreSQL database. Secrets (`JWT_SECRET`, `ENCRYPTION_KEY`) are generated for you, and the public Railway domain is wired into the URLs automatically. After the first deploy, open the domain and sign up: the first account becomes the admin, everyone else joins by invitation. Add connectors from the catalog, then connect your AI client to `https:///mcp`; Claude, ChatGPT and Cursor sign in with OAuth. If you add a custom domain, update `SERVER_URL`, `FRONTEND_URL`, `CORS_ORIGIN` and `NEXT_PUBLIC_API_URL`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| AnythingMCP | `helpcodeai/anythingmcp:v0.52.2` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | AnythingMCP | 4000 | Internal backend port. Keep 4000; the public domain points at the web app on port 3000. |
| `NODE_ENV` | AnythingMCP | production | Runtime mode. Keep production. |
| `JWT_SECRET` | AnythingMCP | (secret) | Signs dashboard sessions. Generated for you (48 random characters). |
| `SERVER_URL` | AnythingMCP | - | Public URL of the backend. Defaults to the Railway domain; change it if you add a custom domain. |
| `CORS_ORIGIN` | AnythingMCP | - | Allowed browser origin for the API. Same as the public URL. |
| `DATABASE_URL` | AnythingMCP | - | PostgreSQL connection string from the Postgres service. |
| `FRONTEND_URL` | AnythingMCP | - | Public URL of the dashboard, used in e-mails and sign-in links. |
| `MCP_AUTH_MODE` | AnythingMCP | oauth2 | How MCP clients authenticate. oauth2 = Claude, ChatGPT and Cursor sign in with OAuth (recommended). |
| `ENCRYPTION_KEY` | AnythingMCP | - | Encrypts connector credentials at rest. Generated for you; never change it after the first start. |
| `FILES_STORAGE_DIR` | AnythingMCP | /data/files | Where shared files (File Share) are stored. Mount a volume here to keep them across redeploys. |
| `NEXT_PUBLIC_API_URL` | AnythingMCP | - | URL the dashboard calls for the API. Same as the public URL (the web app proxies /api and /mcp). |
| `ALLOW_OPEN_REGISTRATION` | AnythingMCP | false | false = the first sign-up becomes admin, everyone else joins by invitation. true = anyone can register. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/anythingmcp-1)
