# Deploy Bagisto on Railway

Run your own Laravel online store with MySQL, admin panel and no fees.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bagisto-shopify-alternative)

## About

![Bagisto logo](https://cdn.jsdelivr.net/gh/selfhst/icons/svg/bagisto.svg)

Bagisto is an open source **eCommerce platform** built on Laravel and Vue.js. It gives you a complete online store: a responsive storefront, a full admin panel, products with variants and custom attributes, categories, carts, checkout, orders, invoices, shipments, refunds, customer accounts, promotions and CMS pages, plus official REST and GraphQL API packages. It supports multiple channels, locales and currencies, and its extension ecosystem adds marketplaces, B2B and POS. It is MIT licensed with about 28,300 GitHub stars. This template runs Bagisto 2.4.3 with MySQL on Railway, with migrations on every boot, sample data seeded once on the first boot, HTTPS-aware links behind Railway's proxy, and a volume for uploads. Shopify's Basic plan costs $39/month billed monthly plus transaction fees on third-party gateways. Bagisto on Railway costs about $10–20/month with no platform fees.

---

Hosted store builders are quick to start but charge every month, take a cut on payment gateways they don't own, and lock your data and checkout into their platform. Bagisto gives you the same core features on your own server with full access to the code.

**Catalog.** Simple, configurable, virtual, downloadable, grouped and bundle products. Attribute families let you define custom fields for each product type, and inventory sources track stock across warehouses.

**Checkout and orders.** Guest and account checkout, cart rules, catalog price rules, coupons, tax categories and rates, shipping methods, invoices, shipments, refunds and returns.

**Multi-channel and multi-language.** Run several storefronts from one admin, each with its own domain, theme, locales and currencies.

**Customers.** Accounts, groups, addresses, wishlists, reviews, order history and newsletter subscriptions.

**Admin panel.** Dashboards, data grids with filters and exports, role-based access for staff, CMS pages, theme customization and SEO fields on products and categories.

**SEO built in.** Products, categories and CMS pages have their own URL keys, meta titles and descriptions, and the storefront generates a sitemap you can submit to search engines.

**APIs and extensions.** Official REST and GraphQL API packages for headless storefronts and mobile apps, plus extensions for payments, multi-vendor marketplaces and more.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Bagisto | `webkul/bagisto:2.4.3` | Web service |
| MySQL | `mysql:9.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Bagisto | 80 | Port Bagisto listens on; the Railway domain points here. Leave it at 80. |
| `APP_ENV` | Bagisto | production | Runs the store in production mode. |
| `APP_KEY` | Bagisto | - | Generated key that encrypts sessions and cookies. Never change it once in use. |
| `APP_URL` | Bagisto | - | Public address of your store, built from the Railway domain. Change it for a custom domain. |
| `DB_HOST` | Bagisto | - | Private address of the MySQL service, filled in automatically. |
| `DB_PORT` | Bagisto | - | MySQL port from the MySQL service, filled in automatically. |
| `APP_DEBUG` | Bagisto | false | Keeps detailed error pages hidden from shoppers. |
| `MAIL_HOST` | Bagisto | <tbu-by-user> | Your SMTP server's hostname. Set it to send order emails. |
| `MAIL_PORT` | Bagisto | <tbu-by-user> | Your SMTP server's port, often 587. |
| `APP_LOCALE` | Bagisto | en | Default language of the storefront. |
| `CACHE_STORE` | Bagisto | file | Where cached data is kept; file uses the container's disk. |
| `DB_DATABASE` | Bagisto | - | MySQL database name from the MySQL service, filled in automatically. |
| `DB_PASSWORD` | Bagisto | (secret) | MySQL password from the MySQL service, filled in automatically. |
| `DB_USERNAME` | Bagisto | (secret) | MySQL user from the MySQL service, filled in automatically. |
| `MAIL_MAILER` | Bagisto | smtp | How emails are sent; smtp uses the mail settings here. |
| `APP_CURRENCY` | Bagisto | USD | Default currency for prices. |
| `APP_TIMEZONE` | Bagisto | UTC | Time zone for orders and reports. |
| `CACHE_DRIVER` | Bagisto | file | Cache backend for older parts of the app; file. |
| `DB_CONNECTION` | Bagisto | mysql | Database type; mysql. |
| `MAIL_PASSWORD` | Bagisto | (secret) | Password or API key for your SMTP server. |
| `MAIL_USERNAME` | Bagisto | (secret) | Login name for your SMTP server. |
| `MAIL_FROM_NAME` | Bagisto | Shop | Sender name shown on store emails. |
| `SESSION_DRIVER` | Bagisto | file | Where shopper sessions are stored; file. |
| `MYSQL_AUTOSTART` | Bagisto | false | Keeps the image's built-in MySQL off; the MySQL service is used instead. |
| `TRUSTED_PROXIES` | Bagisto | * | Trusts Railway's proxy so links use HTTPS. |
| `QUEUE_CONNECTION` | Bagisto | sync | Runs background jobs right away instead of in a queue. |
| `MAIL_FROM_ADDRESS` | Bagisto | shop@example.com | Address store emails are sent from. |
| `MYSQLHOST` | MySQL | - | MySQL internal hostname |
| `MYSQLPORT` | MySQL | 3306 | MySQL service port |
| `MYSQLUSER` | MySQL | root | Default MySQL root username |
| `MYSQL_URL` | MySQL | - | Internal MySQL connection string |
| `MYSQLDATABASE` | MySQL | - | Database name reference variable |
| `MYSQLPASSWORD` | MySQL | (secret) | MySQL password reference |
| `MYSQL_DATABASE` | MySQL | railway | Default database name created |
| `MYSQL_PUBLIC_URL` | MySQL | - | Public MySQL connection URL |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root user password credential |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /var/www/bagisto/storage/framework/cache/data /var/www/bagisto/storage/framework/sessions /var/www/bagisto/storage/framework/views /var/www/bagisto/storage/framework/testing /var/www/bagisto/storage/app/public /var/www/bagisto/storage/logs /var/www/bagisto/bootstrap/cache && chmod -R 777 /var/www/bagisto/storage /var/www/bagisto/bootstrap/cache && chown -R www-data:www-data /var/www/bagisto/storage /var/www/bagisto/bootstrap/cache 2>/dev/null || true && rm -f /etc/nginx/sites-enabled/default && sed -i "/fastcgi_pass/a\        fastcgi_param HTTPS on;" /etc/nginx/conf.d/bagisto.conf && /usr/local/bin/entrypoint.sh /bin/sh -c "cd /var/www/bagisto && php artisan storage:link --force 2>&1 || true; php artisan migrate --force 2>&1 || true; [ -f /var/www/bagisto/storage/.railway-seeded ] || { php artisan db:seed --force 2>&1 && touch /var/www/bagisto/storage/.railway-seeded; } || true; chmod -R 777 /var/www/bagisto/storage /var/www/bagisto/bootstrap/cache; exec supervisord -n -c /etc/supervisor/supervisord.conf"'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/bagisto/storage`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/bagisto-shopify-alternative)
