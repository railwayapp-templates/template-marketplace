# Deploy Wordpress on Railway

Self-hosted WordPress with MariaDB, HTTPS and a persistent volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wordpress-mariadb)

## About

![WordPress logo](https://s.w.org/style/images/about/WordPress-logotype-standard.png)

WordPress powers **39.6% of all websites** — more than every other CMS combined — with thousands of themes and plugins for blogs, business sites and stores. This template runs the official WordPress image with a MariaDB database on Railway, with HTTPS and your files on a persistent volume. Managed WordPress hosts like WP Engine start at $28/month — run your own WordPress on Railway for ~$5–10/month with full plugin and theme access.

---

A self-hosted WordPress site needs PHP and a web server, a MySQL-compatible database, storage for uploads and plugins that survives updates, HTTPS, and correct site URLs so redirects and logins work. On a VPS that's a LAMP stack, Certbot and backups to manage yourself.

On Railway, WordPress and MariaDB start together, HTTPS is automatic, `WP_HOME` and `WP_SITEURL` point at your Railway domain, and both the site files and the database live on volumes. You install any plugin or theme from the dashboard, with no host restrictions.

**Using a custom domain? Update the site URL.** `WORDPRESS_CONFIG_EXTRA` sets `WP_HOME` and `WP_SITEURL` to the Railway domain. When you add your own domain, change both to `https://yourdomain.com` and redeploy, or WordPress will keep redirecting to the old address.

Typical cost: **~$5–10/month** on Railway for a small site, including the database. WordPress.com's plugin-capable Personal plan is $4/month billed yearly ($9 monthly), WP Engine starts at $28/month and Kinsta at $30/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb` | Database |
| Primary | `wordpress` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_URL` | MariaDB | - | Database url - default: mariadb://${{MARIADB_USER}}:${{MARIADB_PASSWORD}}@${{MARIADB_HOST}}:${{MARIADB_PORT}}/${{MARIADB_DATABASE}} |
| `MARIADB_HOST` | MariaDB | - | Database host - default: ${{RAILWAY_TCP_PROXY_DOMAIN}} |
| `MARIADB_PORT` | MariaDB | - | Database port - default: ${{RAILWAY_TCP_PROXY_PORT}} |
| `MARIADB_USER` | MariaDB | (secret) | Database user - default: railway |
| `MARIADB_DATABASE` | MariaDB | railway | Database name - default: railway |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Database password - default: ${{secret(32, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_!~*")}} |
| `MARIADB_PRIVATE_URL` | MariaDB | - | Database url (private) - default: mariadb://${{MARIADB_USER}}:${{MARIADB_PASSWORD}}@${{MARIADB_PRIVATE_HOST}}:${{MARIADB_PRIVATE_PORT}}/${{MARIADB_DATABASE}} |
| `MARIADB_PRIVATE_HOST` | MariaDB | - | Database host (private) - default: ${{RAILWAY_PRIVATE_DOMAIN}} |
| `MARIADB_PRIVATE_PORT` | MariaDB | 3306 | Database port (private) - default: 3306 |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Database root password - default: ${{secret(32, "abcdefghijklmnopqrstuvwxyzABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789-_!~*")}} |
| `PORT` | Primary | 80 | Port WordPress listens on inside the container; the Railway domain points here. Leave it at 80. |
| `WORDPRESS_DB_HOST` | Primary | - | Private address and port of the MariaDB service, filled in automatically. |
| `WORDPRESS_DB_NAME` | Primary | - | MariaDB database WordPress uses, from the MariaDB service. |
| `WORDPRESS_DB_USER` | Primary | (secret) | MariaDB user from the MariaDB service, filled in automatically. |
| `WORDPRESS_AUTH_KEY` | Primary | (secret) | Generated key for WordPress login cookies. |
| `WORDPRESS_AUTH_SALT` | Primary | - | Generated salt paired with WORDPRESS_AUTH_KEY. |
| `WORDPRESS_NONCE_KEY` | Primary | - | Generated key that protects forms and links against replay. |
| `WORDPRESS_NONCE_SALT` | Primary | - | Generated salt paired with WORDPRESS_NONCE_KEY. |
| `WORDPRESS_DB_PASSWORD` | Primary | (secret) | MariaDB password from the MariaDB service, filled in automatically. |
| `WORDPRESS_CONFIG_EXTRA` | Primary | - | Extra PHP added to wp-config.php; it sets the site domain from Railway's domain. |
| `WORDPRESS_LOGGED_IN_KEY` | Primary | - | Generated key for the signed-in user cookie. |
| `WORDPRESS_LOGGED_IN_SALT` | Primary | - | Generated salt paired with WORDPRESS_LOGGED_IN_KEY. |
| `WORDPRESS_SECURE_AUTH_KEY` | Primary | (secret) | Generated key for login cookies sent over HTTPS. |
| `WORDPRESS_SECURE_AUTH_SALT` | Primary | - | Generated salt paired with WORDPRESS_SECURE_AUTH_KEY. |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/bash -c "echo 'ServerName 0.0.0.0' >> /etc/apache2/apache2.conf && echo 'DirectoryIndex index.php index.html' >> /etc/apache2/apache2.conf && echo 'upload_max_filesize = 50M' >> /usr/local/etc/php/php.ini && echo 'post_max_size = 50M' >> /usr/local/etc/php/php.ini && docker-entrypoint.sh a2dismod mpm_event && a2dismod mpm_worker && a2enmod mpm_prefork && apache2-foreground"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/wordpress-mariadb)
