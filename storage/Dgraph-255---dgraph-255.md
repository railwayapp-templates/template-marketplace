# Deploy Dgraph 25.5 on Railway

Dgraph graph database: GraphQL + DQL, ACL login, Ratel UI, Zero + Alpha

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dgraph-255)

## About

Dgraph is an open-source, distributed graph database with a native GraphQL API and its own query language, DQL. You store data as nodes and edges, and query it with GraphQL or DQL. Use it for knowledge graphs, AI agent memory, recommendations, social and identity graphs, and GraphQL backends. This template runs Dgraph 25.5 as a production-style single node: Zero, Alpha and the Ratel UI, with a login on everything.

A Dgraph cluster has two parts. Zero coordinates the cluster, and Alpha stores the data and serves the APIs. Both need their own persistent volume. Alpha's HTTP port answers queries, mutations and schema changes, and by default it does so for anyone who can reach it. It also serves debug and metrics pages without any login. Most Dgraph templates either run the all-in-one development image or expose Alpha with no authentication.

Since version 25, Dgraph's access control (ACL) is open source. This template turns it on, with `--security anonymous=none`. Every query, mutation and admin call then needs a login token. The admin user `groot` gets a generated password on the first start. Dgraph's default password is never reachable from the internet, because Alpha listens on localhost only until the password is replaced. A Caddy gateway is the only public service. It passes the Dgraph API through to Alpha and keeps Alpha's debug pages private. It also serves the Ratel UI behind a second, browser login.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ratel | `dgraph/ratel:v25.3.0` | Worker |
| Gateway | `caddy:2.11.9-alpine` | Web service |
| Zero | `dgraph/dgraph:v25.5.1` | Database |
| Alpha | `dgraph/dgraph:v25.5.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Ratel | 8000 | Ratel's port (private; the Gateway serves it at /ratel/ behind a login) |
| `DGRAPH_URL` | Ratel | - | Dgraph address Ratel connects to from your browser (the Gateway's public domain) |
| `PORT` | Gateway | 8080 | Port Railway routes the public domain to |
| `RATEL_URL` | Gateway | - | Ratel UI. Log in with AUTH_USERNAME / AUTH_PASSWORD, then with groot / DGRAPH_PASSWORD in Ratel's connection dialog |
| `DGRAPH_URL` | Gateway | - | Public Dgraph HTTP endpoint (DQL /query /mutate /alter, /login, /admin). Every request needs the X-Dgraph-AccessToken header from /login |
| `GRAPHQL_URL` | Gateway | - | Public GraphQL endpoint. Needs X-Dgraph-AccessToken like the DQL endpoints |
| `AUTH_PASSWORD` | Gateway | (secret) | Login password for Ratel (generated). After this prompt, Ratel asks for the Dgraph login (groot / DGRAPH_PASSWORD on the Alpha service) |
| `AUTH_USERNAME` | Gateway | (secret) | Login user name for Ratel (browser login prompt at /ratel/). The Dgraph API itself uses the Dgraph login (groot) |
| `ALPHA_UPSTREAM` | Gateway | - | Dgraph Alpha HTTP API (private network) |
| `GATEWAY_RUN_SH` | Gateway | #!/bin/sh
# Dgraph gateway: the only public service.
# - Dgraph HTTP API (DQL, GraphQL, admin, login): passed through to Alpha. Dgraph ACL
#   (groot login, X-Dgraph-AccessToken) protects it; Alpha refuses callers without a token.
#   Only API paths are forwarded, so Alpha's unauthenticated debug and metrics pages stay private.
# - Ratel UI under /ratel/: browser login (HTTP basic auth), then Dgraph ACL login inside Ratel.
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
	@api path /query /query/* /mutate /mutate/* /commit /commit/* /alter /login /graphql /graphql/* /admin /admin/* /health /state /ui/keywords /probe/graphql
	@ratel path /ratel /ratel/*
	handle /healthz {
		respond "ok" 200
	}
	handle @api {
		reverse_proxy {$ALPHA_UPSTREAM}
	}
	handle @ratel {
		basic_auth {
			{$AUTH_USERNAME} {$AUTH_HASH}
		}
		reverse_proxy {$RATEL_UPSTREAM}
	}
	handle / {
		redir * /ratel/ 302
	}
	handle {
		respond "Not found" 404
	}
}
CADDY
echo "gateway: Ratel login user $AUTH_USERNAME, starting Caddy on port $PORT"
exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
 | Start script: forwards only Dgraph API paths to Alpha (debug and metrics pages stay private), serves Ratel behind a login |
| `RATEL_UPSTREAM` | Gateway | - | Ratel UI (private network) |
| `PORT` | Zero | 6080 | Zero's HTTP port, used only by Railway's healthcheck (/health). Zero's admin pages are turned off and Zero has no public domain |
| `PORT` | Alpha | 8080 | Alpha's HTTP port; Railway's healthcheck uses /health on it |
| `HTTP_URL` | Alpha | - | Dgraph HTTP API for services in this Railway project (private network, needs a login token). Reference it as ${{Alpha.HTTP_URL}} |
| `GRPC_ADDR` | Alpha | - | Dgraph gRPC address for client libraries (dgo, pydgraph, dgraph-js) in this Railway project (private network only). Log in with DGRAPH_USER / DGRAPH_PASSWORD |
| `ZERO_ADDR` | Alpha | - | Dgraph Zero (cluster coordinator) on the private network |
| `ACL_SECRET` | Alpha | (secret) | Key that signs Dgraph's login tokens (JWT, generated, 48 characters). Changing it logs everyone out |
| `DGRAPH_USER` | Alpha | (secret) | Dgraph admin user (ACL superuser). Reference it as ${{Alpha.DGRAPH_USER}} |
| `ALPHA_RUN_SH` | Alpha | #!/bin/bash
# Dgraph Alpha start script.
# Dgraph ACL (open source since v25) is on: every query, mutation and admin call needs a
# login (groot / DGRAPH_PASSWORD). anonymous=none refuses callers without a token.
# Dgraph creates groot with the password "password". On the first start Alpha listens on
# localhost only, the script replaces that password with DGRAPH_PASSWORD, then restarts
# Alpha on all interfaces. Later starts skip this step (marker file on the volume).
set -e
umask 077
if [ ${#ACL_SECRET} -lt 32 ]; then echo "alpha: ACL_SECRET must be at least 32 characters"; exit 1; fi
if [ ${#DGRAPH_PASSWORD} -lt 6 ]; then echo "alpha: DGRAPH_PASSWORD must be at least 6 characters"; exit 1; fi
printf %s "$ACL_SECRET" > /tmp/acl-secret
FLAGS="--my=${RAILWAY_PRIVATE_DOMAIN:-localhost}:7080 --zero=$ZERO_ADDR"
FLAGS="$FLAGS --acl secret-file=/tmp/acl-secret;access-ttl=$ACL_ACCESS_TTL;refresh-ttl=$ACL_REFRESH_TTL"
FLAGS="$FLAGS --security whitelist=0.0.0.0/0,::/0;anonymous=none"
FLAGS="$FLAGS --cache size-mb=$CACHE_SIZE_MB --telemetry reports=false"
FLAGS="$FLAGS --postings /dgraph/p --wal /dgraph/w --tmp /dgraph/t --export /dgraph/export"
MARKER=/dgraph/.groot-password-set
login() { curl -s localhost:8080/login -d "$(jq -cn --arg p "$1" '{userid:"groot",password:$p}')" | jq -r '.data.accessJWT // empty' 2>/dev/null || true; }
if [ ! -f $MARKER ]; then
  echo "alpha: first start, listening on localhost only until the groot password is set"
  dgraph alpha $FLAGS --bindall=false & P=$!
  for i in $(seq 1 150); do
    kill -0 $P 2>/dev/null || { echo "alpha: Dgraph exited during the first start"; exit 1; }
    if [ -n "$(login "$DGRAPH_PASSWORD")" ]; then touch $MARKER; echo "alpha: groot already uses DGRAPH_PASSWORD"; break; fi
    T=$(login password)
    if [ -n "$T" ]; then
      Q='mutation($p: String!){updateUser(input:{filter:{name:{eq:"groot"}},set:{password:$p}}){user{name}}}'
      R=$(jq -cn --arg q "$Q" --arg p "$DGRAPH_PASSWORD" '{query:$q,variables:{p:$p}}' | curl -s localhost:8080/admin -H "Content-Type: application/json" -H "X-Dgraph-AccessToken: $T" -d @-)
      echo "$R" | jq -e '.data.updateUser.user[0].name == "groot"' >/dev/null || { echo "alpha: password change failed: $R"; kill $P; exit 1; }
      touch $MARKER; echo "alpha: groot password set from DGRAPH_PASSWORD"; break
    fi
    sleep 2
  done
  [ -f $MARKER ] || { echo "alpha: could not log in as groot (neither DGRAPH_PASSWORD nor the default works)"; kill $P; exit 1; }
  kill $P; wait $P || true
fi
echo "alpha: starting Dgraph Alpha with ACL"
exec dgraph alpha $FLAGS
 | Start script: turns on ACL (login required for every call), sets the groot password on the first start, starts Dgraph Alpha |
| `CACHE_SIZE_MB` | Alpha | 512 | Dgraph's in-memory cache limit in MB (Dgraph's default is 4096). Raise it for larger graphs on a bigger plan |
| `ACL_ACCESS_TTL` | Alpha | 6h | Lifetime of an access token from /login |
| `ACL_REFRESH_TTL` | Alpha | 30d | Lifetime of a refresh token from /login |
| `DGRAPH_PASSWORD` | Alpha | (secret) | Password of groot (generated, letters and digits). Set on the first start only; change it later with the updateUser mutation on /admin, then update this value |

## Configuration

- **Start command:** `/bin/sh -c 'exec dgraph-ratel -port 8000 -url-prefix /ratel -addr "$DGRAPH_URL"'`
- **Healthcheck:** `/ratel/`
- **Start command:** `/bin/sh -c "printenv GATEWAY_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c 'exec dgraph zero --my=${RAILWAY_PRIVATE_DOMAIN}:5080 --wal /dgraph/zw --limit disable-admin-http=true --telemetry reports=false'`
- **Healthcheck:** `/health`
- **Volume:** `/dgraph`
- **Start command:** `/bin/bash -c "printenv ALPHA_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/dgraph-255)
