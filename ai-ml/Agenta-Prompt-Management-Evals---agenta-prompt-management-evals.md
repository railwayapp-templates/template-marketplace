# Deploy Agenta Prompt Management + Evals on Railway

Agenta prompt management, evals and tracing, with owner-only org creation

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agenta-prompt-management-evals)

## About

Agenta is an open source LLMOps platform. Teams use it to version and deploy prompts, compare models side by side in a playground, run evaluations against test sets with built in or custom evaluators, collect human annotations, and trace LLM calls in production. Developers and product people work on the same prompts, and applications fetch the deployed version through the API or SDK.

Agenta's self host stack is not a single container. Upstream's compose runs a web app, a mobile web app, the API, a workflow services backend, an agent runner, stream and queue workers, a cron service, a migration job, SuperTokens for auth, PostgreSQL, Redis, a SeaweedFS object store and a Traefik proxy.

This template deploys that stack on Railway, pinned to v0.128.7, behind one public domain. A Caddy gateway does the path routing upstream's Traefik does (`/api`, `/services`, `/m`, and the web app). The API creates its three databases and runs migrations on boot, so there is no separate migration job to sequence, and the workers wait for it. Every secret is generated at deploy time and shared between services through references.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| seaweedfs | `chrislusf/seaweedfs:4.47` | Database |
| api | `ghcr.io/agenta-ai/agenta-api:v0.128.7` | Worker |
| services | `ghcr.io/agenta-ai/agenta-services:v0.128.7` | Worker |
| cron | `ghcr.io/agenta-ai/agenta-api:v0.128.7` | Worker |
| worker-streams | `ghcr.io/agenta-ai/agenta-api:v0.128.7` | Worker |
| supertokens | `supertokens/supertokens-postgresql:11.4.8` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| worker-queues | `ghcr.io/agenta-ai/agenta-api:v0.128.7` | Worker |
| Redis | `redis:7.4.6-alpine` | Database |
| Agenta | `caddy:2.11.8-alpine` | Web service |
| web-mobile | `ghcr.io/agenta-ai/agenta-web-mobile:v0.128.7` | Worker |
| runner | `ghcr.io/agenta-ai/agenta-runner:v0.128.7` | Worker |
| web | `ghcr.io/agenta-ai/agenta-web:v0.128.7` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `AGENTA_STORE_BUCKET` | seaweedfs | agenta-store | Bucket name in the IAM policy. |
| `AGENTA_STORE_ACCESS_KEY` | seaweedfs | - | Same access key as the API. |
| `AGENTA_STORE_JWT_ISSUER` | seaweedfs | - | OIDC issuer: the API's in-network URL serving /.well-known/jwks.json. |
| `AGENTA_STORE_SECRET_KEY` | seaweedfs | (secret) | Same secret key as the API. |
| `AGENTA_STORE_SIGNING_KEY` | seaweedfs | - | STS signing key, same as the API. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | seaweedfs | true | Alpine image: enables Railway private DNS resolution. |
| `PORT` | api | 8000 | gunicorn listen port; Railway's healthcheck probes $PORT/health. |
| `REDIS_URI` | api | - | Redis (single instance for volatile and durable data, as in upstream's Railway setup). |
| `SCRIPT_NAME` | api | /api | Mount prefix, as in upstream compose. |
| `AGENTA_API_URL` | api | - | Public API URL (gateway domain + /api). |
| `AGENTA_LICENSE` | api | oss | Open source edition. |
| `AGENTA_WEB_URL` | api | - | Public URL of the web app (the Agenta gateway domain). |
| `AGENTA_AUTH_KEY` | api | (secret) | Admin/internal auth key (generated). Other services reference it. |
| `AGENTA_CRYPT_KEY` | api | - | Encrypts stored secrets such as provider API keys. Never rotate after first use. |
| `POSTGRES_URI_CORE` | api | - | Core database (created by the API on first boot). |
| `REDIS_URI_DURABLE` | api | - | Streams and task queues (AOF persisted). |
| `REDIS_URI_VOLATILE` | api | - | Cache, rate limits, live frames. |
| `AGENTA_RUNNER_TOKEN` | api | (secret) | Shared token the API and services present to the agent runner. |
| `AGENTA_SERVICES_URL` | api | - | Public URL of the services backend (gateway domain + /services). |
| `AGENTA_STORE_BUCKET` | api | agenta-store | Bucket for agent and session files. |
| `POSTGRES_URI_TRACING` | api | - | Tracing database (created by the API on first boot). |
| `SUPERTOKENS_URI_CORE` | api | (secret) | SuperTokens core (private network). |
| `AGENTA_API_INTERNAL_URL` | api | - | In-network API URL. |
| `AGENTA_STORE_ACCESS_KEY` | api | - | Object store access key (generated). SeaweedFS and the other services reference it. |
| `AGENTA_STORE_JWT_ISSUER` | api | - | In-network API URL whose /.well-known/jwks.json SeaweedFS trusts. |
| `AGENTA_STORE_SECRET_KEY` | api | (secret) | Object store secret key (generated). |
| `AGENTA_STORE_SIGNING_KEY` | api | - | SeaweedFS STS HMAC key (44 base64-alphabet chars). Its presence selects the bundled SeaweedFS signing path. |
| `POSTGRES_URI_SUPERTOKENS` | api | (secret) | SuperTokens database (Postgres POSTGRES_DB, exists from first boot). |
| `AGENTA_STORE_ENDPOINT_URL` | api | - | Bundled SeaweedFS S3 endpoint (private network). |
| `AGENTA_RUNNER_INTERNAL_URL` | api | - | Agent runner (private network). |
| `AGENTA_SERVICES_INTERNAL_KEY` | api | - | Proves the services container is the platform runtime. The API refuses to start without it. |
| `AGENTA_ACCESS_ALLOWED_DOMAINS` | api | - | Optional. Comma separated email domains allowed to sign up at all (e.g. company.com). Unset: anyone can create an empty account, but only owner emails get an organization. |
| `AGENTA_INSECURE_EGRESS_ALLOWED` | api | false | SSRF guard for webhooks and custom provider URLs (upstream production default). |
| `AGENTA_ACCESS_ALLOWED_OWNER_EMAILS` | api | - | REQUIRED. Comma separated emails allowed to own an organization, e.g. you@company.com. Sign up with one of them first. Anyone else who signs up gets no organization and no access until invited, so a stranger who finds the URL cannot claim the instance or use it. |
| `PORT` | services | 8080 | gunicorn listen port; Railway's healthcheck probes $PORT/health. |
| `REDIS_URI` | services | - | Redis (single instance for volatile and durable data, as in upstream's Railway setup). |
| `SCRIPT_NAME` | services | /services | Mount prefix, as in upstream compose. |
| `AGENTA_API_URL` | services | - | Public API URL (gateway domain + /api). |
| `AGENTA_LICENSE` | services | oss | Open source edition. |
| `AGENTA_WEB_URL` | services | - | Public URL of the web app (the Agenta gateway domain). |
| `AGENTA_AUTH_KEY` | services | (secret) | Shared with the API service (generated there). |
| `AGENTA_CRYPT_KEY` | services | - | Shared with the API service (generated there). |
| `POSTGRES_URI_CORE` | services | - | Core database (created by the API on first boot). |
| `REDIS_URI_DURABLE` | services | - | Streams and task queues (AOF persisted). |
| `REDIS_URI_VOLATILE` | services | - | Cache, rate limits, live frames. |
| `AGENTA_RUNNER_TOKEN` | services | (secret) | Shared runner token (generated on the API service). |
| `AGENTA_SERVICES_URL` | services | - | Public URL of the services backend (gateway domain + /services). |
| `AGENTA_STORE_BUCKET` | services | agenta-store | Bucket for agent and session files. |
| `POSTGRES_URI_TRACING` | services | - | Tracing database (created by the API on first boot). |
| `AGENTA_API_INTERNAL_URL` | services | - | In-network API URL. |
| `AGENTA_STORE_ACCESS_KEY` | services | - | Object store access key (generated on the API service). |
| `AGENTA_STORE_SECRET_KEY` | services | (secret) | Object store secret key (generated on the API service). |
| `AGENTA_STORE_SIGNING_KEY` | services | - | SeaweedFS STS signing key; its presence selects the bundled SeaweedFS path. |
| `POSTGRES_URI_SUPERTOKENS` | services | (secret) | SuperTokens database (Postgres POSTGRES_DB, exists from first boot). |
| `AGENTA_STORE_ENDPOINT_URL` | services | - | Bundled SeaweedFS S3 endpoint (private network). |
| `AGENTA_RUNNER_INTERNAL_URL` | services | - | Agent runner (private network). |
| `AGENTA_SERVICES_INTERNAL_KEY` | services | - | Platform runtime proof, same value as the API. Never give it to the runner, workers or a sandbox. |
| `AGENTA_INSECURE_EGRESS_ALLOWED` | services | false | SSRF guard for hooks and custom provider URLs. |
| `API_HOST` | cron | - | API private hostname; the start wrapper waits for its /health (migrations done) before starting. |
| `REDIS_URI` | cron | - | Redis (single instance for volatile and durable data, as in upstream's Railway setup). |
| `AGENTA_API_URL` | cron | - | In-network API URL (as in upstream's Railway setup). |
| `AGENTA_LICENSE` | cron | oss | Open source edition. |
| `AGENTA_WEB_URL` | cron | - | Public URL of the web app. |
| `AGENTA_AUTH_KEY` | cron | (secret) | Shared with the API service (generated there). |
| `AGENTA_CRYPT_KEY` | cron | - | Shared with the API service (generated there). |
| `POSTGRES_URI_CORE` | cron | - | Core database (created by the API on first boot). |
| `REDIS_URI_DURABLE` | cron | - | Streams and task queues (AOF persisted). |
| `REDIS_URI_VOLATILE` | cron | - | Cache, rate limits, live frames. |
| `AGENTA_SERVICES_URL` | cron | - | Public URL of the services backend. |
| `AGENTA_STORE_BUCKET` | cron | agenta-store | Bucket for agent and session files. |
| `POSTGRES_URI_TRACING` | cron | - | Tracing database (created by the API on first boot). |
| `SUPERTOKENS_URI_CORE` | cron | (secret) | SuperTokens core (private network). |
| `AGENTA_API_INTERNAL_URL` | cron | - | In-network API URL. |
| `AGENTA_STORE_ACCESS_KEY` | cron | - | Object store access key (generated on the API service). |
| `AGENTA_STORE_SECRET_KEY` | cron | (secret) | Object store secret key (generated on the API service). |
| `AGENTA_STORE_SIGNING_KEY` | cron | - | SeaweedFS STS signing key; its presence selects the bundled SeaweedFS path. |
| `POSTGRES_URI_SUPERTOKENS` | cron | (secret) | SuperTokens database (Postgres POSTGRES_DB, exists from first boot). |
| `AGENTA_STORE_ENDPOINT_URL` | cron | - | Bundled SeaweedFS S3 endpoint (private network). |
| `API_HOST` | worker-streams | - | API private hostname; the start wrapper waits for its /health (migrations done) before starting. |
| `REDIS_URI` | worker-streams | - | Redis (single instance for volatile and durable data, as in upstream's Railway setup). |
| `AGENTA_API_URL` | worker-streams | - | In-network API URL (as in upstream's Railway setup). |
| `AGENTA_LICENSE` | worker-streams | oss | Open source edition. |
| `AGENTA_WEB_URL` | worker-streams | - | Public URL of the web app. |
| `AGENTA_AUTH_KEY` | worker-streams | (secret) | Shared with the API service (generated there). |
| `AGENTA_CRYPT_KEY` | worker-streams | - | Shared with the API service (generated there). |
| `POSTGRES_URI_CORE` | worker-streams | - | Core database (created by the API on first boot). |
| `REDIS_URI_DURABLE` | worker-streams | - | Streams and task queues (AOF persisted). |
| `REDIS_URI_VOLATILE` | worker-streams | - | Cache, rate limits, live frames. |
| `AGENTA_SERVICES_URL` | worker-streams | - | Public URL of the services backend. |
| `AGENTA_STORE_BUCKET` | worker-streams | agenta-store | Bucket for agent and session files. |
| `POSTGRES_URI_TRACING` | worker-streams | - | Tracing database (created by the API on first boot). |
| `SUPERTOKENS_URI_CORE` | worker-streams | (secret) | SuperTokens core (private network). |
| `AGENTA_API_INTERNAL_URL` | worker-streams | - | In-network API URL. |
| `AGENTA_STORE_ACCESS_KEY` | worker-streams | - | Object store access key (generated on the API service). |
| `AGENTA_STORE_SECRET_KEY` | worker-streams | (secret) | Object store secret key (generated on the API service). |
| `AGENTA_STORE_SIGNING_KEY` | worker-streams | - | SeaweedFS STS signing key; its presence selects the bundled SeaweedFS path. |
| `POSTGRES_URI_SUPERTOKENS` | worker-streams | (secret) | SuperTokens database (Postgres POSTGRES_DB, exists from first boot). |
| `AGENTA_STORE_ENDPOINT_URL` | worker-streams | - | Bundled SeaweedFS S3 endpoint (private network). |
| `PORT` | supertokens | 3567 | SuperTokens core port; Railway's healthcheck probes $PORT/hello. |
| `DB_HOST` | supertokens | - | The start command waits until Postgres accepts TCP connections here. |
| `POSTGRESQL_CONNECTION_URI` | supertokens | - | SuperTokens database (Postgres creates it on first boot via POSTGRES_DB). |
| `POSTGRES_DB` | Postgres | agenta_oss_supertokens | Created on first boot so SuperTokens can start before the API creates agenta_oss_core and agenta_oss_tracing. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `API_HOST` | worker-queues | - | API private hostname; the start wrapper waits for its /health (migrations done) before starting. |
| `REDIS_URI` | worker-queues | - | Redis (single instance for volatile and durable data, as in upstream's Railway setup). |
| `AGENTA_API_URL` | worker-queues | - | In-network API URL (as in upstream's Railway setup). |
| `AGENTA_LICENSE` | worker-queues | oss | Open source edition. |
| `AGENTA_WEB_URL` | worker-queues | - | Public URL of the web app. |
| `AGENTA_AUTH_KEY` | worker-queues | (secret) | Shared with the API service (generated there). |
| `AGENTA_CRYPT_KEY` | worker-queues | - | Shared with the API service (generated there). |
| `POSTGRES_URI_CORE` | worker-queues | - | Core database (created by the API on first boot). |
| `REDIS_URI_DURABLE` | worker-queues | - | Streams and task queues (AOF persisted). |
| `REDIS_URI_VOLATILE` | worker-queues | - | Cache, rate limits, live frames. |
| `AGENTA_SERVICES_URL` | worker-queues | - | Public URL of the services backend. |
| `AGENTA_STORE_BUCKET` | worker-queues | agenta-store | Bucket for agent and session files. |
| `POSTGRES_URI_TRACING` | worker-queues | - | Tracing database (created by the API on first boot). |
| `SUPERTOKENS_URI_CORE` | worker-queues | (secret) | SuperTokens core (private network). |
| `AGENTA_API_INTERNAL_URL` | worker-queues | - | In-network API URL. |
| `AGENTA_STORE_ACCESS_KEY` | worker-queues | - | Object store access key (generated on the API service). |
| `AGENTA_STORE_SECRET_KEY` | worker-queues | (secret) | Object store secret key (generated on the API service). |
| `AGENTA_STORE_SIGNING_KEY` | worker-queues | - | SeaweedFS STS signing key; its presence selects the bundled SeaweedFS path. |
| `POSTGRES_URI_SUPERTOKENS` | worker-queues | (secret) | SuperTokens database (Postgres POSTGRES_DB, exists from first boot). |
| `AGENTA_STORE_ENDPOINT_URL` | worker-queues | - | Bundled SeaweedFS S3 endpoint (private network). |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password. |
| `PORT` | Agenta | 8080 | Gateway listen port; Railway's healthcheck and the public domain target it. |
| `API_UPSTREAM` | Agenta | - | Private address of the API. |
| `WEB_UPSTREAM` | Agenta | - | Private address of the web app. |
| `AGENTA_PUBLIC_URL` | Agenta | - | Public base URL every Agenta service reads. If you add a custom domain, change it here and redeploy all services. |
| `SERVICES_UPSTREAM` | Agenta | - | Private address of the services backend. |
| `WEB_MOBILE_UPSTREAM` | Agenta | - | Private address of the mobile web app (/m). |
| `PORT` | web-mobile | 3000 | Next.js listen port (the gateway proxies here). |
| `HOSTNAME` | web-mobile | :: | Next.js bind address. :: is dual stack; Docker sets HOSTNAME to the container id otherwise. |
| `AGENTA_API_URL` | web-mobile | - | Public API URL (gateway domain + /api). |
| `AGENTA_LICENSE` | web-mobile | oss | Open source edition. |
| `AGENTA_WEB_URL` | web-mobile | - | Public URL of the web app (the Agenta gateway domain). |
| `AGENTA_AUTH_KEY` | web-mobile | (secret) | Shared with the API service (generated there). |
| `AGENTA_CRYPT_KEY` | web-mobile | - | Shared with the API service (generated there). |
| `AGENTA_SERVICES_URL` | web-mobile | - | Public URL of the services backend (gateway domain + /services). |
| `AGENTA_API_INTERNAL_URL` | web-mobile | - | Server-side API URL for the embed page config. |
| `PORT` | runner | 8765 | Equal to AGENTA_RUNNER_PORT so Railway's healthcheck reaches /health. |
| `AGENTA_API_URL` | runner | - | Public API URL; the runner uses it to recognise this deployment's trace endpoints. |
| `AGENTA_RUNNER_HOST` | runner | :: | Bind address. The code default is loopback; :: is dual stack for Node. |
| `AGENTA_RUNNER_PORT` | runner | 8765 | Runner listen port. |
| `AGENTA_RUNNER_TOKEN` | runner | (secret) | Shared runner token (generated on the API service). |
| `AGENTA_STORE_BUCKET` | runner | agenta-store | Bucket for agent and session files. |
| `AGENTA_API_INTERNAL_URL` | runner | - | In-network API URL. |
| `AGENTA_STORE_ACCESS_KEY` | runner | - | Object store access key (generated on the API service). |
| `AGENTA_STORE_SECRET_KEY` | runner | (secret) | Object store secret key (generated on the API service). |
| `AGENTA_STORE_SIGNING_KEY` | runner | - | SeaweedFS STS signing key; its presence selects the bundled SeaweedFS path. |
| `AGENTA_STORE_ENDPOINT_URL` | runner | - | Bundled SeaweedFS S3 endpoint (private network). |
| `AGENTA_RUNNER_DAYTONA_API_KEY` | runner | (secret) | Optional. Daytona key for isolated agent sandboxes. |
| `AGENTA_INSECURE_EGRESS_ALLOWED` | runner | false | SSRF guard. |
| `AGENTA_RUNNER_DEFAULT_SANDBOX_PROVIDER` | runner | local | Default sandbox provider; must be one of the enabled ones. |
| `AGENTA_RUNNER_ENABLED_SANDBOX_PROVIDERS` | runner | local | local runs agents inside this container. Add daytona (with AGENTA_RUNNER_DAYTONA_API_KEY) for isolated cloud sandboxes. |
| `PORT` | web | 3000 | Next.js listen port (the gateway proxies here). |
| `HOSTNAME` | web | :: | Next.js bind address. :: is dual stack; Docker sets HOSTNAME to the container id otherwise. |
| `AGENTA_API_URL` | web | - | Public API URL (gateway domain + /api). |
| `AGENTA_LICENSE` | web | oss | Open source edition. |
| `AGENTA_WEB_URL` | web | - | Public URL of the web app (the Agenta gateway domain). |
| `AGENTA_AUTH_KEY` | web | (secret) | Shared with the API service (generated there). |
| `AGENTA_CRYPT_KEY` | web | - | Shared with the API service (generated there). |
| `AGENTA_SERVICES_URL` | web | - | Public URL of the services backend (gateway domain + /services). |

## Configuration

- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBjb21tYW5kIGZvciBTZWF3ZWVkRlMgKGJhc2U2NC1lbWJlZGRlZCkuIFNhbWUgY29udGVudCBhcyB1cHN0cmVhbSdzCiMgaG9zdGluZy9yYWlsd2F5L29zcy9pbWFnZXMvc2Vhd2VlZGZzL2VudHJ5cG9pbnQuc2g6IHdyaXRlIHMzLmpzb24gKyB0aGUgYWR2YW5jZWQgSUFNIGNvbmZpZwojIChTVFMgQXNzdW1lUm9sZVdpdGhXZWJJZGVudGl0eSBhZ2FpbnN0IHRoZSBBUEkncyBKV0tTKSwgdGhlbiBzdGFydCB3ZWVkIHNlcnZlciB3aXRoIFMzIG9uIDgzMzMuCnNldCAtZXUKbWtkaXIgLXAgL2V0Yy9zZWF3ZWVkZnMgL2RhdGEKY2F0ID4gL2V0Yy9zZWF3ZWVkZnMvczMuanNvbiA8PEpTT04KeyJpZGVudGl0aWVzIjpbeyJuYW1lIjoiYWdlbnRhIiwiY3JlZGVudGlhbHMiOlt7ImFjY2Vzc0tleSI6IiR7QUdFTlRBX1NUT1JFX0FDQ0VTU19LRVl9Iiwic2VjcmV0S2V5IjoiJHtBR0VOVEFfU1RPUkVfU0VDUkVUX0tFWX0ifV0sImFjdGlvbnMiOlsiQWRtaW4iLCJSZWFkIiwiV3JpdGUiLCJMaXN0IiwiVGFnZ2luZyJdfV19CkpTT04KY2F0ID4gL2V0Yy9zZWF3ZWVkZnMvaWFtLmpzb24gPDxKU09OCnsic3RzIjp7InRva2VuRHVyYXRpb24iOiIxaCIsIm1heFNlc3Npb25MZW5ndGgiOiIxMmgiLCJpc3N1ZXIiOiJzZWF3ZWVkZnMtc3RzIiwic2lnbmluZ0tleSI6IiR7QUdFTlRBX1NUT1JFX1NJR05JTkdfS0VZfSJ9LCJwcm92aWRlcnMiOlt7Im5hbWUiOiJhZ2VudGEiLCJ0eXBlIjoib2lkYyIsImVuYWJsZWQiOnRydWUsImNvbmZpZyI6eyJpc3N1ZXIiOiIke0FHRU5UQV9TVE9SRV9KV1RfSVNTVUVSfSIsImNsaWVudElkIjoiYWdlbnRhLXN0b3JlIiwiandrc1VyaSI6IiR7QUdFTlRBX1NUT1JFX0pXVF9JU1NVRVJ9Ly53ZWxsLWtub3duL2p3a3MuanNvbiJ9fV0sInBvbGljaWVzIjpbeyJuYW1lIjoic3RvcmUtcnciLCJkb2N1bWVudCI6eyJWZXJzaW9uIjoiMjAxMi0xMC0xNyIsIlN0YXRlbWVudCI6W3siRWZmZWN0IjoiQWxsb3ciLCJBY3Rpb24iOlsiczM6KiJdLCJSZXNvdXJjZSI6WyJhcm46YXdzOnMzOjo6JHtBR0VOVEFfU1RPUkVfQlVDS0VUfSIsImFybjphd3M6czM6Ojoke0FHRU5UQV9TVE9SRV9CVUNLRVR9LyoiXX1dfX1dLCJyb2xlcyI6W3sicm9sZU5hbWUiOiJhZ2VudGEtc3RvcmUiLCJyb2xlQXJuIjoiYXJuOmF3czppYW06OnJvbGUvYWdlbnRhLXN0b3JlIiwiYXR0YWNoZWRQb2xpY2llcyI6WyJzdG9yZS1ydyJdLCJ0cnVzdFBvbGljeSI6eyJWZXJzaW9uIjoiMjAxMi0xMC0xNyIsIlN0YXRlbWVudCI6W3siRWZmZWN0IjoiQWxsb3ciLCJQcmluY2lwYWwiOnsiRmVkZXJhdGVkIjoiYWdlbnRhIn0sIkFjdGlvbiI6WyJzdHM6QXNzdW1lUm9sZVdpdGhXZWJJZGVudGl0eSJdfV19fV19CkpTT04KZXhlYyB3ZWVkIHNlcnZlciAtZGlyPS9kYXRhIC1pcD0iJChob3N0bmFtZSAtaSkiIC12b2x1bWUubWF4PTY0IC1zMyAtczMucG9ydD04MzMzIC1zMy5jb25maWc9L2V0Yy9zZWF3ZWVkZnMvczMuanNvbiAtczMuaWFtLmNvbmZpZz0vZXRjL3NlYXdlZWRmcy9pYW0uanNvbgo= | base64 -d > /tmp/seaweedfs-start.sh && exec sh /tmp/seaweedfs-start.sh'`
- **Volume:** `/data`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBjb21tYW5kIGZvciB0aGUgQWdlbnRhIEFQSSAoYmFzZTY0LWVtYmVkZGVkIGluIHNlcmlhbGl6ZWQtY29uZmlnLmpzb24pLgojIEZvbGRzIHVwc3RyZWFtJ3Mgb25lLXNob3QgYGFsZW1iaWNgIGNvbnRhaW5lciBpbnRvIHRoZSBBUEkgYm9vdDogd2FpdCBmb3IgUG9zdGdyZXMsCiMgY3JlYXRlIHRoZSB0aHJlZSBkYXRhYmFzZXMsIHJ1biBtaWdyYXRpb25zLCB0aGVuIHN0YXJ0IGd1bmljb3JuLiBUaGUgQVBJIG9ubHkgbGlzdGVucwojIGFmdGVyIG1pZ3JhdGlvbnMgZmluaXNoLCBzbyB0aGUgd29ya2VycyBhbmQgY3JvbiB3YWl0IG9uIGl0cyAvaGVhbHRoLgpzZXQgLWUKdW50aWwgcHNxbCAtdEFjICdTRUxFQ1QgMScgPi9kZXYvbnVsbCAyPiYxOyBkbyBlY2hvICJ3YWl0aW5nIGZvciBQb3N0Z3JlcyBhdCAkUEdIT1NUOiRQR1BPUlQiOyBzbGVlcCAyOyBkb25lCmZvciBkYiBpbiBhZ2VudGFfb3NzX2NvcmUgYWdlbnRhX29zc190cmFjaW5nIGFnZW50YV9vc3Nfc3VwZXJ0b2tlbnM7IGRvCiAgaWYgWyAiJChwc3FsIC10QWMgIlNFTEVDVCAxIEZST00gcGdfZGF0YWJhc2UgV0hFUkUgZGF0bmFtZSA9ICckZGInIikiICE9ICIxIiBdOyB0aGVuCiAgICBlY2hvICJjcmVhdGluZyBkYXRhYmFzZSAkZGIiCiAgICBwc3FsIC1xYyAiQ1JFQVRFIERBVEFCQVNFIFwiJGRiXCIiCiAgZmkKZG9uZQplY2hvICJydW5uaW5nIGRhdGFiYXNlIG1pZ3JhdGlvbnMiCnB5dGhvbiAtbSBvc3MuZGF0YWJhc2VzLnBvc3RncmVzLm1pZ3JhdGlvbnMucnVubmVyCmVjaG8gIm1pZ3JhdGlvbnMgZG9uZSwgc3RhcnRpbmcgZ3VuaWNvcm4gb24gWzo6XToke1BPUlQ6LTgwMDB9IgpleGVjIGd1bmljb3JuIGVudHJ5cG9pbnRzLnJvdXRlcnM6YXBwIFwKICAtLWJpbmQgIls6Ol06JHtQT1JUOi04MDAwfSIgXAogIC0td29ya2VyLWNsYXNzIGVudHJ5cG9pbnRzLnV2aWNvcm5fd29ya2VyLkRyYWluaW5nVXZpY29ybldvcmtlciBcCiAgLS13b3JrZXJzIDIgLS13b3JrZXItY29ubmVjdGlvbnMgMTAwMCAtLWJhY2tsb2cgMjA0OCAtLWtlZXAtYWxpdmUgNjIwIFwKICAtLW1heC1yZXF1ZXN0cyAxMDAwMDAgLS1tYXgtcmVxdWVzdHMtaml0dGVyIDEwMDAwIFwKICAtLXRpbWVvdXQgNjAgLS1ncmFjZWZ1bC10aW1lb3V0IDkwMCBcCiAgLS1sb2ctbGV2ZWwgaW5mbyAtLWFjY2Vzcy1sb2dmaWxlIC0gLS1lcnJvci1sb2dmaWxlIC0K | base64 -d > /tmp/api-start.sh && exec sh /tmp/api-start.sh'`
- **Healthcheck:** `/health`
- **Start command:** `gunicorn entrypoints.main:app --bind [::]:8080 --worker-class uvicorn.workers.UvicornWorker --workers 2 --worker-connections 1000 --backlog 2048 --keep-alive 620 --max-requests 10000 --max-requests-jitter 1000 --timeout 60 --graceful-timeout 60 --log-level info --access-logfile - --error-logfile -`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBjb21tYW5kIGZvciB0aGUgQWdlbnRhIGNyb24gc2VydmljZSAoYmFzZTY0LWVtYmVkZGVkKS4KIyBVcHN0cmVhbSBjcm9uIHNjcmlwdHMgY2FsbCB0aGUgY29tcG9zZSBob3N0bmFtZSBodHRwOi8vYXBpOjgwMDAuIENvcHkgdGhlbSB0byAvdG1wIHdpdGgKIyB0aGUgQVBJJ3MgUmFpbHdheSBwcml2YXRlIGhvc3RuYW1lIGluc3RlYWQsIHRoZW4gcnVuIHN1cGVyY3JvbmljIG9uIHRoZSByZXdyaXR0ZW4gY3JvbnRhYi4Kc2V0IC1lCjogIiR7QVBJX0hPU1Q6P0FQSV9IT1NUIGlzIHJlcXVpcmVkfSIKdW50aWwgcHl0aG9uIC1jICdpbXBvcnQgb3MsdXJsbGliLnJlcXVlc3Q7IHVybGxpYi5yZXF1ZXN0LnVybG9wZW4oImh0dHA6Ly8lczo4MDAwL2hlYWx0aCIgJSBvcy5lbnZpcm9uWyJBUElfSE9TVCJdLCB0aW1lb3V0PTUpJyA+L2Rldi9udWxsIDI+JjE7IGRvCiAgZWNobyAid2FpdGluZyBmb3IgdGhlIEFnZW50YSBBUEkgYXQgJEFQSV9IT1NUOjgwMDAgKG1pZ3JhdGlvbnMpIjsgc2xlZXAgNQpkb25lCm1rZGlyIC1wIC90bXAvY3Jvbgpmb3IgZiBpbiBxdWVyaWVzIHRyaWdnZXJzIGdhdGV3YXlzOyBkbwogIHNlZCAicyNodHRwOi8vYXBpOjgwMDAjaHR0cDovLyRBUElfSE9TVDo4MDAwI2ciICIvJGYuc2giID4gIi90bXAvY3Jvbi8kZi5zaCIKZG9uZQpzZWQgLUUgJ3MjIC8ocXVlcmllc3x0cmlnZ2Vyc3xnYXRld2F5cylcLnNoIyAvdG1wL2Nyb24vXDEuc2gjJyAvYXBwL2Nyb250YWIgPiAvdG1wL2Nyb24vY3JvbnRhYgpleGVjIC91c3IvbG9jYWwvYmluL3N1cGVyY3JvbmljIC90bXAvY3Jvbi9jcm9udGFiCg== | base64 -d > /tmp/cron-start.sh && exec sh /tmp/cron-start.sh'`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3b3JrZXItc3RyZWFtcyAvIHdvcmtlci1xdWV1ZXMgKGJhc2U2NC1lbWJlZGRlZCkuCiMgVGhlIEFQSSBydW5zIG1pZ3JhdGlvbnMgYmVmb3JlIGl0IGxpc3RlbnMsIHNvIGEgMjAwIGZyb20gaXRzIC9oZWFsdGggbWVhbnMgdGhlIHNjaGVtYSBleGlzdHMuCnNldCAtZQo6ICIke0FQSV9IT1NUOj9BUElfSE9TVCBpcyByZXF1aXJlZH0iCnVudGlsIHB5dGhvbiAtYyAnaW1wb3J0IG9zLHVybGxpYi5yZXF1ZXN0OyB1cmxsaWIucmVxdWVzdC51cmxvcGVuKCJodHRwOi8vJXM6ODAwMC9oZWFsdGgiICUgb3MuZW52aXJvblsiQVBJX0hPU1QiXSwgdGltZW91dD01KScgPi9kZXYvbnVsbCAyPiYxOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBBZ2VudGEgQVBJIGF0ICRBUElfSE9TVDo4MDAwIChtaWdyYXRpb25zKSI7IHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-api.sh && exec sh /tmp/wait-api.sh python -m entrypoints.worker_streams'`
- **Start command:** `bash -c 'until (exec 3<>"/dev/tcp/$DB_HOST/5432") 2>/dev/null; do echo "waiting for Postgres"; sleep 2; done; exec docker-entrypoint.sh supertokens start'`
- **Healthcheck:** `/hello`
- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=* -c max_connections=400`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3b3JrZXItc3RyZWFtcyAvIHdvcmtlci1xdWV1ZXMgKGJhc2U2NC1lbWJlZGRlZCkuCiMgVGhlIEFQSSBydW5zIG1pZ3JhdGlvbnMgYmVmb3JlIGl0IGxpc3RlbnMsIHNvIGEgMjAwIGZyb20gaXRzIC9oZWFsdGggbWVhbnMgdGhlIHNjaGVtYSBleGlzdHMuCnNldCAtZQo6ICIke0FQSV9IT1NUOj9BUElfSE9TVCBpcyByZXF1aXJlZH0iCnVudGlsIHB5dGhvbiAtYyAnaW1wb3J0IG9zLHVybGxpYi5yZXF1ZXN0OyB1cmxsaWIucmVxdWVzdC51cmxvcGVuKCJodHRwOi8vJXM6ODAwMC9oZWFsdGgiICUgb3MuZW52aXJvblsiQVBJX0hPU1QiXSwgdGltZW91dD01KScgPi9kZXYvbnVsbCAyPiYxOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBBZ2VudGEgQVBJIGF0ICRBUElfSE9TVDo4MDAwIChtaWdyYXRpb25zKSI7IHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-api.sh && exec sh /tmp/wait-api.sh python -m entrypoints.worker_queues'`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data --port 6379 --bind :: 0.0.0.0'`
- **Start command:** `sh -c 'echo IyBBZ2VudGEgZ2F0ZXdheSAocmVwbGFjZXMgdXBzdHJlYW0ncyBUcmFlZmlrL25naW54KS4gT25lIHB1YmxpYyBkb21haW4sIHBhdGggcm91dGluZzoKIyAgIC9hcGkvKiAgICAgIC0+IGFwaSAgICAgICAgKHByZWZpeCBrZXB0OiB0aGUgQVBJIHN0cmlwcyAvYXBpIGl0c2VsZiwgbGlrZSBjb21wb3NlIFRyYWVmaWspCiMgICAvc2VydmljZXMvKiAtPiBzZXJ2aWNlcyAgIChwcmVmaXggc3RyaXBwZWQsIGxpa2UgY29tcG9zZSBUcmFlZmlrIGFuZCB1cHN0cmVhbSdzIFJhaWx3YXkgbmdpbngpCiMgICAvbSwgL20vKiAgICAtPiB3ZWItbW9iaWxlIChubyBzdHJpcDogdGhlIGFwcCBpcyBidWlsdCB3aXRoIGJhc2VQYXRoIC9tKQojICAgZXZlcnl0aGluZyBlbHNlIC0+IHdlYgojIENhZGR5IHJlLXJlc29sdmVzIHVwc3RyZWFtIGhvc3RuYW1lcyBwZXIgY29ubmVjdGlvbiwgc28gYSByZWRlcGxveSAobmV3IHByaXZhdGUgSVApCiMgZG9lcyBub3Qgc3RyYW5kIHRoZSBnYXRld2F5IHRoZSB3YXkgYSBsaXRlcmFsIG5naW54IHByb3h5X3Bhc3MgZG9lcy4KewoJYXV0b19odHRwcyBvZmYKCWFkbWluIG9mZgoJc2VydmVycyB7CgkJcHJvdG9jb2xzIGgxIGgyYwoJCXRydXN0ZWRfcHJveGllcyBzdGF0aWMgcHJpdmF0ZV9yYW5nZXMgMTAwLjY0LjAuMC8xMAoJfQp9Cgo6eyRQT1JUfSB7CgloYW5kbGUgL2dhdGV3YXktaGVhbHRoIHsKCQlyZXNwb25kICJvayIgMjAwCgl9CgloYW5kbGUgL2FwaS8qIHsKCQlyZXZlcnNlX3Byb3h5IHskQVBJX1VQU1RSRUFNfQoJfQoJaGFuZGxlX3BhdGggL3NlcnZpY2VzLyogewoJCXJldmVyc2VfcHJveHkgeyRTRVJWSUNFU19VUFNUUkVBTX0KCX0KCUBtb2JpbGUgcGF0aCAvbSAvbS8qCgloYW5kbGUgQG1vYmlsZSB7CgkJcmV2ZXJzZV9wcm94eSB7JFdFQl9NT0JJTEVfVVBTVFJFQU19Cgl9CgloYW5kbGUgewoJCXJldmVyc2VfcHJveHkgeyRXRUJfVVBTVFJFQU19Cgl9Cn0K | base64 -d > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/app/entrypoint.sh node /app/oss/server.js`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agenta-prompt-management-evals)
