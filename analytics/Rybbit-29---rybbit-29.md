# Deploy Rybbit 2.9 on Railway

Rybbit privacy-friendly web analytics on ClickHouse, sign-up closed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rybbit-29)

## About

Rybbit is open-source, privacy-friendly web and product analytics, an alternative to Google Analytics. It shows real-time visitors, pages, sources, countries and devices, plus custom events, goals, funnels, user journeys, retention, session replay and web vitals. It uses no cookies by default, and one script tag (about 2 KB) adds a site.

Self-hosted Rybbit is a Node.js backend that ingests events and serves the API, a Next.js dashboard, and three databases: ClickHouse for events, PostgreSQL for users, organizations and sites, and Redis for sessions and bot detection. The dashboard expects the API on the same domain under `/api`, the prebuilt images listen on IPv4 only, and a fresh install lets the first visitor sign up and take over.

This template runs Rybbit's official images behind one public Caddy proxy. It creates your admin account at deploy and keeps sign-up closed, makes the backend and dashboard work on Railway's IPv6 private network, and keeps all three databases private on volumes. ClickHouse uses our tested settings (small internal log tables) and every version is pinned.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Rybbit | `caddy:2.11.9-alpine` | Web service |
| Redis | `redis:8.10.3-alpine` | Database |
| Client | `ghcr.io/rybbit-io/rybbit-client:v2.9.3` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Backend | `ghcr.io/rybbit-io/rybbit-backend:v2.9.3` | Worker |
| ClickHouse | `clickhouse/clickhouse-server:26.8.46.6` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Rybbit | 8080 | Port Railway routes the public domain to |
| `CADDYFILE` | Rybbit | {
	admin off
	auto_https off
	servers {
		# Only Railway's edge reaches this port; keep the visitor IP it forwards.
		trusted_proxies static 0.0.0.0/0 ::/0
	}
}

:{$PORT} {
	encode zstd gzip
	request_body {
		max_size 50MiB
	}
	handle /healthz {
		respond "ok" 200
	}
	# API, tracking script and event endpoint.
	handle /api/* {
		reverse_proxy {$BACKEND_UPSTREAM}
	}
	# OAuth/OIDC discovery documents for MCP clients.
	handle /.well-known/oauth-* {
		reverse_proxy {$BACKEND_UPSTREAM}
	}
	handle /.well-known/openid-configuration* {
		reverse_proxy {$BACKEND_UPSTREAM}
	}
	handle {
		reverse_proxy {$CLIENT_UPSTREAM}
	}
}
 | Caddy config: /api goes to the backend, everything else to the dashboard |
| `CLIENT_UPSTREAM` | Rybbit | - | Dashboard on the private network |
| `BACKEND_UPSTREAM` | Rybbit | - | Backend on the private network |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | Client | 3002 | Port the dashboard listens on |
| `HOSTNAME` | Client | :: | Listen on IPv6 and IPv4 (Railway's private network is IPv6) |
| `NODE_ENV` | Client | production | Production mode |
| `POSTGRES_DB` | Postgres | rybbit | Database name (users, sites, settings) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `PORT` | Backend | 3001 | Port the API listens on (Railway's healthcheck uses it) |
| `BASE_URL` | Backend | - | Public URL of Rybbit. Change it when you add a custom domain |
| `NODE_ENV` | Backend | production | Production mode |
| `REDIS_HOST` | Backend | - | Redis host (private network) |
| `REDIS_PORT` | Backend | 6379 | Redis port |
| `ADMIN_EMAIL` | Backend | admin@example.com | Email of the admin account created on first start. Sign in with it |
| `POSTGRES_DB` | Backend | - | Postgres database |
| `CLICKHOUSE_DB` | Backend | - | ClickHouse database for events |
| `POSTGRES_HOST` | Backend | - | Postgres host (private network) |
| `POSTGRES_PORT` | Backend | 5432 | Postgres port |
| `POSTGRES_USER` | Backend | (secret) | Postgres user |
| `ADMIN_PASSWORD` | Backend | (secret) | Password of the admin account (generated; see this variable) |
| `BACKEND_RUN_SH` | Backend | # Rybbit backend on Railway. Patches two network settings in the prebuilt
# image, creates the admin account on first boot, then starts the official
# entrypoint (database migrations, then the API).
set -eu
cd /app

# Railway's private network is IPv6: listen on "::" (IPv6 and IPv4), not 0.0.0.0.
f=dist/index.js
grep -q 'process.env.LISTEN_HOST' "$f" || sed -i 's/host: "0.0.0.0"/host: process.env.LISTEN_HOST || "::"/' "$f"
grep -q 'process.env.LISTEN_HOST' "$f" || { echo "rybbit: listen patch failed" >&2; exit 1; }

# ioredis resolves IPv4 only by default; family 0 also finds IPv6 addresses.
f=dist/db/redis/redis.js
grep -q 'family: 0' "$f" || sed -i 's/host: process.env.REDIS_HOST/family: 0, host: process.env.REDIS_HOST/' "$f"
grep -q 'family: 0' "$f" || { echo "rybbit: redis patch failed" >&2; exit 1; }

# First boot: create the admin account while the API listens on localhost only,
# so nobody else can sign up first. Sign-up stays closed afterwards
# (DISABLE_SIGNUP=true); invite more people from the organization settings.
export PGPASSWORD="$POSTGRES_PASSWORD"
psql_q() { psql -h "$POSTGRES_HOST" -p "$POSTGRES_PORT" -U "$POSTGRES_USER" -d "$POSTGRES_DB" -tAc "$1"; }
users=$(psql_q 'select count(*) from "user"' 2>/dev/null || echo 0)
if [ "${users:-0}" = "0" ] && [ -n "${ADMIN_EMAIL:-}" ] && [ -n "${ADMIN_PASSWORD:-}" ]; then
  echo "rybbit: creating the admin account $ADMIN_EMAIL"
  DISABLE_SIGNUP=false LISTEN_HOST=127.0.0.1 CLUSTER_WORKERS=0 /docker-entrypoint.sh node dist/cluster.js &
  pid=$!
  node --input-type=module -e '
    const base = "http://127.0.0.1:3001";
    for (let i = 0; i < 300; i++) {
      try { if ((await fetch(base + "/api/health")).ok) break; } catch {}
      await new Promise(r => setTimeout(r, 1000));
    }
    const r = await fetch(base + "/api/auth/sign-up/email", {
      method: "POST",
      headers: { "content-type": "application/json", origin: process.env.BASE_URL },
      body: JSON.stringify({ email: process.env.ADMIN_EMAIL, password: process.env.ADMIN_PASSWORD, name: "Admin" }),
    });
    console.log("rybbit: admin sign-up", r.status, (await r.text()).slice(0, 120));
  ' || true
  psql_q "update \"user\" set role = 'admin' where email = lower('$ADMIN_EMAIL')" >/dev/null 2>&1 || true
  kill "$pid" 2>/dev/null || true
  wait "$pid" 2>/dev/null || true
fi

exec /docker-entrypoint.sh node dist/cluster.js
 | Start script: network patches, admin account on first boot, then the official entrypoint |
| `DISABLE_SIGNUP` | Backend | true | Keep public sign-up closed (true). Invite people from the organization settings |
| `REDIS_PASSWORD` | Backend | (secret) | Redis password |
| `CLICKHOUSE_HOST` | Backend | - | ClickHouse HTTP endpoint (private network) |
| `CLUSTER_WORKERS` | Backend | 2 | API worker processes. Raise it for more traffic (uses more memory) |
| `DISABLE_TELEMETRY` | Backend | true | Don't send anonymous usage statistics to Rybbit |
| `POSTGRES_PASSWORD` | Backend | (secret) | Postgres password |
| `BETTER_AUTH_SECRET` | Backend | (secret) | Signs login sessions (generated) |
| `CLICKHOUSE_PASSWORD` | Backend | (secret) | Password of the ClickHouse default user |
| `CLICKHOUSE_QUERY_PASSWORD` | Backend | (secret) | Password of the read-only ClickHouse user Rybbit creates for custom queries (generated) |
| `CLICKHOUSE_DB` | ClickHouse | analytics | Database for events |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user (Rybbit always connects as default) |
| `CLICKHOUSE_RUN_SH` | ClickHouse | # ClickHouse for Rybbit on Railway: the settings of our tested ClickHouse
# template (small internal log tables) plus Rybbit's recommended profile, then
# the official entrypoint. The image listens on IPv6 and IPv4, which Railway's
# private network needs.
set -eu
cat > /etc/clickhouse-server/config.d/railway.xml <<'XML'
<clickhouse>
    <logger><level>warning</level><console>true</console></logger>
    <max_server_memory_usage_to_ram_ratio>0.80</max_server_memory_usage_to_ram_ratio>
    <merges_mutations_memory_usage_to_ram_ratio>0.25</merges_mutations_memory_usage_to_ram_ratio>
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
    <background_schedule_pool_log remove="remove"/>
    <session_log remove="remove"/>
    <latency_log remove="remove"/>
    <query_log><ttl>event_date + INTERVAL 3 DAY DELETE</ttl></query_log>
    <part_log><ttl>event_date + INTERVAL 3 DAY DELETE</ttl></part_log>
    <error_log><ttl>event_date + INTERVAL 7 DAY DELETE</ttl></error_log>
</clickhouse>
XML
cat > /etc/clickhouse-server/users.d/railway-profile.xml <<'XML'
<clickhouse>
    <profiles>
        <default>
            <async_insert>1</async_insert>
            <wait_for_async_insert>1</wait_for_async_insert>
            <log_queries>0</log_queries>
            <log_query_threads>0</log_query_threads>
            <log_processors_profiles>0</log_processors_profiles>
        </default>
    </profiles>
</clickhouse>
XML
exec /entrypoint.sh
 | Start script: small log tables and Rybbit's settings, then the official entrypoint |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets Rybbit create its read-only query user |

## Configuration

- **Start command:** `/bin/sh -c "printenv CADDYFILE > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --appendfsync everysec --dir /data --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv BACKEND_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/health`
- **Start command:** `/bin/sh -c "printenv CLICKHOUSE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/rybbit-29)
