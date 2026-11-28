# Deploy Kaneo 2 Project Management (Postgres, S3 uploads) on Railway

Kanban, list and timeline project tracking with a pre-created admin.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kaneo-2-project-management-postgres-s3-u)

## About

Kaneo is an open-source project management tool with kanban boards, list and timeline views, time tracking, labels, comments and integrations. This template runs Kaneo 2.50 with PostgreSQL 18 and a Railway Bucket for task images and attachments, and creates your admin account before the site goes online.

Kaneo ships as one container: a Node.js API and an nginx server for the web app. The API applies its database migrations on start and keeps all data in PostgreSQL. Uploads go straight from the browser to S3-compatible storage through short-lived signed URLs; the bucket stays private and Kaneo checks access before serving a file.

On Railway the template adds a small start script. It creates the first admin from template variables while the public port is still closed, so nobody can claim a fresh instance before you. It also sets the Bucket's CORS rule for your domain, so uploads work without manual storage setup. Registration is closed by default; you add teammates yourself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kaneo | [baranberkay96/kaneo-railway](https://github.com/baranberkay96/kaneo-railway) (branch: main) (root: /services/kaneo) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Kaneo | 5173 | Port of Kaneo's web server (public domain target and healthcheck). |
| `S3_BUCKET` | Kaneo | - | Railway Bucket name. |
| `S3_REGION` | Kaneo | - | Railway Bucket region (used for signing). |
| `SMTP_FROM` | Kaneo | - | Optional sender, e.g. Kaneo <kaneo@example.com>. |
| `SMTP_HOST` | Kaneo | - | Optional SMTP server for invitations and password resets (outbound SMTP needs Railway Pro). |
| `SMTP_PORT` | Kaneo | - | Optional SMTP port, e.g. 587 or 465. |
| `SMTP_USER` | Kaneo | (secret) | Optional SMTP user. |
| `AUTH_SECRET` | Kaneo | (secret) | Protects sign-in sessions (32+ chars). Keep it stable; changing it signs everyone out. |
| `S3_ENDPOINT` | Kaneo | - | Railway Bucket S3 endpoint for task images and attachments (reached by the API and the browser). |
| `SMTP_SECURE` | Kaneo | - | Optional: true for implicit TLS (port 465). |
| `DATABASE_URL` | Kaneo | - | PostgreSQL connection over the private network. Kaneo applies its migrations on start. |
| `SMTP_PASSWORD` | Kaneo | (secret) | Optional SMTP password. |
| `S3_BUCKET_CORS` | Kaneo | true | Set the Bucket CORS rule for KANEO_CLIENT_URL on each start so browsers can upload. false = leave the rule alone. |
| `KANEO_ADMIN_NAME` | Kaneo | Admin | Display name of the first admin. |
| `KANEO_CLIENT_URL` | Kaneo | - | Public URL of Kaneo. Change it when you add a custom domain; the API URL is derived from it. |
| `S3_ACCESS_KEY_ID` | Kaneo | - | Railway Bucket access key. |
| `KANEO_ADMIN_EMAIL` | Kaneo | admin@example.com | E-mail (login) of the first admin, created on the first start before the site opens. Change it later in Settings. |
| `S3_FORCE_PATH_STYLE` | Kaneo | false | Railway Buckets use virtual-hosted-style URLs. |
| `DISABLE_REGISTRATION` | Kaneo | true | true = only invited people can create accounts. Set to false to let anyone with the URL sign up. |
| `KANEO_ADMIN_PASSWORD` | Kaneo | (secret) | Password of the first admin (8-128 chars). Generated; read it here to sign in. Used only on the first start. |
| `S3_SECRET_ACCESS_KEY` | Kaneo | (secret) | Railway Bucket secret key. |
| `DISABLE_EMAIL_OTP_SIGN_IN` | Kaneo | true | Keep password sign-in when you add SMTP (otherwise Kaneo switches to e-mailed codes). |
| `S3_MAX_IMAGE_UPLOAD_BYTES` | Kaneo | 10485760 | Largest upload (images and attachments) in bytes. Default 10 MiB. |
| `NOTIFICATION_SECRET_ENCRYPTION_KEY` | Kaneo | (secret) | Encrypts saved notification tokens and webhook signing secrets. Keep it stable. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** kaneo, project-management, kanban, jira-alternative, linear-alternative · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/kaneo-2-project-management-postgres-s3-u)
