# Deploy DocuSeal 3 Document Signing (Postgres) on Railway

Self-hosted e-signature: PDF forms, signing links, audit log. Postgres.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docuseal-3-document-signing-postgres)

## About

DocuSeal is an open-source platform for creating fillable PDF forms and collecting electronic signatures. This community template runs the official DocuSeal 3 image with PostgreSQL, a persistent volume for documents, a pinned version and an admin account created for you before the instance goes public.

DocuSeal is a Ruby on Rails app that runs its web server, background jobs and a small Redis in one container. It needs a database, a stable `SECRET_KEY_BASE` (it encrypts settings and the signing certificate) and persistent storage for uploaded and signed documents. A fresh DocuSeal shows a setup page where the first visitor creates the admin account; on a public URL anyone could get there first. This template completes that setup on a private loopback port during the first start, with a generated password, and only then opens the public port. Documents stay on a Railway volume across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| DocuSeal | [baranberkay96/docuseal-railway](https://github.com/baranberkay96/docuseal-railway) (branch: main) (root: /services/docuseal) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to the Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to the database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to the database (generated). |
| `PORT` | DocuSeal | 3000 | HTTP port of DocuSeal (public domain target and healthcheck). |
| `FORCE_SSL` | DocuSeal | true | HTTPS-only cookies and HSTS behind Railway's TLS proxy. |
| `DATABASE_URL` | DocuSeal | - | PostgreSQL over the private network. Tables are migrated on start. |
| `SECRET_KEY_BASE` | DocuSeal | (secret) | Signs sessions and encrypts stored settings and signing keys. Keep it: changing it locks you out of encrypted data. |
| `DOCUSEAL_APP_URL` | DocuSeal | - | Base URL for signing links, set on the first start. Later changes: Settings > Account. |
| `DOCUSEAL_ADMIN_EMAIL` | DocuSeal | admin@example.com | Login e-mail of the admin created on the first start. Change it here before deploying or later in your profile. |
| `DOCUSEAL_COMPANY_NAME` | DocuSeal | DocuSeal | Account (company) name shown to signers, set on the first start. |
| `DOCUSEAL_ADMIN_PASSWORD` | DocuSeal | (secret) | Admin password (8-128 chars), set on the first start. Generated; read it here to log in. |
| `DOCUSEAL_RESET_ADMIN_PASSWORD` | DocuSeal | (secret) | true = on the next start, set the admin password to DOCUSEAL_ADMIN_PASSWORD and unlock it. Then set back to false. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/docuseal`

**Category:** Other · **Tags:** docuseal, e-signature, document-signing, docusign-alternative, pdf · **Languages:** Shell, Ruby, Dockerfile

[View on Railway →](https://railway.com/deploy/docuseal-3-document-signing-postgres)
