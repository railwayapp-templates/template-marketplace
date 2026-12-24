# Deploy Errbit on Railway

Error tracker for your apps: groups crashes, works with Airbrake clients

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/errbit)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/errbit?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=errbit)

[Errbit](https://github.com/errbit/errbit) is an open-source error tracker that speaks the Airbrake API: your apps send their exceptions to it with the Airbrake libraries you can install today, and it groups them, counts them, keeps the backtraces and tells you when something new breaks. This template runs the official image, pinned to a release, with MongoDB, and creates your admin account on the first boot.

- **No default login.** Upstream's setup prints the admin password to the logs. Here the admin is created from `ERRBIT_ADMIN_EMAIL` and the generated `ERRBIT_ADMIN_PASSWORD`, the password never appears in a log, and there is no public sign-up: you add people yourself.
- **Two services.** Errbit has a public HTTPS domain. MongoDB is reachable only inside the project, with a generated password, and keeps its data on a volume.
- **A first boot that survives an interruption.** The database user, the indexes and the admin are created before Errbit opens its port, and a first boot that is cut short carries on at the next one.
- **A clear page instead of a crash loop.** If a variable is wrong, or MongoDB doesn't answer or refuses the password, the domain says what to fix, and Errbit starts by itself once MongoDB is back.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:8.0.40` | Database |
| Errbit | [two-workspaces/errbit](https://github.com/two-workspaces/errbit) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB root password, set on the first boot. Changing it here later doesn't change it in MongoDB. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user, created on the first boot. |
| `PORT` | Errbit | 8080 | Port Errbit listens on; the Railway domain points here. Leave it at 8080. |
| `MONGO_URL` | Errbit | - | MongoDB over the private network; leave as is. |
| `SMTP_PORT` | Errbit | - | Optional: SMTP port, for example 587. |
| `ERRBIT_HOST` | Errbit | - | Host name people open Errbit at, without https://, used in links and emails. Set it to your custom domain when you add one. |
| `SMTP_SERVER` | Errbit | - | Optional: SMTP server for error notifications and password resets. Railway allows outbound SMTP on the Pro plan and up. |
| `SMTP_PASSWORD` | Errbit | (secret) | Optional: SMTP password. |
| `SMTP_USERNAME` | Errbit | (secret) | Optional: SMTP user name. |
| `SECRET_KEY_BASE` | Errbit | (secret) | Signs the session cookies. Generated; a new value signs everyone out. |
| `ERRBIT_EMAIL_FROM` | Errbit | - | Optional: sender address of notification emails, for example errbit@example.com. |
| `ERRBIT_ADMIN_EMAIL` | Errbit | admin@example.com | Email of the administrator, created on the first boot. Change it to yours before deploying: you sign in with it. |
| `ERRBIT_ADMIN_PASSWORD` | Errbit | (secret) | Password of the administrator (12 to 72 characters). Generated; read it here to sign in. Giving it a new value later resets the password. |
| `ERRBIT_PROBLEM_DESTROY_AFTER_DAYS` | Errbit | - | Optional: delete errors not seen for this many days, once a day, for example 90. Empty keeps everything. |

## Configuration

- **Start command:** `/bin/bash -c 'd=/data/db; if [ -e $d/.initializing ] && [ ! -e $d/.init-done ]; then echo "clearing a first start that was cut short"; rm -rf $d/data; fi; if [ ! -e $d/data/WiredTiger ]; then touch $d/.initializing; mkdir -p $d/data; echo "\"\${mongo[@]}\" admin --eval \"db.adminCommand({fsync:1}).ok||quit(1)\" && touch $d/.init-done" >/docker-entrypoint-initdb.d/zz-done.sh; fi; m=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; c=$((m / 1048576 / 4)); [ $c -gt 256 ] && c=256; [ $c -lt 96 ] && c=96; exec docker-entrypoint.sh mongod --dbpath $d/data --bind_ip_all --ipv6 --wiredTigerEngineConfigString cache_size=${c}M'`
- **Volume:** `/data/db`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability · **Languages:** Ruby, Dockerfile

[View on Railway →](https://railway.com/deploy/errbit)
