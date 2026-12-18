# Deploy WordPress with MariaDB and Redis on Railway

WordPress 7.2 on MariaDB with Redis wired for object caching

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wordpress-with-mariadb-and-redis)

## About

WordPress is the open-source publishing platform behind a large share of the web. This template deploys WordPress 7.2 with a private MariaDB database and a Redis instance that is already wired into wp-config for object caching, so pages and admin screens make fewer database queries as your site grows.

The template deploys three services. WordPress runs from the official Apache image with its files on a persistent volume at /var/www/html, so themes, plugins and uploads survive redeploys. MariaDB 11.8 stores the site data on its own volume with a generated user password and root password, and is reachable only over Railway private networking. Redis is connected through WP_REDIS_HOST, WP_REDIS_PORT and WP_REDIS_PASSWORD constants. The site URL is set from the Railway domain, so the installer and admin load over HTTPS without redirect loops. After deploying, open the public URL, finish the WordPress installer, then install and enable the Redis Object Cache plugin to switch caching on.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8` | Database |
| WordPress | `wordpress:7.2-apache` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | MariaDB | (secret) | Database user WordPress connects as. |
| `MARIADB_DATABASE` | MariaDB | wordpress | Name of the database created for WordPress on first start. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated password for the WordPress database user. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated root password for MariaDB. Only needed for database administration. |
| `PORT` | WordPress | 80 | Port Apache listens on. Matches the public HTTP proxy port; leave at 80. |
| `SITE_URL` | WordPress | - | Public URL of the site. Defaults to the Railway domain; set it to your custom domain if you add one. |
| `REDIS_HOST` | WordPress | - | Private-network host of the Redis service used for object caching. |
| `REDIS_PORT` | WordPress | 6379 | Port of the Redis service. |
| `REDIS_PASSWORD` | WordPress | (secret) | Password for the Redis service. Wired to the Redis service. |
| `WORDPRESS_DB_HOST` | WordPress | - | Private-network host and port of the MariaDB service. |
| `WORDPRESS_DB_NAME` | WordPress | - | Database WordPress uses. Wired to the MariaDB service. |
| `WORDPRESS_DB_USER` | WordPress | (secret) | Database user WordPress connects as. Wired to the MariaDB service. |
| `WORDPRESS_DB_PASSWORD` | WordPress | (secret) | Password for the WordPress database user. Wired to the MariaDB service. |
| `WORDPRESS_CONFIG_EXTRA` | WordPress | define('WP_HOME',getenv('SITE_URL'));define('WP_SITEURL',getenv('SITE_URL'));define('WP_REDIS_HOST',getenv('REDIS_HOST'));define('WP_REDIS_PORT',(int)getenv('REDIS_PORT'));define('WP_REDIS_PASSWORD',getenv('REDIS_PASSWORD'));define('WP_CACHE',true); | PHP appended to wp-config.php. Sets the site URL and the Redis object cache constants. |
| `WORDPRESS_TABLE_PREFIX` | WordPress | wp_ | Prefix for WordPress database tables. Change only before the first install. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Start command:** `sh -c 'rm -f /etc/apache2/mods-enabled/mpm_event.* /etc/apache2/mods-enabled/mpm_worker.*; exec docker-entrypoint.sh apache2-foreground'`
- **Healthcheck:** `/wp-admin/install.php`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/wordpress-with-mariadb-and-redis)
