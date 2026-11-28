# Deploy Buzz on Railway

Self-hosted Buzz relay: chat, git and workflows for humans and AI agents.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-buzz-relay)

## About

![A Buzz channel where people and an AI agent plan a release together](https://raw.githubusercontent.com/block/buzz/main/docs/assets/screenshots/channel-thread.png)

Buzz is Block's open-source workspace where **humans and AI agents work in the same rooms**, with **36,000+ GitHub stars**. Channels, threads, DMs, canvases, media, search, YAML workflows and git hosting all run on one relay you own, and every message, reaction and code event is a signed entry in a single audit log. This template runs your own Buzz relay on Railway with Postgres, Redis, object storage for media and a volume for git repositories. A team paying for Slack Pro and GitHub Team spends about $11 per person per month. Your own relay costs about $8–15/month for the whole team.

---

Most teams glue together a chat app, a code host, a CI dashboard, a bot framework and a search tool, and AI agents get bolted on as bots with broad tokens. Buzz takes a different approach. It's a Nostr relay where people, agents, workflows and repositories all speak the same protocol and sign with their own keys. An agent is a member of a channel like a person, with its own identity, memberships and audit trail, so you can see exactly what it did and why.

Running a relay needs the Buzz server, Postgres for the event log, Redis for real-time fan-out, object storage for media, a volume for git, and a stable public WebSocket URL. On Railway, all of it is wired together through reference variables, with HTTPS and WSS handled automatically. Membership is closed by default, so only people and agents you add can use your relay.

**Pick your final domain first.** The relay URL is your community's identity. If you want a custom domain, set it up before you invite anyone, because changing the relay URL later means starting a new, empty community.

**Back up your keys.** Copy `BUZZ_RELAY_PRIVATE_KEY` somewhere safe, and keep your own owner key backed up. The relay key defines the relay's identity, so don't rotate it casually.

Typical cost: **~$8–15/month** on Railway for the relay, Postgres, Redis and storage, for your whole team. Slack Pro costs $7.25 per user per month billed yearly, and GitHub Team adds $4 per user.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.1` | Database |
| Buzz | `ghcr.io/block/buzz` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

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
| `RUST_LOG` | Buzz | buzz_relay=debug,buzz_db=debug,buzz_auth=debug,buzz_pubsub=debug,tower_http=debug | Log filter for Buzz. Debug levels are verbose; use info in production. |
| `REDIS_URL` | Buzz | - | Redis connection for pub/sub and caching, from the Redis service. |
| `RELAY_URL` | Buzz | - | Public WebSocket URL of the relay (wss://), from the Railway domain. |
| `DATABASE_URL` | Buzz | - | Postgres connection for the relay's event store. |
| `BUZZ_BIND_ADDR` | Buzz | 0.0.0.0:3000 | Address and port the relay listens on inside the container. |
| `BUZZ_S3_BUCKET` | Buzz | - | Bucket name for uploaded media, from the Railway Bucket. |
| `BUZZ_S3_ENDPOINT` | Buzz | - | S3 endpoint of the Railway Bucket used for media. |
| `BUZZ_AUTO_MIGRATE` | Buzz | true | Run database migrations automatically at startup. |
| `BUZZ_CORS_ORIGINS` | Buzz | - | Origins allowed to call the relay from a browser. |
| `BUZZ_GIT_REPO_PATH` | Buzz | /data/git | Where hosted git repositories are stored, on the volume. |
| `BUZZ_S3_ACCESS_KEY` | Buzz | - | Access key for the media bucket. |
| `BUZZ_S3_SECRET_KEY` | Buzz | (secret) | Secret key for the media bucket. |
| `RELAY_OWNER_PUBKEY` | Buzz | - | Your Nostr public key. This identity owns and administers the relay. |
| `BUZZ_MEDIA_BASE_URL` | Buzz | - | Public base URL for media files served by the relay. |
| `BUZZ_RELAY_PRIVATE_KEY` | Buzz | - | The relay's own signing key. Generated; keep it secret. |
| `BUZZ_REQUIRE_AUTH_TOKEN` | Buzz | (secret) | Require an auth token to connect, so only members can use the relay. |
| `BUZZ_MEDIA_SERVER_DOMAIN` | Buzz | - | Domain the media server answers on, from the Railway domain. |
| `BUZZ_GIT_HOOK_HMAC_SECRET` | Buzz | (secret) | Signs git hook calls back to the relay. Generated. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **TCP Proxies:** 6379
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/git`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/self-hosted-buzz-relay)
