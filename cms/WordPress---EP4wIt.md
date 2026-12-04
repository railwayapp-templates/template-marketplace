# Deploy WordPress on Railway

Build and manage websites with an open-source publishing platform.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/EP4wIt)

## About

Deploy a self-hosted WordPress site with MariaDB on Railway. The template sets up the web server, database connection, and persistent storage. Open the generated WordPress domain to finish installation and start building your site.

[![WordPress admin dashboard](https://wordpress.org/documentation/files/2018/10/500px-dashboard.png)](https://wordpress.org/documentation/article/dashboard-screen/)

WordPress is an open-source content management system for building websites and publishing content. Use the block editor to create pages and posts, choose a theme to control your site's appearance, and install plugins to add features.

This template deploys two services. **WordPress** runs on Apache and PHP and serves your website and admin dashboard. **MariaDB** stores posts, pages, users, comments, and site settings. WordPress connects to MariaDB over Railway's private network using credentials generated for your deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.4.14` | Database |
| Primary | `wordpress:7.1.5-php8.4-apache` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_USER` | MariaDB | (secret) |
| `MARIADB_DATABASE` | MariaDB | railway |
| `MARIADB_PASSWORD` | MariaDB | (secret) |
| `MARIADB_ROOT_HOST` | MariaDB | localhost |
| `MARIADB_PRIVATE_PORT` | MariaDB | 3306 |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) |
| `PORT` | Primary | 80 |
| `WORDPRESS_DB_USER` | Primary | (secret) |
| `WORDPRESS_AUTH_KEY` | Primary | (secret) |
| `WORDPRESS_DB_PASSWORD` | Primary | (secret) |
| `WORDPRESS_CONFIG_EXTRA` | Primary | define('WP_HOME', getenv('WP_PUBLIC_URL')); define('WP_SITEURL', getenv('WP_PUBLIC_URL')); |
| `WORDPRESS_SECURE_AUTH_KEY` | Primary | (secret) |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'printf "%s\n" "upload_max_filesize=50M" "post_max_size=64M" > /usr/local/etc/php/conf.d/zz-railway-uploads.ini && exec docker-entrypoint.sh apache2-foreground'`
- **Healthcheck:** `/wp-includes/js/jquery/jquery.min.js`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/EP4wIt)
