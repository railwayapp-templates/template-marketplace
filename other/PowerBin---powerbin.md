# Deploy PowerBin on Railway

Private, E2EE, cross-platform and network resilient snippet sharing tool.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/powerbin)

## About

PowerBin is a self-hosted app for sharing end-to-end encrypted text. It's like PasteBin, but cooler.

Send snippets between paired devices, save text across your own devices, or create a one-use link for someone else. It even has a CLI client.

Built with Native Shell, PowerSync, and Postgres, it includes a browser app and supports separately built native clients.

This template deploys three services using prebuilt container images: the PowerBin API and browser app, PowerSync, and one shared Postgres database for application data and sync storage. Railway provides persistent volumes and public HTTPS endpoints while keeping Postgres private. PowerSync uses its own schema and storage role, and the replication publication lists only the devices and items tables.

After deployment, open PowerBin and initialize your first device using the generated `BOOTSTRAP_TOKEN` from the PowerBin service’s Variables tab. Pair additional devices through an existing device. Credentials are generated automatically, and the application’s signing key persists on a volume. Browser use requires no local build tools; native clients are built separately.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| powerbin | `ghcr.io/kobiebotha/powerbin:latest` | Web service |
| postgres | `ghcr.io/kobiebotha/powerbin-postgres:latest` | Database |
| powersync | `ghcr.io/kobiebotha/powerbin-powersync:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | powerbin | :: | Listen on IPv6 and IPv4 for Railway private networking |
| `PORT` | powerbin | 8080 | PowerBin API and browser app HTTP port |
| `API_ORIGIN` | powerbin | - | Public PowerBin origin and session JWT issuer; pin to the current literal HTTPS URL before adding custom domains |
| `DATABASE_URL` | powerbin | - | Private source database connection using the restricted application role |
| `POWERSYNC_URL` | powerbin | - | Public HTTPS endpoint used by PowerSync clients |
| `ALLOWED_ORIGINS` | powerbin | - | Additional trusted cross-origin frontends, comma-separated HTTPS origins with no spaces or trailing slashes; older images also require custom domains here; redeploy after changes |
| `BOOTSTRAP_TOKEN` | powerbin | (secret) | Retrieve this generated token from Railway variables to initialize the first PowerBin device |
| `TRUST_PROXY_HEADER` | powerbin | x-real-ip | Trust Railway's overwritten client IP and HTTPS headers; expose PowerBin only through Railway's edge |
| `JWT_PRIVATE_JWK_FILE` | powerbin | /data/signing-key.json | Generate and preserve the private signing key on the mounted volume |
| `POSTGRES_DB` | postgres | powerbin | Database initialized on a fresh volume |
| `DATABASE_URL` | postgres | - | Private database administration URL |
| `POSTGRES_USER` | postgres | (secret) | Database initialization user |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated database password |
| `POWERBIN_APP_PASSWORD` | postgres | (secret) | Generated password for the restricted PowerBin application role |
| `POWERBIN_STORAGE_PASSWORD` | postgres | (secret) | Generated password for the PowerSync storage role in the shared database |
| `POWERBIN_REPLICATION_PASSWORD` | postgres | (secret) | Generated password for the PowerSync replication role |
| `PORT` | powersync | 8080 | PowerSync HTTP port |
| `PS_JWKS_URI` | powersync | - | PowerBin public signing keys over the private network |
| `PS_ADMIN_TOKEN` | powersync | (secret) | Generated PowerSync administration API token |
| `PS_DATA_SOURCE_URI` | powersync | - | Private source database connection using the replication role |
| `PS_STORAGE_SOURCE_URI` | powersync | - | Private PowerSync storage connection to the shared application database using a separate role and schema |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/probes/startup`

**Category:** Other

[View on Railway →](https://railway.com/deploy/powerbin)
