# Deploy Temporal 1.32 on Railway

Durable workflow engine on Postgres, auto schema, Web UI with login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/temporal-132)

## About

Temporal is an open-source durable execution platform. You write workflows as ordinary code in Go, Java, TypeScript, Python, .NET, PHP or Ruby, and Temporal keeps their state, retries failed steps and resumes after crashes or deploys. Use it for background jobs, long-running processes, sagas, AI agents and scheduled tasks.

A self-hosted Temporal cluster needs a database with two schemas (history and visibility), the schema created and upgraded with Temporal's own tool before the server starts, a default namespace, the server itself, and the Web UI. The official all-in-one `auto-setup` image stopped at Temporal 1.29, so newer versions need the schema step done separately. The Temporal UI has no login of its own except OIDC, so a public UI without a gateway lets anyone see and terminate your workflows.

This template runs Temporal 1.32 from official images on PostgreSQL, with no Elasticsearch. An Admin Tools service creates and upgrades the schema on every deploy and creates the default namespace. The server waits for it, then starts. The Temporal UI sits behind a login, and the server and database are private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Admin Tools | `temporalio/admin-tools:1.32.2` | Worker |
| UI | `temporalio/ui:2.58.1` | Worker |
| Temporal | `temporalio/server:1.32.2` | Worker |
| Gateway | `caddy:2.11.9-alpine` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SQL_HOST` | Admin Tools | - | Postgres host (private network) |
| `SQL_PORT` | Admin Tools | 5432 | Postgres port |
| `SQL_USER` | Admin Tools | (secret) | Postgres user |
| `READY_PORT` | Admin Tools | 7299 | Port opened when the schema is ready; must match SCHEMA_READY_PORT on Temporal |
| `SQL_PLUGIN` | Admin Tools | postgres12 | Schema tool driver (Postgres) |
| `ADMIN_RUN_SH` | Admin Tools | #!/bin/sh
# Temporal admin tools on Railway: creates and upgrades the database schema on every start,
# creates the default namespace once the server is up, then stays running as a shell for the temporal CLI.
set -eu
: "${SQL_PLUGIN:=postgres12}"
export SQL_PLUGIN SQL_HOST SQL_PORT SQL_USER SQL_PASSWORD
SCHEMA_DIR=/etc/temporal/schema/postgresql/v12
i=0
until nc -z -w 3 "$SQL_HOST" "$SQL_PORT" 2>/dev/null; do
  i=$((i+1)); [ "$i" -ge 90 ] && { echo "setup: Postgres not reachable"; exit 1; }
  echo "setup: waiting for Postgres at $SQL_HOST:$SQL_PORT"; sleep 2
done
for pair in "$TEMPORAL_DBNAME:temporal" "$VISIBILITY_DBNAME:visibility"; do
  db="${pair%%:*}"; dir="${pair##*:}"
  n=0
  until out="$(temporal-sql-tool --db "$db" create 2>&1)" || echo "$out" | grep -qi "already exists"; do
    n=$((n+1)); [ "$n" -ge 30 ] && { echo "$out"; exit 1; }
    echo "setup: waiting to create database $db"; sleep 2
  done
  if ! temporal-sql-tool --db "$db" setup-schema -v 0.0 >/tmp/schema.log 2>&1 ||
     ! temporal-sql-tool --db "$db" update-schema -d "$SCHEMA_DIR/$dir/versioned" >>/tmp/schema.log 2>&1; then
    cat /tmp/schema.log; echo "setup: schema setup of $db failed"; exit 1
  fi
  grep -o 'Schema updated from [0-9.]* to [0-9.]*' /tmp/schema.log | sed "s/^/setup: $db: /" || true
  echo "setup: schema of $db is current"
done
# Tell the server the schema is ready (it waits for this port before starting)
nc -lk -p "${READY_PORT:-7299}" -s :: -e true &
n=0
until temporal operator cluster health >/dev/null 2>&1; do
  n=$((n+1)); [ "$n" -ge 150 ] && { echo "setup: server not healthy yet, skipping namespace check"; break; }
  sleep 2
done
if ! temporal operator namespace describe -n "$DEFAULT_NAMESPACE" >/dev/null 2>&1; then
  temporal operator namespace create -n "$DEFAULT_NAMESPACE" --retention "$DEFAULT_NAMESPACE_RETENTION" && echo "setup: namespace $DEFAULT_NAMESPACE created"
else
  echo "setup: namespace $DEFAULT_NAMESPACE exists"
fi
temporal operator namespace list 2>/dev/null | grep -E 'NamespaceInfo\.(Name|State) ' | sed 's/^/setup: /' || true
echo "setup: done. Open a shell here to use the temporal CLI (TEMPORAL_ADDRESS=$TEMPORAL_ADDRESS)"
trap 'exit 0' INT TERM HUP
while :; do sleep 3600 & wait $!; done
 | Start script: creates and upgrades the schema, creates the default namespace, then stays up as a temporal CLI shell |
| `SQL_PASSWORD` | Admin Tools | (secret) | Postgres password |
| `TEMPORAL_DBNAME` | Admin Tools | - | History database; must match DBNAME on Temporal |
| `TEMPORAL_ADDRESS` | Admin Tools | - | Temporal frontend (gRPC, private network) used by the temporal CLI |
| `DEFAULT_NAMESPACE` | Admin Tools | default | Namespace created on first start |
| `VISIBILITY_DBNAME` | Admin Tools | - | Visibility database; must match VISIBILITY_DBNAME on Temporal |
| `DEFAULT_NAMESPACE_RETENTION` | Admin Tools | 72h | How long closed workflows are kept in the default namespace (applies when it is created) |
| `PORT` | UI | 8080 | Port for the healthcheck (same as TEMPORAL_UI_PORT) |
| `TEMPORAL_ADDRESS` | UI | - | Temporal frontend (gRPC, private network) |
| `TEMPORAL_UI_PORT` | UI | 8080 | Port the UI listens on (private network only; the Gateway is public) |
| `TEMPORAL_CORS_ORIGINS` | UI | - | Public URL of the Gateway. Change it when you add a custom domain, or buttons like Terminate fail |
| `TEMPORAL_DEFAULT_NAMESPACE` | UI | default | Namespace the UI opens first |
| `TEMPORAL_NOTIFY_ON_NEW_VERSION` | UI | false | Show a banner when a newer UI version exists |
| `DB` | Temporal | postgres12 | Persistence driver (Postgres) |
| `PORT` | Temporal | 7243 | Frontend HTTP API port; the healthcheck uses it. gRPC clients use 7233 |
| `DBNAME` | Temporal | temporal | Database for workflow history (created by Admin Tools) |
| `DB_PORT` | Temporal | 5432 | Postgres port |
| `ENABLE_ES` | Temporal | false | Workflow search uses Postgres, no Elasticsearch |
| `LOG_LEVEL` | Temporal | warn | Server log level: debug, info, warn, error |
| `BIND_ON_IP` | Temporal | :: | Listen on all addresses (IPv4 and IPv6 private network) |
| `POSTGRES_PWD` | Temporal | - | Postgres password |
| `POSTGRES_USER` | Temporal | (secret) | Postgres user |
| `POSTGRES_SEEDS` | Temporal | - | Postgres host (private network) |
| `TEMPORAL_RUN_SH` | Temporal | #!/bin/sh
# Temporal server on Railway: waits until Admin Tools has set up the schema, then starts.
set -eu
i=0
until nc -z -w 3 "$SCHEMA_READY_HOST" "$SCHEMA_READY_PORT" 2>/dev/null; do
  i=$((i+1)); [ "$i" -ge 300 ] && { echo "server: schema not ready after 10 minutes"; exit 1; }
  [ $((i % 10)) -eq 1 ] && echo "server: waiting for Admin Tools to finish the schema setup"
  sleep 2
done
mkdir -p /tmp/temporal/dynamicconfig
printenv DYNAMIC_CONFIG_YAML > /tmp/temporal/dynamicconfig/railway.yaml
export DYNAMIC_CONFIG_FILE_PATH=/tmp/temporal/dynamicconfig/railway.yaml
exec /etc/temporal/entrypoint.sh
 | Start script: waits for the schema, writes the dynamic config, starts the server |
| `SCHEMA_READY_HOST` | Temporal | - | Admin Tools host: the server starts after it has set up the database schema |
| `SCHEMA_READY_PORT` | Temporal | 7299 | Port Admin Tools opens when the schema is ready |
| `VISIBILITY_DBNAME` | Temporal | temporal_visibility | Database for workflow search / visibility (created by Admin Tools) |
| `NUM_HISTORY_SHARDS` | Temporal | 4 | History shards. Fixed when the cluster is first created; changing it later breaks the cluster |
| `DYNAMIC_CONFIG_YAML` | Temporal | # Temporal dynamic config (https://docs.temporal.io/references/dynamic-config).
# Changes are picked up after a redeploy of the Temporal service.
limit.maxIDLength:
  - value: 255
    constraints: {}
 | Temporal dynamic config (YAML). Edit to tune limits, then redeploy |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | 127.0.0.1 | Single-node cluster address |
| `PORT` | Gateway | 8080 | Port Railway routes the public domain to |
| `UI_UPSTREAM` | Gateway | - | Temporal UI (private network) |
| `AUTH_PASSWORD` | Gateway | (secret) | Login password (generated). Read it here after deploy |
| `AUTH_USERNAME` | Gateway | (secret) | Login user name for the Temporal UI (browser login prompt) |
| `GATEWAY_RUN_SH` | Gateway | #!/bin/sh
# Temporal UI gateway: the only public service. Asks for a login (HTTP basic auth),
# then forwards to the Temporal UI on the private network.
set -e
if [ -z "$AUTH_PASSWORD" ]; then echo "gateway: AUTH_PASSWORD is empty, refusing to start without a login"; exit 1; fi
AUTH_HASH="$(caddy hash-password --plaintext "$AUTH_PASSWORD")"
export AUTH_HASH
cat > /etc/caddy/Caddyfile <<'CADDY'
{
	admin off
	servers {
		trusted_proxies static private_ranges
	}
}
:{$PORT} {
	@protected not path /healthz
	basic_auth @protected {
		{$AUTH_USERNAME} {$AUTH_HASH}
	}
	handle /healthz {
		respond "ok" 200
	}
	handle {
		reverse_proxy {$UI_UPSTREAM}
	}
}
CADDY
echo "gateway: login user $AUTH_USERNAME, starting Caddy on port $PORT"
exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
 | Start script: hashes the password and starts Caddy with basic auth in front of the UI |
| `POSTGRES_DB` | Postgres | postgres | Default database (Temporal uses temporal and temporal_visibility, created by Admin Tools) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Start command:** `/bin/sh -c "printenv ADMIN_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -c "printenv TEMPORAL_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/v1/system-info`
- **Start command:** `/bin/sh -c "printenv GATEWAY_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Queues

[View on Railway →](https://railway.com/deploy/temporal-132)
