# Deploy Magento | Open Source E-Commerce Store, Installed and Ready on Railway

Magento 2.4.9 with MariaDB and OpenSearch, installed before it goes live

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/magento)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/magento?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=magento)

[Magento Open Source](https://github.com/magento/magento2) is the e-commerce platform for stores that have outgrown simpler carts: multiple storefronts, complex catalogs, and full control of the code. This template builds it from [Mage-OS](https://mage-os.org) 4.2.0 ([source](https://github.com/mage-os/mageos-magento2)), the community distribution of Magento Open Source: the same Magento 2.4.9 base with Adobe's security patches ported, installed without Adobe access keys. The slow parts are already done, so a deploy takes minutes rather than an afternoon.

Three services: **Magento** (Apache and PHP 8.4), **MariaDB**, and **OpenSearch**, which Magento requires for its catalog search.

- **Compiled in advance.** Magento's code generation and static assets take many minutes and several GB of memory. They are built into the image, so your deploy only has to install the database.
- **No open installer.** The store is installed before the public port opens, with a generated admin password and a private admin path.
- **Cron included.** Indexers, order emails and scheduled tasks need Magento's cron, which is the step many hand-built installs miss. It runs inside the Magento service.
- **Your images survive redeploys.** Uploaded media and the encryption key are on a volume.
- **Upgrades run themselves.** When a new image has a newer version, the database upgrade runs on boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenSearch | [two-workspaces/magento-store](https://github.com/two-workspaces/magento-store) (root: /opensearch) | Database |
| MariaDB | `mariadb:11.4.13` | Database |
| Magento | `ghcr.io/two-workspaces/magento-store:014e4d5` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `OPENSEARCH_JAVA_OPTS` | OpenSearch | -Xms256m -Xmx256m | Search engine memory. Raise it for a large catalog |
| `MARIADB_USER` | MariaDB | (secret) | Database user for Magento |
| `MARIADB_DATABASE` | MariaDB | magento | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | Magento | 8080 | Port the store listens on - leave as is |
| `DB_HOST` | Magento | - | MariaDB host - leave as is |
| `DB_NAME` | Magento | - | Database name - leave as is |
| `DB_USER` | Magento | (secret) | Database user - leave as is |
| `DB_PASSWORD` | Magento | (secret) | Database password - leave as is |
| `OPENSEARCH_HOST` | Magento | - | OpenSearch host - leave as is |
| `MAGENTO_BASE_URL` | Magento | - | Store address. Change it when you add a custom domain |
| `MAGENTO_ADMIN_URL` | Magento | - | Open this to sign in to the admin panel |
| `MAGENTO_ADMIN_PATH` | Magento | - | Private path of the admin panel, used on first boot only |
| `MAGENTO_ADMIN_EMAIL` | Magento | admin@example.com | Email for the 'admin' login, used on first boot only |
| `MAGENTO_ADMIN_PASSWORD` | Magento | (secret) | Password for the 'admin' login, used on first boot only |

## Configuration

- **Volume:** `/usr/share/opensearch/data`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=128M --performance-schema=off`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/railway-health.php`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS · **Languages:** Shell, Dockerfile, PHP

[View on Railway →](https://railway.com/deploy/magento)
