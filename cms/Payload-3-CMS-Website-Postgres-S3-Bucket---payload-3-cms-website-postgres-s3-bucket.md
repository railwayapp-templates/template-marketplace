# Deploy Payload 3 CMS Website (Postgres, S3 Bucket) on Railway

Payload 3 + Next.js website: pages, posts, forms, SEO, media in a Bucket.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/payload-3-cms-website-postgres-s3-bucket)

## About

Payload is an open-source, TypeScript-first headless CMS and application framework that runs inside Next.js. This community template deploys Payload 3 with its official website starter (pages, posts, forms, SEO, search, redirects) on Postgres 18, stores media in a Railway Bucket and creates the first admin for you.

Payload 3 is a Next.js app: the admin panel, the REST and GraphQL APIs and your website are served by one Node.js process. It needs a database and storage for uploads. This template builds Payload's website starter as a standalone Next.js server, connects it to Postgres over Railway's private network, applies the bundled database migrations on start and keeps uploaded media in a private Railway Bucket through Payload's S3 storage adapter, which serves files through Payload's own access control. The first admin is created from the template variables before Payload serves any request, so the "create first user" page is never open to visitors.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Payload | [baranberkay96/payload-railway](https://github.com/baranberkay96/payload-railway) (branch: main) (root: /services/payload) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Payload | 3000 | HTTP port of the website, admin panel and API (domain target and healthcheck). |
| `S3_BUCKET` | Payload | - | Railway Bucket name. |
| `S3_REGION` | Payload | - | Railway Bucket region. |
| `ADMIN_NAME` | Payload | Admin | Display name of the first admin. |
| `SERVER_URL` | Payload | - | Public URL read by the server at runtime (follows NEXT_PUBLIC_SERVER_URL). |
| `ADMIN_EMAIL` | Payload | admin@example.com | E-mail (login) of the first admin, created on the first start. Change it before deploying or later in the admin panel. |
| `CRON_SECRET` | Payload | (secret) | Bearer token for running Payload jobs from an external scheduler. |
| `S3_ENDPOINT` | Payload | - | Railway Bucket S3 endpoint. |
| `DATABASE_URL` | Payload | - | Postgres on the private network. The bundled migrations run on start. |
| `ADMIN_PASSWORD` | Payload | (secret) | Password of the first admin (12-128 characters). Generated; read it here to log in. |
| `PAYLOAD_SECRET` | Payload | (secret) | Signs Payload sessions and tokens. Changing it signs everyone out. |
| `PREVIEW_SECRET` | Payload | (secret) | Protects draft preview links. |
| `S3_ACCESS_KEY_ID` | Payload | - | Railway Bucket access key (media uploads). |
| `RESET_ADMIN_PASSWORD` | Payload | (secret) | true = on the next start, set the password of ADMIN_EMAIL to ADMIN_PASSWORD. Set back to false afterwards. |
| `S3_SECRET_ACCESS_KEY` | Payload | (secret) | Railway Bucket secret key. |
| `NEXT_PUBLIC_SERVER_URL` | Payload | - | Public URL (links, SEO, CORS). Compiled into the browser bundle at build time; after adding a custom domain, change it and deploy the latest commit. |
| `NEXT_TELEMETRY_DISABLED` | Payload | 1 | No Next.js telemetry. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Payload. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Tags:** payload, payloadcms, headless-cms, nextjs, website · **Languages:** TypeScript, JavaScript, CSS, Dockerfile, Shell, SCSS

[View on Railway →](https://railway.com/deploy/payload-3-cms-website-postgres-s3-bucket)
