# Deploy OpenReq on Railway

Quick deployment of OpenReq on Railway + Postgres support

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openreq)

## About

OpenReq is an open-source, self-hosted API client for sending requests, testing responses, and documenting APIs. It supports HTTP, GraphQL, and WebSocket requests, with reusable collections, environment variables, authentication, and scripts. Teams can import existing Postman collections, OpenAPI specifications, or cURL commands and build visual test flows for multi-step API scenarios.

Deploy the OpenReq web interface and FastAPI backend on Railway. In the upstream Docker setup, the web interface is served on port `8000`, with the backend exposed through `/api`. OpenReq uses SQLite by default. Attach a persistent volume to the backend and set `DATABASE_URL` to point to a SQLite file inside that volume so saved collections and environments survive redeployments. Set a unique `JWT_SECRET_KEY` and configure `ALLOW_REGISTRATION` according to who should have access. After deployment, open the HTTPS domain and send a test request to an API reachable from the OpenReq backend.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| railway-openreq | [Pluma-Negra/railway-openreq](https://github.com/Pluma-Negra/railway-openreq) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CORS_ORIGINS` | railway-openreq | - | Allowed CORS origins |
| `DATABASE_URL` | railway-openreq | - | Database connection string |
| `JWT_SECRET_KEY` | railway-openreq | (secret) | Secret key for JWT tokens |
| `ALLOW_REGISTRATION` | railway-openreq | true | Enable/disable user registration |
| `PROXY_REQUEST_TIMEOUT` | railway-openreq | 30 | Request proxy timeout in seconds |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** TypeScript, Python, JavaScript, CSS, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/openreq)
