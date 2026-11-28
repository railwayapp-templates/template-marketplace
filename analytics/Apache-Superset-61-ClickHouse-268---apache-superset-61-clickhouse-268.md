# Deploy Apache Superset 6.1 + ClickHouse 26.8 on Railway

Apache Superset with ClickHouse connected, Celery worker and Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-superset-61-clickhouse-268)

## About

Apache Superset is open-source business intelligence: dashboards, 40+ chart types, a SQL editor (SQL Lab), datasets with metrics, and a REST API, as an alternative to Tableau, Looker and Power BI. ClickHouse is the open-source columnar database for analytics, which answers aggregate queries over billions of rows in milliseconds. Together they give you a self-hosted analytics stack: store your events and metrics in ClickHouse and explore them in Superset.

Self-hosted Superset is a web app and a Celery worker with a metadata database (Postgres) and Redis for caches, query results and the task queue; ClickHouse holds the data you analyze. The official Superset image ships without database drivers, so neither Postgres nor ClickHouse works out of the box, the default setup uses SQLite and a known secret key, and nothing is connected until you add a database by hand. Superset also has to migrate its metadata database and create the first admin before anyone can log in.

This template builds Superset 6.1 with the Postgres and ClickHouse drivers, generates the secret key and the admin password, creates the admin at deploy and registers the ClickHouse connection, so SQL Lab works right after the first start. All databases are private on volumes, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/clickhouse/clickhouse) | Database |
| Superset Worker | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/superset-clickhouse/superset) | Worker |
| Redis | `redis:8.12` | Database |
| Superset | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/superset-clickhouse/superset) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClickHouse | 8123 | HTTP port |
| `CLICKHOUSE_DB` | ClickHouse | default | Database created on startup; the Superset connection opens it |
| `CLICKHOUSE_URL` | ClickHouse | - | HTTP connection URL for other services (private network) |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user (replaces the passwordless 'default' user) |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_IMAGE_TAG` | ClickHouse | 26.8 | ClickHouse version (image tag of clickhouse/clickhouse-server). ClickHouse can't be downgraded |
| `PG_HOST` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `REDIS_URL` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `REDIS_HOST` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `SUPERSET_RUN_SH` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `SUPERSET_CONFIG_PY` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `CELERYD_CONCURRENCY` | Superset Worker | 2 | Parallel Celery tasks (async queries, alerts and reports, cache warm-up) |
| `SUPERSET_SECRET_KEY` | Superset Worker | (secret) | Same as Superset (auto-configured; edit it there) |
| `SUPERSET_CONFIG_EXTRA` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `SUPERSET_DATABASE_URI` | Superset Worker | - | Same as Superset (auto-configured; edit it there) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | Superset | 8088 | Port Railway routes the public domain to |
| `PG_HOST` | Superset | - | Postgres host the start script waits for (auto-configured) |
| `REDIS_URL` | Superset | - | Redis for caches, query results and the Celery queue (auto-configured) |
| `REDIS_HOST` | Superset | - | Redis host the start script waits for (auto-configured) |
| `ADMIN_EMAIL` | Superset | admin@example.com | Admin email address (optional) |
| `SUPERSET_PORT` | Superset | 8088 | Port Superset listens on |
| `ADMIN_PASSWORD` | Superset | (secret) | Admin password (generated). Read it here after deploy. Changing it later doesn't change the account: use Settings > Info in Superset, or `superset fab reset-password` |
| `ADMIN_USERNAME` | Superset | (secret) | Admin user name, created on the first start. You log in with it |
| `CLICKHOUSE_HOST` | Superset | - | ClickHouse host the start script waits for (auto-configured) |
| `SUPERSET_RUN_SH` | Superset | # Apache Superset on Railway. Writes superset_config.py, waits for Postgres and
# Redis, then (web) migrates the metadata database, creates the admin account
# from ADMIN_USERNAME / ADMIN_PASSWORD on the first start (so no visitor can
# claim it), registers the ClickHouse connection and starts gunicorn on [::]
# (IPv6 and IPv4), or (worker) starts the Celery worker with the scheduler.
set -eu
log() { echo "superset-setup: $*"; }
ROLE="${1:-web}"

# Our image has the drivers. A plain apache/superset image doesn't: add them.
if ! python -c "import clickhouse_connect, psycopg2" 2>/dev/null; then
  log "installing database drivers"
  uv pip install --python /app/.venv/bin/python --no-cache-dir psycopg2-binary==2.9.9 clickhouse-connect==0.15.1
fi

mkdir -p /app/pythonpath
printenv SUPERSET_CONFIG_PY > /app/pythonpath/superset_config.py

wait_for() {
  python - "$1" "$2" <<'PY'
import socket, sys, time
host, port = sys.argv[1], int(sys.argv[2])
for i in range(120):
    try:
        socket.create_connection((host, port), timeout=3).close()
        sys.exit(0)
    except OSError:
        time.sleep(2)
sys.exit(f"{host}:{port} not reachable")
PY
}
log "waiting for Postgres and Redis"
wait_for "$PG_HOST" 5432
wait_for "$REDIS_HOST" 6379

if [ "$ROLE" = "worker" ]; then
  log "starting Celery worker and scheduler"
  exec celery --app=superset.tasks.celery_app:app worker -B -O fair -l INFO \
    --concurrency="${CELERYD_CONCURRENCY:-2}" -s /tmp/celerybeat-schedule
fi

log "migrating the metadata database"
superset db upgrade
if superset fab list-users 2>/dev/null | grep -q "username:${ADMIN_USERNAME} "; then
  log "admin ${ADMIN_USERNAME} exists"
else
  log "creating admin ${ADMIN_USERNAME}"
  superset fab create-admin --username "$ADMIN_USERNAME" --password "$ADMIN_PASSWORD" \
    --email "${ADMIN_EMAIL:-admin@example.com}" --firstname Superset --lastname Admin
fi
superset init

if [ -n "${CLICKHOUSE_SQLALCHEMY_URI:-}" ]; then
  # Registered once. Later edits in Superset (Settings > Database Connections)
  # are kept; delete the connection to have it registered again.
  NAME="${CLICKHOUSE_DATABASE_NAME:-ClickHouse}"
  if python - "$NAME" <<'PY'
import sys
from superset.app import create_app
app = create_app()
with app.app_context():
    from superset.extensions import db
    from superset.models.core import Database
    sys.exit(0 if db.session.query(Database).filter_by(database_name=sys.argv[1]).first() else 1)
PY
  then
    log "database connection $NAME exists"
  else
    log "registering database connection $NAME"
    superset set-database-uri -d "$NAME" -u "$CLICKHOUSE_SQLALCHEMY_URI"
  fi
fi

log "starting Superset on port ${SUPERSET_PORT}"
export SUPERSET_BIND_ADDRESS="[::]"
exec /usr/bin/run-server.sh
 | Start script: writes the config, migrates, creates the admin, registers ClickHouse, starts Superset (do not change) |
| `GUNICORN_TIMEOUT` | Superset | 120 | Seconds a web request (and a synchronous SQL Lab query) may take |
| `SUPERSET_CONFIG_PY` | Superset | # Superset settings for Railway, written to /app/pythonpath/superset_config.py
# by the start script. Everything comes from the service's variables.
import os

import redis
from cachelib.redis import RedisCache
from celery.schedules import crontab

SECRET_KEY = os.environ["SUPERSET_SECRET_KEY"]
SQLALCHEMY_DATABASE_URI = os.environ["SUPERSET_DATABASE_URI"]
REDIS_URL = os.environ["REDIS_URL"].rstrip("/")

# Railway terminates HTTPS in front of the service.
ENABLE_PROXY_FIX = True
PREFERRED_URL_SCHEME = "https"


def _cache(prefix, db=1, timeout=300):
    return {
        "CACHE_TYPE": "RedisCache",
        "CACHE_DEFAULT_TIMEOUT": timeout,
        "CACHE_KEY_PREFIX": prefix,
        "CACHE_REDIS_URL": f"{REDIS_URL}/{db}",
    }


CACHE_CONFIG = _cache("superset_")
DATA_CACHE_CONFIG = _cache("superset_data_", timeout=86400)
FILTER_STATE_CACHE_CONFIG = _cache("superset_filter_", timeout=86400)
EXPLORE_FORM_DATA_CACHE_CONFIG = _cache("superset_explore_", timeout=86400)
RESULTS_BACKEND = RedisCache(host=redis.Redis.from_url(f"{REDIS_URL}/2"), key_prefix="superset_results_")
# Login rate limits are kept in Redis too, so they hold across restarts.
RATELIMIT_STORAGE_URI = f"{REDIS_URL}/3"


class CeleryConfig:
    broker_url = f"{REDIS_URL}/0"
    result_backend = f"{REDIS_URL}/0"
    imports = ("superset.sql_lab", "superset.tasks.scheduler", "superset.tasks.thumbnails", "superset.tasks.cache")
    worker_prefetch_multiplier = 1
    task_acks_late = False
    beat_schedule = {
        "reports.scheduler": {"task": "reports.scheduler", "schedule": crontab(minute="*", hour="*")},
        "reports.prune_log": {"task": "reports.prune_log", "schedule": crontab(minute=10, hour=0)},
    }


CELERY_CONFIG = CeleryConfig

# Optional extra settings: Python code in SUPERSET_CONFIG_EXTRA runs last and
# can override anything above (feature flags, mail server, ...).
exec(os.environ.get("SUPERSET_CONFIG_EXTRA", ""))
 | superset_config.py written at every start (do not change; use SUPERSET_CONFIG_EXTRA) |
| `SUPERSET_SECRET_KEY` | Superset | (secret) | Signs sessions and encrypts saved database passwords (generated). Don't change it after deploy, or saved connections can no longer be decrypted |
| `SERVER_WORKER_AMOUNT` | Superset | 1 | Gunicorn worker processes. Each one adds about 300 MB of RAM |
| `SUPERSET_CONFIG_EXTRA` | Superset | - | Optional Python appended to superset_config.py, e.g. FEATURE_FLAGS = {"ALERT_REPORTS": True} or mail settings. Redeploy Superset and Superset Worker after changing it |
| `SUPERSET_DATABASE_URI` | Superset | - | Postgres metadata database: users, dashboards, charts, saved queries (auto-configured) |
| `CLICKHOUSE_DATABASE_NAME` | Superset | ClickHouse | Name of the ClickHouse connection registered in Superset on the first start |
| `CLICKHOUSE_SQLALCHEMY_URI` | Superset | - | ClickHouse connection registered on the first start (private network, auto-configured). Empty: register nothing. Later changes: Settings > Database Connections |
| `POSTGRES_DB` | Postgres | superset | Database name (Superset metadata) |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/bash -c 'printenv SUPERSET_RUN_SH > /tmp/superset-run.sh && exec bash /tmp/superset-run.sh worker'`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory-policy noeviction --appendonly yes --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/bash -c 'printenv SUPERSET_RUN_SH > /tmp/superset-run.sh && exec bash /tmp/superset-run.sh web'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/apache-superset-61-clickhouse-268)
