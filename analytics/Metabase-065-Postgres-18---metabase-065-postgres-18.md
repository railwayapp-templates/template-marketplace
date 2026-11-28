# Deploy Metabase 0.65 + Postgres 18 on Railway

Metabase BI with private Postgres 18, admin seeded, encrypted, pinned

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-065-postgres-18)

## About

Metabase is the open-source business intelligence tool: ask questions in a visual query builder or SQL, build dashboards, set up alerts and share results with your team. Connect it to PostgreSQL, MySQL, BigQuery, Snowflake, ClickHouse, MongoDB and many other databases, and give everyone in the company answers without writing code.

Self-hosted Metabase is one Java app that keeps its own users, settings, questions and dashboards in an application database. The built-in H2 file is not meant for production and is lost on a redeploy without a volume, so production installs use PostgreSQL. A fresh Metabase also opens a setup page where the first visitor becomes the admin, and Java sizes its heap from the host's RAM unless you cap it.

This template runs Metabase's official open-source image with a private PostgreSQL 18 on a volume. It creates your admin account before Metabase is reachable, so the setup page is never public, encrypts stored database credentials with a generated key, caps the Java heap, and pins every version.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Metabase | `metabase/metabase:v0.65.6.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | metabase | Database name (Metabase settings, questions, dashboards) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `PORT` | Metabase | 3000 | Port Metabase listens on |
| `JAVA_OPTS` | Metabase | -Xmx2g | JVM options. -Xmx caps Metabase's memory (heap); without it Java sizes the heap from the host's RAM |
| `MB_RUN_SH` | Metabase | #!/bin/bash
# Metabase start script from the template (variable MB_RUN_SH).
# Metabase first listens on 127.0.0.1 only. If nobody has set it up yet, the
# script creates the admin from METABASE_ADMIN_EMAIL / METABASE_ADMIN_PASSWORD.
# Then Metabase restarts on all interfaces (dual-stack "::"), so the setup
# page is never public.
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
  curl -fsS -o /dev/null -X POST "$local_url/api/setup" -H 'Content-Type: application/json' -d "{
    \"token\": \"$token\",
    \"user\": {\"first_name\": \"Admin\", \"last_name\": \"User\", \"email\": \"$METABASE_ADMIN_EMAIL\",
               \"password\": \"$METABASE_ADMIN_PASSWORD\", \"password_confirm\": \"$METABASE_ADMIN_PASSWORD\",
               \"site_name\": \"$METABASE_SITE_NAME\"},
    \"prefs\": {\"site_name\": \"$METABASE_SITE_NAME\", \"site_locale\": \"en\", \"allow_tracking\": false}
  }" || { echo "[seed] setup failed"; kill "$pid"; exit 1; }
  echo "[seed] admin created"
else
  echo "[seed] Metabase is already set up"
fi

kill "$pid"
wait "$pid" 2>/dev/null
export MB_JETTY_HOST="::"
exec /app/run_metabase.sh
 | Start script: creates the admin account before Metabase is reachable, so nobody can claim the setup page |
| `MB_DB_HOST` | Metabase | - | Postgres host (private network) |
| `MB_DB_PASS` | Metabase | - | Postgres password |
| `MB_DB_PORT` | Metabase | 5432 | Postgres port |
| `MB_DB_TYPE` | Metabase | postgres | Metabase stores its settings, questions and dashboards in Postgres |
| `MB_DB_USER` | Metabase | (secret) | Postgres user |
| `MB_SITE_URL` | Metabase | - | Public URL of Metabase (used in links and emails). Change it when you add a custom domain |
| `MB_DB_DBNAME` | Metabase | - | Postgres database |
| `METABASE_SITE_NAME` | Metabase | Metabase | Instance name shown in Metabase |
| `METABASE_ADMIN_EMAIL` | Metabase | admin@example.com | Email of the admin account created on first start (you log in with it; set your own) |
| `METABASE_ADMIN_PASSWORD` | Metabase | (secret) | Password of the admin account (generated; used only on first start, change it in Metabase afterwards) |
| `MB_ANON_TRACKING_ENABLED` | Metabase | false | Send anonymous usage statistics to Metabase |
| `MB_ENCRYPTION_SECRET_KEY` | Metabase | (secret) | Encrypts database connection details stored by Metabase (generated). Don't change it after the first start |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c "printenv MB_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/metabase-065-postgres-18)
