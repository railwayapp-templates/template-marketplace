# Deploy opensign-railway-creator on Railway

Self-host OpenSign e-signing on Railway - signing works without SMTP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opensign-railway-creator)

## About

This template provisions three services on Railway. The Server runs OpenSign's Parse Server (Node 22) with LibreOffice bundled for DOCX to PDF conversion — give it at least 1 GB of RAM; signature application and conversions are memory-hungry. Documents and uploads persist on a volume mounted at /usr/src/app/files/files on the Server; MongoDB persists on its own volume. On first boot the Server runs database migrations before it starts listening, so the first deploy can take a few minutes. Both app services expose healthcheck endpoints (/health on the Client, /app/health on the Server) and Railway restarts them automatically if they crash. Existing OpenSign templates on the marketplace show small deploy counts (1 and 7 deploys at publish time); this template differentiates with digest-pinned images, zero required variables, working signing on first boot, and verified volume persistence.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Client | `opensign/opensign@sha256:c341e31f8946b22340fd79a0daa5b8b94cf9a39ba5021331d16728b08a7dc5bf` | Web service |
| Server | `opensign/opensignserver@sha256:674fa8393122cb550d5c2fa4ddae5e13989387f27d63db98e6c23272849a551e` | Web service |
| MongoDB | `mongo:8.0@sha256:b9924c330a8bbc5800fe9c69f04a84e221eca7b28fd049a0354147d9908fa142` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `MONGOPASSWORD` | (secret) |
| `MONGO_INITDB_ROOT_PASSWORD` | (secret) |
| `MONGO_INITDB_ROOT_USERNAME` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'export USE_LOCAL=true PASS_PHRASE=opensign PFX_BASE64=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 && exec npm start'`
- **Healthcheck:** `/app/health`
- **Volume:** `/usr/src/app/files/files`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/opensign-railway-creator)
