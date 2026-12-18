# Deploy Shopware on Railway

Open-source e-commerce shop: storefront, admin, checkout, MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/shopware-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/shopware-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=shopware-server)

[Shopware](https://github.com/shopware/shopware) is the open-source e-commerce platform behind thousands of online shops: a storefront with products, variants, categories and search, cart and checkout, customer accounts, promotions, multiple sales channels, languages and currencies, rule-based prices and shipping, invoices and other documents, and an Administration for orders, customers and content, extended by thousands of plugins and apps. This template runs Shopware 6.7 (MIT, built from a pinned release on Shopware's own production image) with its own MariaDB, installs it on the first boot, and keeps media, the theme and documents on a volume.

- **Installed and locked before it opens.** On the first boot Shopware's own deployment helper installs the shop from the command line before the web server starts: the database, the storefront sales channel on your Railway domain, the theme, and the first administrator with the generated `INSTALL_ADMIN_PASSWORD`. There is no web installer, and the shop refuses to open while any administrator still has Shopware's published default password.
- **Two services.** Shopware (PHP 8.4 on FrankenPHP, with the message queue worker and scheduled tasks running next to it, so mails, indexing and imports happen without the Administration open) and MariaDB 11.4. Product images, thumbnails, the compiled theme, invoices and documents, the sitemap and the extensions you upload live on a volume at `/data`; the database has its own.
- **Secrets generated.** `APP_SECRET` (which signs every Administration and API token), the administrator's password and the database passwords are generated at deploy.
- **Real visitor addresses.** Shopware trusts only Railway's edge, so it builds https links, and its sign-in rate limits apply per visitor instead of to one shared address.
- **A clear page instead of a crash loop.** If the volume is missing, the database refuses the credentials, a variable is unusable or the plan's memory is too small, the service shows a page that says what to fix and touches nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.4.14` | Database |
| Shopware | [two-workspaces/shopware](https://github.com/two-workspaces/shopware) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | MariaDB | (secret) | Database user for Shopware. |
| `MARIADB_DATABASE` | MariaDB | shopware | Database name. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated database password. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated database administrator password. |
| `PORT` | Shopware | 8000 | Port FrankenPHP listens on; leave it at 8000. |
| `APP_URL` | Shopware | - | The shop's public address. Shopware builds links and the storefront's domain from it; for a custom domain, also add the domain to the sales channel in the Administration. |
| `APP_SECRET` | Shopware | (secret) | Signs the Administration's and the API's access tokens. Keep it secret; changing it signs everyone out. |
| `INSTALL_LOCALE` | Shopware | en-GB | The shop's default language at install, like en-GB, en-US or de-DE. Set at install only. |
| `INSTALL_CURRENCY` | Shopware | EUR | The shop's default currency at install, like EUR, USD or GBP. Set at install only. |
| `SHOPWARE_DB_HOST` | Shopware | - | MariaDB host on the private network; leave as is. |
| `SHOPWARE_DB_NAME` | Shopware | - | Database name, wired to the bundled MariaDB; leave as is. |
| `SHOPWARE_DB_USER` | Shopware | (secret) | Database user, wired to the bundled MariaDB; leave as is. |
| `INSTALL_ADMIN_EMAIL` | Shopware | admin@example.com | Email of the first administrator, set at install only. Use a real one to get password resets. |
| `SHOPWARE_DB_PASSWORD` | Shopware | (secret) | Database password, wired to the bundled MariaDB; leave as is. |
| `INSTALL_ADMIN_PASSWORD` | Shopware | (secret) | Password of the first administrator (12+ characters), set at install only: change it in the Administration afterwards. |
| `INSTALL_ADMIN_USERNAME` | Shopware | (secret) | Username of the first administrator, set at install only. |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --innodb-buffer-pool-size=128M --max-connections=100 --max-allowed-packet=64M --key-buffer-size=8M --performance-schema=OFF`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/api/_info/health-check`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, PHP, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/shopware-server)
