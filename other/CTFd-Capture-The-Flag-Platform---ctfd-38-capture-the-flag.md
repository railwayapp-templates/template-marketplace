# Deploy CTFd Capture The Flag Platform on Railway

CTF platform with MariaDB and Redis, admin pre-created, no open setup page

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ctfd-38-capture-the-flag)

## About

CTFd is an open-source Capture The Flag platform for security competitions, training and classroom exercises. This community template runs CTFd 3.8.9 with MariaDB and Redis, finishes CTFd's setup wizard for you from Railway variables, and creates the administrator before the site goes online, so the setup page is never open on the internet.

CTFd is a Python (Flask) web application. In production it needs a relational database for users, teams, challenges and submissions, a Redis cache for sessions, scoreboard caching and rate limits, and persistent storage for challenge files. This template runs the official CTFd image with Gunicorn (gevent workers), MariaDB 10.11 LTS with the character set and timeouts CTFd's own docker-compose uses, and Redis with a password. Uploaded challenge files live on a Railway volume. On a fresh instance CTFd normally shows a public `/setup` page where the first visitor becomes the administrator; here a start script runs database migrations and completes that setup from variables before the web server starts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CTFd | [baranberkay96/ctfd-railway](https://github.com/baranberkay96/ctfd-railway) (branch: main) (root: /services/ctfd) | Web service |
| Redis | `redis:8.8.4-alpine@sha256:1273af45b299d2b8b60d0e400d90aa6c2c5b1794f01d6a7ca60ff3ba6e65efb5` | Database |
| MariaDB | `mariadb:10.11.19@sha256:e5fe75b2b9de0eb9f6f9a4d9c97272fb3a7480e389ccd487a786bab2a12cc0d7` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | CTFd | 8000 | Port CTFd's web server listens on (Railway's healthcheck and domain use it). |
| `WORKERS` | CTFd | 2 | Gunicorn worker processes (gevent). Raise for big events together with the service's memory. |
| `CTFD_NAME` | CTFd | CTF | Name of your event, used by the first-boot setup (change it later in Admin Panel > Config). |
| `REDIS_URL` | CTFd | - | Redis cache (sessions, scoreboard cache, rate limits) on the private network. |
| `SECRET_KEY` | CTFd | (secret) | Signs sessions and tokens. Keep it unchanged after the first boot. |
| `DATABASE_URL` | CTFd | - | MariaDB connection on the private network. |
| `REVERSE_PROXY` | CTFd | true | Trust Railway's proxy headers (real client IPs, https links). |
| `UPLOAD_FOLDER` | CTFd | /var/uploads | Challenge files and uploads (on the volume). |
| `CTFD_USER_MODE` | CTFd | users | users = players compete alone; teams = players join teams. Used by the first-boot setup. |
| `CTFD_ADMIN_NAME` | CTFd | admin | Administrator created by the first-boot setup (no open /setup page). |
| `CTFD_ADMIN_EMAIL` | CTFd | admin@example.com | E-mail of the administrator (change it later in the admin's profile). |
| `CTFD_DESCRIPTION` | CTFd | - | Short event description for the first-boot setup. |
| `CTFD_REGISTRATION` | CTFd | public | public = anyone can register; private = only admins create accounts. Used by the first-boot setup. |
| `SERVER_SENT_EVENTS` | CTFd | true | Live notifications to players (server-sent events). |
| `CTFD_ADMIN_PASSWORD` | CTFd | (secret) | Administrator password (8-128 characters). Used on the first boot, or with CTFD_ADMIN_PASSWORD_RESET=true. |
| `CTFD_ADMIN_PASSWORD_RESET` | CTFd | (secret) | true = set the administrator's password to CTFD_ADMIN_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `MYSQLHOST` | MariaDB | - | Private hostname of this database (for the Data panel and other services). |
| `MYSQLPORT` | MariaDB | 3306 | MariaDB port (private network). |
| `MYSQLUSER` | MariaDB | - | User for the Data panel. |
| `MARIADB_USER` | MariaDB | (secret) | CTFd's database user, created on the first boot. |
| `MYSQLDATABASE` | MariaDB | - | Database for the Data panel. |
| `MYSQLPASSWORD` | MariaDB | (secret) | Password of MYSQLUSER. |
| `MARIADB_DATABASE` | MariaDB | ctfd | Database created on the first boot (CTFd's database). |
| `MARIADB_PASSWORD` | MariaDB | (secret) | App user password, generated at deploy. Changing it later needs ALTER USER as well. |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Run mariadb-upgrade automatically after an image upgrade. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Root password, generated at deploy (letters and digits, URL-safe). MariaDB root account for admin tasks; CTFd connects with its own MARIADB_USER. Changing it later needs ALTER USER as well. |
| `MARIADB_INNODB_BUFFER_POOL_SIZE` | MariaDB | 256M | InnoDB buffer pool (main memory knob). Raise it for large events. |

## Configuration

- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/uploads`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH --maxmemory 256mb --maxmemory-policy allkeys-lru"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf /var/lib/mysql/lost+found && exec docker-entrypoint.sh mariadbd --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --wait_timeout=28800 --log-warnings=0 '--bind-address=*' --innodb-buffer-pool-size=${MARIADB_INNODB_BUFFER_POOL_SIZE:-256M}"`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Tags:** ctfd, ctf, capture-the-flag, security, cybersecurity · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/ctfd-38-capture-the-flag)
