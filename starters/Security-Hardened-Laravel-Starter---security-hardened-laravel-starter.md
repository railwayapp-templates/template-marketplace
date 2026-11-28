# Deploy Security-Hardened Laravel Starter on Railway

Hardened Laravel 13 starter — PHP 8.5.13, MySQL 9.7 LTS, Sanctum auth.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/security-hardened-laravel-starter)

## About

A production-wired, security-hardened Laravel 13 starter: PHP 8.5.13 (exact pin) + MySQL 9.7 LTS + Sanctum API auth, behind php-fpm + nginx — no mod_php, no token guard, no demo stubs.

Hosting this starter on Railway uses two services: the Laravel app, deployed from the GitHub repo with a Dockerfile builder (php:8.5.13-fpm-alpine, nginx, and php-fpm), and the Railway MySQL service. The Laravel app is the only public service, exposed at an auto-generated Railway domain on port 80. The Laravel app connects to the MySQL service over Railway's private network using the `DATABASE_URL` and other service variables, with sessions persisted in MySQL. To deploy this starter to Railway, select this template and click Deploy Now.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:9.7.4@sha256:c1bd2dbe9bbe17691b380547e2a804e853692a38434b9a7d994fc03c226a359d` | Database |
| laravel-starter-railway | [AdeelAhmedKhan/laravel-starter-railway](https://github.com/AdeelAhmedKhan/laravel-starter-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Railway Private Domain Name. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | - | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL. |
| `MYSQL_USER` | MySQL | (secret) | MySQL user to be created on image startup. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | MySQL password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_PASSWORD` | MySQL | (secret) | Password for the MySQL user. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB. |
| `APP_KEY` | laravel-starter-railway | - | Required. Generate your own unique key with: php artisan key:generate --show — never reuse a key from another deploy. |
| `APP_URL` | laravel-starter-railway | - | The deploy's public domain — set this to the domain generated for the app service (Networking → Generate Domain). |
| `DATABASE_URL` | laravel-starter-railway | - | MySQL connection string, referenced from the MySQL service. |
| `DB_CONNECTION` | laravel-starter-railway | mysql | Laravel database connection — MySQL. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/usr/local/bin/entrypoint.sh`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** PHP, Blade, Dockerfile, Shell, JavaScript, CSS

[View on Railway →](https://railway.com/deploy/security-hardened-laravel-starter)
