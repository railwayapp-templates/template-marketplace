# Deploy Postiz on Railway

Schedule posts to X, LinkedIn, Instagram and more from your own server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postiz-social-medi-2)

## About

![Postiz logo](https://github.com/gitroomhq.png)

Postiz is an open source **social media scheduling and management platform**. Teams plan, write, schedule and analyze posts for X, LinkedIn, Instagram, Facebook, TikTok, YouTube, Reddit, Bluesky, Mastodon, Threads, Pinterest, Discord and more from one calendar. It also has a public API, webhooks, an n8n node and an MCP server, so you can schedule posts from your own code, automations or AI agents. Postiz is AGPL-3.0 licensed with about 41,900 GitHub stars, and v2.26.0 shipped in November 2026; this template follows the latest Postiz image. It deploys the full current stack on Railway: the Postiz app, PostgreSQL, Redis, and the Temporal workflow engine that publishes scheduled posts, with Elasticsearch for Temporal. Hosted schedulers such as Buffer and Hootsuite charge per channel or per seat, roughly $5 to $100+ per month (approximate). Postiz on Railway costs about $20–40/month for unlimited channels and team members.

---

Social media tools usually bill per connected channel and per team member, so costs climb as a brand grows. Postiz gives you the same planning workflow on your own server, with no channel limits and your content, drafts and analytics in your own database.

**Calendar and scheduling.** Plan posts on a week or month calendar, schedule them for the best time, and reuse content across channels with per-network edits.

**Many networks.** Connect X, LinkedIn, Instagram, Facebook, TikTok, YouTube, Reddit, Pinterest, Threads, Bluesky, Mastodon, Discord, Slack and more.

**Team collaboration.** Invite teammates, assign roles, leave comments and run an approval step before posts go live.

**Public API and webhooks.** Create and schedule posts from your own backend, and react to events with webhooks.

**Automation.** Use the official n8n node, or tools such as Make and Zapier through the API, to post from feeds, forms or spreadsheets.

**AI agents.** Point the Postiz MCP server or CLI at your instance so assistants can draft and schedule posts.

**AI writing and images.** Bring your own OpenAI key to generate post ideas, captions and images.

**Analytics.** See engagement per post and channel where the network's API provides it.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| temporal-admin-tools | `temporalio/admin-tools` | Worker |
| elasticsearch-railway | [praveen-ks-2001/elasticsearch-railway](https://github.com/praveen-ks-2001/elasticsearch-railway) | Database |
| temporal-postgres | `ghcr.io/railwayapp-templates/postgres-ssl` | Database |
| postiz_redis | `redis:8.2.1` | Database |
| temporal-ui | `temporalio/ui` | Worker |
| postiz_postgres | `ghcr.io/railwayapp-templates/postgres-ssl` | Database |
| postiz-app | `ghcr.io/gitroomhq/postiz-app` | Web service |
| temporal_server | `temporalio/auto-setup` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TEMPORAL_ADDRESS` | temporal-admin-tools | - | Private address of the temporal_server service. |
| `TEMPORAL_CLI_ADDRESS` | temporal-admin-tools | - | Server the tctl command-line tool connects to. |
| `PORT` | elasticsearch-railway | 9200 | Elasticsearch HTTP service port |
| `ES_JAVA_OPTS` | elasticsearch-railway | -Xms256m -Xmx512m | JVM heap memory settings |
| `ELASTIC_PASSWORD` | elasticsearch-railway | (secret) | Password for Elasticsearch authentication |
| `ELASTIC_USERNAME` | elasticsearch-railway | (secret) | Elasticsearch admin username |
| `POSTGRES_DB` | temporal-postgres | temporal | Temporal service database name |
| `DATABASE_URL` | temporal-postgres | - | Internal Postgres connection string |
| `POSTGRES_USER` | temporal-postgres | (secret) | Temporal database username |
| `POSTGRES_PASSWORD` | temporal-postgres | (secret) | Password for Temporal Postgres user |
| `DATABASE_PUBLIC_URL` | temporal-postgres | - | External Postgres connection string |
| `REDISHOST` | postiz_redis | - | Internal Redis service hostname |
| `REDISPORT` | postiz_redis | 6379 | Default Redis server port |
| `REDISUSER` | postiz_redis | default | Redis authentication username |
| `REDIS_URL` | postiz_redis | - | Internal Redis connection URI |
| `REDISPASSWORD` | postiz_redis | (secret) | Redis password alias variable |
| `REDIS_PASSWORD` | postiz_redis | (secret) | Redis authentication password |
| `REDIS_PUBLIC_URL` | postiz_redis | - | External Redis connection URI |
| `PORT` | temporal-ui | 8080 | Port the Temporal web UI listens on. Leave it at 8080. |
| `TEMPORAL_ADDRESS` | temporal-ui | - | Private address of the temporal_server service the UI connects to. |
| `TEMPORAL_UI_PORT` | temporal-ui | 8080 | Port the Temporal UI serves on. |
| `TEMPORAL_CORS_ORIGINS` | temporal-ui | http://localhost:3000 | Browser origins allowed to call the UI's API. |
| `POSTGRES_DB` | postiz_postgres | railway | Postiz application database |
| `DATABASE_URL` | postiz_postgres | - | Internal Postgres connection string |
| `POSTGRES_USER` | postiz_postgres | (secret) | Postgres admin username |
| `POSTGRES_PASSWORD` | postiz_postgres | (secret) | Password for Postiz Postgres user |
| `DATABASE_PUBLIC_URL` | postiz_postgres | - | External Postgres connection string |
| `PORT` | postiz-app | 3000 | Port Postiz listens on inside the container; the Railway domain points here. Leave it at 3000. |
| `MAIN_URL` | postiz-app | - | Public address of Postiz, used in links and social sign-in callbacks. |
| `RUN_CRON` | postiz-app | true | Runs scheduled posting jobs inside this service. |
| `REDIS_URL` | postiz-app | - | Redis connection string from the postiz_redis service, filled in automatically over the private network. |
| `IS_GENERAL` | postiz-app | true | Runs Postiz in its standard self-hosted mode. |
| `JWT_SECRET` | postiz-app | (secret) | Generated key that signs Postiz login sessions. Keep it unchanged. |
| `NOT_SECURED` | postiz-app | true | Relaxes cookie checks Postiz needs behind Railway's proxy. |
| `DATABASE_URL` | postiz-app | - | Postgres connection string from the postiz_postgres service, filled in automatically over the private network. |
| `FRONTEND_URL` | postiz-app | - | Public address the Postiz web app is served from. |
| `STORAGE_PROVIDER` | postiz-app | local | Where uploaded media goes; local uses the service's volume. |
| `TEMPORAL_ADDRESS` | postiz-app | - | Private address of the temporal_server service that runs Postiz workflows. |
| `UPLOAD_DIRECTORY` | postiz-app | /uploads | Folder on the volume for uploaded media. |
| `BACKEND_INTERNAL_URL` | postiz-app | http://localhost:3000 | Address the Postiz web app uses to reach its own API inside the container. |
| `DISABLE_REGISTRATION` | postiz-app | false | Set to true after creating your account to close sign-up. |
| `NEXT_PUBLIC_BACKEND_URL` | postiz-app | - | Public address of the Postiz API: your domain plus /api. |
| `NEXT_PUBLIC_UPLOAD_DIRECTORY` | postiz-app | /uploads | Web path uploaded media is served from. |
| `DB` | temporal_server | postgres12 | Database type Temporal uses; postgres12 works with newer Postgres too. |
| `ES_PWD` | temporal_server | - | Elasticsearch password from the elasticsearch-railway service. |
| `DB_PORT` | temporal_server | 5432 | Port of the temporal-postgres database. Leave it at 5432. |
| `ES_PORT` | temporal_server | 9200 | Port of the Elasticsearch service. Leave it at 9200. |
| `ES_USER` | temporal_server | (secret) | Elasticsearch user from the elasticsearch-railway service. |
| `ES_SEEDS` | temporal_server | - | Private address of the elasticsearch-railway service. |
| `ENABLE_ES` | temporal_server | true | Uses Elasticsearch to search workflow history. |
| `ES_SCHEME` | temporal_server | http | Protocol for reaching Elasticsearch on the private network. |
| `BIND_ON_IP` | temporal_server | 0.0.0.0 | Address Temporal binds to; 0.0.0.0 accepts connections from other services. |
| `ES_VERSION` | temporal_server | v7 | Elasticsearch API version Temporal expects. |
| `POSTGRES_PWD` | temporal_server | - | Password of the temporal-postgres database, filled in automatically. |
| `POSTGRES_USER` | temporal_server | (secret) | Postgres user from the temporal-postgres service. |
| `POSTGRES_SEEDS` | temporal_server | - | Private address of the temporal-postgres service. |
| `TEMPORAL_ADDRESS` | temporal_server | 127.0.0.1:7233 | Address Temporal's own tools use to reach the server inside this container. |
| `DEFAULT_NAMESPACE` | temporal_server | default | Namespace created when Temporal starts. |
| `TEMPORAL_NAMESPACE` | temporal_server | default | Namespace Postiz workflows run in. |
| `TEMPORAL_BROADCAST_ADDRESS` | temporal_server | 127.0.0.1 | Address this node announces to the cluster; local only here. |
| `SKIP_DEFAULT_NAMESPACE_CREATION` | temporal_server | false | false makes Temporal create the default namespace on start. |

## Configuration

- **Volume:** `/esdata`
- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/uploads`

**Category:** Automation · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/postiz-social-medi-2)
