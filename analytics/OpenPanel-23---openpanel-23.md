# Deploy OpenPanel 2.3 on Railway

Open-source Mixpanel alternative: product analytics on ClickHouse

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openpanel-23)

## About

OpenPanel is open-source product and web analytics, an alternative to Mixpanel, Amplitude and Google Analytics. It tracks events from websites, apps and backends, and shows real-time dashboards, funnels, retention, user profiles and sessions. It can run without cookies, and its SDKs cover JavaScript, React, Next.js, React Native, iOS, Android and server-side languages.

Self-hosted OpenPanel is three apps (an API that ingests events and serves the dashboard's backend, a web dashboard, and a worker that batches events into ClickHouse) with three databases: ClickHouse for events and profiles, PostgreSQL for users and projects, and Redis for queues. The apps need the Postgres and ClickHouse migrations run before they start, OpenPanel's defaults expect an IPv4 network, its login cookie is set for the parent domain (which browsers reject on shared hosting domains), and a fresh install lets the first visitor sign up as the admin.

This template runs OpenPanel's official images behind one public Caddy proxy. It creates your admin account at deploy, closes sign-up, pins the login cookie to your domain, and keeps all three databases private on volumes. The API runs migrations on every start, ClickHouse runs with small internal log tables, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenPanel | `caddy:2.10.2-alpine` | Web service |
| Dashboard | `lindesvard/openpanel-dashboard:2.3.0` | Worker |
| Redis | `redis:8.12` | Database |
| API | `lindesvard/openpanel-api:2.3.0` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| ClickHouse | `clickhouse/clickhouse-server:25.10.2.65-alpine` | Database |
| Worker | `lindesvard/openpanel-worker:2.3.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | OpenPanel | 8080 | Port Railway routes the public domain to |
| `CADDYFILE` | OpenPanel | {
	admin off
	auto_https off
	servers {
		# Only Railway's edge reaches this port; keep the visitor IP it forwards.
		trusted_proxies static 0.0.0.0/0 ::/0
	}
}

:{$PORT} {
	encode gzip
	handle /healthz {
		respond "ok" 200
	}
	# Tracking API and the dashboard's backend, with /api stripped (as upstream).
	handle_path /api* {
		reverse_proxy {$API_UPSTREAM}
	}
	handle {
		reverse_proxy {$DASHBOARD_UPSTREAM}
	}
}
 | Caddy config: /api goes to the API, everything else to the dashboard |
| `API_UPSTREAM` | OpenPanel | - | API on the private network |
| `DASHBOARD_UPSTREAM` | OpenPanel | - | Dashboard on the private network |
| `PORT` | Dashboard | 3000 | Port the dashboard listens on |
| `API_URL` | Dashboard | - | Public URL of the API (the dashboard URL plus /api) |
| `NODE_ENV` | Dashboard | production | Runs OpenPanel in production mode |
| `REDIS_URL` | Dashboard | - | Redis connection (private network); family=0 lets the client use Railway's IPv6 network |
| `BATCH_SIZE` | Dashboard | 5000 | Events written to ClickHouse per batch |
| `SELF_HOSTED` | Dashboard | true | Self-hosted mode (no billing, first user becomes admin) |
| `DATABASE_URL` | Dashboard | - | Postgres connection (private network) |
| `EMAIL_SENDER` | Dashboard | - | Sender address for invitations and password resets (optional, needs RESEND_API_KEY) |
| `COOKIE_SECRET` | Dashboard | (secret) | Session cookie secret (shared with the API) |
| `DASHBOARD_URL` | Dashboard | - | Public URL of the dashboard. Change it when you add a custom domain |
| `BATCH_INTERVAL` | Dashboard | 10000 | Milliseconds between event batches |
| `CLICKHOUSE_URL` | Dashboard | - | ClickHouse connection (private network) |
| `RESEND_API_KEY` | Dashboard | (secret) | Resend API key for sending email (optional) |
| `ALLOW_INVITATION` | Dashboard | true | Let the admin invite team members |
| `ALLOW_REGISTRATION` | Dashboard | false | Let anyone sign up. false: only the admin and people they invite |
| `DATABASE_URL_DIRECT` | Dashboard | - | Postgres connection for migrations (private network) |
| `CUSTOM_COOKIE_DOMAIN` | Dashboard | - | Domain the login cookie is set for. Must be the dashboard's host: OpenPanel would otherwise use the parent domain (up.railway.app), which browsers reject |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | API | 3000 | Port Railway health-checks |
| `API_URL` | API | - | Public URL of the API (the dashboard URL plus /api) |
| `CH_HOST` | API | - | ClickHouse host the start script waits for |
| `API_HOST` | API | :: | Listen on all IPv6 and IPv4 addresses (Railway's private network is IPv6) |
| `API_PORT` | API | 3000 | Port the API listens on |
| `NODE_ENV` | API | production | Runs OpenPanel in production mode |
| `REDIS_URL` | API | - | Redis connection (private network); family=0 lets the client use Railway's IPv6 network |
| `API_RUN_SH` | API | # OpenPanel API on Railway. Waits for ClickHouse, runs the Postgres (Prisma)
# and ClickHouse migrations, creates the admin account from ADMIN_EMAIL and
# ADMIN_PASSWORD on a private port before the API is reachable (so the first
# visitor can't claim it), then starts the API on Railway's IPv6 network.
set -eu
log() { echo "openpanel-setup: $*"; }

log "waiting for ClickHouse at $CH_HOST"
i=0
until curl -sf "http://$CH_HOST:8123/ping" >/dev/null 2>&1; do
  i=$((i+1)); [ "$i" -ge 120 ] && { log "ClickHouse did not answer in 10 minutes"; exit 1; }
  sleep 5
done

log "running migrations"
cd /app/packages/db
i=0
# The migration runner prints the database URLs with their passwords; keep those lines out of the log.
until CI=true pnpm run migrate:deploy >/tmp/migrate.log 2>&1; do
  grep -v -E "POSTGRES:|CLICKHOUSE:" /tmp/migrate.log | tail -15
  i=$((i+1)); [ "$i" -ge 30 ] && { log "migrations kept failing"; exit 1; }
  log "migrations failed, retrying in 10 s"; sleep 10
done
grep -v -E "POSTGRES:|CLICKHOUSE:" /tmp/migrate.log | grep -E "Applied|migrat|Will run|Finished" | tail -12 || true
cd /app/apps/api

if [ -n "${ADMIN_EMAIL:-}" ]; then
  log "creating the admin account $ADMIN_EMAIL (skipped if any user exists)"
  API_PORT=3999 API_HOST=127.0.0.1 node dist/index.js >/tmp/seed.log 2>&1 &
  seed=$!
  i=0
  until curl -sf http://127.0.0.1:3999/healthcheck >/dev/null 2>&1; do
    i=$((i+1)); [ "$i" -ge 90 ] && { log "seed instance did not start"; tail -20 /tmp/seed.log; break; }
    sleep 2
  done
  node -e '
    const e = process.env;
    const body = { json: { firstName: e.ADMIN_FIRST_NAME || "Admin", lastName: e.ADMIN_LAST_NAME || "User",
      email: e.ADMIN_EMAIL, password: e.ADMIN_PASSWORD, confirmPassword: e.ADMIN_PASSWORD } };
    fetch("http://127.0.0.1:3999/trpc/auth.signUpEmail", { method: "POST",
      headers: { "content-type": "application/json" }, body: JSON.stringify(body) })
      .then(async (r) => {
        const t = await r.text();
        if (r.ok) console.log("openpanel-setup: admin created");
        else console.log("openpanel-setup: admin not created (" + r.status + "): " + ((t.match(/"message":"([^"]*)"/) || [])[1] || t.slice(0, 120)));
      })
      .catch((err) => console.log("openpanel-setup: admin request failed: " + err.message));
  '
  kill "$seed" 2>/dev/null || true
  wait "$seed" 2>/dev/null || true
fi

log "starting the API on [$API_HOST]:$API_PORT"
exec node dist/index.js
 | Start script: waits for ClickHouse, runs migrations, creates the admin, starts the API |
| `BATCH_SIZE` | API | 5000 | Events written to ClickHouse per batch |
| `ADMIN_EMAIL` | API | - | Email of the admin account, created on first start. You log in with it |
| `SELF_HOSTED` | API | true | Self-hosted mode (no billing, first user becomes admin) |
| `DATABASE_URL` | API | - | Postgres connection (private network) |
| `EMAIL_SENDER` | API | - | Sender address for invitations and password resets (optional, needs RESEND_API_KEY) |
| `COOKIE_SECRET` | API | (secret) | Session cookie secret (generated) |
| `DASHBOARD_URL` | API | - | Public URL of the dashboard. Change it when you add a custom domain |
| `ADMIN_PASSWORD` | API | (secret) | Admin password (generated). Read it here after deploy |
| `BATCH_INTERVAL` | API | 10000 | Milliseconds between event batches |
| `CLICKHOUSE_URL` | API | - | ClickHouse connection (private network) |
| `RESEND_API_KEY` | API | (secret) | Resend API key for sending email (optional) |
| `ADMIN_LAST_NAME` | API | User | Admin last name |
| `ADMIN_FIRST_NAME` | API | Admin | Admin first name |
| `ALLOW_INVITATION` | API | true | Let the admin invite team members |
| `ALLOW_REGISTRATION` | API | false | Let anyone sign up. false: only the admin and people they invite |
| `DATABASE_URL_DIRECT` | API | - | Postgres connection for migrations (private network) |
| `CUSTOM_COOKIE_DOMAIN` | API | - | Domain the login cookie is set for. Must be the dashboard's host: OpenPanel would otherwise use the parent domain (up.railway.app), which browsers reject |
| `POSTGRES_DB` | Postgres | openpanel | Database name (users, projects, settings) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `CLICKHOUSE_DB` | ClickHouse | openpanel | Database for events |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_RUN_SH` | ClickHouse | # ClickHouse for OpenPanel on Railway: keeps internal log tables small, limits
# threads for a small container, then starts the official entrypoint. The image
# listens on IPv6 and IPv4, which Railway's private network needs.
set -eu
cat > /etc/clickhouse-server/config.d/railway.xml <<'XML'
<clickhouse>
    <logger><level>warning</level><console>true</console></logger>
    <keep_alive_timeout>10</keep_alive_timeout>
    <mark_cache_size>524288000</mark_cache_size>
    <trace_log remove="remove"/>
    <text_log remove="remove"/>
    <metric_log remove="remove"/>
    <asynchronous_metric_log remove="remove"/>
    <processors_profile_log remove="remove"/>
    <query_metric_log remove="remove"/>
    <query_thread_log remove="remove"/>
    <query_views_log remove="remove"/>
    <asynchronous_insert_log remove="remove"/>
    <opentelemetry_span_log remove="remove"/>
    <session_log remove="remove"/>
    <latency_log remove="remove"/>
    <query_log replace="1">
        <database>system</database>
        <table>query_log</table>
        <flush_interval_milliseconds>7500</flush_interval_milliseconds>
        <engine>ENGINE = MergeTree PARTITION BY event_date ORDER BY (event_time) TTL event_date + interval 3 day SETTINGS ttl_only_drop_parts=1</engine>
    </query_log>
    <part_log><ttl>event_date + INTERVAL 3 DAY DELETE</ttl></part_log>
    <error_log><ttl>event_date + INTERVAL 7 DAY DELETE</ttl></error_log>
    <macros>
        <shard>1</shard>
        <replica>replica1</replica>
        <cluster>openpanel_cluster</cluster>
    </macros>
</clickhouse>
XML
cat > /etc/clickhouse-server/users.d/railway-low-resources.xml <<'XML'
<clickhouse>
    <profiles>
        <default>
            <max_threads>2</max_threads>
            <max_download_threads>1</max_download_threads>
            <input_format_parallel_parsing>0</input_format_parallel_parsing>
            <output_format_parallel_formatting>0</output_format_parallel_formatting>
            <log_query_threads>0</log_query_threads>
        </default>
    </profiles>
</clickhouse>
XML
exec /entrypoint.sh
 | Start script: small log tables and thread limits, then the official entrypoint |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets the user manage access |
| `PORT` | Worker | 3000 | Port of the worker's health endpoint |
| `API_URL` | Worker | - | Public URL of the API (the dashboard URL plus /api) |
| `NODE_ENV` | Worker | production | Runs OpenPanel in production mode |
| `REDIS_URL` | Worker | - | Redis connection (private network); family=0 lets the client use Railway's IPv6 network |
| `BATCH_SIZE` | Worker | 5000 | Events written to ClickHouse per batch |
| `SELF_HOSTED` | Worker | true | Self-hosted mode (no billing, first user becomes admin) |
| `DATABASE_URL` | Worker | - | Postgres connection (private network) |
| `EMAIL_SENDER` | Worker | - | Sender address for invitations and password resets (optional, needs RESEND_API_KEY) |
| `COOKIE_SECRET` | Worker | (secret) | Session cookie secret (shared with the API) |
| `DASHBOARD_URL` | Worker | - | Public URL of the dashboard. Change it when you add a custom domain |
| `BATCH_INTERVAL` | Worker | 10000 | Milliseconds between event batches |
| `CLICKHOUSE_URL` | Worker | - | ClickHouse connection (private network) |
| `RESEND_API_KEY` | Worker | (secret) | Resend API key for sending email (optional) |
| `ALLOW_INVITATION` | Worker | true | Let the admin invite team members |
| `ALLOW_REGISTRATION` | Worker | false | Let anyone sign up. false: only the admin and people they invite |
| `DATABASE_URL_DIRECT` | Worker | - | Postgres connection for migrations (private network) |
| `CUSTOM_COOKIE_DOMAIN` | Worker | - | Domain the login cookie is set for. Must be the dashboard's host: OpenPanel would otherwise use the parent domain (up.railway.app), which browsers reject |

## Configuration

- **Start command:** `/bin/sh -c "printenv CADDYFILE > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/healthcheck`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data --maxmemory 512mb --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv API_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/healthcheck`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv CLICKHOUSE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/openpanel-23)
