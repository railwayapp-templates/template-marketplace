# Deploy Strapi 5 Headless CMS (Postgres, S3 Bucket) on Railway

Headless CMS with REST API, admin panel and media in a Railway Bucket.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/strapi-5-headless-cms-postgres-s3-bucket)

## About

Strapi is an open-source headless CMS: you model content types, editors manage content in the admin panel, and your apps read it through a REST API. This community template runs a Strapi 5 project with Postgres 18 on Railway, stores the media library in a Railway Bucket and creates the first super admin for you.

A Strapi deployment is a Node.js project (your content types live in its code), a database and somewhere to keep uploaded files. This template builds a plain Strapi 5 JavaScript project from its own repository folder, connects it to Postgres over Railway's private network and points Strapi's official AWS S3 upload provider at a private Railway Bucket, so the Strapi service keeps no files and survives redeploys. The admin panel is compiled during the build. On the first start Strapi creates the super admin from the template variables before the server opens, so the "create the first administrator" page is never open to visitors.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Strapi | [baranberkay96/strapi-railway](https://github.com/baranberkay96/strapi-railway) (branch: main) (root: /services/strapi) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Strapi. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `HOST` | Strapi | :: | Listen address. :: accepts IPv4 and IPv6 (Railway private network). |
| `PORT` | Strapi | 1337 | HTTP port of the Strapi API and admin panel (domain target and healthcheck). |
| `APP_KEYS` | Strapi | - | Session keys (comma-separated). Generated. |
| `S3_BUCKET` | Strapi | - | Railway Bucket name. |
| `S3_REGION` | Strapi | - | Railway Bucket region. |
| `JWT_SECRET` | Strapi | (secret) | Signs end-user (Users & Permissions) tokens. |
| `PUBLIC_URL` | Strapi | - | Public URL of Strapi (admin links, e-mails). Change it when you add a custom domain. |
| `ADMIN_EMAIL` | Strapi | admin@example.com | E-mail (login) of the first super admin, created on the first start. Change it before deploying or later in the admin panel. |
| `S3_ENDPOINT` | Strapi | - | Railway Bucket S3 endpoint. |
| `DATABASE_SSL` | Strapi | false | Traffic stays on Railway's private network. |
| `DATABASE_URL` | Strapi | - | Postgres on the private network. Tables are created and migrated on start. |
| `ADMIN_PASSWORD` | Strapi | (secret) | Password of the first super admin (8-72 bytes, upper and lower case and a digit). Generated; read it here to log in. |
| `API_TOKEN_SALT` | Strapi | (secret) | Salt for API tokens. Changing it invalidates existing API tokens. |
| `ENCRYPTION_KEY` | Strapi | - | Encrypts API tokens so they can be shown again in the admin panel. |
| `ADMIN_FIRSTNAME` | Strapi | Admin | First name of the first super admin. |
| `ADMIN_JWT_SECRET` | Strapi | (secret) | Signs admin panel sessions. Changing it signs admins out. |
| `S3_ACCESS_KEY_ID` | Strapi | - | Railway Bucket access key (media library). |
| `TRANSFER_TOKEN_SALT` | Strapi | (secret) | Salt for data transfer tokens. |
| `RESET_ADMIN_PASSWORD` | Strapi | (secret) | true = on the next start, set the password of ADMIN_EMAIL to ADMIN_PASSWORD. Set back to false afterwards. |
| `S3_SECRET_ACCESS_KEY` | Strapi | (secret) | Railway Bucket secret key. |
| `S3_SIGNED_URL_EXPIRES` | Strapi | 900 | Lifetime in seconds of the signed media URLs Strapi returns (the Bucket is private). |
| `STRAPI_TELEMETRY_DISABLED` | Strapi | true | No usage data is sent to Strapi. |
| `STRAPI_DISABLE_UPDATE_NOTIFICATION` | Strapi | true | No update check on start. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/_health`
- **Networking:** Public domain with automatic HTTPS

**Category:** CMS · **Tags:** strapi, headless-cms, cms, rest-api, postgres · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/strapi-5-headless-cms-postgres-s3-bucket)
