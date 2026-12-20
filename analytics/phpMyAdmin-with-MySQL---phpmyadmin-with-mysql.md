# Deploy phpMyAdmin with MySQL on Railway

MySQL 8.4 with phpMyAdmin on the private network. Logins survive redeploys.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/phpmyadmin-with-mysql)

## About

phpMyAdmin is a web interface for MySQL and MariaDB. You can browse and edit tables, run SQL, manage users and privileges, and import or export data from a browser. This template deploys it together with a MySQL 8.4 LTS database, already connected.

The template creates two services. MySQL runs the official `mysql:8.4` image with a volume at `/var/lib/mysql` and a generated root password. phpMyAdmin runs the official `phpmyadmin:5` image and connects to MySQL over Railway's private network, so the database never needs a public TCP proxy. Only phpMyAdmin gets a public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| phpMyAdmin | `phpmyadmin:5` | Web service |
| MySQL | `mysql:8.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | phpMyAdmin | 8080 | Port Railway routes traffic and healthchecks to. |
| `PMA_HOST` | phpMyAdmin | - | MySQL host, reached over Railway's private network. |
| `PMA_PORT` | phpMyAdmin | - | MySQL port. |
| `APACHE_PORT` | phpMyAdmin | 8080 | Port Apache listens on inside the container. |
| `UPLOAD_LIMIT` | phpMyAdmin | 64M | Largest file you can import through the web interface. |
| `HIDE_PHP_VERSION` | phpMyAdmin | true | Stops PHP from adding its version to response headers. |
| `PMA_ABSOLUTE_URI` | phpMyAdmin | - | Public URL of phpMyAdmin, used for links and redirects behind Railway's proxy. |
| `PMA_BLOWFISH_SECRET` | phpMyAdmin | (secret) | Generated key that encrypts login cookies. Keeping it fixed means logins survive redeploys. |
| `PMA_USER_CONFIG_BASE64` | phpMyAdmin | PD9waHAKLy8gS2VlcCB0aGUgY29va2llIGVuY3J5cHRpb24ga2V5IHN0YWJsZSBhY3Jvc3MgcmVkZXBsb3lzLCBzbyBsb2dpbnMgc3Vydml2ZS4KJHNlY3JldCA9IGdldGVudignUE1BX0JMT1dGSVNIX1NFQ1JFVCcpOwppZiAoaXNfc3RyaW5nKCRzZWNyZXQpICYmIHN0cmxlbigkc2VjcmV0KSA9PT0gNjQgJiYgY3R5cGVfeGRpZ2l0KCRzZWNyZXQpKSB7CiAgICAkY2ZnWydibG93ZmlzaF9zZWNyZXQnXSA9IHNvZGl1bV9oZXgyYmluKCRzZWNyZXQpOwp9Cg== | Small phpMyAdmin config, base64 encoded, that loads PMA_BLOWFISH_SECRET. Leave as is. |
| `MYSQLHOST` | MySQL | - | Private domain name of the MySQL service. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | Connection URL for other services in the project. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for the Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for the Data panel. |
| `GLIBC_TUNABLES` | MySQL | glibc.malloc.trim_threshold=131072:glibc.malloc.mmap_threshold=4194304 | Memory allocator settings that make MySQL hand freed memory back to the system. |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first start. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL. Also your phpMyAdmin login password. |

## Configuration

- **Start command:** `sh -c 'rm -f /etc/apache2/mods-enabled/mpm_event.* /etc/apache2/mods-enabled/mpm_worker.* && chown www-data:www-data /sessions && chmod 700 /sessions && exec /docker-entrypoint.sh apache2-foreground'`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/sessions`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0`
- **Volume:** `/var/lib/mysql`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/phpmyadmin-with-mysql)
