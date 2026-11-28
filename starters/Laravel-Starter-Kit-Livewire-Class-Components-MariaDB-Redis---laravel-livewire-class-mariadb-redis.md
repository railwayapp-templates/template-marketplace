# Deploy Laravel Starter Kit Livewire Class Components (MariaDB, Redis) on Railway

Livewire class components kit powered by FrankenPHP, MariaDB and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-livewire-class-mariadb-redis)

## About

Laravel Starter Kit Livewire Class Components (MariaDB, Redis) deploys Laravel's official Livewire starter kit with class-based components, built with Livewire, Flux UI and Tailwind CSS. It runs an APP service on the Server Side Up FrankenPHP image, dedicated Queue and Scheduler workers, a managed MariaDB database, Redis for cache, sessions and queues, and S3-compatible file storage on a Railway Bucket.

This template builds the application from the public repository https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components with its own Dockerfiles. Railway builds three services from the same source: APP serves the site on port 8080 and runs database migrations when it starts, Queue runs `php artisan queue:work`, and Scheduler runs `php artisan schedule:work`. Redis stores cache, sessions and queued jobs. Uploaded files go to the bucket through Laravel's `s3` disk. Variables such as `APP_KEY`, `APP_URL`, the database URL and the bucket credentials are preconfigured, and the health check uses `/up`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| APP | [hosmelq/railway-template-laravel-starter-kit-livewire-class-components](https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components) | Web service |
| MariaDB | `mariadb:11.8` | Database |
| Redis | `redis:8.2.1` | Database |
| Scheduler | [hosmelq/railway-template-laravel-starter-kit-livewire-class-components](https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components) | Worker |
| Queue | [hosmelq/railway-template-laravel-starter-kit-livewire-class-components](https://github.com/hosmelq/railway-template-laravel-starter-kit-livewire-class-components) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_URL` | APP | - | Database connection URL. |
| `APP_ENV` | APP | production | Application environment. |
| `APP_KEY` | APP | - | Application encryption key. |
| `APP_URL` | APP | - | Public application URL. |
| `REDIS_URL` | APP | - | Redis server URL. |
| `AWS_BUCKET` | APP | - | S3 compatible storage bucket name. |
| `CACHE_STORE` | APP | redis | Cache store driver. |
| `LOG_CHANNEL` | APP | stderr | Sends application logs to stderr. |
| `AWS_ENDPOINT` | APP | - | S3 compatible storage endpoint URL. |
| `BCRYPT_ROUNDS` | APP | 12 | Bcrypt work factor for password hashing. |
| `DB_CONNECTION` | APP | mariadb | Database driver. |
| `SESSION_DRIVER` | APP | redis | Session driver. |
| `FILESYSTEM_DISK` | APP | s3 | Default filesystem disk for uploads. |
| `QUEUE_CONNECTION` | APP | redis | Queue connection driver. |
| `AWS_ACCESS_KEY_ID` | APP | - | S3 compatible storage access key. |
| `AWS_DEFAULT_REGION` | APP | - | S3 compatible storage region. |
| `LOG_STDERR_FORMATTER` | APP | \Monolog\Formatter\JsonFormatter | Formats stderr logs as JSON for structured logging. |
| `AWS_SECRET_ACCESS_KEY` | APP | (secret) | S3 compatible storage secret key. |
| `MARIADB_URL` | MariaDB | - | URL to connect to MariaDB over the private network. |
| `MARIADB_DATABASE` | MariaDB | railway | Database created on first start. |
| `MARIADB_PUBLIC_URL` | MariaDB | - | URL to connect to MariaDB from outside Railway. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Root password for MariaDB. |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `DB_URL` | Scheduler | - | Database connection URL. |
| `APP_ENV` | Scheduler | production | Application environment. |
| `APP_KEY` | Scheduler | - | Application encryption key. |
| `APP_URL` | Scheduler | - | Public application URL. |
| `REDIS_URL` | Scheduler | - | Redis server URL. |
| `AWS_BUCKET` | Scheduler | - | S3 compatible storage bucket name. |
| `CACHE_STORE` | Scheduler | redis | Cache store driver. |
| `LOG_CHANNEL` | Scheduler | stderr | Sends application logs to stderr. |
| `AWS_ENDPOINT` | Scheduler | - | S3 compatible storage endpoint URL. |
| `BCRYPT_ROUNDS` | Scheduler | 12 | Bcrypt work factor for password hashing. |
| `DB_CONNECTION` | Scheduler | mariadb | Database driver. |
| `SESSION_DRIVER` | Scheduler | redis | Session driver. |
| `FILESYSTEM_DISK` | Scheduler | s3 | Default filesystem disk for uploads. |
| `QUEUE_CONNECTION` | Scheduler | redis | Queue connection driver. |
| `AWS_ACCESS_KEY_ID` | Scheduler | - | S3 compatible storage access key. |
| `AWS_DEFAULT_REGION` | Scheduler | - | S3 compatible storage region. |
| `LOG_STDERR_FORMATTER` | Scheduler | \Monolog\Formatter\JsonFormatter | Formats stderr logs as JSON for structured logging. |
| `AWS_SECRET_ACCESS_KEY` | Scheduler | (secret) | S3 compatible storage secret key. |
| `DB_URL` | Queue | - | Database connection URL. |
| `APP_ENV` | Queue | production | Application environment. |
| `APP_KEY` | Queue | - | Application encryption key. |
| `APP_URL` | Queue | - | Public application URL. |
| `REDIS_URL` | Queue | - | Redis server URL. |
| `AWS_BUCKET` | Queue | - | S3 compatible storage bucket name. |
| `CACHE_STORE` | Queue | redis | Cache store driver. |
| `LOG_CHANNEL` | Queue | stderr | Sends application logs to stderr. |
| `AWS_ENDPOINT` | Queue | - | S3 compatible storage endpoint URL. |
| `BCRYPT_ROUNDS` | Queue | 12 | Bcrypt work factor for password hashing. |
| `DB_CONNECTION` | Queue | mariadb | Database driver. |
| `SESSION_DRIVER` | Queue | redis | Session driver. |
| `FILESYSTEM_DISK` | Queue | s3 | Default filesystem disk for uploads. |
| `QUEUE_CONNECTION` | Queue | redis | Queue connection driver. |
| `AWS_ACCESS_KEY_ID` | Queue | - | S3 compatible storage access key. |
| `AWS_DEFAULT_REGION` | Queue | - | S3 compatible storage region. |
| `LOG_STDERR_FORMATTER` | Queue | \Monolog\Formatter\JsonFormatter | Formats stderr logs as JSON for structured logging. |
| `AWS_SECRET_ACCESS_KEY` | Queue | (secret) | S3 compatible storage secret key. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mariadbd --innodb-use-native-aio=0`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`

**Category:** Starters · **Languages:** Blade, PHP, Dockerfile, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/laravel-livewire-class-mariadb-redis)
