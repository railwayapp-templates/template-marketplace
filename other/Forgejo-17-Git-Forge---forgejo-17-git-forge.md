# Deploy Forgejo 17 Git Forge on Railway

Self-hosted Git forge: repos, pull requests, issues, packages, SSH

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/forgejo-17-git-forge)

## About

Forgejo is a self-hosted software forge: Git hosting with pull requests, issues, wikis, code review, a package registry and CI integration, in one lightweight Go service. This community template runs Forgejo v17.0.2 with PostgreSQL 18, Git over HTTPS and SSH, Git LFS, and an administrator created for you on the first boot.

Forgejo needs one web service with persistent storage for repositories and a database. This template runs the official Forgejo container image (Forgejo plus OpenSSH), stores repositories, LFS objects, attachments and SSH host keys on a Railway volume, and keeps users, issues and pull requests in Postgres on the private network. The web installer is skipped: everything is configured from Railway variables, a secret key is generated at deploy, registration is closed, and the first administrator is created from variables once the server is healthy. SSH clone and push work through a Railway TCP proxy, and the clone URLs Forgejo shows already contain the proxy's host and port. Measured on Railway: about 0.25 GB of RAM for Forgejo and 0.13 GB for Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Forgejo | [baranberkay96/forgejo-railway](https://github.com/baranberkay96/forgejo-railway) (branch: main) (root: /services/forgejo) | TCP service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Forgejo | 3000 | Port Forgejo's web server listens on (Railway's healthcheck and domain use it). |
| `SSH_LISTEN_PORT` | Forgejo | 22 | Port the image's OpenSSH config is written with (keep 22, the TCP proxy target). |
| `FORGEJO_ADMIN_EMAIL` | Forgejo | admin@example.com | E-mail of the first administrator (change it later in your profile). |
| `FORGEJO__log__LEVEL` | Forgejo | Info | Log level (Trace, Debug, Info, Warn, Error). |
| `FORGEJO_ADMIN_PASSWORD` | Forgejo | (secret) | Password of the first administrator (at least 8 characters). Used only when no admin exists, or with FORGEJO_ADMIN_PASSWORD_RESET=true. |
| `FORGEJO_ADMIN_USERNAME` | Forgejo | (secret) | First administrator, created on the first boot. 'admin' is reserved by Forgejo; an invalid name falls back to forgejo-admin. |
| `FORGEJO__database__HOST` | Forgejo | - | Postgres host:port on the private network. |
| `FORGEJO__database__NAME` | Forgejo | - | Database name. |
| `FORGEJO__database__USER` | Forgejo | (secret) | Database user. |
| `FORGEJO__server__DOMAIN` | Forgejo | - | Public hostname. Change it (and ROOT_URL) when you add a custom domain. |
| `FORGEJO__mailer__ENABLED` | Forgejo | false | true + the FORGEJO__mailer__* settings to send e-mail (outbound SMTP needs Railway Pro; see README). |
| `FORGEJO__database__PASSWD` | Forgejo | - | Database password. |
| `FORGEJO__server__ROOT_URL` | Forgejo | - | Public URL used in links, clone URLs, OAuth and webhooks. |
| `FORGEJO__server__SSH_PORT` | Forgejo | - | Port shown in SSH clone URLs (Railway TCP proxy port). |
| `FORGEJO__DEFAULT__APP_NAME` | Forgejo | Forgejo | Instance name shown in the page title and e-mails. |
| `FORGEJO__database__DB_TYPE` | Forgejo | postgres | Database type. |
| `FORGEJO__server__HTTP_PORT` | Forgejo | 3000 | Port of the web server (keep equal to PORT). |
| `FORGEJO__database__SSL_MODE` | Forgejo | disable | Postgres TLS mode (private network traffic is already encrypted by Railway). |
| `FORGEJO__server__SSH_DOMAIN` | Forgejo | - | Host shown in SSH clone URLs (Railway TCP proxy). |
| `FORGEJO_ADMIN_PASSWORD_RESET` | Forgejo | (secret) | true = set the admin's password to FORGEJO_ADMIN_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `FORGEJO__database__DB_RETRIES` | Forgejo | 60 | Connection attempts at startup while Postgres boots (3 s apart). |
| `FORGEJO__security__SECRET_KEY` | Forgejo | (secret) | Encrypts 2FA secrets and other data in the database. Never change it after the first boot. |
| `FORGEJO__security__INSTALL_LOCK` | Forgejo | true | Skip the web installer: everything is configured from these variables. |
| `FORGEJO__server__SSH_LISTEN_PORT` | Forgejo | 22 | Port OpenSSH listens on inside the container (the TCP proxy targets 22). |
| `FORGEJO__server__LFS_START_SERVER` | Forgejo | true | Serve Git LFS (objects are stored on the volume). |
| `FORGEJO__repository__DEFAULT_BRANCH` | Forgejo | main | Default branch of new repositories. |
| `FORGEJO__service__REQUIRE_SIGNIN_VIEW` | Forgejo | false | true = visitors must sign in to see anything, including public repositories. |
| `FORGEJO__service__DISABLE_REGISTRATION` | Forgejo | true | true = only admins create accounts (Site administration > User accounts). false opens sign-up to anyone. |
| `FORGEJO__service__DEFAULT_KEEP_EMAIL_PRIVATE` | Forgejo | true | Hide e-mail addresses of new users by default. |
| `POSTGRES_DB` | Postgres | forgejo | Database created on the first boot (Forgejo's database). |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** forgejo, git, github-alternative, gitea, code-hosting · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/forgejo-17-git-forge)
