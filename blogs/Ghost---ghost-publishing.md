# Deploy Ghost on Railway

Ghost 6 blog and newsletter on MySQL, owner account ready on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ghost-publishing)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ghost-publishing?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ghost-publishing)

[Ghost](https://ghost.org/) is an open-source publishing platform for blogs, newsletters and paid memberships. You write in a clean editor, publish to a fast themeable site, send posts as email newsletters, and sell subscriptions through Stripe, all from one admin. This template runs Ghost 6.79.0 from the official image on its own MySQL 8.4. The owner account is created on first boot, so the `/ghost` setup page is never left open on a public URL.

The stack is two services: Ghost and MySQL.

- **Upstream's image, pinned.** Ghost runs the official `ghost` image at a fixed release (6.79.0), not `latest`. A thin wrapper ([source](https://github.com/two-workspaces/ghost)) adds three small scripts and changes nothing else in Ghost. Upgrading means bumping the tag.
- **Owner account ready on first boot.** A fresh Ghost hands its setup page to whoever opens `/ghost` first, and on a public Railway domain that could be anyone. Here a small script waits for Ghost to start and creates the owner account from `GHOST_ADMIN_EMAIL` and the generated `GHOST_ADMIN_PASSWORD`. On later boots it does nothing.
- **MySQL 8.4, the database Ghost supports in production.** Posts, members, settings and newsletters live in MySQL on a volume. Ghost waits for MySQL to accept connections before it starts, so the first deploy doesn't crash-loop while the database initializes, and it runs its migrations on every start.
- **Images and themes on a volume.** Uploaded images, files and themes are kept in Ghost's content directory on its own volume, so they survive redeploys.
- **Lean by default.** MySQL runs with a 64 MB buffer pool and without the performance schema or binary log. Both services fit in Railway's smaller plans.
- **Healthchecked.** Railway's healthcheck calls Ghost's admin site endpoint, which only answers once Ghost has started and connected to MySQL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ghost | [two-workspaces/ghost](https://github.com/two-workspaces/ghost) | Web service |
| MySQL | `mysql:8.4.13` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `url` | Ghost | - | Public URL of the site. Change it after adding a custom domain. |
| `PORT` | Ghost | 2368 | Port Ghost listens on - leave as is. |
| `GHOST_SITE_TITLE` | Ghost | My Ghost Site | Site title set on first boot. Change it later in Settings. |
| `database__client` | Ghost | mysql | Ghost's database driver - leave as is. |
| `GHOST_ADMIN_EMAIL` | Ghost | - | Email for the owner account, created on first boot. You sign in to /ghost with it. |
| `logging__transports` | Ghost | ["stdout"] | Log to stdout so Railway shows Ghost's logs - leave as is. |
| `GHOST_ADMIN_PASSWORD` | Ghost | (secret) | Password for the owner account, generated at deploy time. Used once on first boot; change it in Ghost afterwards. |
| `database__connection__host` | Ghost | - | MySQL host (private network) |
| `database__connection__port` | Ghost | 3306 | MySQL port |
| `database__connection__user` | Ghost | (secret) | MySQL user |
| `database__connection__database` | Ghost | - | MySQL database |
| `database__connection__password` | Ghost | (secret) | MySQL password |
| `security__staffDeviceVerification` | Ghost | false | Email code on sign-in from a new device. Needs working email; set to true once SMTP is configured. |
| `MYSQL_USER` | MySQL | (secret) | Database user |
| `MYSQL_DATABASE` | MySQL | ghost | Database name |
| `MYSQL_PASSWORD` | MySQL | (secret) | Auto-generated database password |
| `MYSQL_RANDOM_ROOT_PASSWORD` | MySQL | (secret) | Root gets a random password; Ghost uses its own user - leave as is. |

## Configuration

- **Healthcheck:** `/ghost/api/admin/site/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/ghost/content`
- **Start command:** `docker-entrypoint.sh mysqld --datadir=/var/lib/mysql/data --performance-schema=OFF --skip-log-bin --innodb-buffer-pool-size=64M`
- **Volume:** `/var/lib/mysql`

**Category:** Blogs · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/ghost-publishing)
