# Deploy Open Wearables on Railway

One self-hosted API for wearable health data, with sync jobs and MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-wearables-api)

## About

![Open Wearables logo](https://openwearables.io/favicon.svg)

Open Wearables gives developers **one REST API for wearable health data** instead of a separate integration for every device brand. It is MIT-licensed, built with FastAPI, Celery and SvelteKit, and maintained by Momentum. Connect Garmin, Oura, Whoop, Polar, Suunto, Strava, Withings, Ultrahuman and Google Health through OAuth, add Apple Health, Health Connect and Samsung Health through the mobile SDKs, and read everything back in one schema. A built-in MCP server lets AI assistants query the same data. This template deploys the complete platform on Railway, with the API on its own domain, the developer portal, background sync workers, a task monitor, PostgreSQL and Redis. Aggregator APIs charge $300–499/month before usage. Running it yourself costs about $15–30/month, with no per-user fees.

---

Health apps want data from the devices their users already wear. Each brand has its own developer program, OAuth scopes, payload shapes and rate limits, and keeping five integrations healthy is a job in itself. Open Wearables does that integration work once, as open software, and stores the results in your own Postgres.

**How a sync works.** Your app sends the user a connection link. They approve access with their provider, the backend stores the encrypted tokens, and beat schedules regular pulls. The worker fetches new data, normalizes it into sleep, activity, workouts, heart rate, HRV, SpO2 and body metrics, and can push a webhook to your app when it lands.

**Startup does the setup.** On every deploy the backend applies database migrations, creates the database it needs for outgoing webhooks, and seeds provider and device priority tables, so a fresh install is ready without manual SQL.

**Before your first deploy.** `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the backend are required. Production mode refuses the default password, and the values are only used to create the first admin.

**Flower is public by default.** The task dashboard has its own domain and no login. Remove that domain in Railway, or keep it only while debugging, so job details aren't exposed.

Typical cost: **~$15–30/month** on Railway for seven services at small scale. Terra's Quick Start is from $499/month and Junction's Launch plan is $300/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| celery-flower | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) (root: /backend) | Web service |
| celery-beat | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) (root: /backend) | Worker |
| celery-worker | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) (root: /backend) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| backend | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) (root: /backend) | Web service |
| frontend | [the-momentum/open-wearables](https://github.com/the-momentum/open-wearables) (root: /frontend) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private hostname of Redis on Railway's internal network. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis ACL username. |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect this name. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password, generated at deploy time. |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `DB_HOST` | celery-flower | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | celery-flower | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | celery-flower | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | celery-flower | (secret) | Postgres user, referenced from the Postgres service. |
| `REDIS_DB` | celery-flower | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | celery-flower | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | celery-flower | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | celery-flower | (secret) | Same secret key as the backend service, referenced from it. |
| `DB_PASSWORD` | celery-flower | (secret) | Postgres password, referenced from the Postgres service. |
| `ENVIRONMENT` | celery-flower | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | celery-flower | - | Origins allowed to call the API, set to the frontend's public URL. |
| `REDIS_PASSWORD` | celery-flower | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | celery-flower | (secret) | Redis username, referenced from the Redis service. |
| `API_URL` | celery-beat | - | Public URL of the backend API. |
| `DB_HOST` | celery-beat | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | celery-beat | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | celery-beat | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | celery-beat | (secret) | Postgres user, referenced from the Postgres service. |
| `REDIS_DB` | celery-beat | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | celery-beat | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | celery-beat | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | celery-beat | (secret) | Same secret key as the backend service, referenced from it. |
| `DB_PASSWORD` | celery-beat | (secret) | Postgres password, referenced from the Postgres service. |
| `ENVIRONMENT` | celery-beat | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | celery-beat | - | Origins allowed to call the API, set to the frontend's public URL. |
| `REDIS_PASSWORD` | celery-beat | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | celery-beat | (secret) | Redis username, referenced from the Redis service. |
| `DB_HOST` | celery-worker | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | celery-worker | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | celery-worker | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | celery-worker | (secret) | Postgres user, referenced from the Postgres service. |
| `REDIS_DB` | celery-worker | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | celery-worker | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | celery-worker | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | celery-worker | (secret) | Same secret key as the backend service, referenced from it. |
| `DB_PASSWORD` | celery-worker | (secret) | Postgres password, referenced from the Postgres service. |
| `ENVIRONMENT` | celery-worker | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | celery-worker | - | Origins allowed to call the API, set to the frontend's public URL. |
| `FRONTEND_URL` | celery-worker | - | Public URL of the developer portal, used in links and redirects. |
| `REDIS_PASSWORD` | celery-worker | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | celery-worker | (secret) | Redis username, referenced from the Redis service. |
| `POSTGRES_DB` | Postgres | open-wearables | Database created at first start (open-wearables). |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `DB_HOST` | backend | - | Postgres host on the private network, referenced from the Postgres service. |
| `DB_NAME` | backend | - | Postgres database name, referenced from the Postgres service. |
| `DB_PORT` | backend | - | Postgres port, referenced from the Postgres service. |
| `DB_USER` | backend | (secret) | Postgres user, referenced from the Postgres service. |
| `REDIS_DB` | backend | 0 | Redis database number used for the Celery queue and cache. |
| `REDIS_HOST` | backend | - | Redis host on the private network, referenced from the Redis service. |
| `REDIS_PORT` | backend | - | Redis port, referenced from the Redis service. |
| `SECRET_KEY` | backend | (secret) | Signs login tokens and encrypts stored provider tokens. Generated at deploy time; keep it stable. |
| `ADMIN_EMAIL` | backend | - | Email for the first admin account. Set it before the first deploy. |
| `DB_PASSWORD` | backend | (secret) | Postgres password, referenced from the Postgres service. |
| `ENVIRONMENT` | backend | production | Runtime environment name. production turns off debug features. |
| `CORS_ORIGINS` | backend | - | Origins allowed to call the API, set to the frontend's public URL. |
| `FRONTEND_URL` | backend | - | Public URL of the developer portal, used in links and redirects. |
| `ADMIN_PASSWORD` | backend | (secret) | Password for the first admin account. Set it before the first deploy; the default is refused in production. |
| `REDIS_PASSWORD` | backend | (secret) | Redis password, referenced from the Redis service. |
| `REDIS_USERNAME` | backend | (secret) | Redis username, referenced from the Redis service. |
| `SENTRY_ENABLED` | backend | false | Send errors to Sentry when true. Off by default. |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | backend | (secret) | How long developer portal login tokens stay valid, in minutes. |
| `VITE_API_URL` | frontend | - | Public URL of the backend API that the developer portal calls. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `scripts/start/flower.sh`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `scripts/start/beat.sh`
- **Start command:** `scripts/start/worker.sh`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `scripts/start/app.sh`

**Category:** AI/ML · **Languages:** Python, TypeScript, Svelte, MDX, Shell, CSS, Makefile, Dockerfile, JavaScript, HTML, Mako

[View on Railway →](https://railway.com/deploy/open-wearables-api)
