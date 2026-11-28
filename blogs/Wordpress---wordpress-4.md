# Deploy Wordpress on Railway

WordPress (PHP 8.3 + Apache) and MariaDB 12.3 LTS with persistent volumes.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wordpress-4)

## About

WordPress is an open-source content management system used to build blogs, business websites, and online stores. This template deploys WordPress (PHP 8.3 + Apache) together with a MariaDB 12.3 LTS database, each with its own persistent volume.

Hosting WordPress means running a PHP web server and a MySQL-compatible database, and keeping both the site files and the data safe across restarts and redeploys. This template runs both as separate Railway services connected over the private network. WordPress core, themes, plugins, and uploads are stored in a persistent volume, and the database lives in its own persistent volume.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| WordPress | [RevivalDigital/railway-wordpress](https://github.com/RevivalDigital/railway-wordpress) (root: /wordpress) | Web service |
| MariaDB | [RevivalDigital/railway-wordpress](https://github.com/RevivalDigital/railway-wordpress) (root: /mariadb) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | WordPress | 80 | Port that Apache listens on. Must stay 80. |
| `WORDPRESS_DB_HOST` | WordPress | - | MariaDB host and port over Railway’s private network. |
| `WORDPRESS_DB_NAME` | WordPress | - | Name of the database WordPress uses. |
| `WORDPRESS_DB_USER` | WordPress | (secret) | Database user WordPress connects with. |
| `WORDPRESS_AUTH_KEY` | WordPress | (secret) | Auto-generated security key for WordPress authentication. |
| `WORDPRESS_AUTH_SALT` | WordPress | - | Auto-generated salt for authentication. |
| `WORDPRESS_NONCE_KEY` | WordPress | - | Auto-generated security key for nonces. |
| `WORDPRESS_NONCE_SALT` | WordPress | - | Auto-generated salt for nonces. |
| `WORDPRESS_DB_PASSWORD` | WordPress | (secret) | Password for the database user. Linked to the MariaDB service. |
| `WORDPRESS_CONFIG_EXTRA` | WordPress | if (isset(\$_SERVER['HTTP_X_FORWARDED_PROTO']) && \$_SERVER['HTTP_X_FORWARDED_PROTO'] === 'https') { \$_SERVER['HTTPS'] = 'on'; } | Extra PHP added to wp-config.php so HTTPS is detected behind Railway’s proxy. |
| `WORDPRESS_LOGGED_IN_KEY` | WordPress | - | Auto-generated security key for logged-in sessions. |
| `WORDPRESS_LOGGED_IN_SALT` | WordPress | - | Auto-generated salt for logged-in sessions. |
| `WORDPRESS_SECURE_AUTH_KEY` | WordPress | (secret) | Auto-generated security key for secure (HTTPS) authentication. |
| `WORDPRESS_SECURE_AUTH_SALT` | WordPress | - | Auto-generated salt for secure authentication. |
| `MARIADB_USER` | MariaDB | (secret) | Application user created on first start. |
| `MARIADB_DATABASE` | MariaDB | wordpress | Database created on first start for WordPress. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | 	Auto-generated password for the application user. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated password for the database root user. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`
- **Volume:** `/var/lib/mysql`

**Category:** Blogs · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/wordpress-4)
