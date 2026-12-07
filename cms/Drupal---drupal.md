# Deploy Drupal on Railway

Drupal 11 CMS with Postgres: admin made at install, files kept.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drupal)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drupal?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=drupal)

[Drupal](https://git.drupalcode.org/project/drupal) is the open-source content management system behind government, university, media and company sites: structured content types, fine-grained roles and permissions, multilingual sites, views and a REST/JSON:API out of the box. This template runs Drupal 11 (the official image, pinned) with its own PostgreSQL database. The site is installed for you on the first boot, and uploads are kept on a volume.

- **Installed and locked before it opens.** On the first boot the site is installed from the command line with Drush, before the web server starts. The first administrator gets the generated `DRUPAL_ADMIN_PASSWORD`. The web installer is never reachable, and new accounts are created only by an administrator (the standard profile would let visitors sign up for approval).
- **Two services.** Drupal on Apache with PHP 8.4, and Railway's PostgreSQL. Uploaded files, private files and config exports are kept in `/opt/drupal/data`, which is a Railway volume. The code stays in the image, so an upgrade is a redeploy, and pending database updates run on the next boot.
- **Sized for the plan.** Apache's worker count follows the service's memory limit, so the site runs within the 0.5 GB Free plan limit.
- **A clear page instead of a crash loop.** If the volume is missing, a secret is too short or the database isn't wired, the service shows a page that says what to fix and touches nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Drupal | [two-workspaces/drupal](https://github.com/two-workspaces/drupal) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Drupal | 8080 | Port Apache listens on; leave it at 8080. |
| `DRUPAL_RECIPES` | Drupal | page_content_type article_tags article_comment | Core recipes applied at install (Basic page, Article with tags and comments). "none" skips them. |
| `DRUPAL_HASH_SALT` | Drupal | - | Signs logins, reset links and forms. Generated; changing it signs everyone out. |
| `DRUPAL_SITE_NAME` | Drupal | Drupal | Site name, set at install only: change it under Configuration > Basic site settings. |
| `DRUPAL_ADMIN_USER` | Drupal | (secret) | Username of the first administrator, set at install only. |
| `DRUPAL_MAILER_DSN` | Drupal | - | Outgoing email, e.g. smtp://user:pass@smtp.example.com:587. Empty = no email. |
| `DRUPAL_ADMIN_EMAIL` | Drupal | admin@example.com | Email of the first administrator and the site, set at install only. |
| `DRUPAL_TRUSTED_HOSTS` | Drupal | - | Custom domains the site answers to, comma-separated (www.example.com). The Railway domain is always allowed. |
| `DRUPAL_ADMIN_PASSWORD` | Drupal | (secret) | Password of the first administrator (12+ characters), set at install only: change it in Drupal afterwards. |
| `POSTGRES_DB` | Postgres | drupal | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/drupal/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS · **Languages:** Shell, Dockerfile, PHP

[View on Railway →](https://railway.com/deploy/drupal)
