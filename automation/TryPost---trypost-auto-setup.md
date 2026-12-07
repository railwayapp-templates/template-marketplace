# Deploy TryPost on Railway

Social media scheduler for teams and AI agents, with MCP and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trypost-auto-setup)

## About

[TryPost](https://github.com/trypostit/trypost) is an open-source social media scheduler built for teams and AI agents. Write a post once, tailor it per network, and schedule it to LinkedIn, X, Instagram, Threads, TikTok, YouTube, Facebook, Pinterest, Bluesky, Mastodon, Telegram, Discord and Google Business from one calendar. Claude, ChatGPT and other AI clients can create and schedule posts for you through TryPost's built-in MCP server and REST API.

This template runs TryPost 2.1.0 as one app service (web app, realtime server, queue workers and scheduler in a single container) with Postgres and Redis on Railway's private network. Uploaded media lives on an attached volume. Migrations run on every boot.

The stock TryPost image needs hand work before it runs anywhere but `localhost`. This template does that work for you:

- **You can log in.** Self-hosted TryPost closes public signup, so a fresh install has no way in. Your account is created on first boot from the email you enter in the deploy form, with a generated password.
- **It boots in production.** TryPost refuses to start without an RSA key pair for its API and MCP tokens. The template generates one on first boot and keeps it on the volume, so API keys and AI connections survive every redeploy.
- **Realtime works on your domain.** The stock browser bundle connects live updates to `localhost:8080`. Here it connects to whatever domain you open TryPost on, Railway's or your own.
- **It runs on Railway at all.** The stock image boots on Railway into `Class "Laravel\Pail\PailServiceProvider" not found`. This image is rebuilt flat so that cannot happen.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |
| TryPost | `ghcr.io/hmseeb/trypost-railway:2.1.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | TryPost | 80 | Port nginx listens on inside the container; the public domain targets it. Railway would otherwise inject 8080, which is Reverb's internal port. |
| `APP_ENV` | TryPost | production | Laravel environment. |
| `APP_KEY` | TryPost | - | Laravel encryption key (32 characters). Encrypts sessions and stored social tokens; changing it disconnects every channel. |
| `APP_URL` | TryPost | - | Public URL. Social OAuth callbacks are built from it. Change it when you add a custom domain. |
| `DB_HOST` | TryPost | - | Postgres host (private network). |
| `DB_PORT` | TryPost | - | Postgres port. |
| `APP_NAME` | TryPost | TryPost | Name shown in the app and in emails. |
| `APP_DEBUG` | TryPost | false | Show stack traces in the browser. Keep false on a public URL. |
| `LOG_LEVEL` | TryPost | info | Minimum log level. |
| `REDIS_HOST` | TryPost | - | Redis host (private network). Queues, cache and Horizon live here. |
| `REDIS_PORT` | TryPost | - | Redis port. |
| `CACHE_STORE` | TryPost | redis | Cache backend. |
| `DB_DATABASE` | TryPost | - | Postgres database. |
| `DB_PASSWORD` | TryPost | (secret) | Postgres password. |
| `DB_USERNAME` | TryPost | (secret) | Postgres user. |
| `LOG_CHANNEL` | TryPost | stderr | Send Laravel logs to Railway's log view instead of a file on disk. |
| `MAIL_MAILER` | TryPost | log | Mail transport. log writes emails to the logs; set smtp plus MAIL_HOST, MAIL_PORT, MAIL_USERNAME, MAIL_PASSWORD to send invites and password resets. |
| `REVERB_HOST` | TryPost | localhost | Where the server publishes broadcasts: Reverb inside this container. Browsers connect through nginx on the public domain instead. |
| `REVERB_PORT` | TryPost | 8080 | Internal Reverb port. |
| `SELF_HOSTED` | TryPost | true | Self-hosted mode: no billing, every feature unlocked, signup by invite only. |
| `ADMIN_EMAILS` | TryPost | - | Same list under the name newer TryPost releases read. Keep it equal to HORIZON_ALLOWED_EMAILS. |
| `DB_CONNECTION` | TryPost | pgsql | Database driver. |
| `REVERB_APP_ID` | TryPost | 1001 | Reverb app id. |
| `REVERB_SCHEME` | TryPost | http | Internal Reverb scheme. |
| `MAIL_FROM_NAME` | TryPost | TryPost | Sender name for outgoing email. |
| `REDIS_PASSWORD` | TryPost | (secret) | Redis password. |
| `REVERB_APP_KEY` | TryPost | trypost-reverb-key | Reverb public app key. Must stay trypost-reverb-key: it is compiled into the browser bundle. |
| `SESSION_DRIVER` | TryPost | database | Session storage. |
| `FILESYSTEM_DISK` | TryPost | public | Media storage. public = the attached volume. Set r2 or s3 plus their keys to use object storage. |
| `TRUSTED_PROXIES` | TryPost | * | Trust Railway's edge for X-Forwarded-Proto and client IPs. Upstream's default trusts only Cloudflare ranges, which makes Laravel think requests are plain http. |
| `QUEUE_CONNECTION` | TryPost | redis | Queue backend (Horizon). |
| `MAIL_FROM_ADDRESS` | TryPost | hello@example.com | Sender address for outgoing email. |
| `REVERB_APP_SECRET` | TryPost | (secret) | Reverb app secret, used server-side to sign broadcasts. |
| `TRYPOST_ADMIN_EMAIL` | TryPost | - | Email for your TryPost login. Your account is created with it on first boot (public signup is closed on self-hosted TryPost). |
| `BROADCAST_CONNECTION` | TryPost | reverb | Realtime broadcaster (Reverb runs inside this container). |
| `HORIZON_ALLOWED_EMAILS` | TryPost | - | Comma-separated emails allowed to open the Horizon queue dashboard at /horizon. |
| `TRYPOST_ADMIN_PASSWORD` | TryPost | (secret) | Password for your first login. Generated for you; read it here after deploy and change it in Settings. Only used while no account exists yet. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/app`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/trypost-auto-setup)
