# Deploy FreeScout on Railway

Help desk and shared inbox, a Help Scout alternative, with MariaDB

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freescout-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/freescout-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=freescout-server)

[FreeScout](https://github.com/freescout-help-desk/freescout) is a free, open-source help desk and shared inbox, a self-hosted alternative to Help Scout and Zendesk. Your team answers customer email together from one place: every message becomes a conversation that can be assigned, noted, tagged and followed, with saved replies and customer history. This template builds FreeScout 1.8.256 from its release with MariaDB, creates your administrator account so nobody else can claim the site, and runs the scheduler that fetches mail and sends replies.

**Sign in.** Wait for the first deploy, open the FreeScout service's domain and sign in with `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` from the service's **Variables** tab. Set your own `ADMIN_EMAIL` before deploying if you can; otherwise change it under your profile. If you forget the password, set a new `ADMIN_PASSWORD` in Railway: that administrator gets it at the next start.

**Connect a mailbox.** **Manage > Mailboxes > New Mailbox**, then **Connection Settings**. Under **Fetching Emails**, enter your mail server's IMAP details (for example `imap.gmail.com`, port 993, SSL, with an app password). FreeScout checks it every minute and turns new mail into conversations. Fetching works on every Railway plan.

**Sending replies needs SMTP, and Railway opens outbound SMTP on the Pro plan and above only.** On Pro, choose **SMTP** under **Sending Emails** in the same mailbox and enter your provider's server (and do the same under **Manage > Settings > Mail Settings** for FreeScout's own notifications). The other two methods, PHP mail() and Sendmail, have no mail server behind them in this container. On Free, Trial and Hobby, FreeScout still collects and organizes your mail, but replies, agent notifications and invitations are not delivered: [Railway's email notes](https://docs.railway.com/networking/outbound-networking#email-delivery).

**Your team.** **Manage > Users > New User**. Without email, untick **Send an invite email** and set the person's password yourself. Nobody can sign up on their own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FreeScout | [two-workspaces/freescout-server](https://github.com/two-workspaces/freescout-server) | Web service |
| MariaDB | `mariadb:11.4.14` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | FreeScout | 8080 | Port Apache listens on; leave it at 8080. |
| `APP_KEY` | FreeScout | - | Generated key that encrypts the mailboxes' passwords. Keep a copy and never change it. |
| `APP_URL` | FreeScout | - | Public HTTPS address, without a trailing slash. Change it when you add a custom domain. |
| `DB_HOST` | FreeScout | - | MariaDB host on the private network; leave as is. |
| `DB_PORT` | FreeScout | 3306 | MariaDB port; leave as is. |
| `ADMIN_EMAIL` | FreeScout | admin@example.com | You sign in with this address. Set your own before the first deploy, or change it in FreeScout later. |
| `DB_DATABASE` | FreeScout | - | Database name, wired to the bundled MariaDB; leave as is. |
| `DB_PASSWORD` | FreeScout | (secret) | Database password, wired to the bundled MariaDB; leave as is. |
| `DB_USERNAME` | FreeScout | (secret) | Database user, wired to the bundled MariaDB; leave as is. |
| `ADMIN_PASSWORD` | FreeScout | (secret) | Password of the administrator. Change it here later to reset a forgotten one. |
| `MARIADB_USER` | MariaDB | (secret) | Database user for FreeScout. |
| `MALLOC_ARENA_MAX` | MariaDB | 2 | Fewer allocator arenas keep MariaDB's memory low. |
| `MARIADB_DATABASE` | MariaDB | freescout | Database name. |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Generated database password, set when the volume is empty. |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Generated database administrator password. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'd=/var/lib/mysql; if [ -e $d/.initializing ] && [ ! -e $d/data/.init-done ]; then echo "clearing a first start that was cut short"; rm -rf $d/data; fi; if [ ! -d $d/data/mysql ]; then touch $d/.initializing; echo "touch $d/data/.init-done" >/docker-entrypoint-initdb.d/zz-done.sh; fi; m=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; bp=$((m / 1048576 / 8)); [ $bp -gt 128 ] && bp=128; [ $bp -lt 48 ] && bp=48; exec docker-entrypoint.sh mariadbd --datadir=$d/data --performance-schema=OFF --skip-name-resolve --innodb-buffer-pool-size=${bp}M --innodb-log-buffer-size=8M --max-connections=80 --key-buffer-size=8M --table-open-cache=400 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci'`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/freescout-server)
