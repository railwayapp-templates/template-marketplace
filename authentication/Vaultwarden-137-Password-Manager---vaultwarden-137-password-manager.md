# Deploy Vaultwarden 1.37 Password Manager on Railway

Bitwarden-compatible password vault with Postgres and encrypted backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vaultwarden-137-password-manager)

## About

Vaultwarden is a lightweight, self-hosted password manager server written in Rust that works with the Bitwarden apps, browser extensions and CLI. This community template runs Vaultwarden 1.37.5 with PostgreSQL 18, invitation-only sign-up, a hashed admin token, and a daily encrypted backup of the whole vault to a Railway Bucket.

A password vault needs a reliable database, persistent file storage for attachments, HTTPS, and backups you can actually restore. This template runs Vaultwarden on Railway with Postgres on the private network and a volume for attachments, Sends and the server's signing key. Public sign-up is off: you invite people from the admin panel. The admin token from the Railway variables is turned into an argon2id hash before Vaultwarden starts. Every night the service dumps the database, packs it with the volume, encrypts the archive with GnuPG (AES-256) and uploads it to a Railway Bucket, verifies it, and prunes old runs. A restore is one variable away. Measured on Railway: about 0.04 GB of RAM for Vaultwarden and 0.1 GB for Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Vaultwarden | [baranberkay96/vaultwarden-railway](https://github.com/baranberkay96/vaultwarden-railway) (branch: main) (root: /services/vaultwarden) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | vaultwarden | Database created on the first boot (Vaultwarden's database). |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |
| `PORT` | Vaultwarden | 8080 | Port Railway's healthcheck and domain use (keep equal to ROCKET_PORT). |
| `DOMAIN` | Vaultwarden | - | Public URL of the vault (used in e-mails, WebAuthn/passkeys and attachments). Update it when you add a custom domain. |
| `LOG_LEVEL` | Vaultwarden | info | Log level (error, warn, info, debug). |
| `SMTP_FROM` | Vaultwarden | - | Optional sender address for e-mails (e.g. vault@example.com). |
| `SMTP_HOST` | Vaultwarden | - | Optional SMTP server for invitations, 2FA e-mail and alerts. Outbound SMTP needs Railway Pro (see README). |
| `SMTP_PORT` | Vaultwarden | 587 | SMTP port. |
| `ADMIN_TOKEN` | Vaultwarden | (secret) | Password of the /admin panel. Hashed with argon2id at boot; an argon2 PHC string ($argon2id$...) is also accepted. Empty or < 12 chars disables /admin. |
| `BACKUP_TIME` | Vaultwarden | 03:15 | Time of the daily backup, HH:MM in UTC. |
| `ROCKET_PORT` | Vaultwarden | 8080 | Port Vaultwarden listens on. |
| `DATABASE_URL` | Vaultwarden | - | Postgres connection URL on the private network. |
| `PUSH_ENABLED` | Vaultwarden | false | true + PUSH_INSTALLATION_ID/KEY from bitwarden.com/host for mobile push sync. |
| `BACKUP_PREFIX` | Vaultwarden | vaultwarden | Folder in the bucket; each run writes {prefix}/{UTC timestamp}/vaultwarden.tar.gpg and MANIFEST.txt. |
| `SMTP_PASSWORD` | Vaultwarden | (secret) | Optional SMTP password. |
| `SMTP_SECURITY` | Vaultwarden | starttls | starttls, force_tls or off. |
| `SMTP_USERNAME` | Vaultwarden | (secret) | Optional SMTP user name. |
| `BACKUP_ENABLED` | Vaultwarden | true | Daily encrypted backup of the database and /data to the Railway Bucket. |
| `SIGNUPS_VERIFY` | Vaultwarden | false | Require e-mail verification before login (needs SMTP). |
| `BACKUP_KEEP_MIN` | Vaultwarden | 3 | Always keep at least this many complete runs, whatever their age. |
| `BACKUP_ON_START` | Vaultwarden | false | true = also run a backup about one minute after each boot (handy to test the backup). |
| `SIGNUPS_ALLOWED` | Vaultwarden | false | false = only invited e-mails can create accounts (invite them in /admin). true opens sign-up to anyone who finds the URL. |
| `BACKUP_S3_BUCKET` | Vaultwarden | - | Railway Bucket that stores the backups. |
| `BACKUP_S3_REGION` | Vaultwarden | - | Bucket region. |
| `BACKUP_RESTORE_RUN` | Vaultwarden | - | One-shot restore at boot: latest or a run folder (e.g. 20261120T031500Z). Replaces the database and /data. Needs BACKUP_RESTORE_CONFIRM. |
| `BACKUP_S3_ENDPOINT` | Vaultwarden | - | Bucket S3 endpoint. |
| `DATABASE_MAX_CONNS` | Vaultwarden | 10 | Maximum Postgres connections. |
| `SHOW_PASSWORD_HINT` | Vaultwarden | (secret) | Never show password hints on the login page. |
| `INVITATIONS_ALLOWED` | Vaultwarden | true | Let admins and organization owners invite users. Without SMTP, invited people register on the start page with the invited e-mail. |
| `PUSH_INSTALLATION_ID` | Vaultwarden | - | Optional: installation id from https://bitwarden.com/host. |
| `BACKUP_RETENTION_DAYS` | Vaultwarden | 30 | Delete complete runs older than this many days. |
| `DB_CONNECTION_RETRIES` | Vaultwarden | 0 | 0 = keep retrying the database at startup while Postgres boots. |
| `PUSH_INSTALLATION_KEY` | Vaultwarden | - | Optional: installation key from https://bitwarden.com/host. |
| `BACKUP_RESTORE_CONFIRM` | Vaultwarden | - | Must equal BACKUP_RESTORE_RUN to confirm the restore. Clear both afterwards. |
| `BACKUP_S3_ACCESS_KEY_ID` | Vaultwarden | - | Bucket access key. |
| `SIGNUPS_DOMAINS_WHITELIST` | Vaultwarden | - | Optional: comma-separated e-mail domains that may sign up without an invitation (e.g. example.com). |
| `BACKUP_S3_SECRET_ACCESS_KEY` | Vaultwarden | (secret) | Bucket secret key. |
| `BACKUP_ENCRYPTION_PASSPHRASE` | Vaultwarden | - | gpg passphrase of the backups (AES-256). Keep a copy outside Railway: without it the backups cannot be decrypted. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/alive`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Authentication · **Tags:** vaultwarden, password-manager, bitwarden-compatible, self-hosted, backups · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/vaultwarden-137-password-manager)
