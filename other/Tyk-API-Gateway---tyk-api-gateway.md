# Deploy Tyk API Gateway on Railway

Open-source API gateway with keys, rate limits and quotas, backed by Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tyk-api-gateway)

## About

Tyk is an open-source API gateway written in Go. It sits in front of your APIs and handles authentication with API keys, JWT or OAuth2, rate limiting and quotas, versioning, transformations and caching for REST, GraphQL, TCP and gRPC services. This template deploys the open-source Tyk Gateway with Redis, ready to manage through Tyk's REST API.

This template runs the official Tyk Gateway image together with Redis. API definitions and policies are saved on a volume, and API keys are stored in Redis, which has its own volume. Your configuration survives restarts and redeploys. A public URL is generated automatically, and a health check (`/hello`, which also reports the Redis status) makes sure each deploy is up before it goes live.

**Seeing "Not Found" at your URL is normal.** Tyk Gateway has no web interface, and a new gateway has no APIs yet, so `/` returns 404. To check that it works, open `/hello`: it should report `"status":"pass"` for the gateway and Redis.

After deploying:

1. Copy the `TYK_GW_SECRET` variable from the Tyk Gateway service. It protects the Gateway API.
2. Create an API with `POST https://<your-domain>/tyk/apis`, sending the header `x-tyk-authorization: <TYK_GW_SECRET>` and an API definition as JSON.
3. Reload the gateway with `GET /tyk/reload/group` (same header).
4. Create policies with `POST /tyk/policies` and keys with `POST /tyk/keys`. Give policies and keys `"org_id": "default"`, the same as your APIs.

For example, this adds an open API that forwards `/httpbin/` to httpbin.org:

```bash
curl -X POST https://<your-domain>/tyk/apis \
  -H "x-tyk-authorization: <TYK_GW_SECRET>" -H "Content-Type: application/json" \
  -d '{"name":"httpbin","api_id":"httpbin","org_id":"default","use_keyless":true,"active":true,
       "proxy":{"listen_path":"/httpbin/","target_url":"https://httpbin.org/","strip_listen_path":true},
       "version_data":{"not_versioned":true,"versions":{"Default":{"name":"Default"}}}}'
curl https://<your-domain>/tyk/reload/group -H "x-tyk-authorization: <TYK_GW_SECRET>"
```

Then `https://<your-domain>/httpbin/get` goes through the gateway.

See Tyk's Gateway API documentation for every endpoint, or use the Tyk Postman collection.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| Tyk Gateway | `tykio/tyk-gateway:v5.16.3` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | Tyk Gateway | 8080 | Port the gateway listens on. Keep it equal to TYK_GW_LISTENPORT. |
| `TYK_GW_SECRET` | Tyk Gateway | (secret) | Generated secret for the Gateway API (/tyk/...). Send it in the x-tyk-authorization header. |
| `TYK_GW_APPPATH` | Tyk Gateway | /data | Folder for API definitions, on the volume. Leave as is. |
| `TYK_GW_HASHKEYS` | Tyk Gateway | true | Store API keys hashed in Redis (recommended). |
| `TYK_GW_LISTENPORT` | Tyk Gateway | 8080 | Port the gateway listens on. Keep it equal to PORT. |
| `TYK_GW_STORAGE_HOST` | Tyk Gateway | - | Redis host, taken from the Redis service. |
| `TYK_GW_STORAGE_PORT` | Tyk Gateway | - | Redis port, taken from the Redis service. |
| `TYK_GW_STORAGE_TYPE` | Tyk Gateway | redis | Key store type. Leave as redis. |
| `TYK_GW_ENABLEANALYTICS` | Tyk Gateway | false | Analytics need Tyk Pump, which is not included. Leave false. |
| `TYK_GW_STORAGE_PASSWORD` | Tyk Gateway | (secret) | Redis password, taken from the Redis service. |
| `TYK_GW_POLICIES_POLICYPATH` | Tyk Gateway | /data/lost+found | Folder for policies, on the volume. Must differ from TYK_GW_APPPATH. Leave as is. |
| `TYK_GW_GLOBALSESSIONLIFETIME` | Tyk Gateway | 0 | Key lifetime in seconds. 0 means keys never expire. |
| `TYK_GW_POLICIES_POLICYSOURCE` | Tyk Gateway | file | Load policies from files on the volume. Leave as file. |
| `TYK_GW_PROXYSSLINSECURESKIPVERIFY` | Tyk Gateway | false | Set true only to accept self-signed certificates from your upstream APIs. |
| `TYK_GW_HTTPSERVEROPTIONS_ENABLEWEBSOCKETS` | Tyk Gateway | true | Allow WebSocket connections through the gateway. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/hello`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/tyk-api-gateway)
