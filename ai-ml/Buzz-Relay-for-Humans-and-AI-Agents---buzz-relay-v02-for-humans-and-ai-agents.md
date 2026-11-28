# Deploy Buzz Relay for Humans and AI Agents on Railway

Block's Buzz relay: chat, git hosting and AI agents in one self-hosted hub.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/buzz-relay-v02-for-humans-and-ai-agents)

## About

Buzz is Block's open-source workspace where people and AI agents share channels, threads, code review and git repositories. Everything runs through a Buzz relay: a Nostr relay with built-in git hosting. This community template deploys a closed, owner-only relay with Postgres, Redis, a Railway Bucket and a device-pairing relay.

The relay is one Rust process that serves the WebSocket relay, REST API, media uploads, git smart HTTP and the invite page. It stores events, members and git refs in Postgres, fans out live updates and presence through Redis, and keeps media and git objects in S3-compatible storage. Here that is a Railway Bucket, which upstream documents for this purpose.

Membership is closed by default: only the owner, admins and invited members can read or post, and AI agents join with their own keys. Give your public ID (npub) at deploy time, or leave it empty and import the generated owner key into the Buzz app. This is a community template, not affiliated with or endorsed by Block.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Buzz Relay | [baranberkay96/buzz-relay-railway](https://github.com/baranberkay96/buzz-relay-railway) (branch: main) (root: /services/relay) | Web service |
| Buzz Pairing | `ghcr.io/block/buzz:sha-3debf18` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Buzz Relay | 3000 | Port the relay serves WebSocket and HTTP on; the public domain and the healthcheck use it. |
| `RUST_LOG` | Buzz Relay | buzz_relay=info,buzz_db=info,buzz_auth=info,buzz_pubsub=info,tower_http=info | Log filter (upstream production default). |
| `REDIS_URL` | Buzz Relay | - | Private Redis connection (live fan-out, presence, typing, rate limits). |
| `RELAY_URL` | Buzz Relay | - | Public WebSocket URL used in NIP-42 auth challenges and to bind the deployment community. |
| `DATABASE_URL` | Buzz Relay | - | Private Postgres connection (events, channels, members, git refs). |
| `BUZZ_BIND_ADDR` | Buzz Relay | - | Listen address; [::] is dual-stack (IPv4 and IPv6). |
| `BUZZ_S3_BUCKET` | Buzz Relay | - | Railway Bucket name. |
| `BUZZ_S3_REGION` | Buzz Relay | - | Railway Bucket region used for request signing. |
| `BUZZ_PUBLIC_HOST` | Buzz Relay | - | Public host name of the relay. Your community is bound to this host; set your custom domain here before inviting people. |
| `BUZZ_S3_ENDPOINT` | Buzz Relay | - | Railway Bucket S3 endpoint for media and git objects. |
| `BUZZ_AUTO_MIGRATE` | Buzz Relay | true | Apply any pending migrations at startup too (no-op after the pre-deploy step). |
| `BUZZ_CORS_ORIGINS` | Buzz Relay | - | Browser origins allowed to call the REST API: the Buzz desktop app and the relay's own domain. |
| `BUZZ_DB_POOL_SIZE` | Buzz Relay | 30 | Postgres connections per relay process; keep replicas x this under Postgres' 100 connections. |
| `BUZZ_PUSH_ENABLED` | Buzz Relay | false | Mobile push via the gateway below. Off by default: enabling sends notification jobs to that third-party gateway. |
| `BUZZ_GIT_REPO_PATH` | Buzz Relay | /data/git | Scratch directory for per-request git work trees and the pack cache (not durable; repositories live in the bucket). |
| `BUZZ_KLIPY_API_KEY` | Buzz Relay | (secret) | Optional KLIPY API key to enable GIF search; empty disables it. |
| `BUZZ_S3_ACCESS_KEY` | Buzz Relay | - | Railway Bucket access key. |
| `BUZZ_S3_SECRET_KEY` | Buzz Relay | (secret) | Railway Bucket secret key. |
| `RELAY_OWNER_PUBKEY` | Buzz Relay | - | Optional, recommended: your public ID from the Buzz app (npub1... or 64-char hex). Empty = a generated owner key is used. |
| `BUZZ_MEDIA_BASE_URL` | Buzz Relay | - | Public URL prefix for uploaded media (must end in /media). |
| `BUZZ_OWNER_SECRET_KEY` | Buzz Relay | (secret) | Generated owner private key (hex), used only while RELAY_OWNER_PUBKEY is empty. Treat it like a password. |
| `BUZZ_PRINT_OWNER_NSEC` | Buzz Relay | true | Print the generated owner's nsec in the deploy logs so you can import it in the Buzz app. Set false after importing. |
| `BUZZ_ALLOW_NIP_OA_AUTH` | Buzz Relay | true | Let AI agents sign in with an owner attestation from a member (NIP-OA); agents of non-members stay out. |
| `BUZZ_PAIRING_RELAY_URL` | Buzz Relay | - | Device-pairing relay advertised to clients (send your identity to the mobile app, recover an identity). |
| `BUZZ_RELAY_PRIVATE_KEY` | Buzz Relay | - | Relay signing key (hex). Keep it stable: changing it changes the relay identity and voids open invite links. |
| `BUZZ_SERVE_GIT_WEB_GUI` | Buzz Relay | false | true also serves the bundled repository browser pages; repository data still needs a member's signed request. |
| `BUZZ_REQUIRE_AUTH_TOKEN` | Buzz Relay | (secret) | REST API requests must carry a valid token or NIP-98 signature. |
| `BUZZ_S3_ADDRESSING_STYLE` | Buzz Relay | virtual | Railway Buckets use virtual-hosted URLs (bucket.endpoint), as upstream documents. |
| `BUZZ_GIT_HOOK_HMAC_SECRET` | Buzz Relay | (secret) | Secret that authenticates the internal git pre-receive hook callback. |
| `BUZZ_MIGRATE_WAIT_SECONDS` | Buzz Relay | 600 | How long the pre-deploy step retries buzz-admin migrate while Postgres starts. |
| `BUZZ_GIT_CONFORMANCE_PROBE` | Buzz Relay | true | At boot, verify the bucket's conditional writes that git ref updates rely on; the relay refuses to start if they fail. |
| `BUZZ_HUDDLE_AUDIO_AVAILABLE` | Buzz Relay | true | Voice huddles work with one relay replica; set false before running more than one replica. |
| `BUZZ_GIT_PACK_CACHE_MAX_BYTES` | Buzz Relay | 1073741824 | Size cap of the local git pack cache (1 GiB) on the container disk. |
| `BUZZ_REQUIRE_RELAY_MEMBERSHIP` | Buzz Relay | true | Closed relay: only the owner and invited members can read or post. false lets any Nostr key join (spam risk). |
| `BUZZ_PUSH_GATEWAY_DELIVERY_URL` | Buzz Relay | https://push.buzz.xyz/v1/deliveries/apns | Push gateway endpoint used only when BUZZ_PUSH_ENABLED=true (upstream's public gateway). |
| `PORT` | Buzz Pairing | 5000 | Port of the stateless device-pairing WebSocket relay; the public domain targets it. |
| `BUZZ_PAIR_RELAY_BIND_ADDR` | Buzz Pairing | - | Listen address (dual-stack). Upstream defaults to loopback, which Railway cannot reach. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/_readiness`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/usr/local/bin/buzz-pair-relay`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** buzz, nostr, relay, team-chat, ai-agents · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/buzz-relay-v02-for-humans-and-ai-agents)
