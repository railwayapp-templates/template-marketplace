# Deploy Metabase 0.65 + ClickHouse 26.8 on Railway

Metabase BI with a ClickHouse warehouse connected and admin seeded

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-065-clickhouse-268)

## About

Metabase is the open-source business intelligence tool: ask questions in a visual query builder or SQL, build dashboards, set up alerts and share results with your team. ClickHouse is the open-source columnar database for analytics, which scans billions of rows in seconds. Together they give you a self-hosted analytics stack: load events, logs or exports into ClickHouse and explore them in Metabase.

Self-hosted Metabase is one Java app that keeps its own settings, questions and dashboards in an application database (PostgreSQL for production; the built-in H2 file loses everything on a redeploy without a volume). A fresh Metabase opens a setup page where the first visitor becomes the admin, and every data source has to be added by hand. ClickHouse needs a volume, a password, a listener on Railway's IPv6 private network and smaller internal log tables to run well on a small service.

This template runs Metabase's official image with PostgreSQL and ClickHouse. It creates your admin account and the ClickHouse connection before Metabase is reachable, so the setup page is never public, and you can query ClickHouse right after deploy. Both databases are on volumes, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: solutions/clickhouse/clickhouse) | Web service |
| Metabase | `metabase/metabase:v0.65.6.4` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClickHouse | 8123 | HTTP port ClickHouse listens on |
| `CLICKHOUSE_DB` | ClickHouse | railway | Database created on first start; Metabase connects to it |
| `CLICKHOUSE_URL` | ClickHouse | - | Connection URL for other services in the project (private network) |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | User created on first start (replaces 'default') |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | User password (generated) |
| `CLICKHOUSE_IMAGE_TAG` | ClickHouse | 26.8 | ClickHouse version (26.8 LTS, tested with this template). ClickHouse can't be downgraded |
| `CLICKHOUSE_PUBLIC_URL` | ClickHouse | - | Connection URL from outside Railway (public domain, HTTPS), for loading data |
| `CLICKHOUSE_SKIP_USER_SETUP` | ClickHouse | 0 | Keep 0: 1 leaves the default user without a password |
| `PORT` | Metabase | 3000 | Port Metabase listens on |
| `JAVA_OPTS` | Metabase | -Xmx2g | JVM options. -Xmx caps Metabase's memory (heap); without it Java sizes the heap from the host's RAM |
| `MB_RUN_SH` | Metabase | #!/bin/bash
# Metabase start script from the template (variable MB_RUN_SH).
# Metabase first listens on 127.0.0.1 only. If nobody has set it up yet, the
# script creates the admin from METABASE_ADMIN_EMAIL / METABASE_ADMIN_PASSWORD
# and adds the ClickHouse service as a database. Then Metabase restarts on all
# interfaces (dual-stack "::"), so the setup page is never public.
set -u
PORT="${PORT:-3000}"
export MB_JETTY_PORT="$PORT"
local_url="http://127.0.0.1:$PORT"

wait_up() {
  for _ in $(seq 1 900); do
    curl -fsS "$local_url/api/health" >/dev/null 2>&1 && return 0
    kill -0 "$1" 2>/dev/null || return 1
    sleep 1
  done
  return 1
}

MB_JETTY_HOST=127.0.0.1 /app/run_metabase.sh &
pid=$!
if ! wait_up "$pid"; then
  echo "[seed] Metabase did not start"
  exit 1
fi

props=$(curl -fsS "$local_url/api/session/properties")
if echo "$props" | grep -q '"has-user-setup":false'; then
  token=$(echo "$props" | grep -o '"setup-token":"[^"]*"' | cut -d'"' -f4)
  echo "[seed] creating admin $METABASE_ADMIN_EMAIL"
  setup=$(curl -fsS -X POST "$local_url/api/setup" -H 'Content-Type: application/json' -d "{
    \"token\": \"$token\",
    \"user\": {\"first_name\": \"Admin\", \"last_name\": \"User\", \"email\": \"$METABASE_ADMIN_EMAIL\",
               \"password\": \"$METABASE_ADMIN_PASSWORD\", \"password_confirm\": \"$METABASE_ADMIN_PASSWORD\",
               \"site_name\": \"$METABASE_SITE_NAME\"},
    \"prefs\": {\"site_name\": \"$METABASE_SITE_NAME\", \"site_locale\": \"en\", \"allow_tracking\": false}
  }") || { echo "[seed] setup failed"; kill "$pid"; exit 1; }
  session=$(echo "$setup" | grep -o '"id":"[^"]*"' | cut -d'"' -f4)
  if [ -n "${CLICKHOUSE_HOST:-}" ]; then
    echo "[seed] adding ClickHouse database $CLICKHOUSE_HOST/$CLICKHOUSE_DB"
    curl -fsS -X POST "$local_url/api/database" -H 'Content-Type: application/json' \
      -H "X-Metabase-Session: $session" -d "{
      \"engine\": \"clickhouse\", \"name\": \"ClickHouse\", \"is_full_sync\": true,
      \"details\": {\"host\": \"$CLICKHOUSE_HOST\", \"port\": $CLICKHOUSE_PORT, \"user\": \"$CLICKHOUSE_USER\",
                    \"password\": \"$CLICKHOUSE_PASSWORD\", \"enable-multiple-db\": false,
                    \"dbname\": \"$CLICKHOUSE_DB\", \"ssl\": false}
    }" >/dev/null && echo "[seed] ClickHouse added" || echo "[seed] could not add ClickHouse; add it in Admin > Databases"
  fi
else
  echo "[seed] Metabase is already set up"
fi

kill "$pid"
wait "$pid" 2>/dev/null
export MB_JETTY_HOST="::"
exec /app/run_metabase.sh
 | Start script: creates the admin and the ClickHouse connection before Metabase is reachable |
| `MB_DB_HOST` | Metabase | - | Postgres host (private network) |
| `MB_DB_PASS` | Metabase | - | Postgres password |
| `MB_DB_PORT` | Metabase | 5432 | Postgres port |
| `MB_DB_TYPE` | Metabase | postgres | Metabase stores its settings, questions and dashboards in Postgres |
| `MB_DB_USER` | Metabase | (secret) | Postgres user |
| `MB_SITE_URL` | Metabase | - | Public URL of Metabase (used in links and emails). Change it when you add a custom domain |
| `MB_DB_DBNAME` | Metabase | - | Postgres database |
| `CLICKHOUSE_DB` | Metabase | - | ClickHouse database |
| `CLICKHOUSE_HOST` | Metabase | - | ClickHouse host added as a database on first start (private network) |
| `CLICKHOUSE_PORT` | Metabase | - | ClickHouse HTTP port |
| `CLICKHOUSE_USER` | Metabase | (secret) | ClickHouse user |
| `METABASE_SITE_NAME` | Metabase | Metabase | Instance name shown in Metabase |
| `CLICKHOUSE_PASSWORD` | Metabase | (secret) | ClickHouse password |
| `METABASE_ADMIN_EMAIL` | Metabase | admin@example.com | Email of the admin account created on first start (you log in with it) |
| `METABASE_ADMIN_PASSWORD` | Metabase | (secret) | Password of the admin account (generated; used only on first start, change it in Metabase afterwards) |
| `MB_ANON_TRACKING_ENABLED` | Metabase | false | Send anonymous usage statistics to Metabase |
| `MB_ENCRYPTION_SECRET_KEY` | Metabase | (secret) | Encrypts database connection details stored by Metabase (generated). Don't change it after the first start |
| `POSTGRES_DB` | Postgres | metabase | Database name (Metabase settings, questions, dashboards) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/bash -c "printenv MB_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/metabase-065-clickhouse-268)
