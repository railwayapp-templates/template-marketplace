# Deploy Flarum on Railway

Community forum software: discussions, tags, mentions, on MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flarum-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/flarum-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=flarum-server)

[Flarum](https://github.com/flarum/flarum) is a fast, simple forum for online communities: discussions sorted by activity, tags instead of sub-forums, mentions, likes, notifications and a mobile-friendly single-page interface, with an extension system for everything else. This template runs Flarum 2 with a private MariaDB, the admin account created before the forum goes public, and no open installer.

The stack is two services: Flarum (nginx and PHP-FPM 8.5, from the maintained `crazymax/flarum` image) and a private MariaDB.

- **Installed before it goes public.** A fresh Flarum shows its installer to whoever opens the URL first, and the image this builds on installs itself with the login `flarum` / `flarum`. This template installs Flarum on the first boot with the username `admin` and a generated password instead, before the web server starts. MariaDB has a generated password and no public proxy.
- **Sign-up closed until you open it.** A new forum has no mail set up, so people who sign up could never confirm their address. Set `FLARUM_ALLOW_SIGNUP=true` once mail works (see below). The variable is applied on every boot and wins over the switch in the admin panel.
- **Data on a volume.** Uploaded avatars and logos, compiled assets, logs and the list of installed extensions live on `/data`. Extensions you add in the admin panel's extension manager are reinstalled from that list on every boot, so they survive redeploys and upgrades. Migrations run on every boot.
- **Scheduler included.** Flarum's scheduled tasks run inside the same container every minute; no extra service.
- **A page instead of a crash loop.** A wrong variable or an unreachable database shows a page saying what to fix, and the deploy stays up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Flarum | [two-workspaces/flarum](https://github.com/two-workspaces/flarum) (root: /) | Web service |
| MariaDB | `mariadb:11.8.10` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Flarum | 8000 | Port nginx listens on - leave as is |
| `DB_HOST` | Flarum | - | MariaDB host - private network only, leave as is |
| `DB_NAME` | Flarum | - | Database name - wired to the bundled MariaDB, leave as is |
| `DB_USER` | Flarum | (secret) | Database user - wired to the bundled MariaDB, leave as is |
| `DB_PASSWORD` | Flarum | (secret) | Database password - wired to the bundled MariaDB, leave as is |
| `REAL_IP_FROM` | Flarum | 100.64.0.0/10 | Railway's proxy range, so logs and rate limits see visitors' real IPs - leave as is |
| `FLARUM_BASE_URL` | Flarum | - | Public address of the forum; change it if you add a custom domain |
| `FLARUM_ADMIN_EMAIL` | Flarum | admin@example.com | Admin email, set on first boot only - change it in Settings afterwards |
| `FLARUM_FORUM_TITLE` | Flarum | Flarum | Forum title, used on first boot only - change it later in the admin panel |
| `FLARUM_ALLOW_SIGNUP` | Flarum | false | Let visitors create accounts (true/false), applied on every boot - set up mail first so they can confirm their address |
| `FLARUM_ADMIN_PASSWORD` | Flarum | (secret) | Admin password, set on first boot only - change it in Settings afterwards |
| `FLARUM_ADMIN_USERNAME` | Flarum | (secret) | Admin username, created on first boot only |
| `MARIADB_USER` | MariaDB | (secret) | Database user for Flarum |
| `MARIADB_DATABASE` | MariaDB | flarum | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |

## Configuration

- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, Dockerfile, PHP

[View on Railway →](https://railway.com/deploy/flarum-server)
