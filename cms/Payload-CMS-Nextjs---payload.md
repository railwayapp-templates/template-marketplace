# Deploy Payload CMS + Next.js on Railway

Payload 3 CMS on Next.js 16 with Postgres and S3 media bucket

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/payload)

## About

Payload is an open-source, TypeScript-first headless CMS that runs inside your Next.js app. This template gives you Payload 3 on Next.js 16 with Postgres and an S3-compatible bucket for media: developers build the pages in code, editors change text and images in the admin at /admin.

One click creates three services: the Next.js app with Payload built in, a Postgres database and a Railway Bucket for uploads, already wired together. The app builds from a public GitHub starter; PAYLOAD_SECRET and the database password are generated for you. Database migrations run on every deploy, so schema changes ship with a git push. Pages on Railway preview domains are noindex by default; only the domain you set as SITE_URL is indexed. After the first deploy, open /admin and create your first user. To build your own site, copy the starter repo and point the app service at your copy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| payload-railway | [web-bvdo/payload-railway](https://github.com/web-bvdo/payload-railway) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `S3_BUCKET` | payload-railway | - | Railway Bucket name for media uploads |
| `S3_REGION` | payload-railway | - | Railway Bucket region |
| `S3_ENDPOINT` | payload-railway | - | Railway Bucket S3 endpoint |
| `DATABASE_URI` | payload-railway | - | Postgres connection string for Payload |
| `PAYLOAD_SECRET` | payload-railway | (secret) | Signs Payload sessions and tokens (generated). Never share it |
| `S3_ACCESS_KEY_ID` | payload-railway | - | Railway Bucket access key |
| `S3_SECRET_ACCESS_KEY` | payload-railway | (secret) | Railway Bucket secret key |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** TypeScript, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/payload)
