# Deploy Drupal CMS by Tech Progress on Railway

Drupal CMS on PostgreSQL with a generated admin and a files volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drupal-cms-by-tech-progress)

## About

Drupal CMS is the ready-to-use distribution of Drupal for marketers, content editors and site builders. It ships smart defaults: the Canvas page builder, media, SEO tools, scheduled publishing, an editorial workflow and an administrator dashboard. This template installs Drupal CMS 2.2.10 (Drupal core 11.4.13) on PostgreSQL 18, unattended, on the first boot.

The template runs two services. `Drupal CMS` is Apache with PHP 8.4, built from a pinned Composer lock file on the official Drupal image. It is the only public service. `PostgreSQL` holds content, configuration, users and sessions, and is reachable only on Railway's private network.

On the first boot the start wrapper installs Drupal CMS with Drush and the Starter site template before Apache opens its port, so nobody can reach the web installer. It then creates the administrator `admin` with a generated password. Find the password in the `DRUPAL_ADMIN_PASSWORD` variable of the `Drupal CMS` service and sign in at `/user/login`. Set `DRUPAL_ADMIN_EMAIL` to your own address before deploying.

Uploads, private files and the configuration sync directory live on a 5 GB volume at `/var/lib/drupal`. Database updates run on every boot, and a built-in loop runs Drupal's cron every five minutes, so scheduled publishing works without an external cron service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `postgres:18.7-alpine@sha256:0115267ab5a509022df9319c77be365cef335adb71556c75f60f5360ee247e71` | Database |
| Drupal CMS | [tech-progress/railway-template-drupal-cms](https://github.com/tech-progress/railway-template-drupal-cms) (branch: release-v1) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | PostgreSQL | drupal | Database created on the first boot for Drupal. |
| `POSTGRES_USER` | PostgreSQL | (secret) | PostgreSQL user created on the first boot. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated password of the PostgreSQL user, set on the first boot. |
| `PORT` | Drupal CMS | 80 | Port of the image's Apache server, also used by Railway's health check. |
| `DRUPAL_HASH_SALT` | Drupal CMS | - | Generated secret Drupal uses for one-time login links, form tokens and other hashes. Changing it invalidates them. |
| `DRUPAL_SITE_NAME` | Drupal CMS | Drupal CMS | Site name set on the first boot; change it later under Configuration > Basic site settings. |
| `DRUPAL_ADMIN_USER` | Drupal CMS | (secret) | User name of the administrator account created on the first boot. |
| `DRUPAL_ADMIN_EMAIL` | Drupal CMS | admin@example.com | Email of the administrator account and the site's sender address, set on the first boot. Use your own address. |
| `DRUPAL_DATABASE_HOST` | Drupal CMS | - | Private address of the PostgreSQL service. |
| `DRUPAL_DATABASE_NAME` | Drupal CMS | - | Database that holds Drupal's content, configuration, users and sessions. |
| `DRUPAL_DATABASE_PORT` | Drupal CMS | 5432 | PostgreSQL port on the private network. |
| `DRUPAL_DATABASE_USER` | Drupal CMS | (secret) | PostgreSQL user Drupal connects as. |
| `DRUPAL_ADMIN_PASSWORD` | Drupal CMS | (secret) | Generated password of the administrator account, used only on the first boot. Change it in Drupal after signing in. |
| `DRUPAL_DATABASE_PASSWORD` | Drupal CMS | (secret) | Password of the PostgreSQL user, referenced from the PostgreSQL service. |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/user/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/drupal`

**Category:** CMS · **Languages:** Shell, Python, PHP, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/drupal-cms-by-tech-progress)
