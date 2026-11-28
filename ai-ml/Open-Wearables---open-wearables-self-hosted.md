# Deploy Open Wearables on Railway

Self-hosted API for Garmin, Oura, Whoop and Apple Health data, with MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-wearables-self-hosted)

## About

![Open Wearables unifies data from wearable providers behind one API](https://github.com/user-attachments/assets/b626405d-99a3-4ff7-b044-442483a3edea)

Open Wearables is an MIT-licensed platform that puts Garmin, Oura, Whoop, Polar, Suunto, Fitbit, Strava, Apple Health and more behind **one normalized health data API**, with webhooks, mobile SDKs and a built-in MCP server for AI agents. Hosted wearable APIs are expensive: Terra starts at $499/month and Junction's Launch plan is $300/month. Self-hosted Open Wearables on Railway costs a fraction of that, and your users' health data stays in your own database.

---

Supporting several wearables in a health app means a separate OAuth flow, data format, rate limit and sync schedule for every provider, plus the work of keeping up with their API changes. Hosted aggregators solve that for a monthly fee and per-connection charges, and every user's heart rate, sleep and workouts pass through their servers.

Open Wearables does the same job on your own infrastructure. Users connect their devices through a link, data syncs in the background, and your app reads one consistent model for activity, sleep, workouts, heart rate, HRV, SpO2, weight and more. On Railway, the backend, workers, scheduler, Postgres and Redis run together from the first deploy, with HTTPS, private networking and persistent storage.

**Change the admin login before you share the portal.** If `ADMIN_EMAIL` and `ADMIN_PASSWORD` are empty, the first admin account is created as `admin@admin.com` with the password `your-secure-password`. Set both on the backend service before deploying, or change the password in the portal right after your first login. Setting them after an account exists has no effect.

Typical cost: **~$15–30/month** on Railway for all seven services at small scale. Terra's entry plan is $499/month and Junction's is $300/month, before you add users.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| celery-beat | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| celery-flower | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) | Worker |
| Redis | `redis:8.2.1` | Database |
| frontend | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) | Worker |
| celery-worker | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) | Worker |
| backend | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `API_URL` | celery-beat | - | Public URL of the backend API. |
| `DB_HOST` | celery-beat | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | celery-beat | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | celery-beat | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | celery-beat | (secret) | Postgres user from the Postgres service, so the scheduler can read its tasks. |
| `REDIS_DB` | celery-beat | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | celery-beat | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | celery-beat | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | celery-beat | (secret) | Same secret key as the backend service, referenced from it. |
| `DB_PASSWORD` | celery-beat | (secret) | Postgres password from the Postgres service, for the scheduler. |
| `ENVIRONMENT` | celery-beat | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | celery-beat | - | Origins allowed to call the API, set to the frontend's public URL. |
| `REDIS_PASSWORD` | celery-beat | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | celery-beat | (secret) | Redis username, referenced from the Redis service. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `DB_HOST` | celery-flower | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | celery-flower | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | celery-flower | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | celery-flower | (secret) | Postgres user from the Postgres service, for the Flower monitor. |
| `REDIS_DB` | celery-flower | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | celery-flower | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | celery-flower | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | celery-flower | (secret) | Same secret key as the backend service, referenced from it. |
| `DB_PASSWORD` | celery-flower | (secret) | Postgres password from the Postgres service, for the Flower monitor. |
| `ENVIRONMENT` | celery-flower | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | celery-flower | - | Origins allowed to call the API, set to the frontend's public URL. |
| `REDIS_PASSWORD` | celery-flower | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | celery-flower | (secret) | Redis username, referenced from the Redis service. |
| `REDISHOST` | Redis | - | Private hostname of Redis on Railway's internal network. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis ACL username. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `VITE_API_URL` | frontend | - | Public URL of the backend API that the developer portal calls. |
| `DB_HOST` | celery-worker | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | celery-worker | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | celery-worker | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | celery-worker | (secret) | Postgres user from the Postgres service, for background jobs. |
| `REDIS_DB` | celery-worker | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | celery-worker | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | celery-worker | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | celery-worker | (secret) | Same secret key as the backend service, referenced from it. |
| `DB_PASSWORD` | celery-worker | (secret) | Postgres password from the Postgres service, for background jobs. |
| `ENVIRONMENT` | celery-worker | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | celery-worker | - | Origins allowed to call the API, set to the frontend's public URL. |
| `FRONTEND_URL` | celery-worker | - | Public URL of the developer portal, used in links and redirects. |
| `REDIS_PASSWORD` | celery-worker | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | celery-worker | (secret) | Redis username, referenced from the Redis service. |
| `DB_HOST` | backend | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | backend | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | backend | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | backend | (secret) | Postgres user from the Postgres service, for the API. |
| `REDIS_DB` | backend | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | backend | - | Redis host on the private network, referenced from the Redis service. |
| `SECRET_KEY` | backend | (secret) | Signs login tokens and encrypts stored provider tokens. Generated at deploy time; keep it stable. |
| `ADMIN_EMAIL` | backend | - | Email for the first admin account. Set it before the first deploy; empty uses admin@admin.com. |
| `DB_PASSWORD` | backend | (secret) | Postgres password from the Postgres service, for the API. |
| `ENVIRONMENT` | backend | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | backend | - | Origins allowed to call the API, set to the frontend's public URL. |
| `FRONTEND_URL` | backend | - | Public URL of the developer portal, used in links and redirects. |
| `ADMIN_PASSWORD` | backend | (secret) | Password for the first admin account. Set it before the first deploy, or change the default after logging in. |
| `REDIS_PASSWORD` | backend | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | backend | (secret) | Redis username, referenced from the Redis service. |
| `SENTRY_ENABLED` | backend | false | Send errors to Sentry when true. Off by default. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | backend | (secret) | How long developer portal login tokens stay valid, in minutes. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, TypeScript, Svelte, MDX, Shell, CSS, Makefile, Dockerfile, JavaScript, HTML, Mako

[View on Railway →](https://railway.com/deploy/open-wearables-self-hosted)
