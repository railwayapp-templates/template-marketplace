# Deploy Sim agent workflows on Railway

Sim AI agent workflow builder with realtime, cron, migrations and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sim-agent-workflows)

## About

Deploy Sim, the open-source visual builder for AI agent workflows, with its realtime collaboration server, automatic database migrations, a scheduler for timed workflows, pgvector PostgreSQL, and private Redis. Railway generates every secret; you enter only your email address, and Sim creates your owner account with a generated password at first boot.

Sim lets you design agent workflows on a canvas, connect models and integrations, and run them from the editor, a REST API, webhooks, chat or a schedule. This template runs Sim Studio's own `v0.9.63` images, pinned by digest, as six services. A migrations service applies the schema before the app and realtime server start, so a fresh deployment never races its own database.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Sim Cron | `ghcr.io/simstudioai/cron:v0.9.63@sha256:ba61c2b4b8e04f1a5377364741c078b5eebc11fa77c811d4080af50138fe9c7c` | Worker |
| Sim | `ghcr.io/simstudioai/simstudio:v0.9.63@sha256:76059f19dc6ca67a22c71b87af928e2bf97ee9e768255eb307d8a5a66192d7c6` | Web service |
| Sim Realtime | `ghcr.io/simstudioai/realtime:v0.9.63@sha256:3f578ddb8fc3b754f60b5662a4e6b40b7c7e7ea873f7a902a2db92689d3cfb2a` | Web service |
| Sim PostgreSQL | `pgvector/pgvector:0.8.7-pg17@sha256:b513c48566e4777cd3370451400000c78eda6a08131d68f4c31d4a76f27bd8fd` | Database |
| Sim Redis | `redis:8.10.3-alpine@sha256:7958cfbb9d152f87dadfbc89f1b0b15938f0b81ff8982feb327476f4911935c3` | Database |
| Sim Migrations | `ghcr.io/simstudioai/migrations:v0.9.63@sha256:bc5a72a06b485fcdf7488dba260a2ef57b82034ffef73683250ffa160a72ab9f` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Sim Cron | UTC | - |
| `SIM_URL` | Sim Cron | - | Private Sim URL the scheduler calls. |
| `CRON_SECRET` | Sim Cron | (secret) | Bearer token shared with Sim for scheduled jobs. |
| `PORT` | Sim | 3000 | - |
| `HOSTNAME` | Sim | :: | Listen on IPv4 and IPv6 so Railway private networking reaches Sim. |
| `NODE_ENV` | Sim | production | - |
| `REDIS_URL` | Sim | - | Private password-protected Redis for pub/sub and caches. |
| `CRON_SECRET` | Sim | (secret) | Generated bearer token the private cron service uses for scheduled jobs. |
| `DATABASE_URL` | Sim | - | Private pgvector PostgreSQL connection string. |
| `INBOX_ENABLED` | Sim | false | Keeps the separately licensed enterprise inbox feature off. |
| `ENCRYPTION_KEY` | Sim | - | Generated 64-hex key that encrypts stored credentials. Changing it makes saved credentials unreadable. |
| `BETTER_AUTH_URL` | Sim | - | Public Sim URL used for authentication callbacks. |
| `SOCKET_SERVER_URL` | Sim | - | Private realtime URL Sim uses for server-side notifications. |
| `API_ENCRYPTION_KEY` | Sim | - | Generated 64-hex key that encrypts workspace API keys at rest. |
| `BETTER_AUTH_SECRET` | Sim | (secret) | Generated session-signing secret shared with the realtime server. |
| `SIM_MIGRATIONS_URL` | Sim | - | Private migrations listener; Sim waits for it before booting. |
| `SIM_OWNER_PASSWORD` | Sim | (secret) | Generated password of the owner account Sim creates during its loopback-only first boot for the first ALLOWED_LOGIN_EMAILS address. Sign in with it, then change it in Sim. |
| `DISABLE_GITHUB_AUTH` | Sim | true | Keeps GitHub login off: social login does not check ALLOWED_LOGIN_EMAILS. |
| `DISABLE_GOOGLE_AUTH` | Sim | true | Keeps Google login off: social login does not check ALLOWED_LOGIN_EMAILS. |
| `INTERNAL_API_SECRET` | Sim | (secret) | Generated secret for calls between Sim and the realtime server. |
| `NEXT_PUBLIC_APP_URL` | Sim | - | Public Sim URL. |
| `ALLOWED_LOGIN_EMAILS` | Sim | (secret) | Required. Your email address. Sim creates the owner account for the first address at boot; only listed addresses can register or sign in, and Sim refuses to start while the list is empty. |
| `AUTH_TRUSTED_PROXIES` | Sim | 100.64.0.0/10 | Railway edge and private-network range. The start command takes each client's address from Railway's X-Real-IP, so a Railway-internal address is never used as a client's rate-limit key. |
| `WHITELABELING_ENABLED` | Sim | false | Keeps the separately licensed enterprise whitelabeling feature off. |
| `DISABLE_MICROSOFT_AUTH` | Sim | true | Keeps Microsoft login off: social login does not check ALLOWED_LOGIN_EMAILS. |
| `NEXT_PUBLIC_SOCKET_URL` | Sim | - | Public realtime URL the browser connects to. |
| `NEXT_TELEMETRY_DISABLED` | Sim | 1 | - |
| `SESSION_POLICIES_ENABLED` | Sim | false | Keeps the separately licensed enterprise session-policy feature off. |
| `NEXT_PUBLIC_INBOX_ENABLED` | Sim | false | - |
| `NEXT_PUBLIC_WHITELABELING_ENABLED` | Sim | false | - |
| `NEXT_PUBLIC_SESSION_POLICIES_ENABLED` | Sim | false | - |
| `PORT` | Sim Realtime | 3002 | - |
| `NODE_ENV` | Sim Realtime | production | - |
| `REDIS_URL` | Sim Realtime | - | Private Redis used by the Socket.IO adapter. |
| `DATABASE_URL` | Sim Realtime | - | Private pgvector PostgreSQL connection string. |
| `BETTER_AUTH_SECRET` | Sim Realtime | (secret) | Session-signing secret shared with Sim. |
| `SIM_MIGRATIONS_URL` | Sim Realtime | - | Private migrations listener; realtime waits for it before booting. |
| `INTERNAL_API_SECRET` | Sim Realtime | (secret) | Secret for calls between Sim and the realtime server. |
| `NEXT_PUBLIC_APP_URL` | Sim Realtime | - | Public Sim URL, allowed as the Socket.IO CORS origin. |
| `POSTGRES_DB` | Sim PostgreSQL | simstudio | - |
| `POSTGRES_USER` | Sim PostgreSQL | (secret) | - |
| `POSTGRES_PASSWORD` | Sim PostgreSQL | (secret) | Generated password for the private pgvector database. |
| `REDIS_PASSWORD` | Sim Redis | (secret) | Generated password for the private Redis. |
| `PORT` | Sim Migrations | 8080 | - |
| `LISTEN_HOST` | Sim Migrations | :: | - |
| `SIM_RELEASE` | Sim Migrations | v0.9.63 | Sim release these migrations belong to; returned by the readiness listener. |
| `DATABASE_URL` | Sim Migrations | - | Private pgvector PostgreSQL connection string. |
| `ENCRYPTION_KEY` | Sim Migrations | - | Sim's credential encryption key, used to seal stored account tokens during migration. |

## Configuration

- **Start command:** `/bin/sh -ec 'if [ -n "$(printf "%s" "${ALLOWED_LOGIN_DOMAINS:-}" | tr -d " \t\r,")" ]; then echo "Refusing to start: this template does not support ALLOWED_LOGIN_DOMAINS; list each address in ALLOWED_LOGIN_EMAILS." >&2; exit 64; fi; n=$(printf "%s" "${ALLOWED_LOGIN_EMAILS:-}" | tr -d " \t\r" | tr "," "\n" | grep -c . || true); if [ "$n" -eq 0 ]; then echo "Refusing to start: set ALLOWED_LOGIN_EMAILS to the address that may sign in." >&2; exit 64; fi; owner=$(printf "%s" "${ALLOWED_LOGIN_EMAILS:-}" | tr -d " \t\r" | tr "," "\n" | grep -m1 . | tr "A-Z" "a-z"); if ! printf "%s" "$owner" | grep -Eq "^[a-z0-9._%+-]+@[a-z0-9.-]+[.][a-z]{2,}$"; then echo "Refusing to start: the first ALLOWED_LOGIN_EMAILS entry is not a plain email address." >&2; exit 64; fi; if ! printf "%s" "${SIM_OWNER_PASSWORD:-}" | grep -Eq "^[A-Za-z0-9]{16,}$"; then echo "Refusing to start: SIM_OWNER_PASSWORD must be at least 16 letters and digits." >&2; exit 64; fi; until curl -fsS -o /dev/null "$SIM_MIGRATIONS_URL"; do echo "Waiting for Sim migrations"; sleep 3; done; printf "%s\n" "const http = require(\"node:http\"), net = require(\"node:net\"); const edge = new net.BlockList(); edge.addSubnet(\"100.64.0.0\", 10, \"ipv4\"); const create = http.createServer; http.createServer = function (...args) { const i = args.findIndex((a) => typeof a === \"function\"); if (i >= 0) { const listener = args[i]; args[i] = function (req, res) { let peer = String((req.socket && req.socket.remoteAddress) || \"\"); if (peer.startsWith(\"::ffff:\")) peer = peer.slice(7); const real = String(req.headers[\"x-real-ip\"] || \"\").trim(); const ip = net.isIPv4(peer) && edge.check(peer, \"ipv4\") && net.isIP(real) ? real : peer; req.headers[\"x-forwarded-for\"] = ip; req.headers[\"x-real-ip\"] = ip; return listener.call(this, req, res); }; } return create.apply(this, args); };" > /tmp/sim-client-ip.cjs; HOSTNAME=127.0.0.1 env -u SIM_OWNER_PASSWORD bun --preload /tmp/sim-client-ip.cjs apps/sim/bootstrap.js & pid=$!; trap "kill -TERM $pid 2>/dev/null; exit 143" TERM INT; until curl -fsS -o /dev/null "http://127.0.0.1:${PORT}/api/health"; do if ! kill -0 "$pid" 2>/dev/null; then echo "Sim exited during the provisioning boot." >&2; exit 1; fi; sleep 1; done; code=$(printf "{\"email\":\"%s\",\"password\":\"%s\",\"name\":\"Owner\"}" "$owner" "$SIM_OWNER_PASSWORD" | curl -sS -o /tmp/sim-owner-bootstrap.json -w "%{http_code}" -X POST "http://127.0.0.1:${PORT}/api/auth/sign-up/email" -H "Origin: ${NEXT_PUBLIC_APP_URL}" -H "Content-Type: application/json" -H "X-Forwarded-For: 127.0.0.1" --data-binary @- || echo 000); if [ "$code" = 200 ]; then echo "Created the Sim owner account for $owner."; elif [ "$code" = 422 ] && grep -qi "already exists" /tmp/sim-owner-bootstrap.json; then echo "The Sim owner account already exists."; else echo "Owner bootstrap failed with HTTP $code; stopping." >&2; kill -TERM "$pid"; wait "$pid" || true; exit 1; fi; rm -f /tmp/sim-owner-bootstrap.json; kill -TERM "$pid" 2>/dev/null || true; wait "$pid" || true; env -u SIM_OWNER_PASSWORD bun --preload /tmp/sim-client-ip.cjs apps/sim/bootstrap.js & pid=$!; trap "kill -TERM $pid 2>/dev/null" TERM INT; status=0; wait "$pid" || status=$?; if kill -0 "$pid" 2>/dev/null; then wait "$pid" || status=$?; fi; exit "$status"'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -ec 'until wget -q -O /dev/null "$SIM_MIGRATIONS_URL"; do echo "Waiting for Sim migrations"; sleep 3; done; exec bun apps/realtime/src/bootstrap.ts'`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec 'set -- redis-server --save "" --appendonly no --maxmemory 96mb --maxmemory-policy allkeys-lru --requirepass "$REDIS_PASSWORD"; if [ "$(id -u)" = 0 ] && setpriv --reuid redis --regid redis --clear-groups true 2>/dev/null; then exec setpriv --reuid redis --regid redis --clear-groups --nnp --inh-caps=-all --ambient-caps=-all --bounding-set=-all "$@"; fi; exec "$@"'`
- **Start command:** `/bin/sh -ec 'bun run db:migrate && exec bun -e "process.on(\"SIGTERM\",()=>process.exit(0));Bun.serve({port:Number(process.env.PORT),hostname:process.env.LISTEN_HOST,fetch:()=>new Response(process.env.SIM_RELEASE)})"'`
- **Healthcheck:** `/`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sim-agent-workflows)
