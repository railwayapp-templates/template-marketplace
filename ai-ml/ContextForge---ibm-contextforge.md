# Deploy ContextForge on Railway

IBM ContextForge MCP gateway and registry with Postgres and Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ibm-contextforge)

## About

ContextForge is IBM's open-source gateway, registry, and proxy for MCP, A2A, and REST/gRPC APIs. It unifies many MCP servers behind one endpoint with centralized discovery, a web admin UI, teams and JWT auth, guardrails, health monitoring, and plugins — one control plane for your agent tooling.

![context-forge](https://ibm.github.io/mcp-context-forge/latest/images/mcpgateway.gif)

Hosting ContextForge takes three services: the gateway, PostgreSQL, and Redis. The gateway is a FastAPI application that runs its own migrations on an empty database, serves the admin UI at `/admin`, and exposes readiness at `/ready` and health at `/health` on port `4444`. PostgreSQL stores the registry, users, and teams; Redis provides auth, registry, and metrics caching to keep database load low. Production mode locks CORS to the public domain and enforces strong secrets, both generated at deploy time. Railway terminates TLS at the edge, so the gateway itself serves plain HTTP.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| ContextForge | [codestorm-official/contextforge](https://github.com/codestorm-official/contextforge) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `HOST` | ContextForge | 0.0.0.0 | Required. Bind address inside the container. |
| `REDIS_URL` | ContextForge | - | Required. Redis cache backend for auth, registry, and metrics caching. |
| `APP_DOMAIN` | ContextForge | - | Required. Public origin for CORS and secure cookies in production mode. |
| `CACHE_TYPE` | ContextForge | redis | Required. Selects Redis as the cache backend. |
| `ENVIRONMENT` | ContextForge | production | Required. Enables strict CORS, secure cookies, and strong-secret enforcement. |
| `DATABASE_URL` | ContextForge | - | Required. PostgreSQL with the psycopg3 driver prefix ContextForge expects. |
| `JWT_SECRET_KEY` | ContextForge | (secret) | Required. JWT signing secret (43-char URL-safe). |
| `TRANSPORT_TYPE` | ContextForge | streamablehttp | Required. MCP transport mode. |
| `PLATFORM_ADMIN_EMAIL` | ContextForge | admin@example.com | Required. Platform admin login for the admin UI at /admin - replace with your own email. |
| `SSRF_ALLOW_LOCALHOST` | ContextForge | false | Do not allow registering localhost upstreams. |
| `DEFAULT_USER_PASSWORD` | ContextForge | (secret) | Required. Default password policy for email-auth users. |
| `AUTH_ENCRYPTION_SECRET` | ContextForge | (secret) | Required. Passphrase encrypting stored auth secrets. |
| `PLATFORM_ADMIN_PASSWORD` | ContextForge | (secret) | Required. Generated - copy from service variables after deploy to sign in. |
| `SSRF_ALLOW_PRIVATE_NETWORKS` | ContextForge | true | Required to reach MCP servers on Railway's private network. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/ibm-contextforge)
