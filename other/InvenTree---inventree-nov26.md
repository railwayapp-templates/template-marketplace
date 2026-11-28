# Deploy InvenTree on Railway

Self-hosted inventory management — parts, stock, BOMs & orders.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/inventree-nov26)

## About

InvenTree is open-source inventory management software for tracking parts, stock levels, suppliers, and purchase and sales orders. It ships a web dashboard, a documented REST API, barcode support, and a plugin system — a self-hosted alternative to spreadsheet stock control and to SaaS tools like Sortly, Katana or Odoo Inventory, built for hardware teams, electronics workshops, labs, makerspaces and small manufacturers.

InvenTree is a Django application that needs more than a single container: a PostgreSQL database, Redis for caching and the background task queue, a persistent volume for uploaded media and generated reports, and a worker process for scheduled and asynchronous jobs. This template wires all of that together in three services. The web service runs nginx in front of gunicorn so `/static/` and `/media/` are served correctly over Railway's single public port, and the django-q2 background worker runs alongside it so both share one volume — there is no S3 bucket or object storage to configure. Database and cache credentials are injected from the Postgres and Redis services, and migrations plus static collection run automatically on every deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| InvenTree | [Amritasha/inventree-railway-nginx](https://github.com/Amritasha/inventree-railway-nginx) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | InvenTree | 8080 | Public nginx port |
| `INVENTREE_DEBUG` | InvenTree | False | Disable debug mode |
| `INVENTREE_DB_HOST` | InvenTree | - | Postgres host |
| `INVENTREE_DB_NAME` | InvenTree | - | Postgres database name |
| `INVENTREE_DB_PORT` | InvenTree | - | Postgres port |
| `INVENTREE_DB_USER` | InvenTree | (secret) | Postgres user |
| `INVENTREE_SITE_URL` | InvenTree | - | Public-facing URL |
| `INVENTREE_WEB_ADDR` | InvenTree | 127.0.0.1 | Bind gunicorn to loopback |
| `INVENTREE_WEB_PORT` | InvenTree | 8000 | Internal gunicorn port |
| `INVENTREE_DB_ENGINE` | InvenTree | postgresql | Database backend engine |
| `INVENTREE_LOG_LEVEL` | InvenTree | WARNING | Logging verbosity |
| `INVENTREE_ADMIN_USER` | InvenTree | (secret) | Initial admin username |
| `INVENTREE_CACHE_HOST` | InvenTree | - | Redis host |
| `INVENTREE_CACHE_PORT` | InvenTree | - | Redis port |
| `INVENTREE_SECRET_KEY` | InvenTree | (secret) | Cryptographic signing key |
| `INVENTREE_ADMIN_EMAIL` | InvenTree | - | Initial admin email address |
| `INVENTREE_AUTO_UPDATE` | InvenTree | True | Run migrations on startup |
| `INVENTREE_DB_PASSWORD` | InvenTree | (secret) | Postgres password |
| `INVENTREE_ALLOWED_HOSTS` | InvenTree | * | Allowed HTTP hosts |
| `INVENTREE_CACHE_ENABLED` | InvenTree | True | Enable Redis caching |
| `INVENTREE_ADMIN_PASSWORD` | InvenTree | (secret) | Initial admin password |
| `INVENTREE_CACHE_PASSWORD` | InvenTree | (secret) | Redis auth password |
| `INVENTREE_STORAGE_TARGET` | InvenTree | local | Store media on the mounted volume |
| `INVENTREE_PLUGINS_ENABLED` | InvenTree | True | Enable plugin system |
| `INVENTREE_TRUSTED_ORIGINS` | InvenTree | - | CSRF trusted origins |
| `INVENTREE_GUNICORN_WORKERS` | InvenTree | 2 | Gunicorn worker processes |
| `INVENTREE_USE_X_FORWARDED_HOST` | InvenTree | True | Trust X-Forwarded-Host header |
| `INVENTREE_USE_X_FORWARDED_PORT` | InvenTree | True | Trust X-Forwarded-Port header |
| `INVENTREE_USE_X_FORWARDED_PROTO` | InvenTree | True | Trust X-Forwarded-Proto header |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `REDISHOST` | Redis | - | Internal Redis service hostname |
| `REDISPORT` | Redis | 6379 | Redis server listening port |
| `REDISUSER` | Redis | default | Redis default authentication user |
| `REDIS_URL` | Redis | - | Internal Redis connection string |
| `REDISPASSWORD` | Redis | (secret) | Redis password environment reference |
| `REDIS_PASSWORD` | Redis | (secret) | Password for Redis authentication |
| `REDIS_PUBLIC_URL` | Redis | - | Public Redis connection URL |

## Configuration

- **Healthcheck:** `/api/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/inventree/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/inventree-nov26)
