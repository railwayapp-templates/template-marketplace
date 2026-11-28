# Deploy drobek on Railway

Cloud workspace for agent-built web apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drobek)

## About

drobek is an open-source (AGPL-3.0) cloud workspace for agent-built web apps. Your AI agent connects over MCP, writes the files, and drobek compiles them, keeps every write as a version with its own preview URL, and publishes the app when you ask. A dashboard covers secrets, data and users.

drobek is one Node.js process plus Postgres and Redis. The template runs the official image `ghcr.io/freema/drobek` with Railway's managed Postgres and Redis on the private network, and a volume at `/data` for uploads, assets and installed modules. Railway's edge terminates TLS. This template is a personal instance that needs no domain of your own: the dashboard and MCP live on one Railway URL, your apps under a second one at `/apps//`, served through a small proxy service from the same image. Sign-in works with e-mailed codes, so you need a Resend API key or an SMTP server. The database migrates itself on the first start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| apps | `ghcr.io/freema/drobek:latest` | Web service |
| drobek | `ghcr.io/freema/drobek:latest` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | apps | 3000 | Port Railway routes to. |
| `APPS_BASE_URL` | apps | - | This service's public origin (the apps origin). |
| `APPS_PROXY_TARGET` | apps | - | drobek over the private network. |
| `PORT` | drobek | 3000 | Port Railway routes to. |
| `NODE_ENV` | drobek | production | Production mode. |
| `FILES_DIR` | drobek | /data/files | Uploads of the files module, on the /data volume. |
| `REDIS_URL` | drobek | - | Private Redis connection string. |
| `ASSETS_DIR` | drobek | /data/assets | App assets, on the /data volume. |
| `EMAIL_FROM` | drobek | - | Required. Sender of sign-in codes, on a domain verified with your mail provider, e.g. drobek <no-reply@example.com>. |
| `DATABASE_URL` | drobek | - | Private Postgres connection string. |
| `APPS_BASE_URL` | drobek | - | Apps origin: the domain of the apps service. |
| `DROBEK_MODULES` | drobek | auth,email,forms,data,proxy,files,sync,oidc,webhooks | Built-in platform modules this server runs. |
| `PUBLIC_APP_URL` | drobek | - | Dashboard origin (OAuth issuer, MCP at /mcp). |
| `RESEND_API_KEY` | drobek | (secret) | Resend API key (with EMAIL_TRANSPORT=resend). Get it at resend.com/api-keys. |
| `EMAIL_TRANSPORT` | drobek | resend | How sign-in codes are sent: resend or smtp. |
| `SUPERADMIN_EMAIL` | drobek | - | Required. Your sign-in e-mail — exactly one address; the only account of this instance. |
| `APPS_ROUTING_MODE` | drobek | path | Apps live under APPS_BASE_URL/apps/<slug>/ — no own domain or DNS needed. One owner only. |
| `DROBEK_MASTER_KEY` | drobek | - | Encryption key for app secrets. Generated; back it up. |
| `DROBEK_MODULES_DIR` | drobek | /data/modules | Installed platform modules, on the /data volume. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `node dist/server/apps-proxy.js`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/drobek)
