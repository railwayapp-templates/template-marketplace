# Deploy Dossier v1 AI Job Search and Resume Tailor on Railway

Track job applications and generate tailored resumes and cover letters.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dossier-v1-ai-job-search-and-resume-tail)

## About

Dossier is an open-source (AGPL-3.0), self-hosted job search workspace: one career profile, a tailored resume and cover letter for each job, PDF export, and every application tracked from draft to offer. This community template runs the official Dossier 1.10.0 image with Postgres, a backup volume and a generated, hashed sign-in password.

Dossier is a single Next.js server for one person. It keeps your profile, applications, documents and history in PostgreSQL, prints PDFs with a bundled headless Chromium, and runs its nightly backups, job agent and AI task queue inside the same process, so it runs as exactly one instance. Hosting it well means a private database, a volume for backups, HTTPS, a long secret that encrypts saved API keys, and a sign-in password stored only as an argon2id hash. This template builds on the official image, waits for Postgres before migrating, runs the app without root, and turns a generated password into that hash on every boot, so you can sign in as soon as it is up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Dossier | [baranberkay96/dossier-railway](https://github.com/baranberkay96/dossier-railway) (branch: main) (root: /services/dossier) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB. |
| `TZ` | Dossier | UTC | Time zone for nightly backups (03:00) and the job agent, e.g. Europe/Berlin. |
| `PORT` | Dossier | 3000 | Port the Next.js server listens on. The public domain and the healthcheck use it. |
| `HOSTNAME` | Dossier | :: | Bind address. :: listens on IPv4 and IPv6 (Node is dual-stack). |
| `DATABASE_URL` | Dossier | - | Postgres on the private network. Migrations run on every boot. |
| `DOSSIER_AI_KEY` | Dossier | - | Optional API key for DOSSIER_AI_PROVIDER. Better: enter it in Settings, where it is stored encrypted. The app runs without one. |
| `DOSSIER_AI_URL` | Dossier | - | Optional base URL for an OpenAI-compatible server or Ollama, e.g. http://ollama.railway.internal:11434. |
| `DOSSIER_SECRET` | Dossier | (secret) | Signs sessions, encrypts API keys saved in Settings and salts the login hash. Keep it: changing it signs you out and makes saved keys unreadable. |
| `DOSSIER_VERSION` | Dossier | v1.10.0 | Tag of ghcr.io/aientech/dossier, passed to the build. Change and redeploy to upgrade; read the upgrade notes and back up first. |
| `DOSSIER_AI_MODEL` | Dossier | - | Optional default model. Empty: Dossier's default for Anthropic and Mistral; OpenAI-compatible and local providers need one here or in Settings. |
| `DOSSIER_DATA_DIR` | Dossier | /data | Nightly backups, pre-import backups and PDF zips. Must stay on the /data volume. |
| `DOSSIER_PASSWORD` | Dossier | (secret) | Optional. An argon2id hash from Dossier's hash-password tool. When set it is used instead of DOSSIER_LOGIN_PASSWORD, so you can delete the plain password. |
| `DOSSIER_TELEMETRY` | Dossier | - | Optional usage ping answer: on or off. Empty: Dossier asks once after sign-in and sends nothing before a yes. |
| `DOSSIER_PUBLIC_URL` | Dossier | - | Public HTTPS address, used for Google sign-in and the Claude connector. Change to https://{your-domain} when you add a custom domain. |
| `DOSSIER_AI_PROVIDER` | Dossier | - | Optional default AI provider: openai, anthropic, mistral, local or lmstudio. Empty: choose in Settings > AI provider (saved choices win). |
| `DOSSIER_JOBS_SOURCE` | Dossier | - | Optional default job source: adzuna, jsearch, freehire or off. Empty: Find jobs stays off until you pick one in Settings. |
| `DOSSIER_LOGIN_PASSWORD` | Dossier | (secret) | Your sign-in password, generated at deploy (min. 12 chars). Hashed with argon2id at boot; Dossier never sees it in plain text. Change and redeploy to rotate. |
| `DOSSIER_DB_WAIT_SECONDS` | Dossier | 300 | How long boot waits for Postgres before giving up (Railway then restarts the service). |
| `DOSSIER_JOBS_ARBEITSAGENTUR` | Dossier | off | off removes the unofficial Bundesagentur für Arbeit source, whose terms forbid automated access. on offers it behind an in-app warning. |
| `DOSSIER_BACKUP_RETENTION_DAYS` | Dossier | 14 | Days of nightly backups kept on the volume. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** dossier, job-search, resume, cover-letter, job-tracker · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/dossier-v1-ai-job-search-and-resume-tail)
