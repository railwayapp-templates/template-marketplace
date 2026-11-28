# Deploy meshcentral-mongodb on Railway

Self-hosted device management: remote desktop, terminal, files, inventory

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/meshcentral-mongodb)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/meshcentral-mongodb)

MeshCentral is an open-source remote device management platform: drive remote desktop sessions, terminals, file transfers, and full device inventory from the browser, over HTTPS, with agents for Windows, Linux, and macOS. This template deploys **MeshCentral 1.3.1** (the official Docker image, digest-pinned) with a dedicated **MongoDB 7 database**, and it deploys **with zero prompts** — every variable carries a per-deployment default, including the generated administrator password, so one click lands a working, seeded, persistent server.

Note: other MeshCentral Railway templates run on the embedded NeDB database, which upstream effectively deprecates; the MeshCentral maintainer recommends MongoDB for production-shaped deployments. That database tier, plus the zero-prompt setup and persistent file-transfer/recordings storage, is what this template adds.

MeshCentral is self-hosted by design: your device management data — inventory, users, session recordings — stays in your own deployment (here, a MongoDB database and a persistent Railway volume you control). Hosting it on Railway gives you a managed always-on server with automatic TLS, private networking between the app and its database, and per-deployment secrets, without exposing the database itself to the internet. The template uses the official upstream Docker image pinned to release 1.3.1 by digest, so upgrades are a conscious choice, not a surprise.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:7` | Database |
| MeshCentral | [lNamelessl/meshcentral-railway-template](https://github.com/lNamelessl/meshcentral-railway-template) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) |
| `ADMIN_PASSWORD` | MeshCentral | (secret) |

## Configuration

- **Volume:** `/data/db`
- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/meshcentral/meshcentral-data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/meshcentral-mongodb)
