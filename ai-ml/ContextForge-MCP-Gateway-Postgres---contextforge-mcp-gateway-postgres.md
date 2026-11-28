# Deploy ContextForge MCP Gateway + Postgres on Railway

IBM MCP gateway and registry with Postgres, Redis, auth and SSRF guard on

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/contextforge-mcp-gateway-postgres)

## About

ContextForge is IBM's open-source MCP gateway and registry. It puts MCP servers, REST APIs and A2A agents behind one authenticated endpoint, lets you bundle their tools into virtual MCP servers, and adds an Admin UI, API tokens, teams, RBAC, rate limiting and observability.

This template runs the official `ghcr.io/ibm/mcp-context-forge:v1.1.0` image with PostgreSQL for durable state and Redis for the cache and session registry shared by the gunicorn workers. The gateway runs its own database migrations on boot, listens on port 4444, and reports ready at `/ready` only when Postgres and Redis both answer. Every credential is generated at deploy time, and ContextForge itself refuses to start if a signing secret is weak or a password is still `changeme`. Self registration is closed, Basic auth is off, and SSRF protection keeps its strict defaults.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:7.4.2-alpine` | Database |
| ContextForge | `ghcr.io/ibm/mcp-context-forge:v1.1.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | Redis | - | Private-network connection string (includes port, db 0). |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password (passed to redis-server --requirepass by the start command). |
| `HOST` | ContextForge | [::] | Bind address. The bracketed [::] makes gunicorn listen dual stack (IPv4 for the Railway healthcheck, IPv6 for private networking). A bare :: breaks gunicorn. |
| `PORT` | ContextForge | 4444 | Gateway listen port. Railway's healthcheck and edge proxy probe $PORT, and gunicorn binds HOST:PORT from these settings, so keep it equal to the domain target port. |
| `LOG_LEVEL` | ContextForge | INFO | DEBUG, INFO, WARNING, ERROR or CRITICAL (upstream default ERROR hides the bootstrap logs). |
| `REDIS_URL` | ContextForge | - | Private Redis connection string (includes port and password). |
| `APP_DOMAIN` | ContextForge | - | Public base URL used for links, CORS origins and OAuth callbacks. Update it if you attach a custom domain. |
| `CACHE_TYPE` | ContextForge | redis | Cache and session backend. redis is what upstream recommends whenever gunicorn runs more than one worker (sessions, LLM chat, GET streams). |
| `JWT_ISSUER` | ContextForge | - | Issuer claim for gateway tokens. Unique per deployment so tokens from another ContextForge instance are rejected. |
| `ENVIRONMENT` | ContextForge | production | production forces Secure cookies and derives CORS origins from APP_DOMAIN. |
| `DATABASE_URL` | ContextForge | - | Postgres connection string. Must use the postgresql+psycopg:// driver prefix (psycopg3). Alembic migrations run automatically on boot. |
| `DB_POOL_SIZE` | ContextForge | 10 | SQLAlchemy pool size per worker (upstream default 200). Keep workers x (DB_POOL_SIZE + DB_MAX_OVERFLOW) below Postgres max_connections (100). |
| `JWT_AUDIENCE` | ContextForge | - | Audience claim for gateway tokens. Unique per deployment. Changing it invalidates existing tokens. |
| `AUTH_REQUIRED` | ContextForge | true | Require authentication on every REST, admin and MCP route. |
| `JWT_SECRET_KEY` | ContextForge | (secret) | HMAC key that signs every session and API token. Generated. The gateway refuses to start with a placeholder, weak, or short value. |
| `SECURE_COOKIES` | ContextForge | true | Mark session cookies Secure (Railway serves the domain over HTTPS). |
| `BASIC_AUTH_USER` | ContextForge | (secret) | HTTP Basic auth user. Basic auth is OFF for the API and docs (API_ALLOW_BASIC_AUTH=false), this only keeps the upstream default out of the config. |
| `DB_MAX_OVERFLOW` | ContextForge | 10 | Extra connections per worker under load. |
| `GUNICORN_WORKERS` | ContextForge | 2 | Gunicorn worker count. The upstream default is 2 x CPU + 1 capped at 16, which Railway's large CPU count turns into 16 workers and several GB of RAM. |
| `MCP_REQUIRE_AUTH` | ContextForge | true | Require a Bearer token on /mcp and /servers/{id}/mcp, including for public items. |
| `TRUST_PROXY_AUTH` | ContextForge | false | Never trust X-Authenticated-User style headers: Railway's edge does not authenticate anyone. |
| `EMAIL_AUTH_ENABLED` | ContextForge | true | Email and password login for the Admin UI and /auth/email/login. |
| `REQUIRE_USER_IN_DB` | ContextForge | true | Every token must belong to a user row in Postgres (upstream secure default; upstream compose sets false for local dev). |
| `BASIC_AUTH_PASSWORD` | ContextForge | (secret) | Generated so the upstream changeme default is never present, even though Basic auth is disabled. |
| `API_ALLOW_BASIC_AUTH` | ContextForge | false | Keep Basic auth off for API endpoints. Use JWT API tokens instead. |
| `PLATFORM_ADMIN_EMAIL` | ContextForge | admin@example.com | Login email of the platform admin created on first boot. Change it to your own address before the first deploy if you like; changing it later creates a second admin. |
| `SSRF_ALLOW_LOCALHOST` | ContextForge | false | Block loopback upstreams (upstream compose sets true for local dev; the code default is false). |
| `SSRF_DNS_FAIL_CLOSED` | ContextForge | true | Reject upstream URLs whose hostname does not resolve. |
| `DEFAULT_USER_PASSWORD` | ContextForge | (secret) | Fallback password for users an admin creates without one. Generated; upstream refuses to start while it is changeme. |
| `DOCS_ALLOW_BASIC_AUTH` | ContextForge | false | Keep Basic auth off for /docs and /redoc. |
| `MCPGATEWAY_UI_ENABLED` | ContextForge | true | Serve the Admin UI at /admin (login required). |
| `SSRF_ALLOWED_NETWORKS` | ContextForge | - | Optional JSON list of private CIDRs the gateway may reach, for example ["fd12::/16"] to register MCP servers on this project's private network. Leave empty to allow public hosts only. |
| `AUTH_ENCRYPTION_SECRET` | ContextForge | (secret) | Encrypts upstream credentials (OAuth tokens, auth headers) stored in Postgres. Generated. Never rotate it without following the upstream rotation guide, or stored credentials become unreadable. |
| `MCP_CLIENT_AUTH_ENABLED` | ContextForge | true | Require a JWT for MCP client connections. |
| `PLATFORM_ADMIN_PASSWORD` | ContextForge | (secret) | Platform admin password, generated. Read it from this variable and sign in at /admin. Changing it later does not overwrite a password you set in the UI. |
| `SSRF_PROTECTION_ENABLED` | ContextForge | true | Validate every gateway, tool, resource and A2A URL before the gateway connects to it. Cloud metadata (169.254.0.0/16) and carrier grade NAT (100.64.0.0/10) are always blocked. |
| `PLATFORM_ADMIN_FULL_NAME` | ContextForge | Platform Administrator | Display name of the bootstrap admin. |
| `MCPGATEWAY_SKIP_MIGRATIONS` | ContextForge | false | Run the Alembic bootstrap inside the gateway on every boot (guarded by a Postgres advisory lock). There is no separate migration job in this template. |
| `PUBLIC_REGISTRATION_ENABLED` | ContextForge | false | Self sign up stays OFF, so nobody can claim the instance. Admins create users from the UI or /auth/email/admin/users. |
| `SSRF_ALLOW_PRIVATE_NETWORKS` | ContextForge | false | Block private ranges (RFC 1918 and IPv6 ULA, which includes Railway's fd12::/16 private network). To proxy an MCP server running in this Railway project, set SSRF_ALLOWED_NETWORKS instead of flipping this. |
| `MCPGATEWAY_ADMIN_API_ENABLED` | ContextForge | true | Enable the /admin API routes the Admin UI calls (login required). |
| `MCPGATEWAY_STDIO_TRANSPORT_ENABLED` | ContextForge | false | Keep stdio process execution off (upstream default). |
| `POSTGRES_DB` | Postgres | contextforge | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |

## Configuration

- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --bind :: 0.0.0.0 --save "" --appendonly no --maxmemory 256mb --maxmemory-policy allkeys-lru'`
- **Healthcheck:** `/ready`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/contextforge-mcp-gateway-postgres)
