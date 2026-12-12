# Deploy Joomla on Railway

Joomla 6 CMS with MariaDB: Super User made at install, site kept.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/joomla-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/joomla-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=joomla-server)

[Joomla](https://github.com/joomla/joomla-cms) is the open-source PHP content management system behind millions of websites: articles and categories, menus, templates, multilingual sites, user groups and access levels, and thousands of extensions. This template runs Joomla 6 (the official image, pinned) with its own MariaDB database. The site is installed for you on the first boot, and the whole site is kept on a volume.

- **Installed and locked before it opens.** On the first boot the official image installs Joomla from the command line, before the web server starts, and deletes the installer. The first Super User gets the generated `JOOMLA_ADMIN_PASSWORD`. The web installer is never reachable, and visitor sign-up is off (Joomla's default) until you turn it on.
- **Two services.** Joomla on Apache with PHP 8.4, and MariaDB 11.8. Joomla's code, extensions, templates, media uploads and `configuration.php` live in `/var/www/html`, which is a Railway volume, and the database has its own volume.
- **Sized for the plan.** Apache's worker count follows the service's memory limit, so the site runs within the 0.5 GB Free plan limit.
- **A clear page instead of a crash loop.** If the volume is missing, the database refuses the credentials or an administrator variable is unusable, the service shows a page that says what to fix and touches nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Joomla | [two-workspaces/joomla](https://github.com/two-workspaces/joomla) | Web service |
| MariaDB | `mariadb:11.8.10` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Joomla | 8080 | Port Apache listens on; leave it at 8080. |
| `JOOMLA_DB_HOST` | Joomla | - | MariaDB host on the private network; leave as is. |
| `JOOMLA_DB_NAME` | Joomla | - | Database name, wired to the bundled MariaDB; leave as is. |
| `JOOMLA_DB_USER` | Joomla | (secret) | Database user, wired to the bundled MariaDB; leave as is. |
| `JOOMLA_SITE_NAME` | Joomla | Joomla | Site name, set at install only: change it later in System > Global Configuration. |
| `JOOMLA_ADMIN_USER` | Joomla | (secret) | Display name of the first Super User, set at install only. |
| `JOOMLA_ADMIN_EMAIL` | Joomla | admin@example.com | Email of the first Super User, set at install only. Use a real one to get password resets. |
| `JOOMLA_DB_PASSWORD` | Joomla | (secret) | Database password, wired to the bundled MariaDB; leave as is. |
| `JOOMLA_ADMIN_PASSWORD` | Joomla | (secret) | Password of the first Super User (12+ characters), set at install only: change it in Joomla afterwards. |
| `JOOMLA_ADMIN_USERNAME` | Joomla | (secret) | Login name of the first Super User, set at install only. |
| `MARIADB_USER` | MariaDB | (secret) | Database user for Joomla |
| `MARIADB_DATABASE` | MariaDB | joomla | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data`
- **Volume:** `/var/lib/mysql`

**Category:** CMS · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/joomla-server)
