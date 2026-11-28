# Deploy Mattermost on Railway

Private team chat with channels, threads, search and file sharing.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mattermost-slack-alternative)

## About

![Mattermost logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/mattermost.svg)

Mattermost is an open source **team messaging platform** for organisations that want Slack-style chat on infrastructure they control. It has public and private channels, direct and group messages, threaded replies, file sharing, full-text search, emoji reactions, webhooks, slash commands and bots, with desktop apps for Windows, macOS and Linux and mobile apps for iOS and Android. About 39,600 GitHub stars back it, and it's used by engineering, security and government teams that can't put their conversations in someone else's cloud. This template runs Mattermost Team Edition on Railway with PostgreSQL for messages and settings and a Railway object storage bucket for uploads, so the app service itself is stateless and safe to redeploy. Your whole team chats for a flat hosting bill of roughly $10–25/month instead of a per-user subscription, and message history never expires.

---

Chat is where decisions, incident timelines, customer details and credentials end up. Hosting it yourself means that history stays in your database, under your retention rules, with no per-seat bill that grows every time you add a contractor.

**Stateless app, durable data.** Messages and settings live in Postgres, and every file goes to the bucket. The Mattermost container keeps nothing it needs on local disk, so redeploys and upgrades don't lose data.

**First user is the admin.** The first account created on a fresh deploy becomes the system admin. Sign up right away, create your team, then decide in the System Console whether others join by open sign-up, invite link or email domain.

**Real client IPs.** The template trusts the `X-Forwarded-For` and `X-Real-IP` headers from Railway's proxy, so audit logs and rate limits see real client addresses rather than the proxy.

**Integrations.** Incoming and outgoing webhooks are Slack-compatible, so many existing Slack scripts work with only a URL change. Plugins from the Marketplace in the System Console add integrations such as GitHub, GitLab, Jira and Zoom.

**Importing from Slack.** The `mmctl` tool can import users, channels and message history from a Slack export, so moving over doesn't mean starting from zero.

**Notifications need email.** Mattermost works without SMTP, but email notifications, invitations and password resets need it. Add an SMTP provider in the System Console when you're ready.

**Mobile push.** The official mobile apps connect to your server URL. Push notifications go through Mattermost's push proxy, which you enable in the System Console.

Typical cost: **~$10–25/month** on Railway for Mattermost, Postgres and the bucket for a small to medium team, with no per-user fees. Slack's free plan keeps only 90 days of history, and its paid plans charge per user.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Mattermost | `mattermost/mattermost-team-edition:11.9` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string, use this from other services |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated superuser password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection string over the TCP proxy, for external tools |
| `TZ` | Mattermost | UTC | Container timezone |
| `PORT` | Mattermost | 8065 | HTTP port for health checks |
| `MM_CONFIG` | Mattermost | - | Stores server config in Postgres |
| `MM_SQLSETTINGS_DATASOURCE` | Mattermost | - | Application database connection |
| `MM_SQLSETTINGS_DRIVERNAME` | Mattermost | postgres | Database driver name |
| `MM_FILESETTINGS_DRIVERNAME` | Mattermost | amazons3 | Use object storage for files |
| `MM_SERVICESETTINGS_SITEURL` | Mattermost | - | Public-facing site URL |
| `MM_FILESETTINGS_AMAZONS3SSL` | Mattermost | true | Use HTTPS to reach storage |
| `MM_FILESETTINGS_AMAZONS3BUCKET` | Mattermost | - | Bucket name for uploads |
| `MM_FILESETTINGS_AMAZONS3REGION` | Mattermost | - | Bucket region |
| `MM_FILESETTINGS_AMAZONS3ENDPOINT` | Mattermost | t3.storageapi.dev | Storage host, no URL scheme |
| `MM_SERVICESETTINGS_LISTENADDRESS` | Mattermost | :8065 | Server listen address |
| `MM_FILESETTINGS_AMAZONS3ACCESSKEYID` | Mattermost | - | Bucket access key id |
| `MM_FILESETTINGS_AMAZONS3SECRETACCESSKEY` | Mattermost | (secret) | Bucket secret access key |
| `MM_SERVICESETTINGS_TRUSTEDPROXYIPHEADER` | Mattermost | X-Forwarded-For X-Real-IP | Read real client IP headers |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v4/system/ping`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/mattermost-slack-alternative)
