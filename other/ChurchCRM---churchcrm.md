# Deploy ChurchCRM on Railway

Church management: members, families, groups, events, attendance, giving

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/churchcrm)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/churchcrm?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=churchcrm)

[ChurchCRM](https://github.com/ChurchCRM/CRM) is free, open-source church management software: people and families, groups and ministries, events and attendance, giving, pledges and deposits, volunteers, reports and a member portal, in 49 languages. This template runs ChurchCRM 7.9.0 (the official image, pinned) with its own private MariaDB database. The database is installed and the administrator password set before the site opens.

- **No setup wizard, no default password.** ChurchCRM's configuration is written from the service variables on every start, so the `/setup` wizard is never offered (and its path is closed). The database is installed from the command line before Apache opens, and the `Admin` account gets the generated `CHURCHCRM_ADMIN_PASSWORD` instead of the `changeme` published in ChurchCRM's documentation. If that default ever still works, the site stays closed.
- **Two services.** ChurchCRM on Apache with PHP 8.5, and MariaDB 11.4 on the private network with no public port. Person and family photos, the church logo and letterhead, the giving-statement signature and community plugins are kept on the ChurchCRM volume at `/var/lib/churchcrm`; everything else lives in MariaDB on its own volume.
- **Closed by default.** Self-registration, the member portal sign-in and the public calendar feed are off (ChurchCRM's defaults), and every other page and API call needs a signed-in user. Photos are served only through the signed-in API, never straight from the volume.
- **A clear page instead of a crash loop.** If the volume is missing, a variable is unusable or the database refuses the credentials, the service shows a page that says what to fix and touches nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ChurchCRM | [two-workspaces/churchcrm](https://github.com/two-workspaces/churchcrm) | Web service |
| MariaDB | `mariadb:11.4.14` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ChurchCRM | 8080 | Port Apache listens on; leave it at 8080. |
| `CHURCHCRM_URL` | ChurchCRM | - | Public HTTPS address with a trailing slash. Change it when you add a custom domain. |
| `CHURCHCRM_DB_HOST` | ChurchCRM | - | MariaDB host on the private network; leave as is. |
| `CHURCHCRM_DB_NAME` | ChurchCRM | - | Database name, wired to the bundled MariaDB; leave as is. |
| `CHURCHCRM_DB_PORT` | ChurchCRM | 3306 | MariaDB port; leave as is. |
| `CHURCHCRM_DB_USER` | ChurchCRM | (secret) | Database user, wired to the bundled MariaDB; leave as is. |
| `CHURCHCRM_DB_PASSWORD` | ChurchCRM | (secret) | Database password, wired to the bundled MariaDB; leave as is. |
| `CHURCHCRM_ADMIN_PASSWORD` | ChurchCRM | (secret) | Password of the Admin account, set when the database is installed. Change it in ChurchCRM afterwards. |
| `MARIADB_USER` | MariaDB | (secret) | Database user for ChurchCRM. |
| `MARIADB_DATABASE` | MariaDB | churchcrm | Database name. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated database password. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated database administrator password. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/churchcrm`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=64M --max-connections=100 --key-buffer-size=8M --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/churchcrm)
