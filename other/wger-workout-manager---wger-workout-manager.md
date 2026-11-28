# Deploy wger-workout-manager on Railway

Self-hosted wger workout and nutrition tracker with REST API, one click

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wger-workout-manager)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wger-workout-manager)

Self-hosted **wger** (2.8-dev, official `wger/server` image, digest-pinned) — the workout and
nutrition manager with an exercise database, routine planner, weight and nutrition tracking,
and a full REST API used by the official Flutter app.

One click provisions **four services**: the wger web container (Django + gunicorn + bundled
nginx for static and media files), a Celery worker with the beat scheduler combined, Railway
Postgres, and Railway Redis. First boot migrates the database, loads the bundled exercise
fixtures, generates a fresh JWT keypair, and **replaces the shipped `admin/adminadmin`
account password with a per-deployment generated secret** (`WGER_ADMIN_PASSWORD`, visible in
the Variables tab) before the server accepts its first request.

The web container runs the stock Django stack on gunicorn (port 8000, internal) behind a
bundled nginx listening on the Railway-injected port (domain targetPort 8080). nginx serves
`/static/` and `/media/` directly from disk — wger does not serve static files in production
on its own, which is why this template keeps the upstream nginx architecture inside the same
container instead of a separate sidecar (Railway volumes cannot be shared across services).

- **web** — wrapper image built from the pinned `wger/server` digest; volume at `/home/wger/media`
  (user uploads, downloaded exercise images, JWT keypair); healthcheck at `/api/v2/version`.
- **celery** — the same digest-pinned image with a start command running a combined Celery
  worker and beat scheduler (`celery worker -B`, volume at `/home/wger/beat`); handles the
  weekly exercise and ingredient sync and the API cache warming.
- **Postgres** — Railway's Postgres plugin; wired via `${{Postgres.*}}` references.
- **Redis** — Railway's Redis plugin; Django cache (db 1), Celery broker and backend (db 2).

Exercise data: bundled fixtures give you a working exercise database immediately on first
boot (offline, no network needed). The Celery weekly job keeps exercise and ingredient data in
sync with wger.de. Exercise images and videos are NOT downloaded by the Celery job — Railway
volumes are per-service, so media downloaded by the worker would never reach the web
container. Set `DOWNLOAD_EXERCISE_IMAGES_ON_STARTUP=True` on web to fetch images during first
boot, or run `python3 manage.py download-exercise-images` once from the web service shell.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| celery | [lNamelessl/railway-wger](https://github.com/lNamelessl/railway-wger) | Database |
| web | [lNamelessl/railway-wger](https://github.com/lNamelessl/railway-wger) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_KEY` | celery | (secret) |
| `DJANGO_DB_USER` | celery | (secret) |
| `DJANGO_DB_PASSWORD` | celery | (secret) |
| `SECRET_KEY` | web | (secret) |
| `DJANGO_DB_USER` | web | (secret) |
| `DJANGO_DB_PASSWORD` | web | (secret) |
| `WGER_ADMIN_PASSWORD` | web | (secret) |
| `POSTGRES_USER` | Postgres | (secret) |
| `POSTGRES_PASSWORD` | Postgres | (secret) |
| `REDISPASSWORD` | Redis | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |

## Configuration

- **Start command:** `chown -R wger:wger /home/wger/beat && exec gosu wger:wger celery --app wger worker -B --pool=gevent --schedule /home/wger/beat/celerybeat-schedule --loglevel INFO`
- **Volume:** `/home/wger/beat`
- **Healthcheck:** `/api/v2/version`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/wger/media`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/wger-workout-manager)
