# Deploy AstralBeam on Railway

Self-host AstralBeam with PostgreSQL 18 and private object storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/astralbeam)

## About

AstralBeam adds an embeddable AI assistant to your application. This template provisions the Platform, PostgreSQL 18, and a private Railway object-storage bucket. It generates infrastructure credentials and connects the resources for you. After deployment, complete operator setup, invite the owner, and connect your organization's model providers.

**Draft status:** Infrastructure deployment has succeeded, but the current Platform image's `/configure` page needs a Railway HTTPS-ingress compatibility fix. Replica scaling and workflow recovery during deployment replacement are not yet validated. Keep this template unpublished and use it only for evaluation until those checks pass.

The template uses the official Platform image pinned to version `0.23.7`, Railway's PostgreSQL 18 image with persistent storage and daily backups configured, and a private Railway bucket for files. Platform receives the database and bucket credentials through reference variables. The database is not exposed through a public TCP proxy. A pre-deploy command applies database migrations, and the deployment healthcheck calls `/api/status` on port 3000. The application service has one replica and no persistent application volume. Its data lives in PostgreSQL and the bucket. Infrastructure, model-provider, email, and optional sandbox usage are billed by their respective providers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Platform | `ghcr.io/astralbeamai/astralbeam-platform` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | Platform | 0.0.0.0 | HTTP bind address used by the container. Leave as 0.0.0.0. |
| `PORT` | Platform | 3000 | HTTP port used by Platform, the public domain, and Railway healthchecks. Leave as 3000. |
| `S3_BUCKET` | Platform | - | Private S3 bucket name supplied by Files. Leave this reference unchanged. |
| `S3_REGION` | Platform | - | S3 signing region supplied by Files. Leave this reference unchanged. |
| `S3_ENDPOINT` | Platform | - | HTTPS S3 endpoint supplied by Files. Used by the server and signed browser downloads. |
| `TRUST_PROXY` | Platform | true | Trust Railway's HTTPS edge headers for initial setup. Keep origin access restricted to trusted Railway services. |
| `APP_BASE_URL` | Platform | - | Public HTTPS origin supplied by Railway. Update this if you attach a custom domain. |
| `DATABASE_URL` | Platform | - | Private PostgreSQL connection supplied by the Postgres service. Leave this reference unchanged. |
| `S3_PATH_STYLE` | Platform | false | Use virtual-hosted addressing for newly created Railway buckets. Leave as false. |
| `S3_ACCESS_KEY_ID` | Platform | - | S3 access key supplied by Files. Independent of any email or model credentials. |
| `CLIENT_IP_HEADERS` | Platform | x-real-ip | Client IP header supplied by Railway's HTTP edge. Leave as x-real-ip. |
| `CLUSTER_RUNNER_HOST` | Platform | auto | Discover this replica's private IP for cluster communication. Set an explicit private IP if discovery is ambiguous. |
| `S3_SECRET_ACCESS_KEY` | Platform | (secret) | S3 secret supplied by Files. Leave this reference unchanged. |
| `DATABASE_ENCRYPTION_KEY` | Platform | - | Generated once per deployment. Used for encryption and operator sign-in at /configure. Preserve and back up this key. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/astralbeam)
