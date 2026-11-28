# Deploy Laravel Starter Kit Livewire Class Components (MariaDB) on Railway

Livewire class components kit powered by FrankenPHP and MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-livewire-class-mariadb)

## About

Laravel Starter Kit Livewire Class Components (MariaDB) deploys Laravel's official Livewire starter kit with class-based components, built with Livewire, Flux UI and Tailwind CSS. It runs an APP service on the Server Side Up FrankenPHP image, dedicated Queue and Scheduler workers, a managed MariaDB database and S3-compatible file storage on a Railway Bucket.

This template builds the application from the public repository https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components with its own Dockerfiles. Railway builds three services from the same source: APP serves the site on port 8080 and runs database migrations when it starts, Queue runs `php artisan queue:work`, and Scheduler runs `php artisan schedule:work`. MariaDB also stores cache, sessions and queued jobs, as Laravel does by default. Uploaded files go to the bucket through Laravel's `s3` disk. Variables such as `APP_KEY`, `APP_URL`, the database URL and the bucket credentials are preconfigured, and the health check uses `/up`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Scheduler | [hosmelq/railway-template-laravel-starter-kit-livewire-class-components](https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components) | Worker |
| APP | [hosmelq/railway-template-laravel-starter-kit-livewire-class-components](https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components) | Web service |
| Queue | [hosmelq/railway-template-laravel-starter-kit-livewire-class-components](https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components) | Worker |
| MariaDB | `mariadb:11.8` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_URL` | Scheduler | - | Database connection URL. |
| `APP_ENV` | Scheduler | production | Application environment. |
| `APP_KEY` | Scheduler | - | Application encryption key. |
| `APP_URL` | Scheduler | - | Public application URL. |
| `AWS_BUCKET` | Scheduler | - | S3 compatible storage bucket name. |
| `LOG_CHANNEL` | Scheduler | stderr | Sends application logs to stderr. |
| `AWS_ENDPOINT` | Scheduler | - | S3 compatible storage endpoint URL. |
| `BCRYPT_ROUNDS` | Scheduler | 12 | Bcrypt work factor for password hashing. |
| `DB_CONNECTION` | Scheduler | mariadb | Database driver. |
| `FILESYSTEM_DISK` | Scheduler | s3 | Default filesystem disk for uploads. |
| `AWS_ACCESS_KEY_ID` | Scheduler | - | S3 compatible storage access key. |
| `AWS_DEFAULT_REGION` | Scheduler | - | S3 compatible storage region. |
| `LOG_STDERR_FORMATTER` | Scheduler | \Monolog\Formatter\JsonFormatter | Formats stderr logs as JSON for structured logging. |
| `AWS_SECRET_ACCESS_KEY` | Scheduler | (secret) | S3 compatible storage secret key. |
| `DB_URL` | APP | - | Database connection URL. |
| `APP_ENV` | APP | production | Application environment. |
| `APP_KEY` | APP | - | Application encryption key. |
| `APP_URL` | APP | - | Public application URL. |
| `AWS_BUCKET` | APP | - | S3 compatible storage bucket name. |
| `LOG_CHANNEL` | APP | stderr | Sends application logs to stderr. |
| `AWS_ENDPOINT` | APP | - | S3 compatible storage endpoint URL. |
| `BCRYPT_ROUNDS` | APP | 12 | Bcrypt work factor for password hashing. |
| `DB_CONNECTION` | APP | mariadb | Database driver. |
| `FILESYSTEM_DISK` | APP | s3 | Default filesystem disk for uploads. |
| `AWS_ACCESS_KEY_ID` | APP | - | S3 compatible storage access key. |
| `AWS_DEFAULT_REGION` | APP | - | S3 compatible storage region. |
| `LOG_STDERR_FORMATTER` | APP | \Monolog\Formatter\JsonFormatter | Formats stderr logs as JSON for structured logging. |
| `AWS_SECRET_ACCESS_KEY` | APP | (secret) | S3 compatible storage secret key. |
| `DB_URL` | Queue | - | Database connection URL. |
| `APP_ENV` | Queue | production | Application environment. |
| `APP_KEY` | Queue | - | Application encryption key. |
| `APP_URL` | Queue | - | Public application URL. |
| `AWS_BUCKET` | Queue | - | S3 compatible storage bucket name. |
| `LOG_CHANNEL` | Queue | stderr | Sends application logs to stderr. |
| `AWS_ENDPOINT` | Queue | - | S3 compatible storage endpoint URL. |
| `BCRYPT_ROUNDS` | Queue | 12 | Bcrypt work factor for password hashing. |
| `DB_CONNECTION` | Queue | mariadb | Database driver. |
| `FILESYSTEM_DISK` | Queue | s3 | Default filesystem disk for uploads. |
| `AWS_ACCESS_KEY_ID` | Queue | - | S3 compatible storage access key. |
| `AWS_DEFAULT_REGION` | Queue | - | S3 compatible storage region. |
| `LOG_STDERR_FORMATTER` | Queue | \Monolog\Formatter\JsonFormatter | Formats stderr logs as JSON for structured logging. |
| `AWS_SECRET_ACCESS_KEY` | Queue | (secret) | S3 compatible storage secret key. |
| `MARIADB_URL` | MariaDB | - | URL to connect to MariaDB over the private network. |
| `MARIADB_DATABASE` | MariaDB | railway | Database created on first start. |
| `MARIADB_PUBLIC_URL` | MariaDB | - | URL to connect to MariaDB from outside Railway. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Root password for MariaDB. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mariadbd --innodb-use-native-aio=0`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`

**Category:** Starters · **Languages:** Blade, PHP, Dockerfile, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/laravel-livewire-class-mariadb)
