# Deploy WhatsApp API — Self-Host Evolution API, No Meta Approval [Updated Nov'26] on Railway

WhatsApp messaging, groups & webhooks via REST. No per-message fees.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-whatsapp)

## About

Evolution API is an open-source WhatsApp REST API built on Baileys and Whatsmeow. It gives developers programmatic control of WhatsApp accounts through a RESTful interface without requiring Meta's Business API approval. Send messages, manage groups, stream events to your queue, and connect AI agents — all through a self-hosted backend you fully control.

---

Running Evolution API in production requires PostgreSQL for session state, Redis for caching, and a persistent volume at `/evolution/instances` for WhatsApp authentication data. Without a managed host, you are configuring Docker Compose, inter-service networking, SSL, volume mounts, and database backups by hand.

Railway handles all of it. Session metadata persists in PostgreSQL, so instances reconnect after restarts without re-scanning the QR code.

Typical cost: **~$5–10/month** on Railway's Hobby plan for all three services, with no per-message billing. Twilio's WhatsApp API charges $0.005–$0.085 per message — at 10,000 messages/month that is $50–$850 in messaging fees alone. Meta's own Cloud API bills per 24-hour conversation window, which stacks up fast on marketing and utility templates. A self-hosted deployment has a flat infrastructure cost regardless of volume.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2.1` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.7` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `REDISPORT` | Redis | 6379 | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDIS_PUBLIC_URL` | Redis | - | Connection string for connecting to redis externally |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on inside the container; Railway's public domain routes here. Leave it at 8080. |
| `SERVER_URL` | Evolution API | - | Public HTTPS address of this Evolution API, built from the Railway domain. Used in webhook and media links; change it if you add a custom domain. |
| `CACHE_REDIS_URI` | Evolution API | - | Private address of the bundled Redis service, referenced automatically, where Evolution API keeps its cache. |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database engine Evolution API uses for instances, chats and contacts. Keep postgresql to use the bundled Postgres. |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Turns Redis caching on for faster lookups and steadier WhatsApp sessions. Keep it true. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Generated global key for the API and Manager. Send it in the apikey header to create instances; keep it secret. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Private connection string to the bundled Postgres service, referenced automatically, where Evolution API stores its data. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-whatsapp)
