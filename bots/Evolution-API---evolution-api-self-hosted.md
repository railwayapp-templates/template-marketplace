# Deploy Evolution API on Railway

Self-hosted WhatsApp REST API: messages, groups, webhooks. No Meta setup.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-self-hosted)

## About

![Evolution API, the open-source WhatsApp API](https://raw.githubusercontent.com/evolution-foundation/evolution-api/main/public/images/cover.png)

Evolution API is the most popular self-hosted WhatsApp API, with nearly **10,000 GitHub stars**. It's a REST API for sending and receiving WhatsApp messages, media, groups and statuses, with webhooks for every event. This template runs Evolution API 2.3.7 on Railway with Postgres for instances and messages, Redis as the cache, and a generated global API key. Connect a number by scanning a QR code, with no Meta Business verification and no template approvals. Twilio charges $0.005 per WhatsApp message plus Meta fees. Your own Evolution API costs about $5–10/month with no per-message fees.

---

Adding WhatsApp to an app through the official route means a Meta Business account, business verification, approved message templates, and paying per template message, often through a provider that adds its own fee per message. For support chats, notifications to your own customers or internal tools, that's slow and expensive.

Evolution API connects the way WhatsApp Web does: link your phone through **Linked devices**, and everything you can do in WhatsApp becomes an API call. Send text, images, documents, audio, locations, buttons and polls; manage groups and contacts; and receive every incoming message and status update as a webhook. One server can run many numbers, each as its own instance with its own token.

On Railway, Evolution API gets automatic HTTPS (required for webhooks and the manager), Postgres and Redis on the private network, and persistent storage, so linked numbers stay connected across redeploys.

**An unofficial connection, so use it responsibly.** Evolution API uses the WhatsApp Web protocol, not Meta's official API. It's well suited to conversations, support and notifications to people who expect them, but mass unsolicited messaging can get a number banned. Use a dedicated number, and send at a human pace.

Typical cost: **~$5–10/month** on Railway for Evolution API, Postgres and Redis, however many messages you send.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Evolution API | `evoapicloud/evolution-api:v2.3.7` | Web service |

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
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on; the Railway domain points here. Leave it at 8080. |
| `SERVER_URL` | Evolution API | - | Public address of Evolution API, used in webhook and media links. Change it for a custom domain. |
| `CACHE_REDIS_URI` | Evolution API | - | Redis address from the Redis service, used to cache WhatsApp sessions. |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Keeps instances, chats and messages in the bundled PostgreSQL. |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Turns on the Redis cache so sessions reconnect faster. |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Generated master API key. Send it in the apikey header to create and manage instances. |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection string from the Postgres service, filled in automatically. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-self-hosted)
