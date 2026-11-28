# Deploy MedusaJS 2 Full Stack Production Ready on Railway

Server + worker, Next.js storefront, search with no extra service to run

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/medusajs-2-full-stack-production-ready)

## About

MedusaJS 2 Full Stack Production Ready is a complete commerce stack deployed the way Medusa's own guide specifies: the API with its admin dashboard, a separate worker for background jobs, a Next.js storefront, PostgreSQL, Redis, and persistent object storage behind a read-only proxy. Seven resources, wired to each other, with no variables to fill in: the deploy form asks only for the bucket's region.

Medusa's deployment guide asks for two instances of the application, one serving the API in server mode and one running jobs and subscribers in worker mode, with Redis behind the event bus, workflow engine, locking and cache. Most one-click Medusa templates run a single process and skip some of those modules, which works until a long workflow starts competing with checkout requests. This one deploys the documented topology instead.

Migrations, the first admin account, regions, a sales channel, the storefront's publishable key and a demo catalogue are created on the first deploy, so what finishes building is a working store rather than an empty one to configure. That is checked rather than asserted: a smoke test logs in, uploads a file, searches the catalogue and places a real order against a deployment, and passes 17 of 17.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| storefront | [acewebs/medusa-js-railway](https://github.com/acewebs/medusa-js-railway) | Web service |
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| medusa-backend | [acewebs/medusa-js-railway](https://github.com/acewebs/medusa-js-railway) | Web service |
| media-proxy | [acewebs/medusa-js-railway](https://github.com/acewebs/medusa-js-railway) | Web service |
| medusa-worker | [acewebs/medusa-js-railway](https://github.com/acewebs/medusa-js-railway) | Worker |
| redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NEXT_PUBLIC_BASE_URL` | storefront | - | Public URL of the storefront, used for canonical URLs, the sitemap and robots.txt. Set for you. Baked in at build time. |
| `NEXT_PUBLIC_STRIPE_KEY` | storefront | - | Stripe publishable key, the counterpart to the server's STRIPE_API_KEY. Leave it empty unless you use Stripe: checkout fails client side if a Stripe payment session is created and this is unset. |
| `NEXT_PUBLIC_DEFAULT_REGION` | storefront | gb | Country code the storefront falls back to, lowercase. The seeded region covers gb, de, dk, se, fr, es and it. |
| `NEXT_PUBLIC_MEDUSA_BACKEND_URL` | storefront | - | Public URL of the Medusa server. Set for you. Baked into the storefront at build time. |
| `NEXT_PUBLIC_MEDUSA_PUBLISHABLE_KEY` | storefront | - | Publishable API key, taken from the Medusa server. Set for you. The storefront's build fails without it. |
| `POSTGRES_DB` | postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | postgres | (secret) | Password to connect to DB |
| `PORT` | medusa-backend | 9000 | Port the Medusa server listens on. Pinned so the worker's MEDUSA_WAIT_FOR target matches. |
| `AUTH_CORS` | medusa-backend | - | Origins allowed to authenticate. Both this service's domain and the storefront's. |
| `REDIS_URL` | medusa-backend | - | Connection to the Redis service in this project. Set for you. Redis backs the event bus, workflow engine, locking and cache. |
| `S3_BUCKET` | medusa-backend | - | Bucket uploaded files are written to. Set from the Bucket in this project, so uploads survive redeploys and restarts. |
| `S3_REGION` | medusa-backend | - | Region the bucket was created in. Set from the Bucket in this project. A bucket cannot be moved to another region later. |
| `ADMIN_CORS` | medusa-backend | - | Origins allowed to call the admin API. This service's own domain. |
| `JWT_SECRET` | medusa-backend | (secret) | Signs admin and customer authentication tokens. Generated on deploy. Changing it signs everyone out. |
| `STORE_CORS` | medusa-backend | - | Origins allowed to call the store API. The storefront's domain. |
| `S3_ENDPOINT` | medusa-backend | - | S3 API endpoint for the bucket. Set from the Bucket in this project rather than hardcoded, because it can differ per bucket. |
| `S3_FILE_URL` | medusa-backend | - | Public base URL for uploaded files, which is the media proxy. Stored on every product image, so it has to stay reachable. |
| `DATABASE_URL` | medusa-backend | - | Connection to the Postgres service in this project. Set for you. |
| `COOKIE_SECRET` | medusa-backend | (secret) | Signs session cookies. Generated on deploy. Changing it signs everyone out. |
| `SEED_DEMO_DATA` | medusa-backend | true | Seeds a demo catalogue on first boot. Set it to false for an empty store. Deleting the products later does not bring them back. |
| `S3_ACCESS_KEY_ID` | medusa-backend | - | Access key ID for the bucket. Set from the Bucket in this project. |
| `MEDUSA_ADMIN_EMAIL` | medusa-backend | admin@example.com | Email of the admin account created on first boot. Change it before deploying. |
| `MEDUSA_BACKEND_URL` | medusa-backend | - | Public URL of this service, which the admin dashboard calls. Set for you. |
| `MEDUSA_WORKER_MODE` | medusa-backend | server | server for the instance serving the API and admin, worker for the one running jobs and subscribers. Do not run two servers. |
| `S3_SECRET_ACCESS_KEY` | medusa-backend | (secret) | Secret access key for the bucket. Set from the Bucket in this project. |
| `MEDUSA_ADMIN_PASSWORD` | medusa-backend | (secret) | Password for that account, generated on deploy. Only used the first time: changing it later does not reset it. Copy it somewhere before the store is in use. |
| `MEDUSA_RUN_MIGRATIONS` | medusa-backend | true | Whether this service applies database migrations on boot. True on the server only, so two services never migrate at once. |
| `MEDUSA_PUBLISHABLE_KEY` | medusa-backend | - | Publishable API key the storefront authenticates with. Generated on deploy and written onto the key in the database, because the storefront needs it while it is being built. |
| `S3_BUCKET` | media-proxy | - | Bucket objects are served from. Set from the Bucket in this project. |
| `S3_REGION` | media-proxy | - | Region the bucket was created in. Set from the Bucket in this project. |
| `S3_ENDPOINT` | media-proxy | - | S3 API endpoint for the bucket. Set from the Bucket in this project rather than hardcoded, because it can differ per bucket. |
| `S3_ACCESS_KEY_ID` | media-proxy | - | Access key ID for the bucket. Set from the Bucket in this project. Used server side only, for read requests. |
| `S3_SECRET_ACCESS_KEY` | media-proxy | (secret) | Secret access key for the bucket. Set from the Bucket in this project. Never sent to the browser. |
| `AUTH_CORS` | medusa-worker | - | Origins allowed to authenticate. Taken from the server, which is the service that serves HTTP.    <-- CHANGED |
| `REDIS_URL` | medusa-worker | - | Connection to the Redis service in this project. Set for you. Redis backs the event bus, workflow engine, locking and cache. |
| `S3_BUCKET` | medusa-worker | - | Bucket uploaded files are written to. Set from the Bucket in this project, so uploads survive redeploys and restarts. |
| `S3_REGION` | medusa-worker | - | Region the bucket was created in. Set from the Bucket in this project. A bucket cannot be moved to another region later. |
| `ADMIN_CORS` | medusa-worker | - | Origins allowed to call the admin API. Taken from the server, which is the service that serves HTTP.    <-- CHANGED |
| `JWT_SECRET` | medusa-worker | (secret) | Signs authentication tokens. Taken from the server so both services agree, never generated separately. |
| `STORE_CORS` | medusa-worker | - | Origins allowed to call the store API. The storefront's domain. |
| `S3_ENDPOINT` | medusa-worker | - | S3 API endpoint for the bucket. Set from the Bucket in this project rather than hardcoded, because it can differ per bucket. |
| `S3_FILE_URL` | medusa-worker | - | Public base URL for uploaded files, which is the media proxy. Stored on every product image, so it has to stay reachable. |
| `DATABASE_URL` | medusa-worker | - | Connection to the Postgres service in this project. Set for you. |
| `COOKIE_SECRET` | medusa-worker | (secret) | Signs session cookies. Taken from the server so both services agree, never generated separately. |
| `MEDUSA_WAIT_FOR` | medusa-worker | - | Host and port the worker waits for before starting, so it never races a database that is still being migrated. |
| `S3_ACCESS_KEY_ID` | medusa-worker | - | Access key ID for the bucket. Set from the Bucket in this project. |
| `MEDUSA_WORKER_MODE` | medusa-worker | worker | server for the instance serving the API and admin, worker for the one running jobs and subscribers. Do not run two servers. |
| `DISABLE_MEDUSA_ADMIN` | medusa-worker | true | Hides the admin dashboard on the worker, which runs the same image. |
| `S3_SECRET_ACCESS_KEY` | medusa-worker | (secret) | Secret access key for the bucket. Set from the Bucket in this project. |
| `MEDUSA_RUN_MIGRATIONS` | medusa-worker | false | Whether this service applies database migrations on boot. True on the server only, so two services never migrate at once. |
| `REDISHOST` | redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | redis | 6379 | Port that Redis listens on |
| `REDISUSER` | redis | default | Username for authenticating with Redis |
| `REDIS_URL` | redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | redis | (secret) |  Randomly generated password for authenticating with Redis |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Healthcheck:** `/_health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript, Dockerfile, Shell, CSS

[View on Railway →](https://railway.com/deploy/medusajs-2-full-stack-production-ready)
