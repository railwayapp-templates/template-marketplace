# Deploy ClassicPress | Lightweight WordPress Fork Without Blocks on Railway

WordPress fork that keeps the classic editor, installed before it goes live

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/classicpress-cms)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/classicpress-cms?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=classicpress-cms)

[ClassicPress](https://www.classicpress.net/) is a community fork of WordPress for people who want a CMS without the block editor: the classic editor, a smaller codebase, and PHP 8 support. Most WordPress plugins and themes that don't depend on blocks work unchanged. This template runs it on the official image with a private MariaDB and no open installer.

The stack is two services: ClassicPress (Apache and PHP 8.3) and a private MariaDB.

- **Installed before it goes public.** A fresh install shows its setup page to whoever opens the URL first, and bots scan new domains for exactly that. This template installs ClassicPress on the first boot with the login `admin` and a generated password. MariaDB has a generated password and no public proxy. The security keys and salts are random, written once and kept on the volume, so logins survive redeploys.
- **Limits for real sites.** 128 MB uploads (the stock image stops at 2 MB), 256 MB of PHP memory and 5-minute requests for imports and big plugin installs. Apache is sized to your plan's memory, and pretty permalinks are on.
- **Updates as usual.** After the first install, ClassicPress updates itself from the dashboard. Its files, themes, plugins and uploads live on the volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClassicPress | [two-workspaces/classicpress](https://github.com/two-workspaces/classicpress) (root: /) | Web service |
| MariaDB | `mariadb:11.8.10` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClassicPress | 8080 | Port Apache listens on - leave as is |
| `CP_ADMIN_EMAIL` | ClassicPress | admin@example.com | Admin email, set on first boot only - change it in Settings > General |
| `CP_ADMIN_PASSWORD` | ClassicPress | (secret) | Password for the 'admin' login, set on first boot only - change it in ClassicPress afterwards |
| `CLASSICPRESS_DB_HOST` | ClassicPress | - | MariaDB host - private network only, leave as is |
| `CLASSICPRESS_DB_NAME` | ClassicPress | - | Database name - wired to the bundled MariaDB, leave as is |
| `CLASSICPRESS_DB_USER` | ClassicPress | (secret) | Database user - wired to the bundled MariaDB, leave as is |
| `CLASSICPRESS_DB_PASSWORD` | ClassicPress | (secret) | Database password - wired to the bundled MariaDB, leave as is |
| `MARIADB_USER` | MariaDB | (secret) | Database user for ClassicPress |
| `MARIADB_DATABASE` | MariaDB | classicpress | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data`
- **Volume:** `/var/lib/mysql`

**Category:** CMS · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/classicpress-cms)
