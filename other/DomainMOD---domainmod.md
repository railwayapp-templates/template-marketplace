# Deploy DomainMOD on Railway

Domain, hosting and SSL certificate manager with renewal reminders

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/domainmod)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/domainmod?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=domainmod)

[DomainMOD](https://github.com/domainmod/domainmod) is an open-source manager for your domains, hosting and SSL certificates. It keeps every registrar, account, renewal date and cost in one place, reminds you before something expires, and reports what it all costs in the currency you choose. This template runs the official image, pinned to release 5.01.0, with its own MariaDB.

- **Nobody else can claim it.** DomainMOD normally makes the first visitor its administrator through a web installer. Here that installer is finished with your own generated password before the site opens, and its address is closed afterwards.
- **Saved credentials are encrypted.** Registrar API keys, passwords and two-factor secrets are encrypted with a key generated for your deploy, so a copy of the database doesn't give them away.
- **Scheduled tasks run by themselves.** Reminders, exchange rates and domain refreshes run every 10 minutes inside the service, with nothing to set up.
- **Two services, two volumes.** MariaDB holds the data and is reachable only inside the project. The DomainMOD volume keeps sign-ins and the progress of a restore across redeploys.
- **A clear page instead of a crash loop.** If a variable is wrong, or MariaDB doesn't answer, the domain says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DomainMOD | `ghcr.io/two-workspaces/domainmod:5128d1d` | Web service |
| MariaDB | `mariadb:11.8.10` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | DomainMOD | 80 | Port Apache listens on; the public domain uses it. Leave as is. |
| `ADMIN_EMAIL` | DomainMOD | admin@example.com | Your email address, for renewal reminders. Read once, at install; change it in DomainMOD afterwards. |
| `ADMIN_PASSWORD` | DomainMOD | (secret) | Generated password for the first sign-in (12 to 72 characters). Changing it here and redeploying resets a lost password. |
| `ADMIN_USERNAME` | DomainMOD | (secret) | Your sign-in name. Better one others won't guess: ten wrong passwords lock a name for 15 minutes. Read once, at install. |
| `DOMAINMOD_USER` | DomainMOD | (secret) | Database user from MariaDB; leave as is. |
| `DEFAULT_CURRENCY` | DomainMOD | USD | Currency for cost reports, as a code such as EUR. Read once, at install. |
| `DEFAULT_TIME_ZONE` | DomainMOD | Etc/UTC | Time zone, such as Europe/Paris. Read once, at install. |
| `DOMAINMOD_DATABASE` | DomainMOD | - | Database name from MariaDB; leave as is. |
| `DOMAINMOD_PASSWORD` | DomainMOD | (secret) | Database password from MariaDB; leave as is. |
| `DOMAINMOD_SECRET_KEY` | DomainMOD | (secret) | Generated key that encrypts saved registrar keys, passwords and two-factor secrets. Keep a copy and don't change it. |
| `DOMAINMOD_DATABASE_HOST` | DomainMOD | - | MariaDB on the private network; leave as is. |
| `MARIADB_USER` | MariaDB | (secret) | Database user for DomainMOD; leave as is. |
| `MARIADB_DATABASE` | MariaDB | domainmod | Database name; leave as is. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated database password. Set when the volume is empty; changing it here later doesn't change the database. |
| `MARIADB_ROOT_HOST` | MariaDB | localhost | The database administrator can sign in only from inside this service. |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Upgrades the system tables after a MariaDB version change. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated database administrator password. |

## Configuration

- **Healthcheck:** `/manifest.php`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=64M --max-connections=100 --key-buffer-size=8M --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/domainmod)
