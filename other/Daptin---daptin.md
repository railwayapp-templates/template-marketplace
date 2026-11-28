# Deploy Daptin on Railway

Daptin | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/daptin)

## About

[Daptin](https://github.com/daptin/daptin) is an open-source, schema-driven backend-as-a-service (BaaS) and application server (1,800+ ★) written in Go. It instantly turns declarative JSON/YAML schemas into full JSON:API, GraphQL, and OAuth2 services with built-in asset storage, workflows, state machines, and real-time synchronization.

This 1-click verified deployment template provisions Daptin alongside a production-ready PostgreSQL database on Railway with automated backups, private mesh connectivity, and zero-ops management.

This deployment stack provisions an isolated application server and a dedicated relational database:

- **Daptin Application Server (`daptin`):** Runs `daptin/daptin:latest` on port `8080`, providing instant JSON:API and GraphQL endpoints, authentication, and state management.
- **Relational Database (`postgres`):** Backed by managed PostgreSQL for persistent relational data, user accounts, and schema state.
- **Persistent Asset Volume (`daptin-data`):** Preserves uploaded blobs, attachments, and generated assets across container redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| daptin | `daptin/daptin:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `POSTGRES_USER` | (secret) |
| `POSTGRES_PASSWORD` | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/daptin/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/daptin)
