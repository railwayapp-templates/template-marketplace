# Deploy Novu on Railway

Send in-app, email, SMS, push and chat notifications from one API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/novu-notifications)

## About

![Novu logo](https://github.com/novuhq.png)

Novu is an open source **notification infrastructure** for product teams. Instead of writing separate code for every channel, you trigger one workflow from your app and Novu delivers the message by in-app inbox, email, SMS, push or chat, with digests, delays, user preferences and templates managed in a dashboard. It ships a ready-made Inbox component for React and other frameworks, SDKs for many languages, and integrations with providers such as SendGrid, Amazon SES, Twilio, Firebase and Slack. Novu has about 40,400 GitHub stars; its core is MIT licensed, with some enterprise features under a separate commercial license. This template runs the full self-hosted stack, Novu 3.19.0 with API, worker, websocket server and dashboard, plus MongoDB 8.0, Redis 8.2 and a Railway storage bucket, all pre-wired with generated secrets. Novu Cloud has a free tier and paid plans from about $30/month (approximate). Self-hosting on Railway usually costs about $20–40/month, with no per-event limits.

---

Notifications touch every product, and they grow complicated fast: each channel has its own provider, retries, templates and opt-outs. Novu turns that into workflows you design once.

**One API, every channel.** Trigger a workflow and let Novu deliver it as in-app, email, SMS, push or chat messages based on each step.

**In-app Inbox.** Drop the prebuilt Inbox into your app for a notification bell with read states, actions and real-time updates.

**Workflows with digests and delays.** Batch many events into one summary, wait before sending, or branch on conditions.

**User preferences.** Let users choose which channels and topics they receive, without building settings screens yourself.

**Bring your providers.** Connect SendGrid, Amazon SES, Mailgun, Postmark, Twilio, Firebase Cloud Messaging, Slack and many more, and switch without code changes.

**Activity feed.** See every message, its steps and delivery status for debugging.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| novu-api | `ghcr.io/novuhq/novu/api:3.19.0` | Web service |
| Redis | `redis:8.2` | Database |
| novu-ws | `ghcr.io/novuhq/novu/ws:3.19.0` | Web service |
| novu-dashboard | `ghcr.io/novuhq/novu/dashboard:3.19.0` | Web service |
| novu-worker | `ghcr.io/novuhq/novu/worker:3.19.0` | Worker |
| MongoDB | `mongo:8.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | novu-api | UTC | Time zone of the API container. |
| `PORT` | novu-api | 3000 | Port the Novu API listens on; the Railway domain points here. Leave it at 3000. |
| `NODE_ENV` | novu-api | production | Node.js mode for the Novu API; keep production. |
| `LOG_LEVEL` | novu-api | info | How much the API logs. Required; the API has no default. |
| `MONGO_URL` | novu-api | - | MongoDB address from the MongoDB service, pointing at the novu-db database. |
| `S3_REGION` | novu-api | - | Region of the novu-storage bucket. |
| `JWT_SECRET` | novu-api | (secret) | Generated key that signs dashboard and Inbox logins. The other services reference it. |
| `REDIS_HOST` | novu-api | - | Private address of the Redis service, used for job queues. |
| `REDIS_PORT` | novu-api | - | Redis port from the Redis service, filled in automatically. |
| `API_ROOT_URL` | novu-api | - | Public address of the API, built from this service's domain. |
| `REDIS_FAMILY` | novu-api | 0 | 0 lets the queue client use IPv6, which Railway's private network needs. |
| `DASHBOARD_URL` | novu-api | - | Public address of the novu-dashboard service, used in links. |
| `IS_V2_ENABLED` | novu-api | true | Turns on the API used by the new dashboard. |
| `FRONT_BASE_URL` | novu-api | - | Dashboard address allowed to call the API from the browser. |
| `IS_SELF_HOSTED` | novu-api | true | Turns off features that only work on Novu Cloud. |
| `REDIS_DB_INDEX` | novu-api | 2 | Redis database number used for queues. |
| `REDIS_PASSWORD` | novu-api | (secret) | Redis password for the queue client, filled in automatically. |
| `S3_BUCKET_NAME` | novu-api | - | Bucket where email attachments are stored. |
| `S3_LOCAL_STACK` | novu-api | - | Endpoint of the novu-storage bucket. |
| `NOVU_SECRET_KEY` | novu-api | (secret) | Generated internal key the Novu services use to trust each other. |
| `STORAGE_SERVICE` | novu-api | AWS | Storage type for attachments; AWS works with Railway's S3 buckets. |
| `AWS_ACCESS_KEY_ID` | novu-api | - | Access key ID of the novu-storage bucket, filled in automatically. |
| `NEW_RELIC_ENABLED` | novu-api | false | Keeps New Relic monitoring off. |
| `REDIS_CACHE_FAMILY` | novu-api | 0 | 0 lets the cache client use IPv6 on Railway's private network. |
| `MONGO_MAX_POOL_SIZE` | novu-api | 20 | Most MongoDB connections the API opens. |
| `MONGO_MIN_POOL_SIZE` | novu-api | 5 | MongoDB connections the API keeps open even when idle. |
| `REDIS_CACHE_PASSWORD` | novu-api | (secret) | Redis password for the cache client, filled in automatically. |
| `STORE_ENCRYPTION_KEY` | novu-api | - | Generated 32-character key that encrypts saved provider credentials. Never change it. |
| `AWS_SECRET_ACCESS_KEY` | novu-api | (secret) | Secret key of the novu-storage bucket, filled in automatically. |
| `REDIS_CACHE_SERVICE_HOST` | novu-api | - | Private address of Redis for the cache client. |
| `REDIS_CACHE_SERVICE_PORT` | novu-api | - | Redis port for the cache client, filled in automatically. |
| `DISABLE_USER_REGISTRATION` | novu-api | false | Set to true once you've created your account to close sign-up. |
| `MONGO_AUTO_CREATE_INDEXES` | novu-api | true | Creates database indexes when the API starts. |
| `IS_API_IDEMPOTENCY_ENABLED` | novu-api | true | Ignores repeated trigger calls that carry the same idempotency key. |
| `IS_API_RATE_LIMITING_ENABLED` | novu-api | true | Applies API rate limits per environment. |
| `IS_NEW_MESSAGES_API_RESPONSE_ENABLED` | novu-api | true | Uses the current response format for the messages API. |
| `SUBSCRIBER_WIDGET_JWT_EXPIRATION_TIME` | novu-api | 15d | How long an Inbox login stays valid. |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |
| `TZ` | novu-ws | UTC | Time zone of the websocket container. |
| `PORT` | novu-ws | 3002 | Port the websocket service listens on; its domain points here. Leave it at 3002. |
| `NODE_ENV` | novu-ws | production | Runs the websocket service in production mode. |
| `LOG_LEVEL` | novu-ws | info | How much the websocket service logs. |
| `MONGO_URL` | novu-ws | - | MongoDB address from the MongoDB service, same database as the API. |
| `JWT_SECRET` | novu-ws | (secret) | Same signing key as novu-api, so the websocket service can check logins. |
| `REDIS_HOST` | novu-ws | - | Private address of the Redis service. |
| `REDIS_PORT` | novu-ws | - | Redis port from the Redis service, filled in automatically. |
| `REDIS_FAMILY` | novu-ws | 0 | 0 lets the Redis client use IPv6 on Railway's private network. |
| `REDIS_DB_INDEX` | novu-ws | 2 | Redis database number; matches the API. |
| `REDIS_PASSWORD` | novu-ws | (secret) | Redis password from the Redis service, filled in automatically. |
| `NEW_RELIC_ENABLED` | novu-ws | false | New Relic monitoring stays off. |
| `MONGO_MAX_POOL_SIZE` | novu-ws | 20 | Most MongoDB connections this service opens. |
| `MONGO_MIN_POOL_SIZE` | novu-ws | 5 | MongoDB connections kept open when idle. |
| `MONGO_AUTO_CREATE_INDEXES` | novu-ws | false | Off here; the API creates the indexes. |
| `PORT` | novu-dashboard | 4000 | Port the dashboard is served on; its domain points here. Leave it at 4000. |
| `VITE_SELF_HOSTED` | novu-dashboard | true | Uses the self-hosted sign-in instead of Novu Cloud's. |
| `VITE_API_HOSTNAME` | novu-dashboard | - | Public address of the novu-api service, set when the dashboard starts. |
| `VITE_DASHBOARD_URL` | novu-dashboard | - | This dashboard's own public address. Change it for a custom domain. |
| `VITE_WEBSOCKET_HOSTNAME` | novu-dashboard | - | Public address of the novu-ws service, for live updates. |
| `TZ` | novu-worker | UTC | Time zone of the worker container. |
| `PORT` | novu-worker | 3004 | Port of the worker's health check. Leave it at 3004. |
| `NODE_ENV` | novu-worker | production | Runs the worker in production mode. |
| `LOG_LEVEL` | novu-worker | info | How much the worker logs. |
| `MONGO_URL` | novu-worker | - | MongoDB address from the MongoDB service, same database as the API. |
| `S3_REGION` | novu-worker | - | Region of the novu-storage bucket. |
| `JWT_SECRET` | novu-worker | (secret) | Same signing key as novu-api, referenced automatically. |
| `REDIS_HOST` | novu-worker | - | Private address of the Redis service the worker reads jobs from. |
| `REDIS_PORT` | novu-worker | - | Redis port from the Redis service, filled in automatically. |
| `API_ROOT_URL` | novu-worker | - | Public address of the novu-api service, used for callbacks. |
| `REDIS_FAMILY` | novu-worker | 0 | 0 lets the queue client use IPv6 on Railway's private network. |
| `IS_SELF_HOSTED` | novu-worker | true | Skips features that only exist on Novu Cloud. |
| `REDIS_DB_INDEX` | novu-worker | 2 | Redis database number of the job queue; matches the API. |
| `REDIS_PASSWORD` | novu-worker | (secret) | Redis password for the queue client, filled in automatically. |
| `S3_BUCKET_NAME` | novu-worker | - | Bucket the worker reads email attachments from. |
| `S3_LOCAL_STACK` | novu-worker | - | Endpoint of the novu-storage bucket. |
| `NOVU_SECRET_KEY` | novu-worker | (secret) | Same internal key as novu-api, referenced automatically. |
| `STORAGE_SERVICE` | novu-worker | AWS | Attachment storage type; AWS works with Railway buckets. |
| `AWS_ACCESS_KEY_ID` | novu-worker | - | Access key ID of the novu-storage bucket, filled in automatically. |
| `NEW_RELIC_ENABLED` | novu-worker | false | New Relic monitoring is off for the worker. |
| `REDIS_CACHE_FAMILY` | novu-worker | 0 | 0 lets the cache client use IPv6 on Railway's private network. |
| `MONGO_MAX_POOL_SIZE` | novu-worker | 20 | Most MongoDB connections the worker opens. |
| `MONGO_MIN_POOL_SIZE` | novu-worker | 5 | MongoDB connections the worker keeps open when idle. |
| `REDIS_CACHE_PASSWORD` | novu-worker | (secret) | Redis password for the cache client, filled in automatically. |
| `STORE_ENCRYPTION_KEY` | novu-worker | - | Same credential key as novu-api, so the worker can use saved provider settings. |
| `AWS_SECRET_ACCESS_KEY` | novu-worker | (secret) | Secret key of the novu-storage bucket, filled in automatically. |
| `REDIS_CACHE_SERVICE_HOST` | novu-worker | - | Private address of Redis for the worker's cache. |
| `REDIS_CACHE_SERVICE_PORT` | novu-worker | - | Redis port for the worker's cache, filled in automatically. |
| `MONGO_AUTO_CREATE_INDEXES` | novu-worker | true | Creates any missing database indexes when the worker starts. |
| `BROADCAST_QUEUE_CHUNK_SIZE` | novu-worker | 100 | Subscribers handled per batch when sending a broadcast. |
| `MULTICAST_QUEUE_CHUNK_SIZE` | novu-worker | 100 | Subscribers handled per batch when sending to a topic. |
| `IS_EMAIL_INLINE_CSS_DISABLED` | novu-worker | false | false keeps CSS inlined in emails so they look right in mail apps. |
| `IS_USE_MERGED_DIGEST_ID_ENABLED` | novu-worker | false | Keeps the older digest ID behaviour. |
| `SUBSCRIBER_WIDGET_JWT_EXPIRATION_TIME` | novu-worker | 15d | How long an Inbox login stays valid; matches the API. |
| `MONGOHOST` | MongoDB | - | Data panel alias, not read by the server |
| `MONGOPORT` | MongoDB | 27017 | Data panel alias, not read by the server |
| `MONGOUSER` | MongoDB | - | Data panel alias, not read by the server |
| `MONGO_URL` | MongoDB | - | Private connection string |
| `MONGOPASSWORD` | MongoDB | (secret) | Data panel alias, not read by the server |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Root password, read by the server |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root user created on first boot |

## Configuration

- **Healthcheck:** `/openapi`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip ::,0.0.0.0 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/novu-notifications)
