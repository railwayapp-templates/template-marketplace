# Deploy FastGPT Knowledge Base + Workflows on Railway

FastGPT knowledge base and AI workflows, factory root password replaced

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastgpt-knowledge-base-workflows)

## About

FastGPT is an open source platform for building AI knowledge bases and agent workflows. Import documents, web pages or APIs into datasets, then build chat apps and visual workflows on top of them with retrieval, tool calls, HTTP and MCP nodes, and JavaScript or Python code nodes. It works with OpenAI, Anthropic, DeepSeek, Ollama and other OpenAI compatible providers.

This template runs the full open source FastGPT stack: the app, MongoDB (as a replica set), Postgres with pgvector, Redis, RustFS object storage, the plugin service, the code sandbox and AI Proxy for model channels. Every secret is generated at deploy time. FastGPT normally creates its admin account with the password 123456; this template replaces it with a generated one before the app goes online, so a fresh instance cannot be claimed by someone who guesses the default.

First steps after deploy:

1. Open the **FastGPT** service, copy `ROOT_PASSWORD` from its Variables tab, then open its public domain.
2. Log in as `root` with that password. FastGPT asks you to set your own password; do it.
3. Open the model provider settings from the account menu, add a channel with your provider API key, then enable a chat model and an embedding model.
4. Create a knowledge base, upload a document, and build an app or workflow that uses it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Code Sandbox | `ghcr.io/labring/fastgpt-code-sandbox:v5.0.0` | Worker |
| RustFS | `rustfs/rustfs:1.0.4` | Web service |
| FastGPT Plugin | `ghcr.io/labring/fastgpt-plugin:v1.2.0` | Worker |
| FastGPT | `ghcr.io/labring/fastgpt:v4.17.4` | Web service |
| Redis | `redis:7.4.6-alpine` | Database |
| Postgres | `pgvector/pgvector:0.8.1-pg17` | Database |
| MongoDB | `mongo:5.0.32` | Database |
| AI Proxy | `ghcr.io/labring/aiproxy:v0.7.7` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Code Sandbox | 3000 | Equals SANDBOX_PORT. Railway's healthcheck probes $PORT. |
| `SANDBOX_PORT` | Code Sandbox | 3000 | Sandbox listen port (Hono, dual stack). |
| `SANDBOX_TOKEN` | Code Sandbox | (secret) | Bearer token for /sandbox/*. FastGPT sends it as CODE_SANDBOX_TOKEN. Without it the sandbox is unauthenticated. |
| `CHECK_INTERNAL_IP` | Code Sandbox | true | Block user code from calling private addresses. |
| `SANDBOX_POOL_SIZE` | Code Sandbox | 2 | Pre-warmed JS workers (upstream 5). Lower uses less RAM. |
| `SANDBOX_MAX_TIMEOUT` | Code Sandbox | 60000 | Per run timeout (ms). |
| `SANDBOX_MAX_MEMORY_MB` | Code Sandbox | 256 | Per run memory limit (MB). |
| `PORT` | RustFS | 9000 | S3 API port. RustFS binds [::]:9000 (dual stack). Railway's healthcheck probes $PORT. |
| `RUSTFS_ADDRESS` | RustFS | :9000 | S3 API listen address. |
| `RUSTFS_VOLUMES` | RustFS | /data | Data directory (the Railway volume). Single disk layout. |
| `RUSTFS_ACCESS_KEY` | RustFS | - | Root access key. Referenced by FastGPT and FastGPT Plugin as STORAGE_ACCESS_KEY_ID. |
| `RUSTFS_SECRET_KEY` | RustFS | (secret) | Root secret key. Referenced as STORAGE_SECRET_ACCESS_KEY. |
| `RUSTFS_CONSOLE_ENABLE` | RustFS | false | Web console off: only the S3 API is exposed, and only the public bucket allows anonymous GetObject. |
| `RUSTFS_OBS_LOGGER_LEVEL` | RustFS | error | Log level. |
| `PORT` | FastGPT Plugin | 3000 | Plugin server port (Hono, dual stack). Railway's healthcheck probes $PORT. |
| `REDIS_URL` | FastGPT Plugin | - | Same Redis as FastGPT. |
| `AUTH_TOKEN` | FastGPT Plugin | (secret) | Shared token FastGPT sends (PLUGIN_TOKEN). Must be at least 32 chars in production. |
| `JWT_SECRET` | FastGPT Plugin | (secret) | Connection token HMAC secret (upstream default is a public string). |
| `MONGODB_URI` | FastGPT Plugin | - | Same MongoDB as FastGPT. |
| `MAX_API_SIZE` | FastGPT Plugin | 10 | Max API request body (MB). |
| `STORAGE_REGION` | FastGPT Plugin | us-east-1 | S3 region. |
| `STORAGE_VENDOR` | FastGPT Plugin | minio | S3 flavour (RustFS). |
| `FASTGPT_BASE_URL` | FastGPT Plugin | - | FastGPT over private networking (reverse invoke). |
| `STORAGE_S3_ENDPOINT` | FastGPT Plugin | - | Internal S3 endpoint. |
| `STORAGE_ACCESS_KEY_ID` | FastGPT Plugin | - | S3 access key. |
| `STORAGE_PUBLIC_BUCKET` | FastGPT Plugin | fastgpt-public | Must match FastGPT. |
| `STORAGE_PRIVATE_BUCKET` | FastGPT Plugin | fastgpt-private | Must match FastGPT. |
| `STORAGE_EXTERNAL_ENDPOINT` | FastGPT Plugin | - | Browser reachable S3 endpoint used in plugin logo URLs. |
| `STORAGE_SECRET_ACCESS_KEY` | FastGPT Plugin | (secret) | S3 secret key. |
| `STORAGE_S3_FORCE_PATH_STYLE` | FastGPT Plugin | true | Path style bucket URLs. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | FastGPT Plugin | true | Alpine (musl) image: lets it resolve *.railway.internal. |
| `SERVICE_REQUEST_MAX_CONTENT_LENGTH` | FastGPT Plugin | 10 | Max tool HTTP request/response body (MB). |
| `PORT` | FastGPT | 3000 | FastGPT listen port (Next.js reads PORT). Railway's healthcheck probes $PORT, keep it equal to the domain port. |
| `PG_URL` | FastGPT | - | pgvector Postgres used as the vector store. |
| `HOSTNAME` | FastGPT | :: | Bind host. :: is dual stack, so the IPv4 healthcheck and IPv6 private callers (FastGPT Plugin) both connect. Docker would otherwise set this to the container id. |
| `ROOT_KEY` | FastGPT | - | Highest privilege system key (rootkey header). Generated; keep it secret. |
| `FE_DOMAIN` | FastGPT | - | Public URL users open; FastGPT uses it to build file and share links. |
| `REDIS_URL` | FastGPT | - | Redis for queues, locks and caches. |
| `SYNC_INDEX` | FastGPT | true | Create MongoDB indexes on boot. |
| `DB_MAX_LINK` | FastGPT | 20 | Max MongoDB/Postgres pool size. |
| `MONGODB_URI` | FastGPT | - | MongoDB replica set connection string (directConnection=true). |
| `PLUGIN_TOKEN` | FastGPT | (secret) | Must equal AUTH_TOKEN on FastGPT Plugin. |
| `ROOT_PASSWORD` | FastGPT | (secret) | Initial password for the root user. The start command swaps FastGPT's factory password (123456) for this value before the app is reachable. Log in as root with it; FastGPT then asks you to set your own password. |
| `FILE_TOKEN_KEY` | FastGPT | (secret) | Signs file read tokens. |
| `STORAGE_REGION` | FastGPT | us-east-1 | S3 region. |
| `STORAGE_VENDOR` | FastGPT | minio | S3 flavour. minio = any S3 compatible store with path style (RustFS here). |
| `PLUGIN_BASE_URL` | FastGPT | - | fastgpt-plugin service (system tools and model provider catalog). Required: boot fails if unreachable. |
| `CODE_SANDBOX_URL` | FastGPT | - | Code sandbox that runs workflow JS/Python code nodes. |
| `AES256_SECRET_KEY` | FastGPT | (secret) | Encrypts stored secrets (tool keys etc). Never rotate after first use. |
| `AIPROXY_API_TOKEN` | FastGPT | (secret) | Must equal ADMIN_KEY on AI Proxy. |
| `CHECK_INTERNAL_IP` | FastGPT | true | Block workflow HTTP/MCP/file fetch nodes from reaching private addresses (SSRF guard; upstream default is false). |
| `LOG_CONSOLE_LEVEL` | FastGPT | info | Console log level. Keep info or lower: the start command waits for the 'System initialized successfully' info line. |
| `AUTH_COOKIE_SECURE` | FastGPT | true | Login cookie only over HTTPS (Railway domains are HTTPS). |
| `CODE_SANDBOX_TOKEN` | FastGPT | (secret) | Must equal SANDBOX_TOKEN on Code Sandbox. |
| `INVOKE_TOKEN_SECRET` | FastGPT | (secret) | Signs plugin reverse invoke JWTs (min 32 chars). The upstream default value was a published advisory (GHSA-w732-rq8c-chc8). |
| `STORAGE_S3_ENDPOINT` | FastGPT | - | Internal S3 endpoint over private networking. |
| `AIPROXY_API_ENDPOINT` | FastGPT | - | AI Proxy, where model channels (provider API keys) live. Required by FastGPT's env schema. |
| `STORAGE_ACCESS_KEY_ID` | FastGPT | - | S3 access key. |
| `STORAGE_PUBLIC_BUCKET` | FastGPT | fastgpt-public | Public read bucket (avatars, plugin logos). FastGPT creates it and sets a GetObject only policy. |
| `STORAGE_PRIVATE_BUCKET` | FastGPT | fastgpt-private | Private bucket (dataset files, chat uploads). Created by FastGPT on boot. |
| `STORAGE_DOWNLOAD_URL_MODE` | FastGPT | short-proxy | Downloads are streamed through FastGPT, so the private bucket never needs a public URL. |
| `STORAGE_EXTERNAL_ENDPOINT` | FastGPT | - | Browser reachable S3 endpoint for public bucket assets (plugin logos redirect here). |
| `STORAGE_SECRET_ACCESS_KEY` | FastGPT | (secret) | S3 secret key. |
| `STORAGE_S3_FORCE_PATH_STYLE` | FastGPT | true | Path style bucket URLs (required for RustFS/MinIO). |
| `REDIS_URL` | Redis | - | Private-network connection string for FastGPT and FastGPT Plugin. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated password, passed to redis-server --requirepass by the start command. |
| `POSTGRES_DB` | Postgres | fastgpt | Database name (FastGPT vectors and AI Proxy tables). |
| `DATABASE_URL` | Postgres | - | Private-network connection string (includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (FastGPT runs CREATE EXTENSION vector). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Alias of DATABASE_URL. |
| `MONGO_URL` | MongoDB | - | Private connection string used by FastGPT and FastGPT Plugin. directConnection=true because the replica set member is registered as 127.0.0.1. |
| `WIREDTIGER_CACHE_GB` | MongoDB | 0.25 | WiredTiger cache size. Mongo sizes the cache from host RAM, not the container limit, so it is capped here. Raise on larger plans. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Generated root password (first boot only; changing it later does not change the database). |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root user, created on first boot only. |
| `PORT` | AI Proxy | 3000 | Equals the LISTEN port. Railway's healthcheck probes $PORT. |
| `LISTEN` | AI Proxy | :3000 | Listen address (Go, empty host = dual stack). |
| `SQL_DSN` | AI Proxy | - | Channels, tokens and request logs. Shares the Postgres database with FastGPT's vectors (different tables). |
| `ADMIN_KEY` | AI Proxy | - | Admin key. FastGPT uses it as AIPROXY_API_TOKEN to manage model channels. |
| `RETRY_TIMES` | AI Proxy | 3 | Upstream retry count. |
| `BILLING_ENABLED` | AI Proxy | false | No AI Proxy billing; FastGPT tracks usage itself. |
| `DISABLE_MODEL_CONFIG` | AI Proxy | true | Do not require AI Proxy model configs; FastGPT owns model settings. |
| `LOG_DETAIL_STORAGE_HOURS` | AI Proxy | 1 | Keep request/response detail logs for 1 hour (upstream FastGPT compose value). |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | AI Proxy | true | Alpine (musl) image: lets it resolve *.railway.internal. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgRmFzdEdQVCBzdGFydCBjb21tYW5kIChlbWJlZGRlZCBiYXNlNjQgaW4gc2VyaWFsaXplZC1jb25maWcuanNvbjsgcmVnZW5lcmF0ZSB3aXRoIHNjcmlwdHMvZW5jb2RlLnNoKS4KIyBGYXN0R1BUID49IDQuMTcuMyBjcmVhdGVzIHRoZSByb290IGFjY291bnQgd2l0aCB0aGUgZml4ZWQgcGFzc3dvcmQgMTIzNDU2IChERUZBVUxUX1JPT1RfUFNXIHdhcyByZW1vdmVkKS4KIyBCb290IG9uY2Ugb24gbG9vcGJhY2sgb25seSwgc3dhcCB0aGF0IHBhc3N3b3JkIGZvciAkUk9PVF9QQVNTV09SRCwgc3RvcCwgdGhlbiBzdGFydCBmb3IgcmVhbC4KIyBUaGUgcHVibGljIGRvbWFpbiBhbmQgdGhlIFJhaWx3YXkgaGVhbHRoY2hlY2sgY2FuIG9ubHkgcmVhY2ggdGhlIHNlY29uZCBwcm9jZXNzLCBzbyBhIHJvb3QKIyBhY2NvdW50IHdpdGggdGhlIGZhY3RvcnkgcGFzc3dvcmQgaXMgbmV2ZXIgcmVhY2hhYmxlIGZyb20gb3V0c2lkZS4gRmFpbHMgY2xvc2VkLgpzZXQgLXUKQVBQPS4vcHJvamVjdHMvYXBwL3NlcnZlci5qcwpIRUFQPS0tbWF4LW9sZC1zcGFjZS1zaXplPTQwOTYKIyBzaGEyNTYoIjEyMzQ1NiIpOiB0aGUgd2ViIGNsaWVudCBzZW5kcyBzaGEyNTYocGFzc3dvcmQpIHRvIGxvZ2luQnlQYXNzd29yZC4KREVGQVVMVF9IQVNIPThkOTY5ZWVmNmVjYWQzYzI5YTNhNjI5MjgwZTY4NmNmMGMzZjVkNWE4NmFmZjNjYTEyMDIwYzkyM2FkYzZjOTIKClsgLW4gIiR7Uk9PVF9QQVNTV09SRDotfSIgXSB8fCB7IGVjaG8gIltib290c3RyYXBdIFJPT1RfUEFTU1dPUkQgaXMgZW1wdHk7IHJlZnVzaW5nIHRvIHN0YXJ0IHdpdGggdGhlIGZhY3Rvcnkgcm9vdCBwYXNzd29yZCI7IGV4aXQgMTsgfQoKc3RvcF9ib290c3RyYXAoKSB7CiAga2lsbCAiJFAiIDI+L2Rldi9udWxsCiAgbj0wCiAgd2hpbGUga2lsbCAtMCAiJFAiIDI+L2Rldi9udWxsICYmIFsgIiRuIiAtbHQgMzAgXTsgZG8gc2xlZXAgMTsgbj0kKChuKzEpKTsgZG9uZQogIGtpbGwgLTkgIiRQIiAyPi9kZXYvbnVsbAogIHdhaXQgIiRQIiAyPi9kZXYvbnVsbAp9CgpMT0c9L3RtcC9mYXN0Z3B0LWJvb3RzdHJhcC5sb2cKSE9TVE5BTUU9MTI3LjAuMC4xIFBPUlQ9Mzk5OSBub2RlICRIRUFQICIkQVBQIiA+IiRMT0ciIDI+JjEgJgpQPSQhCmk9MAp1bnRpbCBncmVwIC1xICdTeXN0ZW0gaW5pdGlhbGl6ZWQgc3VjY2Vzc2Z1bGx5JyAiJExPRyI7IGRvCiAgaWYgISBraWxsIC0wICIkUCIgMj4vZGV2L251bGw7IHRoZW4gY2F0ICIkTE9HIjsgZWNobyAiW2Jvb3RzdHJhcF0gRmFzdEdQVCBleGl0ZWQgZHVyaW5nIHRoZSBsb29wYmFjayBpbml0IjsgZXhpdCAxOyBmaQogIGk9JCgoaSsxKSkKICBpZiBbICIkaSIgLWd0IDQ1MCBdOyB0aGVuIGNhdCAiJExPRyI7IGVjaG8gIltib290c3RyYXBdIGxvb3BiYWNrIGluaXQgZGlkIG5vdCBmaW5pc2ggaW4gMTUgbWludXRlcyI7IHN0b3BfYm9vdHN0cmFwOyBleGl0IDE7IGZpCiAgc2xlZXAgMgpkb25lCgpCPWh0dHA6Ly8xMjcuMC4wLjE6Mzk5OS9hcGkvc3VwcG9ydC91c2VyL2FjY291bnQKQz0kKGN1cmwgLXMgLS1tYXgtdGltZSAzMCAiJEIvcHJlTG9naW4/dXNlcm5hbWU9cm9vdCIgfCBzZWQgLW4gJ3MvLioiY29kZSI6IlwoW14iXSpcKSIuKi9cMS9wJykKaWYgWyAteiAiJEMiIF07IHRoZW4gY2F0ICIkTE9HIjsgZWNobyAiW2Jvb3RzdHJhcF0gcHJlTG9naW4gcmV0dXJuZWQgbm8gY29kZSI7IHN0b3BfYm9vdHN0cmFwOyBleGl0IDE7IGZpCmlmIGN1cmwgLXMgLS1tYXgtdGltZSAzMCAtWCBQT1NUIC1IICdDb250ZW50LVR5cGU6IGFwcGxpY2F0aW9uL2pzb24nIFwKICAgICAtZCAie1widXNlcm5hbWVcIjpcInJvb3RcIixcInBhc3N3b3JkXCI6XCIkREVGQVVMVF9IQVNIXCIsXCJjb2RlXCI6XCIkQ1wifSIgXAogICAgICIkQi9sb2dpbkJ5UGFzc3dvcmQiIHwgZ3JlcCAtcSAnImNvZGUiOjIwMCc7IHRoZW4KICBpZiAhIG5vZGUgL2FwcC9zY3JpcHRzL3Jlc2V0LXJvb3QtcGFzc3dvcmQuY2pzICIkUk9PVF9QQVNTV09SRCI7IHRoZW4KICAgIHN0b3BfYm9vdHN0cmFwOyBlY2hvICJbYm9vdHN0cmFwXSByb290IHBhc3N3b3JkIHJlc2V0IGZhaWxlZCI7IGV4aXQgMQogIGZpCiAgZWNobyAiW2Jvb3RzdHJhcF0gcm9vdCBzdGlsbCBoYWQgdGhlIGZhY3RvcnkgcGFzc3dvcmQ7IHJlcGxhY2VkIGl0IHdpdGggUk9PVF9QQVNTV09SRCIKZWxzZQogIGVjaG8gIltib290c3RyYXBdIHJvb3QgYWxyZWFkeSBoYXMgaXRzIG93biBwYXNzd29yZDsgbGVmdCB1bmNoYW5nZWQiCmZpCnN0b3BfYm9vdHN0cmFwCnRhaWwgLW4gNDAgIiRMT0ciCmVjaG8gIltib290c3RyYXBdIHN0YXJ0aW5nIEZhc3RHUFQgb24gJHtIT1NUTkFNRTotMC4wLjAuMH06JHtQT1JUOi0zMDAwfSIKZXhlYyBub2RlICRIRUFQICIkQVBQIgo= | base64 -d > /tmp/fastgpt-boot.sh && exec sh /tmp/fastgpt-boot.sh'`
- **Healthcheck:** `/api/common/system/getInitData`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --save 60 10 --maxmemory-policy noeviction --dir /data --bind :: 0.0.0.0'`
- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*" -c max_connections=200`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `bash -c 'echo IyEvYmluL2Jhc2gKIyBNb25nb0RCIHN0YXJ0IGNvbW1hbmQgKGVtYmVkZGVkIGJhc2U2NCBpbiBzZXJpYWxpemVkLWNvbmZpZy5qc29uOyByZWdlbmVyYXRlIHdpdGggc2NyaXB0cy9lbmNvZGUuc2gpLgojIEZhc3RHUFQgbmVlZHMgYSByZXBsaWNhIHNldCAodHJhbnNhY3Rpb25zICsgY2hhbmdlIHN0cmVhbXMpLiBBdXRoICsgcmVwbFNldCByZXF1aXJlcyBhIGtleWZpbGUuCiMgU2luZ2xlIG1lbWJlciwgaG9zdCAxMjcuMC4wLjE6IGNsaWVudHMgY29ubmVjdCB3aXRoIGRpcmVjdENvbm5lY3Rpb249dHJ1ZSwgc28gdGhlIG1lbWJlciBob3N0CiMgbmV2ZXIgaGFzIHRvIHJlc29sdmUgb3ZlciBSYWlsd2F5IHByaXZhdGUgRE5TIChubyBib290LXRpbWUgRE5TIHJhY2UsIG5vIHJlbmFtZSBicmVha2FnZSkuCnNldCAtdQpvcGVuc3NsIHJhbmQgLWJhc2U2NCA3NTYgPiAvZGF0YS9tb25nb2RiLmtleQpjaG1vZCA0MDAgL2RhdGEvbW9uZ29kYi5rZXkKY2hvd24gOTk5Ojk5OSAvZGF0YS9tb25nb2RiLmtleQoKZG9ja2VyLWVudHJ5cG9pbnQuc2ggbW9uZ29kIC0tcmVwbFNldCByczAgLS1rZXlGaWxlIC9kYXRhL21vbmdvZGIua2V5IC0tYmluZF9pcF9hbGwgLS1pcHY2IFwKICAtLXdpcmVkVGlnZXJDYWNoZVNpemVHQiAiJHtXSVJFRFRJR0VSX0NBQ0hFX0dCOi0wLjI1fSIgJgpQSUQ9JCEKdHJhcCAna2lsbCAtVEVSTSAiJFBJRCIgMj4vZGV2L251bGw7IHdhaXQgIiRQSUQiOyBleGl0IDAnIFRFUk0gSU5UCgpBVVRIPSgtLXF1aWV0IC11ICIkTU9OR09fSU5JVERCX1JPT1RfVVNFUk5BTUUiIC1wICIkTU9OR09fSU5JVERCX1JPT1RfUEFTU1dPUkQiIC0tYXV0aGVudGljYXRpb25EYXRhYmFzZSBhZG1pbikKIyA5NCA9IE5vdFlldEluaXRpYWxpemVkIChpbml0aWF0ZSBub3cpLiA3NiA9IE5vUmVwbGljYXRpb25FbmFibGVkOiB0aGUgaW1hZ2UncyB0ZW1wb3JhcnkgaW5pdGRiCiMgbW9uZ29kIChzdGFydGVkIHdpdGhvdXQgLS1yZXBsU2V0KSBpcyBzdGlsbCB1cCwgc28ga2VlcCB3YWl0aW5nIGZvciB0aGUgcmVhbCBvbmUuCnVudGlsIG1vbmdvICIke0FVVEhbQF19IiAtLWV2YWwgJwogIHZhciBzID0gZGIuYWRtaW5Db21tYW5kKHtyZXBsU2V0R2V0U3RhdHVzOiAxfSk7CiAgaWYgKHMub2sgPT09IDEpIHF1aXQoMCk7CiAgaWYgKHMuY29kZSA9PT0gOTQpIHsKICAgIHZhciByID0gcnMuaW5pdGlhdGUoe19pZDogInJzMCIsIG1lbWJlcnM6IFt7X2lkOiAwLCBob3N0OiAiMTI3LjAuMC4xOjI3MDE3In1dfSk7CiAgICBwcmludGpzb24ocik7CiAgICBxdWl0KHIub2sgPT09IDEgPyAwIDogMSk7CiAgfQogIHF1aXQoMSk7JyA+L2Rldi9udWxsIDI+JjE7IGRvCiAga2lsbCAtMCAiJFBJRCIgMj4vZGV2L251bGwgfHwgeyBlY2hvICJbbW9uZ29dIG1vbmdvZCBleGl0ZWQgYmVmb3JlIHRoZSByZXBsaWNhIHNldCB3YXMgcmVhZHkiOyBleGl0IDE7IH0KICBzbGVlcCAyCmRvbmUKZWNobyAiW21vbmdvXSByZXBsaWNhIHNldCByczAgcmVhZHkiCndhaXQgIiRQSUQiCg== | base64 -d > /tmp/mongo-start.sh && exec bash /tmp/mongo-start.sh'`
- **Volume:** `/data/db`
- **Healthcheck:** `/api/status`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/fastgpt-knowledge-base-workflows)
