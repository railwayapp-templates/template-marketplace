# Deploy Coolify on Railway

Run the Coolify dashboard on Railway and deploy apps to your own servers.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/coolify-control-panel)

## About

![Coolify logo](https://github.com/coollabsio.png)

Coolify is an open source, self-hostable **platform for deploying apps, databases and services to your own servers**, often described as a self-hosted alternative to Heroku, Netlify and Vercel. From one dashboard you connect servers over SSH, then deploy from Git repositories, Dockerfiles or Docker Compose, launch databases with scheduled backups, and pick from hundreds of one-click services, with automatic HTTPS on every app. Coolify is Apache-2.0 licensed with about 66,300 GitHub stars, and version 4.7.6 is the latest release. This template runs the **Coolify control plane** on Railway: the dashboard, background workers, realtime server, PostgreSQL 18 and Redis 8.2, all wired together with generated secrets. Your apps then run on the servers you add, such as a Hetzner, DigitalOcean or home-lab machine. Coolify Cloud manages the dashboard for you for about $5/month plus more per extra server (approximate). Running it on Railway usually costs about $10–20/month.

---

Most people run Coolify on the same server as their apps. Putting the control plane on Railway keeps the dashboard online even when an app server is down or being rebuilt, and lets one dashboard manage many servers.

**Your own servers, your own bill.** Add any Linux server reachable over SSH and Coolify installs Docker and its proxy there. You pay the server provider directly.

**Git push to deploy.** Connect GitHub, GitLab, Bitbucket or Gitea, deploy on every push, and get preview deployments for pull requests.

**Databases with backups.** Launch PostgreSQL, MySQL, MariaDB, MongoDB, Redis and more, with scheduled backups to S3-compatible storage.

**One-click services.** Deploy hundreds of ready-made services, from analytics to CMS to automation tools.

**Automatic HTTPS.** Every app gets a free certificate on its domain.

**Teams and notifications.** Invite teammates, manage access, and get deploy alerts by email, Discord, Slack or Telegram.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| proxy | [gridalpha/coolify-railway](https://github.com/gridalpha/coolify-railway) | Web service |
| coolify | [gridalpha/coolify-railway](https://github.com/gridalpha/coolify-railway) | Database |
| coolify-realtime | `coollabsio/coolify-realtime:latest` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | proxy | 8080 | Public listening port |
| `APP_HOST` | proxy | - | Dashboard upstream |
| `REALTIME_HOST` | proxy | - | Websocket upstream |
| `PORT` | coolify | 8080 | HTTP port nginx listens on |
| `APP_ID` | coolify | - | Instance identifier |
| `APP_ENV` | coolify | production | Laravel environment |
| `APP_KEY` | coolify | - | At-rest encryption key, never change it |
| `APP_URL` | coolify | - | Public dashboard URL |
| `APP_NAME` | coolify | Coolify | Branding and session cookie name |
| `APP_DEBUG` | coolify | false | Keep stack traces off in production |
| `REDIS_URL` | coolify | - | Redis connection string |
| `SELF_HOSTED` | coolify | true | Enables the self-hosted feature set |
| `CACHE_DRIVER` | coolify | redis | Cache and scheduler locks |
| `DATABASE_URL` | coolify | - | PostgreSQL connection string |
| `PUSHER_APP_ID` | coolify | - | Realtime app id |
| `PUSHER_SCHEME` | coolify | http | Plain HTTP on the private network |
| `ROOT_USERNAME` | coolify | (secret) | Display name of the first admin |
| `PUSHER_APP_KEY` | coolify | - | Realtime app key |
| `SESSION_DRIVER` | coolify | database | Sessions survive redeploys |
| `ROOT_USER_EMAIL` | coolify | admin@coolify.io | Change to your own email before deploying |
| `BROADCAST_DRIVER` | coolify | pusher | Realtime driver |
| `PHP_MEMORY_LIMIT` | coolify | 512M | PHP memory ceiling |
| `QUEUE_CONNECTION` | coolify | redis | Horizon queue backend |
| `PUSHER_APP_SECRET` | coolify | (secret) | Realtime app secret |
| `PHP_FPM_PM_CONTROL` | coolify | dynamic | Worker pool mode |
| `ROOT_USER_PASSWORD` | coolify | (secret) | First admin password, read it back here |
| `PUSHER_BACKEND_HOST` | coolify | - | Private websocket host |
| `PUSHER_BACKEND_PORT` | coolify | 6001 | Private websocket port |
| `PHP_FPM_PM_MAX_CHILDREN` | coolify | 12 | Worker ceiling |
| `PHP_FPM_PM_START_SERVERS` | coolify | 2 | Workers at boot |
| `PHP_FPM_PM_MAX_SPARE_SERVERS` | coolify | 6 | Maximum idle workers |
| `PHP_FPM_PM_MIN_SPARE_SERVERS` | coolify | 1 | Minimum idle workers |
| `PORT` | coolify-realtime | 6002 | Port the health check probes |
| `APP_NAME` | coolify-realtime | Coolify | Must match the app, it derives the session cookie name |
| `SOKETI_HOST` | coolify-realtime | :: | IPv6 bind, required on the private network |
| `SOKETI_DEBUG` | coolify-realtime | false | Quiet websocket logging |
| `SOKETI_DEFAULT_APP_ID` | coolify-realtime | - | Shared realtime app id |
| `SOKETI_DEFAULT_APP_KEY` | coolify-realtime | - | Shared realtime app key |
| `SOKETI_DEFAULT_APP_SECRET` | coolify-realtime | (secret) | Shared realtime app secret |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/app`
- **Healthcheck:** `/ready`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/coolify-control-panel)
