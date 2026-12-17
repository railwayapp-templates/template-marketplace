# Deploy wger on Railway

Workout, nutrition and weight tracker with mobile app sync

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wger-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wger-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=wger-server)

[wger](https://github.com/wger-project/wger) is a self-hosted fitness tracker: plan workout routines from an exercise database of nearly a thousand exercises with images, log your sets and see progress, track body weight and measurements, keep a nutrition diary with meal plans and macros, and keep a photo gallery of your progress. It has a REST API and official Android and iOS apps that sync with your own server, offline included. This template runs the official wger 2.7.0 image with its Postgres, Redis and the PowerSync service the mobile app needs, and creates your admin account on the first boot.

**Sign in.** Wait for the first deploy (the first boot creates the database and loads wger's exercise data, about a minute), open the wger service's domain and sign in as `admin` with the generated `ADMIN_PASSWORD` from the service's **Variables** tab. The password is set once, on the first boot: change it later in wger under your account settings. wger's own setup creates `admin` with the well-known password `adminadmin`; the template replaces it before the site answers and on any later boot where it reappears.

**Registration is closed.** Nobody can create an account on your server until you set `ALLOW_REGISTRATION` to `True` (the service redeploys). Add people yourself under **Gym > Members > Add member** (`/en/gym/1/add-member`): wger shows the new member's first password. Guest accounts (a temporary account for every visitor) are off too: `ALLOW_GUEST_USERS=True` turns them on. Ten wrong passwords from one address lock that address (only that one) out for 30 minutes; to lift it early, open a shell with `railway ssh -s wger` and run `cd /home/wger/src && python3 manage.py axes_reset_ip ‹address›`.

**Mobile app.** Install wger from Google Play, F-Droid or the App Store, choose "custom server" on the login screen, enter your Railway URL (`https://….up.railway.app`) and sign in with your wger account. The app keeps its data offline and syncs through PowerSync at `/ps/` on the same domain, so there is nothing else to open.

**Exercises and images.** The exercise database ships with wger. On the first boot the template also asks wger.de for the latest exercises and downloads their images in the background (a few minutes, about 220 MB); after that a background job repeats it weekly. Exercise videos are not downloaded (they take a lot of space): set `SYNC_EXERCISE_VIDEOS_CELERY=True` to add them.

**Ingredients.** A new wger has no food database, as upstream ships it: wger.de's full ingredient list has over three million products, more than fits a small volume. Create your own ingredients, or load a set by hand with [Railway's CLI](https://docs.railway.com/cli): `railway ssh -s wger` then, for the English ones, `cd /home/wger/src && python3 manage.py sync-ingredients --languages en` (takes hours and several GB of Postgres; give Postgres 1 GB of memory or more while it runs). Barcode scans in the app look up products on Open Food Facts one at a time.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wger | [two-workspaces/wger](https://github.com/two-workspaces/wger) | Web service |
| Redis | `redis:8.12.2-alpine` | Database |
| Postgres | `postgres:17.12-alpine` | Database |
| PowerSync | [two-workspaces/wger](https://github.com/two-workspaces/wger) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | wger | 8080 | Port wger's web server listens on; leave it at 8080. |
| `SITE_URL` | wger | - | Address people and the mobile app open. On a custom domain set https://your-domain. |
| `REDIS_URL` | wger | - | The bundled Redis (cache and task queue) on the private network; leave as is. |
| `TIME_ZONE` | wger | UTC | Server time zone, e.g. Europe/Berlin (tz database name). |
| `SECRET_KEY` | wger | (secret) | Django secret key, generated at deploy. Changing it signs everyone out. |
| `DATABASE_URL` | wger | - | The bundled Postgres on the private network; leave as is. |
| `ADMIN_PASSWORD` | wger | (secret) | Password of the account 'admin', generated at deploy and set on the first boot only. Change it later in wger. |
| `ALLOW_GUEST_USERS` | wger | False | True gives every visitor a temporary guest account to try wger without signing up. |
| `PS_STORAGE_PG_URI` | wger | - | PowerSync's storage role, created by wger at boot; leave as is. |
| `ALLOW_REGISTRATION` | wger | False | True lets anyone with the address create an account. Closed by default: add people in wger's admin. |
| `POWERSYNC_INTERNAL_URL` | wger | - | Where /ps/ (the mobile app's sync) is forwarded on the private network; leave as is. |
| `REDIS_URL` | Redis | - | Connection URL on the private network. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated. |
| `POSTGRES_DB` | Postgres | wger | Database created on the first boot. |
| `DATABASE_URL` | Postgres | - | Connection string on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Private database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |
| `PS_PORT` | PowerSync | 8080 | Port PowerSync listens on (private network only); leave as is. |
| `PS_JWKS_URL` | PowerSync | - | Where PowerSync reads wger's token keys; leave as is. |
| `PS_DATABASE_URI` | PowerSync | - | wger's database, read through logical replication; leave as is. |
| `PS_STORAGE_PG_URI` | PowerSync | - | PowerSync's storage (a schema in wger's database); leave as is. |
| `PS_STORAGE_PASSWORD` | PowerSync | (secret) | Password of PowerSync's own database role, generated at deploy. |

## Configuration

- **Healthcheck:** `/api/v2/version/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory 128mb --maxmemory-policy volatile-lru'`
- **Start command:** `/bin/sh -c 'm=$(cat /sys/fs/cgroup/memory.max 2>/dev/null); case "$m" in ""|max) m=8000000000;; esac; sb=$((m / 1048576 / 8)); [ $sb -gt 128 ] && sb=128; [ $sb -lt 32 ] && sb=32; exec docker-entrypoint.sh postgres -c shared_buffers=${sb}MB -c wal_level=logical -c max_wal_size=256MB -c max_slot_wal_keep_size=256MB'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/wger-server)
