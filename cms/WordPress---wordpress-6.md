# Deploy WordPress on Railway

WordPress 7.2 [Dec '26] | PHP 8.5 + MySQL 8.4 (Blog, CMS, WooCommerce) | Wordpress + MySQL

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wordpress-6)

## About

WordPress powers more than 40% of the web, from personal blogs to WooCommerce stores. This template runs the official WordPress Docker image (7.2 on PHP 8.5, digest-pinned so every deploy is identical) with Apache, and MySQL 8.4 LTS as a separate private service. Your whole site lives on a persistent volume: core files, themes, plugins, uploads, and configuration survive restarts and redeploys. The database is reachable only over Railway private networking, never from the public internet.

Version 7.2 brings the new Ipsum default theme, Notes collaboration with emoji reactions, a refreshed admin interface, browser-side image processing in the Media Library, and PHP 8.6 support.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8.4@sha256:2eefa37102820b382a2655dd5f0d3c237dc9e7101881cf8606f0552b134676ac` | Database |
| WordPress | `ghcr.io/ninja-templates/wordpress-72-php85:7.2.0@sha256:e04ffad78e8bf1a6e8685b7bc6965e97ccdf94b7097f417e0f75353841c0512c` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Private host for other services |
| `MYSQLPORT` | MySQL | 3306 | MySQL port |
| `MYSQLUSER` | MySQL | wordpress | Reference value for other services |
| `MYSQL_USER` | MySQL | (secret) | Application database user |
| `MYSQLDATABASE` | MySQL | wordpress | Reference value for other services |
| `MYSQLPASSWORD` | MySQL | (secret) | Reference value for other services |
| `MYSQL_DATABASE` | MySQL | wordpress | Database created on first boot |
| `MYSQL_PASSWORD` | MySQL | (secret) | Application database password |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password |
| `PORT` | WordPress | 80 | Apache port |
| `WP_PUBLIC_URL` | WordPress | - | Public address of your site, with https:// and no trailing slash. Defaults to your Railway domain. Set it to your custom domain and redeploy to move the site address. |
| `WORDPRESS_DB_HOST` | WordPress | - | Private MySQL host and port |
| `WORDPRESS_DB_NAME` | WordPress | - | Database name |
| `WORDPRESS_DB_USER` | WordPress | (secret) | Database user |
| `WORDPRESS_AUTH_KEY` | WordPress | (secret) | Login salt |
| `WORDPRESS_AUTH_SALT` | WordPress | secret(64, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789") | Login salt |
| `WORDPRESS_NONCE_KEY` | WordPress | secret(64, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789") | Login salt |
| `WORDPRESS_NONCE_SALT` | WordPress | secret(64, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789") | Login salt |
| `WORDPRESS_DB_PASSWORD` | WordPress | (secret) | Database password |
| `WORDPRESS_CONFIG_EXTRA` | WordPress | $wp_public_url = getenv_docker('WP_PUBLIC_URL', ''); if ($wp_public_url) { define('WP_HOME', $wp_public_url); define('WP_SITEURL', $wp_public_url); } | Sets WP_HOME and WP_SITEURL from WP_PUBLIC_URL so the site address follows that variable. Keep these lines; add your own wp-config constants after them. |
| `WORDPRESS_TABLE_PREFIX` | WordPress | wp_ | Table prefix |
| `WORDPRESS_LOGGED_IN_KEY` | WordPress | secret(64, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789") | Login salt |
| `WORDPRESS_LOGGED_IN_SALT` | WordPress | secret(64, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789") | Login salt |
| `WORDPRESS_SECURE_AUTH_KEY` | WordPress | (secret) | Login salt |
| `WORDPRESS_SECURE_AUTH_SALT` | WordPress | secret(64, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789") | Login salt |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/readme.html`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/wordpress-6)
