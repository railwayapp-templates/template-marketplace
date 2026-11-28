# Deploy Baserow 2.4 No-Code Database (Postgres, Redis, Celery, S3) on Railway

Open-source Airtable alternative: API, Celery workers and Bucket files.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/baserow-24-no-code-database-postgres-red)

## About

Baserow is an open-source no-code database and Airtable alternative: build tables, views, forms and apps on top of PostgreSQL, with a REST API and real-time collaboration. This template runs Baserow 2.4 as separate services (API, web frontend, Celery workers, scheduler and gateway) with PostgreSQL 18, Redis and a Railway Bucket for files.

Baserow's official multi-service layout splits work across a Django API, a Nuxt web frontend, two Celery workers (fast jobs and slow exports or imports), a Celery beat scheduler and a Caddy gateway. They share PostgreSQL, Redis and a file store. Upstream uses a shared Docker volume for files; Railway volumes cannot be shared between services, so this template stores uploads, thumbnails and exports in a private Railway Bucket and serves them through signed URLs.

The backend start script waits for Postgres, runs migrations, sets the Bucket's CORS rule and creates the first admin before the API accepts requests, then closes public sign-up. Only the MIT-licensed open-source edition is loaded (`BASEROW_OSS_ONLY`).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Celery Beat | `baserow/backend:2.4.3@sha256:52d77853dca3d533d1e5514b37adc763908486e74fa3ae0b35238c72658eb4c1` | Worker |
| Export Worker | `baserow/backend:2.4.3@sha256:52d77853dca3d533d1e5514b37adc763908486e74fa3ae0b35238c72658eb4c1` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Celery Worker | `baserow/backend:2.4.3@sha256:52d77853dca3d533d1e5514b37adc763908486e74fa3ae0b35238c72658eb4c1` | Worker |
| Backend | [baranberkay96/baserow-railway](https://github.com/baranberkay96/baserow-railway) (branch: main) (root: /services/backend) | Worker |
| Baserow | [baranberkay96/baserow-railway](https://github.com/baranberkay96/baserow-railway) (branch: main) (root: /services/gateway) | Web service |
| Frontend | `baserow/web-frontend:2.4.3@sha256:6f64f0791f0ab8252323f54d34f5ed880e70bef580825cd10920ae2d38392092` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Baserow (cache, websockets, Celery broker). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `REDIS_URL` | Celery Beat | - | Same as on Backend (reference). Redis for cache, realtime updates and the Celery queues.. |
| `EMAIL_SMTP` | Celery Beat | - | Same as on Backend (reference). Optional: set to true to send e-mail (invitations, password resets, notifications) through SMTP. |
| `FROM_EMAIL` | Celery Beat | - | Same as on Backend (reference). Optional sender address, e.g. |
| `SECRET_KEY` | Celery Beat | (secret) | Same as on Backend (reference). Django secret key, shared with the Celery services. |
| `DATABASE_URL` | Celery Beat | - | Same as on Backend (reference). PostgreSQL connection over the private network (pgvector is enabled automatically).. |
| `AWS_DEFAULT_ACL` | Celery Beat | - | Same as on Backend (reference). Files stay private; browsers get signed URLs.. |
| `EMAIL_SMTP_HOST` | Celery Beat | - | Same as on Backend (reference). Optional SMTP server.. |
| `EMAIL_SMTP_PORT` | Celery Beat | - | Same as on Backend (reference). Optional SMTP port, e.g. |
| `EMAIL_SMTP_USER` | Celery Beat | (secret) | Same as on Backend (reference). Optional SMTP user.. |
| `BASEROW_OSS_ONLY` | Celery Beat | - | Same as on Backend (reference). true = load only the MIT-licensed open-source edition (no premium/enterprise code). |
| `AWS_ACCESS_KEY_ID` | Celery Beat | - | Same as on Backend (reference). Railway Bucket access key.. |
| `AWS_S3_REGION_NAME` | Celery Beat | - | Same as on Backend (reference). Railway Bucket region.. |
| `BASEROW_PUBLIC_URL` | Celery Beat | - | Same as on Backend (reference). Public URL of Baserow (the Baserow gateway service). |
| `EMAIL_SMTP_USE_TLS` | Celery Beat | - | Same as on Backend (reference). Optional: true for STARTTLS.. |
| `AWS_S3_ENDPOINT_URL` | Celery Beat | - | Same as on Backend (reference). Railway Bucket S3 endpoint.. |
| `EMAIL_SMTP_PASSWORD` | Celery Beat | (secret) | Same as on Backend (reference). Optional SMTP password.. |
| `PRIVATE_BACKEND_URL` | Celery Beat | - | Same as on Backend (reference). Backend URL on the private network (used by the frontend, the gateway and internal tools).. |
| `AWS_QUERYSTRING_AUTH` | Celery Beat | - | Same as on Backend (reference). Serve files through signed, expiring URLs.. |
| `AWS_SECRET_ACCESS_KEY` | Celery Beat | (secret) | Same as on Backend (reference). Railway Bucket secret key.. |
| `AWS_QUERYSTRING_EXPIRE` | Celery Beat | - | Same as on Backend (reference). Lifetime of signed file URLs in seconds (1 day).. |
| `AWS_S3_ADDRESSING_STYLE` | Celery Beat | - | Same as on Backend (reference). Railway Buckets use virtual-hosted-style URLs.. |
| `AWS_STORAGE_BUCKET_NAME` | Celery Beat | - | Same as on Backend (reference). Railway Bucket for uploaded files, thumbnails and exports (shared by the backend and the Celery workers).. |
| `BASEROW_JWT_SIGNING_KEY` | Celery Beat | - | Same as on Backend (reference). Signs login tokens. |
| `AWS_S3_SIGNATURE_VERSION` | Celery Beat | - | Same as on Backend (reference). Signature version for signed file URLs.. |
| `BASEROW_AMOUNT_OF_WORKERS` | Celery Beat | - | Same as on Backend (reference). Celery concurrency per worker service (default would follow the host's CPU count).. |
| `BASEROW_ENABLE_SECURE_PROXY_SSL_HEADER` | Celery Beat | - | Same as on Backend (reference). Trust X-Forwarded-Proto from Railway's HTTPS edge.. |
| `REDIS_URL` | Export Worker | - | Same as on Backend (reference). Redis for cache, realtime updates and the Celery queues.. |
| `EMAIL_SMTP` | Export Worker | - | Same as on Backend (reference). Optional: set to true to send e-mail (invitations, password resets, notifications) through SMTP. |
| `FROM_EMAIL` | Export Worker | - | Same as on Backend (reference). Optional sender address, e.g. |
| `SECRET_KEY` | Export Worker | (secret) | Same as on Backend (reference). Django secret key, shared with the Celery services. |
| `DATABASE_URL` | Export Worker | - | Same as on Backend (reference). PostgreSQL connection over the private network (pgvector is enabled automatically).. |
| `AWS_DEFAULT_ACL` | Export Worker | - | Same as on Backend (reference). Files stay private; browsers get signed URLs.. |
| `EMAIL_SMTP_HOST` | Export Worker | - | Same as on Backend (reference). Optional SMTP server.. |
| `EMAIL_SMTP_PORT` | Export Worker | - | Same as on Backend (reference). Optional SMTP port, e.g. |
| `EMAIL_SMTP_USER` | Export Worker | (secret) | Same as on Backend (reference). Optional SMTP user.. |
| `BASEROW_OSS_ONLY` | Export Worker | - | Same as on Backend (reference). true = load only the MIT-licensed open-source edition (no premium/enterprise code). |
| `AWS_ACCESS_KEY_ID` | Export Worker | - | Same as on Backend (reference). Railway Bucket access key.. |
| `AWS_S3_REGION_NAME` | Export Worker | - | Same as on Backend (reference). Railway Bucket region.. |
| `BASEROW_PUBLIC_URL` | Export Worker | - | Same as on Backend (reference). Public URL of Baserow (the Baserow gateway service). |
| `EMAIL_SMTP_USE_TLS` | Export Worker | - | Same as on Backend (reference). Optional: true for STARTTLS.. |
| `AWS_S3_ENDPOINT_URL` | Export Worker | - | Same as on Backend (reference). Railway Bucket S3 endpoint.. |
| `EMAIL_SMTP_PASSWORD` | Export Worker | (secret) | Same as on Backend (reference). Optional SMTP password.. |
| `PRIVATE_BACKEND_URL` | Export Worker | - | Same as on Backend (reference). Backend URL on the private network (used by the frontend, the gateway and internal tools).. |
| `AWS_QUERYSTRING_AUTH` | Export Worker | - | Same as on Backend (reference). Serve files through signed, expiring URLs.. |
| `AWS_SECRET_ACCESS_KEY` | Export Worker | (secret) | Same as on Backend (reference). Railway Bucket secret key.. |
| `AWS_QUERYSTRING_EXPIRE` | Export Worker | - | Same as on Backend (reference). Lifetime of signed file URLs in seconds (1 day).. |
| `AWS_S3_ADDRESSING_STYLE` | Export Worker | - | Same as on Backend (reference). Railway Buckets use virtual-hosted-style URLs.. |
| `AWS_STORAGE_BUCKET_NAME` | Export Worker | - | Same as on Backend (reference). Railway Bucket for uploaded files, thumbnails and exports (shared by the backend and the Celery workers).. |
| `BASEROW_JWT_SIGNING_KEY` | Export Worker | - | Same as on Backend (reference). Signs login tokens. |
| `AWS_S3_SIGNATURE_VERSION` | Export Worker | - | Same as on Backend (reference). Signature version for signed file URLs.. |
| `BASEROW_AMOUNT_OF_WORKERS` | Export Worker | - | Same as on Backend (reference). Celery concurrency per worker service (default would follow the host's CPU count).. |
| `BASEROW_ENABLE_SECURE_PROXY_SSL_HEADER` | Export Worker | - | Same as on Backend (reference). Trust X-Forwarded-Proto from Railway's HTTPS edge.. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Baserow. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDIS_URL` | Celery Worker | - | Same as on Backend (reference). Redis for cache, realtime updates and the Celery queues.. |
| `EMAIL_SMTP` | Celery Worker | - | Same as on Backend (reference). Optional: set to true to send e-mail (invitations, password resets, notifications) through SMTP. |
| `FROM_EMAIL` | Celery Worker | - | Same as on Backend (reference). Optional sender address, e.g. |
| `SECRET_KEY` | Celery Worker | (secret) | Same as on Backend (reference). Django secret key, shared with the Celery services. |
| `DATABASE_URL` | Celery Worker | - | Same as on Backend (reference). PostgreSQL connection over the private network (pgvector is enabled automatically).. |
| `AWS_DEFAULT_ACL` | Celery Worker | - | Same as on Backend (reference). Files stay private; browsers get signed URLs.. |
| `EMAIL_SMTP_HOST` | Celery Worker | - | Same as on Backend (reference). Optional SMTP server.. |
| `EMAIL_SMTP_PORT` | Celery Worker | - | Same as on Backend (reference). Optional SMTP port, e.g. |
| `EMAIL_SMTP_USER` | Celery Worker | (secret) | Same as on Backend (reference). Optional SMTP user.. |
| `BASEROW_OSS_ONLY` | Celery Worker | - | Same as on Backend (reference). true = load only the MIT-licensed open-source edition (no premium/enterprise code). |
| `AWS_ACCESS_KEY_ID` | Celery Worker | - | Same as on Backend (reference). Railway Bucket access key.. |
| `AWS_S3_REGION_NAME` | Celery Worker | - | Same as on Backend (reference). Railway Bucket region.. |
| `BASEROW_PUBLIC_URL` | Celery Worker | - | Same as on Backend (reference). Public URL of Baserow (the Baserow gateway service). |
| `EMAIL_SMTP_USE_TLS` | Celery Worker | - | Same as on Backend (reference). Optional: true for STARTTLS.. |
| `AWS_S3_ENDPOINT_URL` | Celery Worker | - | Same as on Backend (reference). Railway Bucket S3 endpoint.. |
| `EMAIL_SMTP_PASSWORD` | Celery Worker | (secret) | Same as on Backend (reference). Optional SMTP password.. |
| `PRIVATE_BACKEND_URL` | Celery Worker | - | Same as on Backend (reference). Backend URL on the private network (used by the frontend, the gateway and internal tools).. |
| `AWS_QUERYSTRING_AUTH` | Celery Worker | - | Same as on Backend (reference). Serve files through signed, expiring URLs.. |
| `AWS_SECRET_ACCESS_KEY` | Celery Worker | (secret) | Same as on Backend (reference). Railway Bucket secret key.. |
| `AWS_QUERYSTRING_EXPIRE` | Celery Worker | - | Same as on Backend (reference). Lifetime of signed file URLs in seconds (1 day).. |
| `AWS_S3_ADDRESSING_STYLE` | Celery Worker | - | Same as on Backend (reference). Railway Buckets use virtual-hosted-style URLs.. |
| `AWS_STORAGE_BUCKET_NAME` | Celery Worker | - | Same as on Backend (reference). Railway Bucket for uploaded files, thumbnails and exports (shared by the backend and the Celery workers).. |
| `BASEROW_JWT_SIGNING_KEY` | Celery Worker | - | Same as on Backend (reference). Signs login tokens. |
| `AWS_S3_SIGNATURE_VERSION` | Celery Worker | - | Same as on Backend (reference). Signature version for signed file URLs.. |
| `BASEROW_AMOUNT_OF_WORKERS` | Celery Worker | - | Same as on Backend (reference). Celery concurrency per worker service (default would follow the host's CPU count).. |
| `BASEROW_ENABLE_SECURE_PROXY_SSL_HEADER` | Celery Worker | - | Same as on Backend (reference). Trust X-Forwarded-Proto from Railway's HTTPS edge.. |
| `PORT` | Backend | 8000 | Port of the backend API (healthcheck). |
| `REDIS_URL` | Backend | - | Redis for cache, realtime updates and the Celery queues. |
| `EMAIL_SMTP` | Backend | - | Optional: set to true to send e-mail (invitations, password resets, notifications) through SMTP. Outbound SMTP needs Railway Pro. |
| `FROM_EMAIL` | Backend | - | Optional sender address, e.g. baserow@example.com. |
| `SECRET_KEY` | Backend | (secret) | Django secret key, shared with the Celery services. Keep it stable. |
| `DATABASE_URL` | Backend | - | PostgreSQL connection over the private network (pgvector is enabled automatically). |
| `AWS_DEFAULT_ACL` | Backend | private | Files stay private; browsers get signed URLs. |
| `EMAIL_SMTP_HOST` | Backend | - | Optional SMTP server. |
| `EMAIL_SMTP_PORT` | Backend | - | Optional SMTP port, e.g. 587. |
| `EMAIL_SMTP_USER` | Backend | (secret) | Optional SMTP user. |
| `BASEROW_OSS_ONLY` | Backend | true | true = load only the MIT-licensed open-source edition (no premium/enterprise code). Empty = load them too; they need a paid Baserow licence. |
| `AWS_ACCESS_KEY_ID` | Backend | - | Railway Bucket access key. |
| `AWS_S3_REGION_NAME` | Backend | - | Railway Bucket region. |
| `BASEROW_ADMIN_NAME` | Backend | Admin | Display name of the first admin. |
| `BASEROW_PUBLIC_URL` | Backend | - | Public URL of Baserow (the Baserow gateway service). Change it when you add a custom domain, here only; the other services reference it. |
| `EMAIL_SMTP_USE_TLS` | Backend | - | Optional: true for STARTTLS. |
| `AWS_S3_ENDPOINT_URL` | Backend | - | Railway Bucket S3 endpoint. |
| `BASEROW_ADMIN_EMAIL` | Backend | admin@example.com | E-mail (login) of the first admin, created on the first start before the API listens. Change it later in account settings. |
| `BASEROW_BUCKET_CORS` | Backend | true | Set the Bucket CORS rule for BASEROW_PUBLIC_URL on each start (file previews in the browser). false = leave it alone. |
| `EMAIL_SMTP_PASSWORD` | Backend | (secret) | Optional SMTP password. |
| `PRIVATE_BACKEND_URL` | Backend | - | Backend URL on the private network (used by the frontend, the gateway and internal tools). |
| `AWS_QUERYSTRING_AUTH` | Backend | true | Serve files through signed, expiring URLs. |
| `BASEROW_BACKEND_PORT` | Backend | 8000 | Port gunicorn listens on. |
| `AWS_SECRET_ACCESS_KEY` | Backend | (secret) | Railway Bucket secret key. |
| `AWS_QUERYSTRING_EXPIRE` | Backend | 86400 | Lifetime of signed file URLs in seconds (1 day). |
| `BASEROW_ADMIN_PASSWORD` | Backend | (secret) | Password of the first admin (8-256 chars). Generated; read it here to log in. |
| `AWS_S3_ADDRESSING_STYLE` | Backend | virtual | Railway Buckets use virtual-hosted-style URLs. |
| `AWS_STORAGE_BUCKET_NAME` | Backend | - | Railway Bucket for uploaded files, thumbnails and exports (shared by the backend and the Celery workers). |
| `BASEROW_JWT_SIGNING_KEY` | Backend | - | Signs login tokens. Changing it signs everyone out. |
| `AWS_S3_SIGNATURE_VERSION` | Backend | s3v4 | Signature version for signed file URLs. |
| `BASEROW_ALLOW_NEW_SIGNUPS` | Backend | false | Applied once at the first start: false = only invited people can sign up. Change later in Admin > Settings. |
| `BASEROW_AMOUNT_OF_WORKERS` | Backend | 1 | Celery concurrency per worker service (default would follow the host's CPU count). |
| `BASEROW_EXTRA_ALLOWED_HOSTS` | Backend | - | Extra Host headers Django accepts: the private name and Railway's healthcheck. |
| `BASEROW_ADMIN_RESET_PASSWORD` | Backend | (secret) | true = on the next start, set the password of BASEROW_ADMIN_EMAIL to BASEROW_ADMIN_PASSWORD. Set back to false afterwards. |
| `BASEROW_BACKEND_BIND_ADDRESS` | Backend | [::] | Listen on IPv4 and IPv6 (Railway private network). |
| `BASEROW_AMOUNT_OF_GUNICORN_WORKERS` | Backend | 2 | API worker processes (each ~200-300 MB). |
| `BASEROW_ENABLE_SECURE_PROXY_SSL_HEADER` | Backend | yes | Trust X-Forwarded-Proto from Railway's HTTPS edge. |
| `BASEROW_POSTGRES_STARTUP_CHECK_ATTEMPTS` | Backend | 120 | Postgres connection attempts on start (Postgres may still be starting). |
| `PORT` | Baserow | 8080 | Port of the gateway (public domain target and healthcheck). |
| `PRIVATE_BACKEND_URL` | Baserow | - | Backend on the private network (/api, /ws, /mcp, /assistant). |
| `PRIVATE_WEB_FRONTEND_URL` | Baserow | - | Web frontend on the private network (everything else). |
| `PORT` | Frontend | 3000 | Port of the Nuxt server (healthcheck). |
| `NITRO_HOST` | Frontend | :: | Listen on IPv4 and IPv6 (Railway private network). |
| `NITRO_PORT` | Frontend | 3000 | Port the Nuxt server listens on. |
| `BASEROW_OSS_ONLY` | Frontend | - | Same as on Backend: load only the open-source modules. |
| `BASEROW_PUBLIC_URL` | Frontend | - | Same as on Backend (reference). |
| `PRIVATE_BACKEND_URL` | Frontend | - | Backend URL for server-side rendering. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/usr/bin/tini -- /bin/bash /baserow/backend/docker/docker-entrypoint.sh celery-beat`
- **Start command:** `/usr/bin/tini -- /bin/bash /baserow/backend/docker/docker-entrypoint.sh celery-exportworker`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/bin/tini -- /bin/bash /baserow/backend/docker/docker-entrypoint.sh celery-worker`
- **Healthcheck:** `/api/_health/`
- **Healthcheck:** `/_gateway/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/_health/`

**Category:** Other · **Tags:** baserow, no-code, database, airtable-alternative, spreadsheet · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/baserow-24-no-code-database-postgres-red)
