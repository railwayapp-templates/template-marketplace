# Deploy Activepieces Hardened + Sandboxed on Railway

Activepieces automation with sandboxed code steps and a pre-claimed owner

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/activepieces-hardened-sandboxed)

## About

Activepieces is an open source automation platform, a self hosted alternative to Zapier and Make, with 600+ integrations (pieces), webhooks, schedules, AI agents and an MCP server. This template runs it with the owner account created at deploy time, Code steps sandboxed, and Postgres plus Redis included.

On a fresh Activepieces install the first person to open the sign-up page becomes the platform admin. This template closes that window: you enter your email at deploy, the container creates your account on loopback, and the healthcheck only passes after that, so the site never goes public unclaimed. Later sign-ups need an invitation. Code steps run in a V8 isolate (`SANDBOX_CODE_ONLY`) and flow code cannot reach private network addresses (`AP_NETWORK_MODE=STRICT`). The image is pinned to `0.92.3-hotfix.2`, which includes the October 2026 Node.js security update and the fix for an unauthenticated webhook crash.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:7.4.6-alpine` | Database |
| Postgres | `pgvector/pgvector:0.8.2-pg17` | Database |
| Activepieces | `ghcr.io/activepieces/activepieces:0.92.3-hotfix.2` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | Redis | - | Private-network connection string (includes port). Referenced by Activepieces. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password (passed to redis-server --requirepass by the start command). |
| `POSTGRES_DB` | Postgres | activepieces | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (includes port). Referenced by Activepieces. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (the knowledge base feature runs CREATE EXTENSION vector, which needs it). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `PORT` | Activepieces | 8080 | Railway healthcheck and edge proxy port. Must equal AP_PORT. |
| `AP_PORT` | Activepieces | 8080 | Port the Activepieces API and web UI listen on (dual stack ::). The in-container worker connects to it on 127.0.0.1. |
| `AP_DB_TYPE` | Activepieces | POSTGRES | Database backend. |
| `AP_REDIS_URL` | Activepieces | - | Redis connection string over the private network (includes port and password). |
| `AP_JWT_SECRET` | Activepieces | (secret) | Signs user and worker JWTs. Rotating it signs everyone out. |
| `AP_REDIS_TYPE` | Activepieces | STANDALONE | Redis mode for the BullMQ job queue. |
| `AP_ADMIN_EMAIL` | Activepieces | - | Email of the platform owner. The template creates this account before the site goes public, so nobody else can claim the instance. Sign in with it and AP_ADMIN_PASSWORD. |
| `AP_ENVIRONMENT` | Activepieces | prod | Runtime environment. |
| `AP_FRONTEND_URL` | Activepieces | - | Public URL used to build webhook and OAuth redirect URLs. Change it if you add a custom domain. |
| `AP_NETWORK_MODE` | Activepieces | STRICT | STRICT blocks flow code from reaching private, loopback and metadata IPs (your Postgres/Redis on railway.internal included). Allow specific targets with AP_SSRF_ALLOW_LIST, or set UNRESTRICTED. |
| `AP_POSTGRES_URL` | Activepieces | - | Postgres connection string over the private network (includes port). Migrations run on boot. |
| `AP_ADMIN_PASSWORD` | Activepieces | (secret) | Generated first login password for AP_ADMIN_EMAIL (used on first boot only). Change it in the UI after signing in; this variable is then ignored. |
| `AP_CONTAINER_TYPE` | Activepieces | WORKER_AND_APP | Runs the API and one worker in this container. Separate workers need their own service with AP_CONTAINER_TYPE=WORKER. |
| `AP_ENCRYPTION_KEY` | Activepieces | - | 32 hex chars. Encrypts stored app connections. Never change it after first boot or saved connections become unreadable. |
| `AP_EXECUTION_MODE` | Activepieces | SANDBOX_CODE_ONLY | SANDBOX_CODE_ONLY runs Code steps in a V8 isolate (no require, no filesystem, no npm packages) without a privileged container. UNSANDBOXED allows npm packages in Code steps but lets anyone who can edit flows read the container. SANDBOX_PROCESS modes need privileged Docker and do not work on Railway. |
| `AP_QUEUE_UI_ENABLED` | Activepieces | false | Bull Board queue dashboard at /api/ui. Keep false unless you also set AP_QUEUE_UI_USERNAME and AP_QUEUE_UI_PASSWORD. |
| `AP_TELEMETRY_ENABLED` | Activepieces | false | Product analytics sent to Activepieces. Starting value only; later changed in Platform Admin. |
| `AP_ALLOW_OPEN_SIGN_UP` | Activepieces | false | false = after the owner exists, new accounts need an invitation from the owner. Do not set true on a public instance. |
| `AP_WORKER_CONCURRENCY` | Activepieces | 2 | Concurrent flow runs per worker. Each uses one sandbox process; raise it on bigger plans. |
| `AP_FLOW_TIMEOUT_SECONDS` | Activepieces | 600 | Maximum runtime of a single flow run. |
| `AP_WEBHOOK_TIMEOUT_SECONDS` | Activepieces | 30 | Timeout for synchronous webhooks (/sync). |
| `AP_PAUSED_FLOW_TIMEOUT_DAYS` | Activepieces | 28 | Longest a paused flow may wait. Upstream asks for a margin below the retention period (equal values race the cleanup job). |
| `AP_EXECUTION_DATA_RETENTION_DAYS` | Activepieces | 30 | Days to keep run data. Keep it at least 1 day above AP_PAUSED_FLOW_TIMEOUT_DAYS. |
| `AP_TRIGGER_DEFAULT_POLL_INTERVAL` | Activepieces | 5 | Minutes between polls for polling triggers. |

## Configuration

- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --save 60 1 --maxmemory-policy noeviction --dir /data --bind :: 0.0.0.0'`
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'echo Ly8gUmFpbHdheSBvd25lciBib290c3RyYXAgZm9yIEFjdGl2ZXBpZWNlcyAocnVucyBpbiB0aGUgYmFja2dyb3VuZCBuZXh0IHRvIGRvY2tlci1lbnRyeXBvaW50LnNoKS4KLy8gMS4gV2FpdHMgZm9yIHRoZSBBUEkgb24gbG9vcGJhY2suIDIuIElmIG5vIHVzZXIgZXhpc3RzIHlldCAoR0VUIC9hcGkvdjEvZmxhZ3MgVVNFUl9DUkVBVEVEKSwKLy8gc2lnbnMgdXAgQVBfQURNSU5fRU1BSUwgLyBBUF9BRE1JTl9QQVNTV09SRCwgd2hpY2ggb24gQ29tbXVuaXR5IEVkaXRpb24gY3JlYXRlcyB0aGUgcGxhdGZvcm0gYW5kCi8vIG1ha2VzIHRoYXQgYWNjb3VudCBpdHMgYWRtaW4uIDMuIE9ubHkgdGhlbiB3cml0ZXMgdGhlIGhlYWx0aGNoZWNrIG1hcmtlciByYWlsd2F5LXJlYWR5Lmpzb24uCi8vIFJhaWx3YXkgcm91dGVzIG5vIHB1YmxpYyB0cmFmZmljIHRvIGEgZGVwbG95bWVudCBiZWZvcmUgaXRzIGhlYWx0aGNoZWNrIHBhc3Nlcywgc28gdGhlCi8vIHNpZ24tdXAgZm9ybSBpcyBuZXZlciByZWFjaGFibGUgd2hpbGUgdGhlIGluc3RhbmNlIGlzIHVuY2xhaW1lZC4gSWRlbXBvdGVudDogb24gbGF0ZXIgYm9vdHMKLy8gVVNFUl9DUkVBVEVEIGlzIGFscmVhZHkgdHJ1ZSBhbmQgaXQgb25seSB3cml0ZXMgdGhlIG1hcmtlciAoYSBjaGFuZ2VkIHBhc3N3b3JkIGlzIG5ldmVyIHJlc2V0KS4KY29uc3QgZnMgPSByZXF1aXJlKCJmcyIpOwpjb25zdCBUQUcgPSAiW3JhaWx3YXktYm9vdHN0cmFwXSI7CmNvbnN0IEFQSSA9ICJodHRwOi8vMTI3LjAuMC4xOiIgKyAocHJvY2Vzcy5lbnYuQVBfUE9SVCB8fCAiODAiKSArICIvYXBpL3YxIjsKY29uc3QgTUFSS0VSID0gIi91c3Ivc3JjL2FwcC9kaXN0L3BhY2thZ2VzL3dlYi9yYWlsd2F5LXJlYWR5Lmpzb24iOwpjb25zdCBlbWFpbCA9IChwcm9jZXNzLmVudi5BUF9BRE1JTl9FTUFJTCB8fCAiIikudHJpbSgpOwpjb25zdCBwYXNzd29yZCA9IHByb2Nlc3MuZW52LkFQX0FETUlOX1BBU1NXT1JEIHx8ICIiOwpjb25zdCBzbGVlcCA9IChtcykgPT4gbmV3IFByb21pc2UoKHIpID0+IHNldFRpbWVvdXQociwgbXMpKTsKY29uc3QgY2FsbCA9IChwYXRoLCBpbml0KSA9PiBmZXRjaChBUEkgKyBwYXRoLCBpbml0KS5jYXRjaCgoKSA9PiBudWxsKTsKCihhc3luYyAoKSA9PiB7CiAgdHJ5IHsgZnMudW5saW5rU3luYyhNQVJLRVIpOyB9IGNhdGNoIHt9CiAgZm9yICg7OykgewogICAgY29uc3QgaCA9IGF3YWl0IGNhbGwoIi9oZWFsdGgiKTsKICAgIGlmIChoICYmIGgub2spIGJyZWFrOwogICAgYXdhaXQgc2xlZXAoMjUwKTsKICB9CiAgbGV0IHdhaXQgPSAxMDAwOwogIGZvciAoOzspIHsKICAgIGNvbnN0IGYgPSBhd2FpdCBjYWxsKCIvZmxhZ3MiKTsKICAgIGNvbnN0IGZsYWdzID0gZiAmJiBmLm9rID8gYXdhaXQgZi5qc29uKCkuY2F0Y2goKCkgPT4gbnVsbCkgOiBudWxsOwogICAgaWYgKGZsYWdzICYmIGZsYWdzLlVTRVJfQ1JFQVRFRCA9PT0gdHJ1ZSkgYnJlYWs7CiAgICBpZiAoZmxhZ3MpIHsKICAgICAgaWYgKCFlbWFpbC5pbmNsdWRlcygiQCIpIHx8IHBhc3N3b3JkLmxlbmd0aCA8IDggfHwgcGFzc3dvcmQubGVuZ3RoID4gNjQpIHsKICAgICAgICBjb25zb2xlLmVycm9yKFRBRywgIkFQX0FETUlOX0VNQUlMIG9yIEFQX0FETUlOX1BBU1NXT1JEICg4IHRvIDY0IGNoYXJzKSBpcyBtaXNzaW5nIG9yIGludmFsaWQ7IGluc3RhbmNlIHN0YXlzIHVucmVhZHkiKTsKICAgICAgfSBlbHNlIHsKICAgICAgICBjb25zdCBib2R5ID0gSlNPTi5zdHJpbmdpZnkoeyBlbWFpbCwgcGFzc3dvcmQsIGZpcnN0TmFtZTogIkFkbWluIiwgbGFzdE5hbWU6ICJPd25lciIsIHRyYWNrRXZlbnRzOiBmYWxzZSwgbmV3c0xldHRlcjogZmFsc2UgfSk7CiAgICAgICAgY29uc3QgcyA9IGF3YWl0IGNhbGwoIi9hdXRoZW50aWNhdGlvbi9zaWduLXVwIiwgeyBtZXRob2Q6ICJQT1NUIiwgaGVhZGVyczogeyAiY29udGVudC10eXBlIjogImFwcGxpY2F0aW9uL2pzb24iIH0sIGJvZHkgfSk7CiAgICAgICAgaWYgKHMgJiYgcy5vaykgeyBjb25zb2xlLmxvZyhUQUcsICJwbGF0Zm9ybSBvd25lciBjcmVhdGVkIGZyb20gQVBfQURNSU5fRU1BSUwiKTsgY29udGludWU7IH0KICAgICAgICBjb25zb2xlLmVycm9yKFRBRywgIm93bmVyIHNpZ24tdXAgZmFpbGVkOiIsIHMgPyBzLnN0YXR1cyA6ICJubyByZXNwb25zZSIsIHMgPyAoYXdhaXQgcy50ZXh0KCkpLnNsaWNlKDAsIDMwMCkgOiAiIik7CiAgICAgIH0KICAgICAgd2FpdCA9IE1hdGgubWluKHdhaXQgKiAyLCAxNTAwMCk7CiAgICB9CiAgICBhd2FpdCBzbGVlcCh3YWl0KTsKICB9CiAgZnMud3JpdGVGaWxlU3luYyhNQVJLRVIsIEpTT04uc3RyaW5naWZ5KHsgcmVhZHk6IHRydWUgfSkpOwogIGNvbnNvbGUubG9nKFRBRywgIm93bmVyIHByZXNlbnQ7IGhlYWx0aGNoZWNrIG1hcmtlciB3cml0dGVuIik7Cn0pKCk7Cg== | base64 -d > /tmp/railway-bootstrap.js; node /tmp/railway-bootstrap.js & exec /usr/src/app/docker-entrypoint.sh'`
- **Healthcheck:** `/railway-ready.json`
- **Networking:** Public domain with automatic HTTPS

**Category:** Automation

[View on Railway →](https://railway.com/deploy/activepieces-hardened-sandboxed)
