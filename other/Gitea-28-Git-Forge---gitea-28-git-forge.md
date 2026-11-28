# Deploy Gitea 28 Git Forge on Railway

Self-hosted Git service: repos, pull requests, issues, packages, SSH

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gitea-28-git-forge)

## About

Gitea is a lightweight, self-hosted Git service: repositories with pull requests, issues, wikis, code review, a package registry and built-in Actions, in one Go binary. This community template runs Gitea v28.4.0 with PostgreSQL 18, Git over HTTPS and SSH, Git LFS, and an administrator created for you on the first boot.

Gitea needs one web service with persistent storage for repositories and a database. This template runs the official Gitea container image (Gitea plus OpenSSH), stores repositories, LFS objects, attachments and SSH host keys on a Railway volume, and keeps users, issues and pull requests in Postgres on the private network. The web installer is skipped: everything is configured from Railway variables, a secret key is generated at deploy, registration is closed, and the first administrator is created from variables once the server is healthy. SSH clone and push work through a Railway TCP proxy, and the clone URLs Gitea shows already contain the proxy's host and port. Measured on Railway: about 0.23 GB of RAM for Gitea and 0.13 GB for Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gitea | [baranberkay96/gitea-railway](https://github.com/baranberkay96/gitea-railway) (branch: main) (root: /services/gitea) | TCP service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gitea | 3000 | Port Gitea's web server listens on (Railway's healthcheck and domain use it). |
| `SSH_LISTEN_PORT` | Gitea | 22 | Port the image's OpenSSH config is written with (keep 22, the TCP proxy target). |
| `GITEA_ADMIN_EMAIL` | Gitea | admin@example.com | E-mail of the first administrator (change it later in your profile). |
| `GITEA__log__LEVEL` | Gitea | Info | Log level (Trace, Debug, Info, Warn, Error). |
| `GITEA_ADMIN_PASSWORD` | Gitea | (secret) | Password of the first administrator (at least 8 characters). Used only when no admin exists, or with GITEA_ADMIN_PASSWORD_RESET=true. |
| `GITEA_ADMIN_USERNAME` | Gitea | (secret) | First administrator, created on the first boot. An invalid or reserved name falls back to gitea-admin. |
| `GITEA__database__HOST` | Gitea | - | Postgres host:port on the private network. |
| `GITEA__database__NAME` | Gitea | - | Database name. |
| `GITEA__database__USER` | Gitea | (secret) | Database user. |
| `GITEA__server__DOMAIN` | Gitea | - | Public hostname. Change it (and ROOT_URL) when you add a custom domain. |
| `GITEA__mailer__ENABLED` | Gitea | false | true + the GITEA__mailer__* settings to send e-mail (outbound SMTP needs Railway Pro; see README). |
| `GITEA__database__PASSWD` | Gitea | - | Database password. |
| `GITEA__server__ROOT_URL` | Gitea | - | Public URL used in links, clone URLs, OAuth and webhooks. |
| `GITEA__server__SSH_PORT` | Gitea | - | Port shown in SSH clone URLs (Railway TCP proxy port). |
| `GITEA__DEFAULT__APP_NAME` | Gitea | Gitea | Instance name shown in the page title and e-mails. |
| `GITEA__database__DB_TYPE` | Gitea | postgres | Database type. |
| `GITEA__server__HTTP_PORT` | Gitea | 3000 | Port of the web server (keep equal to PORT). |
| `GITEA__database__SSL_MODE` | Gitea | disable | Postgres TLS mode (private network traffic is already encrypted by Railway). |
| `GITEA__server__SSH_DOMAIN` | Gitea | - | Host shown in SSH clone URLs (Railway TCP proxy). |
| `GITEA_ADMIN_PASSWORD_RESET` | Gitea | (secret) | true = set the admin's password to GITEA_ADMIN_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `GITEA__database__DB_RETRIES` | Gitea | 60 | Connection attempts at startup while Postgres boots (3 s apart). |
| `GITEA__security__SECRET_KEY` | Gitea | (secret) | Encrypts 2FA secrets and other data in the database. Never change it after the first boot. |
| `GITEA__security__INSTALL_LOCK` | Gitea | true | Skip the web installer: everything is configured from these variables. |
| `GITEA__server__SSH_LISTEN_PORT` | Gitea | 22 | Port OpenSSH listens on inside the container (the TCP proxy targets 22). |
| `GITEA__server__LFS_START_SERVER` | Gitea | true | Serve Git LFS (objects are stored on the volume). |
| `GITEA__repository__DEFAULT_BRANCH` | Gitea | main | Default branch of new repositories. |
| `GITEA__service__REQUIRE_SIGNIN_VIEW` | Gitea | false | true = visitors must sign in to see anything, including public repositories. |
| `GITEA__service__DISABLE_REGISTRATION` | Gitea | true | true = only admins create accounts (Site administration > User accounts). false opens sign-up to anyone. |
| `GITEA__service__DEFAULT_KEEP_EMAIL_PRIVATE` | Gitea | true | Hide e-mail addresses of new users by default. |
| `POSTGRES_DB` | Postgres | gitea | Database created on the first boot (Gitea's database). |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |

## Configuration

- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 22
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Tags:** gitea, git, github-alternative, code-hosting, devops · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/gitea-28-git-forge)
