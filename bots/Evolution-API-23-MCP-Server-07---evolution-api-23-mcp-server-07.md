# Deploy Evolution API 2.3 + MCP Server 0.7 on Railway

WhatsApp tools for Claude and AI agents: MCP server + Evolution API 2.3

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-23-mcp-server-07)

## About

Evolution API + MCP Server gives Claude and other AI agents WhatsApp tools. Evolution API connects a WhatsApp number by scanning a QR code or entering a pairing code, like WhatsApp Web, with no Meta Business approval. mcp-evolution, a Model Context Protocol (MCP) server, turns it into 34 tools your agent calls over one HTTPS URL with a bearer token: read chats and history, send messages, media and polls, list groups, check numbers.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager; it needs PostgreSQL and Redis. mcp-evolution is a TypeScript MCP server that wraps that REST API as tools. It serves streamable HTTP, checks a bearer token on every request, and limits the agent to the instances, tools and recipients you allow.

This template deploys both on Railway's private network: Evolution API with its own PostgreSQL and Redis, and the MCP server, which reaches Evolution API over a private address with the API key filled in from a reference variable. Your agent only gets the MCP URL and token; the Evolution key never leaves Railway and is removed from every tool result.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| Evolution MCP | `node:22.23.4-alpine3.24` | Web service |
| Evolution Redis | `redis:8.12` | Database |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |
| `HOST` | Evolution MCP | :: | Listen on IPv4 and IPv6 |
| `PORT` | Evolution MCP | 3000 | Port of the MCP endpoint and of /health |
| `MCP_URL` | Evolution MCP | - | MCP endpoint (streamable HTTP) to add to your client (auto-configured) |
| `NODE_ENV` | Evolution MCP | production | Node environment |
| `MCP_RUN_SH` | Evolution MCP | set -e
case "$MCP_EVOLUTION_REF" in
  *[!0-9a-f]*|"") echo "MCP_EVOLUTION_REF must be a full git commit sha" >&2; exit 1;;
esac
APP=/opt/mcp-evolution
if [ ! -f "$APP/.built-$MCP_EVOLUTION_REF" ]; then
  echo "Building billyfranklim1/mcp-evolution@$MCP_EVOLUTION_REF" >&2
  rm -rf "$APP" && mkdir -p "$APP" && cd "$APP"
  wget -qO- "https://codeload.github.com/billyfranklim1/mcp-evolution/tar.gz/$MCP_EVOLUTION_REF" | tar xz --strip-components=1
  npm ci --include=dev --ignore-scripts --no-audit --no-fund --loglevel=error
  npm run build --silent
  npm prune --omit=dev --ignore-scripts --no-audit --no-fund --loglevel=error
  touch ".built-$MCP_EVOLUTION_REF"
fi
cd "$APP"
exec node dist/index.js
 | Start script: downloads and builds MCP_EVOLUTION_REF, then starts the server (do not change) |
| `MCP_HTTP_PATH` | Evolution MCP | /mcp | Path of the MCP endpoint |
| `MCP_TRANSPORT` | Evolution MCP | http | Serve MCP over streamable HTTP (do not change) |
| `MCP_AUTH_TOKEN` | Evolution MCP | (secret) | Bearer token for the MCP endpoint (generated, 48 letters and digits). Clients send 'Authorization: Bearer <token>'. Change it to rotate; at least 32 characters |
| `EVOLUTION_API_KEY` | Evolution MCP | (secret) | Evolution API global key; the server never returns it to clients (auto-configured) |
| `EVOLUTION_API_URL` | Evolution MCP | - | Evolution API private address (auto-configured) |
| `MCP_EVOLUTION_REF` | Evolution MCP | 44f1999097a2ed37791937884e73f24cf5867dca | Commit of billyfranklim1/mcp-evolution built at start (release 0.7.0). Change it to upgrade |
| `EVOLUTION_INSTANCES` | Evolution MCP | whatsapp | Comma-separated Evolution instance names the MCP tools may use. Create the instance with this name, or change the list, e.g. sales,support |
| `EVOLUTION_ALLOWED_TOOLS` | Evolution MCP | - | Comma-separated tool names or groups (@read, @send, @default, @dangerous). Unset: every tool except the dangerous ones |
| `EVOLUTION_DEFAULT_INSTANCE` | Evolution MCP | whatsapp | Instance used when a tool call names none; must be in EVOLUTION_INSTANCES |
| `EVOLUTION_ALLOWED_RECIPIENTS` | Evolution MCP | - | Comma-separated phone numbers / JIDs the tools may read and message, e.g. 5511999999999,*@g.us. Unset: any chat |
| `REDISHOST` | Evolution Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Evolution Redis | 6379 | Redis port |
| `REDISUSER` | Evolution Redis | default | Redis user |
| `REDIS_URL` | Evolution Redis | - | Private connection URL |
| `REDISPASSWORD` | Evolution Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Evolution Redis | (secret) | Redis password (generated) |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Start command:** `/bin/sh -c "printenv MCP_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-23-mcp-server-07)
