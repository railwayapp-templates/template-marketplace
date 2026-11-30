# Deploy WooCommerce on Railway

WordPress ecommerce store with MariaDB. Installed for you, no open setup.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/woo-commerce)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/woo-commerce?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=woo-commerce)

[WooCommerce](https://woocommerce.com/) is the open-source online store that runs on WordPress: products, cart, checkout, orders, taxes and shipping, with thousands of extensions and themes. This template installs WordPress and WooCommerce on the first boot, so the deploy ends at a working store with an admin login, not at a setup page anyone can claim.

Two services: the store (WordPress 7.1, PHP 8.3 and Apache, with WooCommerce 11.3) and a private MariaDB. Each has its own volume.

- **Installed before it goes public.** A fresh WordPress shows its installer to whoever opens the URL first. Here WordPress is installed on the first boot, before the site answers, with a generated admin password. WooCommerce is activated, its tables are created, and the Shop, Cart, Checkout and My account pages exist when you first sign in. MariaDB has generated passwords and no public proxy.
- **Sized to the plan.** Apache's worker count is set from the service's memory limit, so a small service queues requests instead of running out of memory. Tested on 0.5 GB services: after bulk product imports, reports and a guest order, the store read about 250 MB on Railway's meter and MariaDB about 135 MB.
- **Limits for a real shop.** 128 MB uploads (the stock image stops at 2 MB), 256 MB of PHP memory, 5-minute requests for imports, pretty permalinks on, and WP-CLI built in.
- **Real visitor addresses.** Orders and rate limits see the customer's IP, not Railway's edge.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| WooCommerce | `ghcr.io/two-workspaces/woocommerce:8ede645` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | MariaDB | (secret) | Database user for the store |
| `MARIADB_DATABASE` | MariaDB | wordpress | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | WooCommerce | 8080 | Port Apache listens on. Do not change. |
| `WP_ADMIN_USER` | WooCommerce | (secret) | User name of the first administrator. Read on the first boot only. |
| `WP_SITE_TITLE` | WooCommerce | My Store | The store's name. Read on the first boot only. |
| `WP_ADMIN_EMAIL` | WooCommerce | admin@example.com | The administrator's email address; order notifications go there. Read on the first boot only; change it later in WordPress under Settings, General. |
| `WORDPRESS_DB_HOST` | WooCommerce | - | MariaDB, over the private network. |
| `WORDPRESS_DB_NAME` | WooCommerce | - | Database name. |
| `WORDPRESS_DB_USER` | WooCommerce | (secret) | Database user. |
| `WP_ADMIN_PASSWORD` | WooCommerce | (secret) | Password of the first administrator, for /wp-admin. Read on the first boot only; change it later in WordPress under Users, Profile. |
| `WORDPRESS_DB_PASSWORD` | WooCommerce | (secret) | Database password. |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/woo-commerce)
