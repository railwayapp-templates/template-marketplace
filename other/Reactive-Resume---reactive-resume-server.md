# Deploy Reactive Resume on Railway

Reactive Resume v6 resume builder + Postgres, your account set at boot.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/reactive-resume-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/reactive-resume-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=reactive-resume)

[Reactive Resume](https://github.com/reactive-resume/reactive-resume) is a free and open-source resume builder: write your resume in a live editor, pick from a dozen templates, export a PDF, share it on a public link, and keep cover letters and job applications next to it, with an optional AI assistant on your own provider key. This template runs Reactive Resume v6 (the official image, pinned to a release) with its own Postgres, keeps your uploads on a Railway volume, and creates your account for you on the first boot, with public sign-up closed.

- **Yours from the first second.** A fresh Reactive Resume lets anyone who finds the address create an account. Here your account is created from `REACTIVE_RESUME_ADMIN_EMAIL` and the generated `REACTIVE_RESUME_ADMIN_PASSWORD` on a port only the container itself can reach, before the public one opens, and sign-up stays closed (`FLAG_DISABLE_SIGNUPS=true`).
- **Two services.** Reactive Resume (web app, API and PDF rendering in one Node.js process) and Postgres for accounts, resumes, cover letters and applications. Uploaded pictures are kept on a volume at `/app/data`. No Chromium or printer service is needed: v6 renders PDFs itself.
- **Secrets generated.** The session secret and the key that encrypts saved AI provider keys are generated at deploy.
- **A clear page instead of a crash loop.** If a secret is too short, the address or database is missing, the volume isn't attached or the service has too little memory, the service shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Reactive Resume | [two-workspaces/reactive-resume](https://github.com/two-workspaces/reactive-resume) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Reactive Resume | 3000 | Port Reactive Resume listens on; leave it at 3000. |
| `APP_URL` | Reactive Resume | - | Public address of the app, with https://. On a custom domain, set it to https://your.domain and redeploy, or sign-in won't stick. |
| `AUTH_SECRET` | Reactive Resume | (secret) | Signs sessions (64 hex characters). Generated; changing it signs everyone out. |
| `DATABASE_URL` | Reactive Resume | - | Connection string of the bundled Postgres; leave as is. |
| `ENCRYPTION_SECRET` | Reactive Resume | (secret) | Encrypts saved AI provider keys (64 hex characters). Generated; changing it loses saved keys. |
| `FLAG_DISABLE_SIGNUPS` | Reactive Resume | true | Public sign-up stays closed, so only your account exists. Set false to let anyone with the link create an account. |
| `REACTIVE_RESUME_ADMIN_NAME` | Reactive Resume | Owner | Display name of your account, set on the first boot; change it in Settings. |
| `REACTIVE_RESUME_ADMIN_EMAIL` | Reactive Resume | owner@example.com | Email you sign in with. Your account is created from it on the first boot only. |
| `REACTIVE_RESUME_ADMIN_PASSWORD` | Reactive Resume | (secret) | Password of your account (12-64 characters), used on the first boot only: change it in Settings afterwards. |
| `POSTGRES_DB` | Postgres | reactive_resume | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/reactive-resume-server)
