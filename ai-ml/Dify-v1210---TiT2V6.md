# Deploy Dify v1.21.0 on Railway

Dify workflows, Classic Knowledge, persistent storage and one-domain login.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/TiT2V6)

## About

Build AI workflows, chatflows and Classic Knowledge applications with Dify Community Edition. This basic template uses one public Gateway and private application, database, queue, vector, plugin, sandbox and storage services.

Wait for all services to start, then open the Gateway URL and immediately complete the one-time administrator setup. Custom domains are optional: Web and API traffic share one origin, without two domains or manual cookie-domain settings. Add your own model-provider credentials in Dify; provider usage is billed separately.

Uploads use persistent SeaweedFS S3-compatible storage. Redis requires authentication, internal keys are generated per deployment, and the scheduler runs periodic jobs. The private HTTP proxy blocks private network destinations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Weaviate | `semitechnologies/weaviate:1.39.13` | Database |
| Gateway | `nginx@sha256:0e52bd054126cdc040b1276c0af347aeb02a41b9cfe305d6094767ac30e97949` | Web service |
| Sandbox | `langgenius/dify-sandbox:0.2.15` | Database |
| Worker | `langgenius/dify-api:1.21.0@sha256:9b695216a19781423c88a1498d9e8350139d510e7ec47e74ffc234d242c6300a` | Worker |
| Api | `langgenius/dify-api:1.21.0@sha256:9b695216a19781423c88a1498d9e8350139d510e7ec47e74ffc234d242c6300a` | Worker |
| Storage | `chrislusf/seaweedfs@sha256:f7a49e3f3972ebed5be2ed4befa4a0c68eb7bdddba6e692d42729ceb545134b8` | Database |
| Scheduler | `langgenius/dify-api:1.21.0@sha256:9b695216a19781423c88a1498d9e8350139d510e7ec47e74ffc234d242c6300a` | Worker |
| SSRF-Proxy | `ubuntu/squid@sha256:6a097f68bae708cedbabd6188d68c7e2e7a38cedd05a176e1cc0ba29e3bbe029` | Worker |
| plugin-daemon | `langgenius/dify-plugin-daemon:0.6.17-local@sha256:3dab8af5bfe6182f7f79b96e7014ba34b0f7814ddc134247b85aa37a7a24d57f` | Database |
| Postgres | `postgres:15-alpine` | Database |
| Redis | `redis:6-alpine` | Database |
| Web | `langgenius/dify-web:1.21.0@sha256:43a5d1243e7aa8e15b0e4dab0b7d4ad8fafb12b0da604bd1e306371de52aa8d0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Weaviate | 8080 | - |
| `CLUSTER_HOSTNAME` | Weaviate | node1 | - |
| `DISABLE_TELEMETRY` | Weaviate | true | - |
| `QUERY_DEFAULTS_LIMIT` | Weaviate | 25 | - |
| `PERSISTENCE_DATA_PATH` | Weaviate | /var/lib/weaviate | - |
| `DEFAULT_VECTORIZER_MODULE` | Weaviate | none | - |
| `AUTHENTICATION_APIKEY_ENABLED` | Weaviate | true | - |
| `AUTHORIZATION_ADMINLIST_ENABLED` | Weaviate | true | - |
| `AUTHENTICATION_ANONYMOUS_ACCESS_ENABLED` | Weaviate | false | - |
| `PORT` | Gateway | 8080 | - |
| `START_SCRIPT_BASE64` | Gateway | c2V0IC1ldQpyZXNvbHZlcj0kKGF3ayAnL15uYW1lc2VydmVyLyB7cHJpbnQgJDI7IGV4aXR9JyAvZXRjL3Jlc29sdi5jb25mKQpjYXNlICIkcmVzb2x2ZXIiIGluICo6KikgcmVzb2x2ZXI9IlskcmVzb2x2ZXJdIjs7IGVzYWMKcHJpbnRmICdyZXNvbHZlciAlcyB2YWxpZD0xMHM7XG4nICIkcmVzb2x2ZXIiID4gL2V0Yy9uZ2lueC9jb25mLmQvZGVmYXVsdC5jb25mCnByaW50ZiAnJXMnICIkTkdJTlhfQ09ORklHIiA+PiAvZXRjL25naW54L2NvbmYuZC9kZWZhdWx0LmNvbmYKZXhlYyBuZ2lueCAtZyAnZGFlbW9uIG9mZjsnCg== | - |
| `PORT` | Sandbox | 8194 | - |
| `API_KEY` | Sandbox | (secret) | - |
| `GIN_MODE` | Sandbox | release | - |
| `SANDBOX_PORT` | Sandbox | 8194 | - |
| `ENABLE_NETWORK` | Sandbox | true | - |
| `WORKER_TIMEOUT` | Sandbox | 15 | - |
| `SANDBOX_API_KEY` | Sandbox | (secret) | - |
| `SANDBOX_GIN_MODE` | Sandbox | release | - |
| `SANDBOX_ENABLE_NETWORK` | Sandbox | true | - |
| `SANDBOX_WORKER_TIMEOUT` | Sandbox | 15 | - |
| `MODE` | Worker | worker | - |
| `PORT` | Worker | 5001 | - |
| `S3_REGION` | Worker | auto | - |
| `SECRET_KEY` | Worker | (secret) | - |
| `DB_PASSWORD` | Worker | (secret) | - |
| `DB_USERNAME` | Worker | (secret) | - |
| `STORAGE_TYPE` | Worker | s3 | - |
| `VECTOR_STORE` | Worker | weaviate | - |
| `S3_SECRET_KEY` | Worker | (secret) | - |
| `REDIS_PASSWORD` | Worker | (secret) | - |
| `REDIS_USERNAME` | Worker | (secret) | - |
| `OPENAPI_ENABLED` | Worker | false | Preserve the previous default for the personal-access-token OpenAPI. |
| `OPS_TRACE_QUEUE` | Worker | ops_trace_v2 | - |
| `WEAVIATE_API_KEY` | Worker | (secret) | - |
| `ENABLE_EVALUATION` | Worker | false | - |
| `MIGRATION_ENABLED` | Worker | false | - |
| `OPENAPI_MCP_ENABLED` | Worker | false | - |
| `DIFY_BUILDER_ENABLED` | Worker | false | - |
| `CODE_EXECUTION_API_KEY` | Worker | (secret) | - |
| `EXTERNAL_AGENTS_ENABLED` | Worker | false | - |
| `INNER_API_KEY_FOR_PLUGIN` | Worker | (secret) | - |
| `CONSOLE_END_USER_AUTH_ENABLED` | Worker | false | - |
| `ENABLE_DIFY_BUILDER_RECONCILER` | Worker | false | - |
| `KNOWLEDGE_AGENT_ACCESS_ENABLED` | Worker | false | - |
| `WEBAPP_ACCOUNT_PASSPORT_ENABLED` | Worker | false | - |
| `MODE` | Api | api | - |
| `PORT` | Api | 5001 | - |
| `REDIS_DB` | Api | 0 | - |
| `LOG_LEVEL` | Api | INFO | - |
| `MAIL_TYPE` | Api | - | smtp or resend |
| `S3_REGION` | Api | auto | - |
| `SMTP_PORT` | Api | - | 465 |
| `SECRET_KEY` | Api | (secret) | - |
| `DB_PASSWORD` | Api | (secret) | - |
| `DB_USERNAME` | Api | (secret) | - |
| `SMTP_SERVER` | Api | - | smtp.gmail.com |
| `SMTP_USE_TLS` | Api | true | - |
| `STORAGE_TYPE` | Api | s3 | - |
| `VECTOR_STORE` | Api | weaviate | - |
| `INIT_PASSWORD` | Api | (secret) | - |
| `S3_SECRET_KEY` | Api | (secret) | - |
| `SMTP_PASSWORD` | Api | (secret) | - |
| `SMTP_USERNAME` | Api | (secret) | - |
| `REDIS_PASSWORD` | Api | (secret) | - |
| `REDIS_USERNAME` | Api | (secret) | - |
| `OPENAPI_ENABLED` | Api | false | Preserve the previous default for the personal-access-token OpenAPI. |
| `OPS_TRACE_QUEUE` | Api | ops_trace_v2 | - |
| `WEAVIATE_API_KEY` | Api | (secret) | - |
| `ENABLE_EVALUATION` | Api | false | - |
| `MIGRATION_ENABLED` | Api | true | - |
| `MARKETPLACE_API_URL` | Api | https://marketplace.dify.ai | - |
| `MARKETPLACE_ENABLED` | Api | true | - |
| `OPENAPI_MCP_ENABLED` | Api | false | - |
| `DIFY_BUILDER_ENABLED` | Api | false | - |
| `CODE_EXECUTION_API_KEY` | Api | (secret) | - |
| `SMTP_OPPORTUNISTIC_TLS` | Api | false | - |
| `UPLOAD_FILE_SIZE_LIMIT` | Api | 15 | - |
| `EXTERNAL_AGENTS_ENABLED` | Api | false | - |
| `UPLOAD_FILE_BATCH_LIMIT` | Api | 5 | - |
| `INNER_API_KEY_FOR_PLUGIN` | Api | (secret) | - |
| `PLUGIN_REMOTE_INSTALL_HOST` | Api | 127.0.0.1 | - |
| `PLUGIN_REMOTE_INSTALL_PORT` | Api | 5003 | - |
| `HTTP_REQUEST_NODE_SSL_VERIFY` | Api | true | - |
| `UPLOAD_AUDIO_FILE_SIZE_LIMIT` | Api | 50 | - |
| `UPLOAD_IMAGE_FILE_SIZE_LIMIT` | Api | 10 | - |
| `UPLOAD_VIDEO_FILE_SIZE_LIMIT` | Api | 100 | - |
| `CONSOLE_END_USER_AUTH_ENABLED` | Api | false | - |
| `ENABLE_DIFY_BUILDER_RECONCILER` | Api | false | - |
| `KNOWLEDGE_AGENT_ACCESS_ENABLED` | Api | false | - |
| `WEBAPP_ACCOUNT_PASSPORT_ENABLED` | Api | false | - |
| `RESPECT_XFORWARD_HEADERS_ENABLED` | Api | true | - |
| `MINIO_BUCKET` | Storage | difyai | - |
| `MINIO_ROOT_USER` | Storage | (secret) | - |
| `MINIO_PRIVATE_PORT` | Storage | 9000 | - |
| `MINIO_ROOT_PASSWORD` | Storage | (secret) | - |
| `AWS_SECRET_ACCESS_KEY` | Storage | (secret) | - |
| `MODE` | Scheduler | beat | - |
| `SECRET_KEY` | Scheduler | (secret) | - |
| `DB_PASSWORD` | Scheduler | (secret) | - |
| `DB_USERNAME` | Scheduler | (secret) | - |
| `S3_SECRET_KEY` | Scheduler | (secret) | - |
| `REDIS_PASSWORD` | Scheduler | (secret) | - |
| `REDIS_USERNAME` | Scheduler | (secret) | - |
| `OPENAPI_ENABLED` | Scheduler | false | Preserve the previous default for the personal-access-token OpenAPI. |
| `OPS_TRACE_QUEUE` | Scheduler | ops_trace_v2 | - |
| `WEAVIATE_API_KEY` | Scheduler | (secret) | - |
| `ENABLE_EVALUATION` | Scheduler | false | - |
| `MIGRATION_ENABLED` | Scheduler | false | - |
| `OPENAPI_MCP_ENABLED` | Scheduler | false | - |
| `DIFY_BUILDER_ENABLED` | Scheduler | false | - |
| `CODE_EXECUTION_API_KEY` | Scheduler | (secret) | - |
| `EXTERNAL_AGENTS_ENABLED` | Scheduler | false | - |
| `INNER_API_KEY_FOR_PLUGIN` | Scheduler | (secret) | - |
| `CONSOLE_END_USER_AUTH_ENABLED` | Scheduler | false | - |
| `ENABLE_DIFY_BUILDER_RECONCILER` | Scheduler | false | - |
| `KNOWLEDGE_AGENT_ACCESS_ENABLED` | Scheduler | false | - |
| `WEBAPP_ACCOUNT_PASSPORT_ENABLED` | Scheduler | false | - |
| `SQUID_CONFIG` | SSRF-Proxy | http_port [::]:3128
acl localnet src all
acl Safe_ports port 80 443 8080 8443
acl SSL_ports port 443 8443
acl CONNECT method CONNECT
acl private_dst dst 0.0.0.0/8 10.0.0.0/8 100.64.0.0/10 127.0.0.0/8 169.254.0.0/16 172.16.0.0/12 192.168.0.0/16 ::1/128 fc00::/7 fe80::/10
http_access deny !Safe_ports
http_access deny CONNECT !SSL_ports
http_access deny private_dst
http_access allow localnet
http_access deny all
cache deny all
access_log stdio:/tmp/squid-access.pipe
cache_log /dev/stderr
pid_filename /tmp/squid.pid
coredump_dir /tmp
pinger_enable off
 | - |
| `GIN_MODE` | plugin-daemon | release | - |
| `PLATFORM` | plugin-daemon | local | - |
| `DB_DATABASE` | plugin-daemon | dify_plugin | - |
| `DB_PASSWORD` | plugin-daemon | (secret) | - |
| `DB_USERNAME` | plugin-daemon | (secret) | - |
| `SERVER_PORT` | plugin-daemon | 5002 | - |
| `PPROF_ENABLED` | plugin-daemon | false | - |
| `REDIS_PASSWORD` | plugin-daemon | (secret) | - |
| `ROUTINE_POOL_SIZE` | plugin-daemon | 1024 | - |
| `DIFY_INNER_API_KEY` | plugin-daemon | (secret) | - |
| `PLUGIN_STORAGE_TYPE` | plugin-daemon | local | - |
| `PLUGIN_WORKING_PATH` | plugin-daemon | cwd | - |
| `PLUGIN_INSTALLED_PATH` | plugin-daemon | plugin | - |
| `PLUGIN_WEBHOOK_ENABLED` | plugin-daemon | true | - |
| `MAX_PLUGIN_PACKAGE_SIZE` | plugin-daemon | 52428800 | - |
| `PYTHON_ENV_INIT_TIMEOUT` | plugin-daemon | 120 | - |
| `PERSISTENCE_STORAGE_PATH` | plugin-daemon | persistence | - |
| `FORCE_VERIFYING_SIGNATURE` | plugin-daemon | true | - |
| `PLUGIN_STORAGE_LOCAL_ROOT` | plugin-daemon | ./storage | - |
| `PERSISTENCE_STORAGE_MAX_SIZE` | plugin-daemon | 104857600 | - |
| `PLUGIN_REMOTE_INSTALLING_HOST` | plugin-daemon | 0.0.0.0 | - |
| `PLUGIN_REMOTE_INSTALLING_PORT` | plugin-daemon | 5003 | - |
| `PLUGIN_REMOTE_INSTALLING_ENABLED` | plugin-daemon | false | - |
| `DIFY_PLUGIN_SERVERLESS_CONNECTOR_URL` | plugin-daemon | http://127.0.0.1:5004 | - |
| `DIFY_INVOCATION_CONNECTION_IDLE_TIMEOUT` | plugin-daemon | 120 | - |
| `DIFY_PLUGIN_SERVERLESS_CONNECTOR_API_KEY` | plugin-daemon | (secret) | - |
| `POSTGRES_DB` | Postgres | dify | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `PGPORT_PRIVATE` | Postgres | 5432 | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `REDISUSER` | Redis | default | - |
| `REDIS_PASSWORD` | Redis | (secret) | - |
| `REDISPORT_PRIVATE` | Redis | 6379 | - |
| `PORT` | Web | 3000 | - |
| `HOSTNAME` | Web | :: | - |
| `MARKETPLACE_URL` | Web | https://marketplace.dify.ai | - |
| `LOOP_NODE_MAX_COUNT` | Web | 100 | - |
| `MARKETPLACE_API_URL` | Web | https://marketplace.dify.ai | - |
| `NEXT_PUBLIC_COOKIE_DOMAIN` | Web | 1 | - |
| `NEXT_PUBLIC_MAX_TOOLS_NUM` | Web | 10 | - |
| `NEXT_PUBLIC_ENABLE_HITL_IM` | Web | false | IM approval callbacks are outside this template’s supported configuration. |
| `NEXT_PUBLIC_ENABLE_AGENT_V2` | Web | false | - |
| `NEXT_PUBLIC_MAX_PARALLEL_LIMIT` | Web | 10 | - |

## Configuration

- **Volume:** `/var/lib/weaviate`
- **Start command:** `/bin/sh -c 'echo $START_SCRIPT_BASE64 | base64 -d > /tmp/start.sh; exec sh /tmp/start.sh'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/dependencies`
- **Start command:** `/usr/bin/weed mini -dir=/data -ip=127.0.0.1 -ip.bind=0.0.0.0 -s3.port=9000 -master.telemetry=false -s3.port.iceberg=0 -s3.port.lance=0`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'printf "%s" "$SQUID_CONFIG" > /etc/squid/squid.conf; mkfifo -m 0660 /tmp/squid-access.pipe && chown proxy:proxy /tmp/squid-access.pipe || exit 1; cat /tmp/squid-access.pipe & exec squid -N -f /etc/squid/squid.conf'`
- **TCP Proxies:** 5003
- **Volume:** `/app/storage`
- **Start command:** `/bin/sh -c "unset PGPORT; docker-entrypoint.sh postgres --port=5432"`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'exec redis-server --bind :: 0.0.0.0 --requirepass "$REDIS_PASSWORD" --appendonly yes'`
- **Healthcheck:** `/`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/TiT2V6)
