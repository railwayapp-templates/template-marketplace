# Deploy Mixpost on Railway

Schedule posts to Facebook, X, Mastodon, Bluesky, Pixelfed (Lite edition)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mixpost-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mixpost-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mixpost-server)

[Mixpost](https://github.com/inovector/mixpost) is an open-source social media scheduler: write a post once, adjust it per network, plan it on a calendar, and it publishes itself on time. This template runs Mixpost Lite 3.0.1 (the official image, pinned) with its own private MySQL and Redis. Your account is created before the site opens.

**This is Mixpost Lite, the free edition.** It is for one person and five networks: Facebook Pages, X, Mastodon, Bluesky and Pixelfed. Instagram, LinkedIn, TikTok, YouTube, Pinterest, Threads, team workspaces, approvals, the AI assistant and the API are in Mixpost's paid Pro edition, which this template doesn't include.

- **No open installation page.** A fresh Mixpost 3 gives the site to whoever opens `/installation` first. Here the database is installed and your account created from the service variables before the web server starts, and there is no default login.
- **Posts go out on time.** The scheduler runs every minute and the queue workers (Laravel Horizon) publish in the background. A post that was due while a service restarted is published as soon as it is back.
- **Three services.** Mixpost on nginx with PHP 8.5, MySQL 8.4, and Redis, which keeps its queue on disk. Only Mixpost has a public address. Uploaded images and videos are on the Mixpost volume.
- **A clear page instead of a crash loop.** If the volume is missing, a variable is unusable, `APP_KEY` has changed or a database refuses its password, the service shows a page that says what to fix and touches nothing. A first install that is cut short starts over by itself.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.12.2-alpine` | Database |
| MySQL | `mysql:8.4.13` | Database |
| Mixpost | [two-workspaces/mixpost-server](https://github.com/two-workspaces/mixpost-server) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated at deploy. |
| `MYSQL_USER` | MySQL | (secret) | Application database user. |
| `MYSQL_DATABASE` | MySQL | mixpost | Database created on the first boot. |
| `MYSQL_PASSWORD` | MySQL | (secret) | Application database password, generated at deploy. |
| `MALLOC_ARENA_MAX` | MySQL | 2 | Fewer allocator arenas keep MySQL's memory low. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Database administrator password, generated at deploy. |
| `PORT` | Mixpost | 8080 | Port nginx listens on; leave it at 8080. |
| `APP_KEY` | Mixpost | - | Generated encryption key for the social accounts' access tokens, API keys and two-factor secrets. Keep a copy and never change it. |
| `APP_URL` | Mixpost | - | Public HTTPS address, without a trailing slash. Change it when you add a custom domain, and update the callback addresses at the social networks. |
| `DB_HOST` | Mixpost | - | MySQL host on the private network; leave as is. |
| `DB_PORT` | Mixpost | 3306 | MySQL port; leave as is. |
| `REDIS_HOST` | Mixpost | - | Redis host on the private network; leave as is. |
| `REDIS_PORT` | Mixpost | 6379 | Redis port; leave as is. |
| `ADMIN_EMAIL` | Mixpost | admin@example.com | The email address you sign in with, used when Mixpost installs. Change it before the first deploy, or in My Settings later. |
| `DB_DATABASE` | Mixpost | - | Database name, wired to the bundled MySQL; leave as is. |
| `DB_PASSWORD` | Mixpost | (secret) | Database password, wired to the bundled MySQL; leave as is. |
| `DB_USERNAME` | Mixpost | (secret) | Database user, wired to the bundled MySQL; leave as is. |
| `MAIL_MAILER` | Mixpost | log | How email is sent: log sends nothing and hides the forgotten-password form. Set smtp (Railway Pro) with the settings in the README. |
| `ADMIN_PASSWORD` | Mixpost | (secret) | Your password, set when Mixpost installs. A new value here (12 characters or more) resets it at the next deploy. |
| `ADMIN_TIMEZONE` | Mixpost | UTC | Time zone for the calendar and scheduled posts when Mixpost installs, like Europe/Berlin. Later, change it in My Settings. |
| `REDIS_PASSWORD` | Mixpost | (secret) | Redis password, wired to the bundled Redis; leave as is. |

## Configuration

- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --dir /data --appendonly yes --save "" --maxmemory-policy noeviction'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'd=/var/lib/mysql; if [ -e $d/.initializing ] && [ ! -e $d/data/.init-done ]; then echo "clearing a first start that was cut short"; rm -rf $d/data; fi; if [ ! -d $d/data/mysql ]; then touch $d/.initializing; echo "touch $d/data/.init-done" >/docker-entrypoint-initdb.d/zz-done.sh; fi; m=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; bp=$((m / 1048576 / 8)); [ $bp -gt 128 ] && bp=128; [ $bp -lt 64 ] && bp=64; exec docker-entrypoint.sh mysqld --datadir=$d/data --skip-log-bin --performance-schema=OFF --mysqlx=OFF --skip-name-resolve --innodb-buffer-pool-size=${bp}M --innodb-log-buffer-size=16M --max-connections=60 --temptable-max-ram=64M --table-open-cache=400 --table-definition-cache=600'`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage/app`

**Category:** CMS · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/mixpost-server)
