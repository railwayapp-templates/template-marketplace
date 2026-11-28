# Deploy Unstract (LLM Document Extraction) on Railway

LLM document extraction: Prompt Studio, ETL and APIs, Docker runner free

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/unstract-llm-document-extraction)

## About

Unstract is an open source platform that turns unstructured documents (PDFs, scans, emails, images) into structured JSON with LLMs. You design extraction prompts in Prompt Studio, then run them as ETL pipelines between your storage and databases or as REST API deployments.

This template runs the official Unstract v0.204.0 images as 13 services: a Caddy gateway on one public domain (web app and API on the same origin, replacing upstream's Traefik), the web frontend, the Django backend, the platform and X2Text services, three worker services that run every Postgres queue consumer from the upstream compose file, and pgvector Postgres, Redis, RabbitMQ, MinIO and Qdrant on the private network. The built in login uses a generated password instead of the fixed `unstract`/`unstract` default, there is no self signup, and every internal secret (Django, Fernet encryption key, worker API key, database, Redis, RabbitMQ, MinIO, Qdrant) is generated per deploy.

Requires the Hobby or Pro plan: the stack is 13 services, and Trial projects are limited to 5.

Not included: upstream's Docker based tool runner, which starts containers through the host Docker socket and cannot run on Railway. Prompt Studio projects, exported tools, ETL pipelines and API deployments do not need it (since v0.200 they run inside the workers). The two registry tools that still need it, Classifier and Text Extractor, are hidden.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MinIO | `unstract/minio:RELEASE.2026-09-22T19-25-18Z` | Database |
| Unstract | `caddy:2.11.8-alpine` | Web service |
| Backend | `unstract/backend:v0.204.0` | Worker |
| Worker Pipeline | `unstract/worker-unified:v0.204.0` | Worker |
| Platform Service | `unstract/platform-service:v0.204.0` | Worker |
| Qdrant | `qdrant/qdrant:v1.16.1` | Database |
| Postgres | `pgvector/pgvector:0.8.2-pg17` | Database |
| X2Text Service | `unstract/x2text-service:v0.204.0` | Worker |
| Redis | `redis:7.4.6-alpine` | Database |
| Worker Executor | `unstract/worker-unified:v0.204.0` | Worker |
| RabbitMQ | `rabbitmq:4.1.0-management` | Database |
| Frontend | `unstract/frontend:v0.204.0` | Worker |
| Worker Background | `unstract/worker-unified:v0.204.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | MinIO | 9000 | S3 API port. Railway's healthcheck probes $PORT. |
| `MINIO_ROOT_USER` | MinIO | (secret) | MinIO root user (the S3 access key the Unstract services use). |
| `MINIO_ROOT_PASSWORD` | MinIO | (secret) | Generated MinIO root password (the S3 secret key). |
| `PORT` | Unstract | 8080 | Gateway listen port; Railway's healthcheck and the public domain target it. |
| `BACKEND_UPSTREAM` | Unstract | - | Private address of the backend (/api/v1, /deployment, /public). |
| `FRONTEND_UPSTREAM` | Unstract | - | Private address of the web frontend (everything else). |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Unstract | true | Lets the Alpine based Caddy image resolve *.railway.internal names. |
| `PORT` | Backend | 8000 | Backend listen port (gunicorn binds 0.0.0.0:8000 in the upstream entrypoint). Railway's healthcheck probes $PORT. |
| `DB_HOST` | Backend | - | Postgres private hostname. |
| `DB_NAME` | Backend | - | Postgres database. |
| `DB_PORT` | Backend | 5432 | Postgres port. |
| `DB_USER` | Backend | (secret) | Postgres user. |
| `DB_SCHEMA` | Backend | unstract | Schema for Unstract tables. The start command creates it (upstream does this in an initdb script). |
| `REDIS_HOST` | Backend | - | Redis private hostname. |
| `REDIS_PORT` | Backend | 6379 | Redis port. |
| `REDIS_USER` | Backend | (secret) | Redis ACL user (built-in default user). |
| `DB_PASSWORD` | Backend | (secret) | Postgres password. |
| `PATH_PREFIX` | Backend | api/v1 | API path prefix. The gateway routes /api/v1 to the backend, so keep it. |
| `X2TEXT_HOST` | Backend | - | X2Text Service private URL (port below). |
| `X2TEXT_PORT` | Backend | 3004 | X2Text Service port. |
| `LOG_TRANSPORT` | Backend | redis | Execution log transport. Must be redis on every publisher: the stack has no Celery log consumer (upstream compose sets it the same way). |
| `ENCRYPTION_KEY` | Backend | - | Fernet key (32 url-safe base64 bytes) that encrypts adapter and connector credentials in Postgres. Shared with Platform Service. Never change it after adding adapters, or stored credentials become unreadable. |
| `REDIS_PASSWORD` | Backend | (secret) | Redis password. |
| `APPLICATION_NAME` | Backend | unstract-backend | Postgres application_name and log label. |
| `LOGS_BATCH_LIMIT` | Backend | 30 | Log rows per batch insert. |
| `DEFAULT_LOG_LEVEL` | Backend | INFO | Backend log level. |
| `DJANGO_SECRET_KEY` | Backend | (secret) | Django secret key (signs sessions and CSRF tokens). Generated. |
| `INDEXING_FLAG_TTL` | Backend | 1800 | Re-index guard TTL (required by backend settings). |
| `CELERY_BROKER_PASS` | Backend | - | RabbitMQ password. |
| `CELERY_BROKER_USER` | Backend | (secret) | RabbitMQ user. |
| `CSRF_COOKIE_SECURE` | Backend | True | CSRF cookie is HTTPS only. |
| `ENABLE_LOG_HISTORY` | Backend | True | Keep workflow execution logs. |
| `SESSION_COOKIE_AGE` | Backend | 86400 | Session lifetime in seconds. |
| `SYSTEM_ADMIN_EMAIL` | Backend | admin@unstract.local | Required by backend settings. |
| `WEB_APP_ORIGIN_URL` | Backend | - | Public origin of the web app (the Unstract gateway). Used for CORS, CSRF trusted origins and the post-login redirect. Change it if you add a custom domain. |
| `NOTIFICATION_TIMEOUT` | Backend | 5 | Webhook notification timeout in seconds. |
| `DEFAULT_AUTH_PASSWORD` | Backend | (secret) | Password of the built-in login. Generated, replacing upstream's fixed unstract/unstract default. Read it from this variable to sign in. |
| `DEFAULT_AUTH_USERNAME` | Backend | (secret) | Username of the single built-in login (the OSS build has no signup). |
| `PLATFORM_SERVICE_HOST` | Backend | - | Platform Service private URL (port below). |
| `PLATFORM_SERVICE_PORT` | Backend | 3001 | Platform Service port. |
| `SESSION_COOKIE_SECURE` | Backend | True | Session cookie is HTTPS only (Railway domains are HTTPS). |
| `SYSTEM_ADMIN_PASSWORD` | Backend | (secret) | Required by backend settings. Generated, replacing upstream's fixed admin/admin. |
| `SYSTEM_ADMIN_USERNAME` | Backend | (secret) | Required by backend settings (upstream sample.env). Not a login for the web UI. |
| `CELERY_BROKER_BASE_URL` | Backend | - | RabbitMQ AMQP URL (credentials are added from the two variables below). |
| `DJANGO_APP_BACKEND_URL` | Backend | - | Public URL the backend advertises (same origin as the web app behind the gateway). |
| `DJANGO_SETTINGS_MODULE` | Backend | backend.settings.dev | Settings module the published image runs (upstream backend/sample.env). DEBUG stays off unless DJANGO_DEBUG is set. |
| `FLIPT_SERVICE_AVAILABLE` | Backend | False | No Flipt feature flag server in this template (upstream sample default). |
| `PROMPT_STUDIO_FILE_PATH` | Backend | /app/prompt-studio-data | Legacy local Prompt Studio path, only read when migrating old files. Live files go to MinIO. |
| `API_EXECUTION_DIR_PREFIX` | Backend | unstract/api | API deployment files in the MinIO bucket. |
| `INTERNAL_SERVICE_API_KEY` | Backend | (secret) | Shared key the workers send as X-API-Key on /internal calls to the backend. Generated (upstream ships dev-internal-key-123). |
| `PERMANENT_REMOTE_STORAGE` | Backend | - | Object storage (MinIO service, bucket created by the backend start command). |
| `STRUCTURE_TOOL_IMAGE_TAG` | Backend | 0.0.101 | Required by backend settings. |
| `STRUCTURE_TOOL_IMAGE_URL` | Backend | docker:unstract/tool-structure:0.0.101 | Required by backend settings. Exported Prompt Studio projects are tagged with this image name; since v0.200 the workers run them in process instead of starting this container. |
| `TEMPORARY_REMOTE_STORAGE` | Backend | - | Object storage (MinIO service, bucket created by the backend start command). |
| `MAX_PARALLEL_FILE_BATCHES` | Backend | 1 | Parallel file batches per execution (upstream default). |
| `STRUCTURE_TOOL_IMAGE_NAME` | Backend | unstract/tool-structure | Image name the workers match to route a workflow to the in-process structure tool. |
| `TOOL_REGISTRY_CONFIG_PATH` | Backend | /data/tool_registry_config | Public Docker tool registry. Left pointing at an empty path on purpose: the registry tools (Classifier, Text Extractor) need the Docker based runner, which Railway cannot run, so they are hidden. |
| `AGENT_KV_STORAGE_DIR_PREFIX` | Backend | unstract/agent_kv | Agent KV files in the MinIO bucket. |
| `API_FILE_STORAGE_CREDENTIALS` | Backend | (secret) | Object storage (MinIO service, bucket created by the backend start command). |
| `PG_SCHEDULER_ADOPT_PERIODICS` | Backend | true | Moves the dashboard metrics periodics onto the Postgres scheduler (there is no Celery Beat; upstream compose sets it the same way). |
| `LOG_HISTORY_CONSUMER_INTERVAL` | Backend | 30 | Log history consumer interval in seconds. |
| `WORKFLOW_EXECUTION_DIR_PREFIX` | Backend | unstract/execution | Workflow execution files in the MinIO bucket. |
| `LOGS_EXPIRATION_TIME_IN_SECOND` | Backend | 86400 | Log expiry. |
| `REMOTE_PROMPT_STUDIO_FILE_PATH` | Backend | unstract/prompt-studio-data | Prompt Studio files in the MinIO bucket. |
| `AGENT_KV_FILE_STORAGE_CREDENTIALS` | Backend | (secret) | Object storage (MinIO service, bucket created by the backend start command). |
| `TOOL_REGISTRY_STORAGE_CREDENTIALS` | Backend | (secret) | Storage for the tool registry files. |
| `HITL_FILES_FILE_STORAGE_CREDENTIALS` | Backend | (secret) | Object storage for human in the loop files (MinIO). |
| `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION` | Backend | python | Upstream sample setting. |
| `WORKFLOW_EXECUTION_FILE_STORAGE_CREDENTIALS` | Backend | (secret) | Object storage (MinIO service, bucket created by the backend start command). |
| `DB_HOST` | Worker Pipeline | - | Postgres host (PG queue + Celery result tables). |
| `DB_NAME` | Worker Pipeline | - | Postgres database. |
| `DB_PORT` | Worker Pipeline | 5432 | Postgres port. |
| `DB_USER` | Worker Pipeline | (secret) | Postgres user. |
| `REDIS_DB` | Worker Pipeline | 0 | Redis database. |
| `DB_SCHEMA` | Worker Pipeline | - | Unstract schema. |
| `LOG_LEVEL` | Worker Pipeline | INFO | Worker log level. |
| `REDIS_HOST` | Worker Pipeline | - | Redis host. |
| `REDIS_PORT` | Worker Pipeline | 6379 | Redis port. |
| `REDIS_USER` | Worker Pipeline | (secret) | Redis user. |
| `DB_PASSWORD` | Worker Pipeline | (secret) | Postgres password. |
| `X2TEXT_HOST` | Worker Pipeline | - | X2Text Service private URL. |
| `X2TEXT_PORT` | Worker Pipeline | 3004 | X2Text Service port. |
| `DATABASE_URL` | Worker Pipeline | - | Postgres connection string. |
| `CACHE_REDIS_DB` | Worker Pipeline | 0 | Cache Redis database. |
| `REDIS_PASSWORD` | Worker Pipeline | (secret) | Redis password. |
| `CACHE_REDIS_HOST` | Worker Pipeline | - | Cache Redis host. |
| `CACHE_REDIS_PORT` | Worker Pipeline | 6379 | Cache Redis port. |
| `DEFAULT_LOG_LEVEL` | Worker Pipeline | INFO | Worker log level. |
| `CELERY_BROKER_PASS` | Worker Pipeline | - | RabbitMQ password. |
| `CELERY_BROKER_USER` | Worker Pipeline | (secret) | RabbitMQ user. |
| `ENABLE_LOG_HISTORY` | Worker Pipeline | true | Keep workflow execution logs. |
| `CACHE_REDIS_ENABLED` | Worker Pipeline | true | Worker cache in Redis. |
| `CACHE_REDIS_PASSWORD` | Worker Pipeline | (secret) | Cache Redis password. |
| `CACHE_REDIS_USERNAME` | Worker Pipeline | (secret) | Cache Redis user. |
| `INTERNAL_API_BASE_URL` | Worker Pipeline | - | Backend internal API used by the workers. |
| `PLATFORM_SERVICE_HOST` | Worker Pipeline | - | Platform Service private URL. |
| `PLATFORM_SERVICE_PORT` | Worker Pipeline | 3001 | Platform Service port. |
| `UNSTRACT_WORKER_GROUP` | Worker Pipeline | pipeline | Runs the orchestrator (API + general), file processing, callback and scheduler consumers. |
| `CELERY_BROKER_BASE_URL` | Worker Pipeline | - | RabbitMQ URL (the worker config refuses to start without a broker). |
| `DJANGO_APP_BACKEND_URL` | Worker Pipeline | - | Backend private URL (workers wait for its /health before starting). |
| `LOG_HISTORY_QUEUE_NAME` | Worker Pipeline | log_history_queue | Redis list for log history. |
| `EXECUTOR_RESULT_TIMEOUT` | Worker Pipeline | 3600 | Seconds a caller waits for an executor result. |
| `FLIPT_SERVICE_AVAILABLE` | Worker Pipeline | False | No Flipt server in this template. |
| `PG_FILEPROC_CONCURRENCY` | Worker Pipeline | 2 | File processing child processes (upstream compose uses 4). |
| `API_EXECUTION_DIR_PREFIX` | Worker Pipeline | unstract/api | API deployment files in MinIO. |
| `CELERY_BACKEND_DB_SCHEMA` | Worker Pipeline | public | Schema for Celery result tables (upstream default). |
| `EXECUTOR_TASK_TIME_LIMIT` | Worker Pipeline | 3600 | Executor hard limit per task in seconds. |
| `INTERNAL_SERVICE_API_KEY` | Worker Pipeline | (secret) | Shared internal API key. |
| `PERMANENT_REMOTE_STORAGE` | Worker Pipeline | - | Object storage (MinIO). |
| `TEMPORARY_REMOTE_STORAGE` | Worker Pipeline | - | Object storage (MinIO). |
| `STRUCTURE_TOOL_IMAGE_NAME` | Worker Pipeline | - | Workflows whose tool has this image name run the structure tool in process (no container runtime). |
| `TOOL_REGISTRY_CONFIG_PATH` | Worker Pipeline | /data/tool_registry_config | Empty on purpose: Docker registry tools need the runner, which Railway cannot run. |
| `AGENT_KV_STORAGE_DIR_PREFIX` | Worker Pipeline | unstract/agent_kv | Agent KV files in MinIO. |
| `API_FILE_STORAGE_CREDENTIALS` | Worker Pipeline | (secret) | Object storage (MinIO). |
| `WORKFLOW_EXECUTION_DIR_PREFIX` | Worker Pipeline | unstract/execution | Workflow execution files in MinIO. |
| `REMOTE_PROMPT_STUDIO_FILE_PATH` | Worker Pipeline | unstract/prompt-studio-data | Prompt Studio files in MinIO. |
| `AGENT_KV_FILE_STORAGE_CREDENTIALS` | Worker Pipeline | (secret) | Object storage (MinIO). |
| `TOOL_REGISTRY_STORAGE_CREDENTIALS` | Worker Pipeline | (secret) | Storage for the tool registry files. |
| `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION` | Worker Pipeline | python | Upstream sample setting. |
| `WORKFLOW_EXECUTION_FILE_STORAGE_CREDENTIALS` | Worker Pipeline | (secret) | Object storage (MinIO). |
| `PORT` | Platform Service | 3001 | Listen port (gunicorn binds 0.0.0.0:3001 in the image CMD). Railway's healthcheck probes $PORT. |
| `DB_SCHEMA` | Platform Service | - | Unstract schema. |
| `LOG_LEVEL` | Platform Service | INFO | Log level. |
| `PG_BE_HOST` | Platform Service | - | Postgres host. |
| `PG_BE_PORT` | Platform Service | 5432 | Postgres port. |
| `REDIS_HOST` | Platform Service | - | Redis host. |
| `REDIS_PORT` | Platform Service | 6379 | Redis port. |
| `ENCRYPTION_KEY` | Platform Service | - | Same Fernet key as the backend (decrypts adapter credentials for the workers). |
| `PG_BE_DATABASE` | Platform Service | - | Postgres database. |
| `PG_BE_PASSWORD` | Platform Service | (secret) | Postgres password. |
| `PG_BE_USERNAME` | Platform Service | (secret) | Postgres user. |
| `REDIS_PASSWORD` | Platform Service | (secret) | Redis password. |
| `REDIS_USERNAME` | Platform Service | (secret) | Redis user. |
| `APPLICATION_NAME` | Platform Service | unstract-platform-service | Postgres application_name. |
| `FLIPT_SERVICE_AVAILABLE` | Platform Service | False | No Flipt server in this template. |
| `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION` | Platform Service | python | Upstream sample setting. |
| `PORT` | Qdrant | 6333 | HTTP port. Railway's healthcheck probes $PORT. |
| `QDRANT__SERVICE__HOST` | Qdrant | :: | Bind address (dual stack) for Railway's private network and healthcheck. |
| `QDRANT__SERVICE__API_KEY` | Qdrant | (secret) | API key. Paste it into the Qdrant vector DB adapter in Unstract together with the URL http://qdrant.railway.internal:6333. |
| `QDRANT__SERVICE__HTTP_PORT` | Qdrant | 6333 | HTTP port. |
| `QDRANT__STORAGE__STORAGE_PATH` | Qdrant | /qdrant/storage | Collections live on the volume. |
| `POSTGRES_DB` | Postgres | unstract_db | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `PORT` | X2Text Service | 3004 | Listen port (gunicorn binds 0.0.0.0:3004 in the image CMD). Railway's healthcheck probes $PORT. |
| `DB_HOST` | X2Text Service | - | Postgres host (platform key lookups). |
| `DB_NAME` | X2Text Service | - | Postgres database. |
| `DB_PORT` | X2Text Service | 5432 | Postgres port. |
| `DB_SCHEMA` | X2Text Service | - | Unstract schema. |
| `DB_PASSWORD` | X2Text Service | (secret) | Postgres password. |
| `DB_USERNAME` | X2Text Service | (secret) | Postgres user. |
| `API_URL_PREFIX` | X2Text Service | /api/v1 | Route prefix (health is /api/v1/x2text/health). |
| `BACKEND_HEALTH_URL` | X2Text Service | - | X2Text waits for this before booting: it creates its audit table in the unstract schema, which only exists after the backend's migrations. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password (passed to --requirepass by the start command). |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Redis | true | Alpine image on Railway's private network. |
| `DB_HOST` | Worker Executor | - | Postgres host (PG queue + Celery result tables). |
| `DB_NAME` | Worker Executor | - | Postgres database. |
| `DB_PORT` | Worker Executor | 5432 | Postgres port. |
| `DB_USER` | Worker Executor | (secret) | Postgres user. |
| `REDIS_DB` | Worker Executor | 0 | Redis database. |
| `DB_SCHEMA` | Worker Executor | - | Unstract schema. |
| `LOG_LEVEL` | Worker Executor | INFO | Worker log level. |
| `REDIS_HOST` | Worker Executor | - | Redis host. |
| `REDIS_PORT` | Worker Executor | 6379 | Redis port. |
| `REDIS_USER` | Worker Executor | (secret) | Redis user. |
| `DB_PASSWORD` | Worker Executor | (secret) | Postgres password. |
| `X2TEXT_HOST` | Worker Executor | - | X2Text Service private URL. |
| `X2TEXT_PORT` | Worker Executor | 3004 | X2Text Service port. |
| `DATABASE_URL` | Worker Executor | - | Postgres connection string. |
| `CACHE_REDIS_DB` | Worker Executor | 0 | Cache Redis database. |
| `REDIS_PASSWORD` | Worker Executor | (secret) | Redis password. |
| `CACHE_REDIS_HOST` | Worker Executor | - | Cache Redis host. |
| `CACHE_REDIS_PORT` | Worker Executor | 6379 | Cache Redis port. |
| `DEFAULT_LOG_LEVEL` | Worker Executor | INFO | Worker log level. |
| `CELERY_BROKER_PASS` | Worker Executor | - | RabbitMQ password. |
| `CELERY_BROKER_USER` | Worker Executor | (secret) | RabbitMQ user. |
| `ENABLE_LOG_HISTORY` | Worker Executor | true | Keep workflow execution logs. |
| `CACHE_REDIS_ENABLED` | Worker Executor | true | Worker cache in Redis. |
| `CACHE_REDIS_PASSWORD` | Worker Executor | (secret) | Cache Redis password. |
| `CACHE_REDIS_USERNAME` | Worker Executor | (secret) | Cache Redis user. |
| `INTERNAL_API_BASE_URL` | Worker Executor | - | Backend internal API used by the workers. |
| `PLATFORM_SERVICE_HOST` | Worker Executor | - | Platform Service private URL. |
| `PLATFORM_SERVICE_PORT` | Worker Executor | 3001 | Platform Service port. |
| `UNSTRACT_WORKER_GROUP` | Worker Executor | executor | Runs the executor consumer: every Prompt Studio run and workflow extraction (LLM calls) goes through it. |
| `CELERY_BROKER_BASE_URL` | Worker Executor | - | RabbitMQ URL (the worker config refuses to start without a broker). |
| `DJANGO_APP_BACKEND_URL` | Worker Executor | - | Backend private URL (workers wait for its /health before starting). |
| `LOG_HISTORY_QUEUE_NAME` | Worker Executor | log_history_queue | Redis list for log history. |
| `EXECUTOR_RESULT_TIMEOUT` | Worker Executor | 3600 | Seconds a caller waits for an executor result. |
| `FLIPT_SERVICE_AVAILABLE` | Worker Executor | False | No Flipt server in this template. |
| `PG_EXECUTOR_CONCURRENCY` | Worker Executor | 2 | Executor child processes (upstream compose uses 4). Each one loads the full LLM SDK stack, so raise it only with RAM to spare. |
| `API_EXECUTION_DIR_PREFIX` | Worker Executor | unstract/api | API deployment files in MinIO. |
| `CELERY_BACKEND_DB_SCHEMA` | Worker Executor | public | Schema for Celery result tables (upstream default). |
| `EXECUTOR_TASK_TIME_LIMIT` | Worker Executor | 3600 | Executor hard limit per task in seconds. |
| `INTERNAL_SERVICE_API_KEY` | Worker Executor | (secret) | Shared internal API key. |
| `PERMANENT_REMOTE_STORAGE` | Worker Executor | - | Object storage (MinIO). |
| `TEMPORARY_REMOTE_STORAGE` | Worker Executor | - | Object storage (MinIO). |
| `STRUCTURE_TOOL_IMAGE_NAME` | Worker Executor | - | Workflows whose tool has this image name run the structure tool in process (no container runtime). |
| `TOOL_REGISTRY_CONFIG_PATH` | Worker Executor | /data/tool_registry_config | Empty on purpose: Docker registry tools need the runner, which Railway cannot run. |
| `AGENT_KV_STORAGE_DIR_PREFIX` | Worker Executor | unstract/agent_kv | Agent KV files in MinIO. |
| `API_FILE_STORAGE_CREDENTIALS` | Worker Executor | (secret) | Object storage (MinIO). |
| `WORKFLOW_EXECUTION_DIR_PREFIX` | Worker Executor | unstract/execution | Workflow execution files in MinIO. |
| `REMOTE_PROMPT_STUDIO_FILE_PATH` | Worker Executor | unstract/prompt-studio-data | Prompt Studio files in MinIO. |
| `AGENT_KV_FILE_STORAGE_CREDENTIALS` | Worker Executor | (secret) | Object storage (MinIO). |
| `TOOL_REGISTRY_STORAGE_CREDENTIALS` | Worker Executor | (secret) | Storage for the tool registry files. |
| `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION` | Worker Executor | python | Upstream sample setting. |
| `WORKFLOW_EXECUTION_FILE_STORAGE_CREDENTIALS` | Worker Executor | (secret) | Object storage (MinIO). |
| `RABBITMQ_NODENAME` | RabbitMQ | rabbit@localhost | Fixed Erlang node name (Railway container hostnames change on every deploy). |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | Generated AMQP password. |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | AMQP user created on first boot (the built-in guest user is loopback only). |
| `PORT` | Frontend | 80 | nginx listen port (fixed in the image's nginx.conf). Railway's healthcheck probes $PORT. |
| `UNSTRACT_APPS_VERSION` | Frontend | v0.204.0 | Version shown on the profile page. |
| `DB_HOST` | Worker Background | - | Postgres host (PG queue + Celery result tables). |
| `DB_NAME` | Worker Background | - | Postgres database. |
| `DB_PORT` | Worker Background | 5432 | Postgres port. |
| `DB_USER` | Worker Background | (secret) | Postgres user. |
| `REDIS_DB` | Worker Background | 0 | Redis database. |
| `DB_SCHEMA` | Worker Background | - | Unstract schema. |
| `LOG_LEVEL` | Worker Background | INFO | Worker log level. |
| `REDIS_HOST` | Worker Background | - | Redis host. |
| `REDIS_PORT` | Worker Background | 6379 | Redis port. |
| `REDIS_USER` | Worker Background | (secret) | Redis user. |
| `DB_PASSWORD` | Worker Background | (secret) | Postgres password. |
| `X2TEXT_HOST` | Worker Background | - | X2Text Service private URL. |
| `X2TEXT_PORT` | Worker Background | 3004 | X2Text Service port. |
| `DATABASE_URL` | Worker Background | - | Postgres connection string. |
| `CACHE_REDIS_DB` | Worker Background | 0 | Cache Redis database. |
| `REDIS_PASSWORD` | Worker Background | (secret) | Redis password. |
| `CACHE_REDIS_HOST` | Worker Background | - | Cache Redis host. |
| `CACHE_REDIS_PORT` | Worker Background | 6379 | Cache Redis port. |
| `DEFAULT_LOG_LEVEL` | Worker Background | INFO | Worker log level. |
| `CELERY_BROKER_PASS` | Worker Background | - | RabbitMQ password. |
| `CELERY_BROKER_USER` | Worker Background | (secret) | RabbitMQ user. |
| `ENABLE_LOG_HISTORY` | Worker Background | true | Keep workflow execution logs. |
| `CACHE_REDIS_ENABLED` | Worker Background | true | Worker cache in Redis. |
| `CACHE_REDIS_PASSWORD` | Worker Background | (secret) | Cache Redis password. |
| `CACHE_REDIS_USERNAME` | Worker Background | (secret) | Cache Redis user. |
| `INTERNAL_API_BASE_URL` | Worker Background | - | Backend internal API used by the workers. |
| `PLATFORM_SERVICE_HOST` | Worker Background | - | Platform Service private URL. |
| `PLATFORM_SERVICE_PORT` | Worker Background | 3001 | Platform Service port. |
| `UNSTRACT_WORKER_GROUP` | Worker Background | background | Runs the Prompt Studio callback, notification, metrics, reaper, log stream and log history consumers. |
| `CELERY_BROKER_BASE_URL` | Worker Background | - | RabbitMQ URL (the worker config refuses to start without a broker). |
| `DJANGO_APP_BACKEND_URL` | Worker Background | - | Backend private URL (workers wait for its /health before starting). |
| `LOG_HISTORY_QUEUE_NAME` | Worker Background | log_history_queue | Redis list for log history. |
| `EXECUTOR_RESULT_TIMEOUT` | Worker Background | 3600 | Seconds a caller waits for an executor result. |
| `FLIPT_SERVICE_AVAILABLE` | Worker Background | False | No Flipt server in this template. |
| `API_EXECUTION_DIR_PREFIX` | Worker Background | unstract/api | API deployment files in MinIO. |
| `CELERY_BACKEND_DB_SCHEMA` | Worker Background | public | Schema for Celery result tables (upstream default). |
| `EXECUTOR_TASK_TIME_LIMIT` | Worker Background | 3600 | Executor hard limit per task in seconds. |
| `INTERNAL_SERVICE_API_KEY` | Worker Background | (secret) | Shared internal API key. |
| `PERMANENT_REMOTE_STORAGE` | Worker Background | - | Object storage (MinIO). |
| `TEMPORARY_REMOTE_STORAGE` | Worker Background | - | Object storage (MinIO). |
| `STRUCTURE_TOOL_IMAGE_NAME` | Worker Background | - | Workflows whose tool has this image name run the structure tool in process (no container runtime). |
| `TOOL_REGISTRY_CONFIG_PATH` | Worker Background | /data/tool_registry_config | Empty on purpose: Docker registry tools need the runner, which Railway cannot run. |
| `AGENT_KV_STORAGE_DIR_PREFIX` | Worker Background | unstract/agent_kv | Agent KV files in MinIO. |
| `API_FILE_STORAGE_CREDENTIALS` | Worker Background | (secret) | Object storage (MinIO). |
| `WORKFLOW_EXECUTION_DIR_PREFIX` | Worker Background | unstract/execution | Workflow execution files in MinIO. |
| `REMOTE_PROMPT_STUDIO_FILE_PATH` | Worker Background | unstract/prompt-studio-data | Prompt Studio files in MinIO. |
| `AGENT_KV_FILE_STORAGE_CREDENTIALS` | Worker Background | (secret) | Object storage (MinIO). |
| `TOOL_REGISTRY_STORAGE_CREDENTIALS` | Worker Background | (secret) | Storage for the tool registry files. |
| `PROTOCOL_BUFFERS_PYTHON_IMPLEMENTATION` | Worker Background | python | Upstream sample setting. |
| `WORKFLOW_EXECUTION_FILE_STORAGE_CREDENTIALS` | Worker Background | (secret) | Object storage (MinIO). |

## Configuration

- **Start command:** `/usr/bin/minio server /data --address :9000 --console-address :9001`
- **Healthcheck:** `/minio/health/live`
- **Volume:** `/data`
- **Start command:** `sh -c 'echo IyBVbnN0cmFjdCBnYXRld2F5IChyZXBsYWNlcyB1cHN0cmVhbSdzIFRyYWVmaWspLiBTb3VyY2Ugb2YgdGhlIGJhc2U2NCBibG9iIGluCiMgc2VyaWFsaXplZC1jb25maWcuanNvbiAtPiBzZXJ2aWNlcy5VbnN0cmFjdC5kZXBsb3kuc3RhcnRDb21tYW5kLiBSZWdlbmVyYXRlIHdpdGg6CiMgICBiYXNlNjQgPCB1bnN0cmFjdC1yYWlsd2F5L0NhZGR5ZmlsZSB8IHRyIC1kICdcbicKIwojIFNhbWUgcm91dGluZyBhcyB0aGUgVHJhZWZpayBsYWJlbHMgaW4gZG9ja2VyL2RvY2tlci1jb21wb3NlLnlhbWwgKHYwLjIwNC4wKToKIyAgIC9hcGkvdjEvKiwgL2RlcGxveW1lbnQvKiwgL3B1YmxpYy8qICAtPiBiYWNrZW5kIChwcmVmaXgga2VwdDsgU29ja2V0LklPIGxpdmVzIGF0IC9hcGkvdjEvc29ja2V0KQojICAgZXZlcnl0aGluZyBlbHNlICAgICAgICAgICAgICAgICAgICAgIC0+IGZyb250ZW5kIChuZ2lueCBTUEEpCiMgL2ludGVybmFsLyogYW5kIC9tZXRyaWNzIG9uIHRoZSBiYWNrZW5kIGFyZSBkZWxpYmVyYXRlbHkgTk9UIHJvdXRlZDogdGhleSBhcmUKIyBmb3Igd29ya2VycyBhbmQgaW4tcHJvamVjdCBzY3JhcGluZyBvbmx5LgojIENhZGR5IHJlLXJlc29sdmVzIHVwc3RyZWFtIGhvc3RuYW1lcyBwZXIgY29ubmVjdGlvbiwgc28gYSByZWRlcGxveSAobmV3CiMgcHJpdmF0ZSBJUCkgZG9lcyBub3Qgc3RyYW5kIHRoZSBnYXRld2F5Lgp7CglhdXRvX2h0dHBzIG9mZgoJYWRtaW4gb2ZmCglzZXJ2ZXJzIHsKCQlwcm90b2NvbHMgaDEgaDJjCgkJdHJ1c3RlZF9wcm94aWVzIHN0YXRpYyBwcml2YXRlX3JhbmdlcyAxMDAuNjQuMC4wLzEwCgl9Cn0KCjp7JFBPUlR9IHsKCWhhbmRsZSAvZ2F0ZXdheS1oZWFsdGggewoJCXJlc3BvbmQgIm9rIiAyMDAKCX0KCUBiYWNrZW5kIHBhdGggL2FwaS92MSAvYXBpL3YxLyogL2RlcGxveW1lbnQgL2RlcGxveW1lbnQvKiAvcHVibGljIC9wdWJsaWMvKgoJaGFuZGxlIEBiYWNrZW5kIHsKCQlyZXZlcnNlX3Byb3h5IHskQkFDS0VORF9VUFNUUkVBTX0KCX0KCWhhbmRsZSB7CgkJcmV2ZXJzZV9wcm94eSB7JEZST05URU5EX1VQU1RSRUFNfQoJfQp9Cg== | base64 -d > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `bash -c 'echo IyEvYmluL2Jhc2gKIyBSYWlsd2F5IHN0YXJ0IGNvbW1hbmQgZm9yIHRoZSBVbnN0cmFjdCBCYWNrZW5kICh1bnN0cmFjdC9iYWNrZW5kOnYwLjIwNC4wKS4KIyBTb3VyY2Ugb2YgdGhlIGJhc2U2NCBibG9iIGluIHNlcmlhbGl6ZWQtY29uZmlnLmpzb24gLT4gc2VydmljZXMuQmFja2VuZC5kZXBsb3kuc3RhcnRDb21tYW5kLgojIFJlZ2VuZXJhdGUgd2l0aDogYmFzZTY0IDwgdW5zdHJhY3QtcmFpbHdheS9zdGFydC1iYWNrZW5kLnNoIHwgdHIgLWQgJ1xuJwojCiMgRm9sZHMgdHdvIHVwc3RyZWFtIG9uZS1zaG90IHN0ZXBzIGludG8gdGhlIGJhY2tlbmQgYm9vdDoKIyAgIDEuIGRvY2tlci9zY3JpcHRzL2RiLXNldHVwL2RiX3NldHVwLnNoIChhbiBpbml0ZGIgc2NyaXB0KSBjcmVhdGVzIHRoZSBEQiBzY2hlbWEKIyAgICAgIG5hbWVkIGJ5IERCX1NDSEVNQS4gRGphbmdvIG9ubHkgc2V0cyBzZWFyY2hfcGF0aCwgaXQgbmV2ZXIgY3JlYXRlcyB0aGUgc2NoZW1hLgojICAgMi4gdGhlIG1pbmlvLWJvb3RzdHJhcCBjb250YWluZXIgcnVucyBgbWMgbWIgbWluaW8vdW5zdHJhY3RgLiBUaGUgTWluSU8gaW1hZ2UKIyAgICAgIChDaGFpbmd1YXJkIG1pcnJvcikgaGFzIG5vIHNoZWxsLCBzbyB0aGUgYnVja2V0IGlzIGNyZWF0ZWQgaGVyZSB3aXRoIHMzZnMsCiMgICAgICB3aGljaCB0aGUgYmFja2VuZCBpbWFnZSBhbHJlYWR5IHNoaXBzLgojIFRoZW4gaXQgaGFuZHMgb3ZlciB0byB0aGUgdXBzdHJlYW0gZW50cnlwb2ludCB3aXRoIC0tbWlncmF0ZSAoc2FtZSBhcyBjb21wb3NlKS4Kc2V0IC1lCmNkIC9hcHAKLnZlbnYvYmluL3B5dGhvbiAtIDw8J1BZJwppbXBvcnQganNvbgppbXBvcnQgb3MKaW1wb3J0IHRpbWUKCmltcG9ydCBwc3ljb3BnMgoKZm9yIGF0dGVtcHQgaW4gcmFuZ2UoOTApOgogICAgdHJ5OgogICAgICAgIGNvbm4gPSBwc3ljb3BnMi5jb25uZWN0KAogICAgICAgICAgICBob3N0PW9zLmVudmlyb25bIkRCX0hPU1QiXSwKICAgICAgICAgICAgcG9ydD1vcy5lbnZpcm9uLmdldCgiREJfUE9SVCIsICI1NDMyIiksCiAgICAgICAgICAgIHVzZXI9b3MuZW52aXJvblsiREJfVVNFUiJdLAogICAgICAgICAgICBwYXNzd29yZD1vcy5lbnZpcm9uWyJEQl9QQVNTV09SRCJdLAogICAgICAgICAgICBkYm5hbWU9b3MuZW52aXJvblsiREJfTkFNRSJdLAogICAgICAgICAgICBjb25uZWN0X3RpbWVvdXQ9NSwKICAgICAgICApCiAgICAgICAgYnJlYWsKICAgIGV4Y2VwdCBwc3ljb3BnMi5PcGVyYXRpb25hbEVycm9yIGFzIGU6CiAgICAgICAgcHJpbnQoZiJ3YWl0aW5nIGZvciBQb3N0Z3JlcyAoe2UuX19jbGFzc19fLl9fbmFtZV9ffSkiLCBmbHVzaD1UcnVlKQogICAgICAgIHRpbWUuc2xlZXAoMikKZWxzZToKICAgIHJhaXNlIFN5c3RlbUV4aXQoIlBvc3RncmVzIG5ldmVyIGJlY2FtZSByZWFjaGFibGUiKQpjb25uLmF1dG9jb21taXQgPSBUcnVlCnNjaGVtYSA9IG9zLmVudmlyb24uZ2V0KCJEQl9TQ0hFTUEiLCAidW5zdHJhY3QiKS5yZXBsYWNlKCciJywgIiIpCndpdGggY29ubi5jdXJzb3IoKSBhcyBjdXI6CiAgICBjdXIuZXhlY3V0ZShmJ0NSRUFURSBTQ0hFTUEgSUYgTk9UIEVYSVNUUyAie3NjaGVtYX0iJykKY29ubi5jbG9zZSgpCnByaW50KGYic2NoZW1hIHJlYWR5OiB7c2NoZW1hfSIsIGZsdXNoPVRydWUpCgppbXBvcnQgczNmcwoKY3JlZHMgPSBqc29uLmxvYWRzKG9zLmVudmlyb25bIlBFUk1BTkVOVF9SRU1PVEVfU1RPUkFHRSJdKVsiY3JlZGVudGlhbHMiXQpidWNrZXQgPSBvcy5lbnZpcm9uLmdldCgiVU5TVFJBQ1RfQlVDS0VUIiwgInVuc3RyYWN0IikKZm9yIGF0dGVtcHQgaW4gcmFuZ2UoOTApOgogICAgdHJ5OgogICAgICAgIGZzID0gczNmcy5TM0ZpbGVTeXN0ZW0oCiAgICAgICAgICAgIGtleT1jcmVkc1sia2V5Il0sCiAgICAgICAgICAgIHNlY3JldD1jcmVkc1sic2VjcmV0Il0sCiAgICAgICAgICAgIGNsaWVudF9rd2FyZ3M9eyJlbmRwb2ludF91cmwiOiBjcmVkc1siZW5kcG9pbnRfdXJsIl19LAogICAgICAgICkKICAgICAgICBpZiBub3QgZnMuZXhpc3RzKGJ1Y2tldCk6CiAgICAgICAgICAgIGZzLm1rZGlyKGJ1Y2tldCkKICAgICAgICBwcmludChmImJ1Y2tldCByZWFkeToge2J1Y2tldH0iLCBmbHVzaD1UcnVlKQogICAgICAgIGJyZWFrCiAgICBleGNlcHQgRXhjZXB0aW9uIGFzIGU6CiAgICAgICAgcHJpbnQoZiJ3YWl0aW5nIGZvciBNaW5JTyAoe2UuX19jbGFzc19fLl9fbmFtZV9ffSkiLCBmbHVzaD1UcnVlKQogICAgICAgIHRpbWUuc2xlZXAoMikKZWxzZToKICAgIHJhaXNlIFN5c3RlbUV4aXQoIk1pbklPIGJ1Y2tldCBjb3VsZCBub3QgYmUgY3JlYXRlZCIpClBZCmV4ZWMgLi9lbnRyeXBvaW50LnNoIC0tbWlncmF0ZQo= | base64 -d > /tmp/start-backend.sh && exec bash /tmp/start-backend.sh'`
- **Healthcheck:** `/health`
- **Start command:** `bash -c 'echo IyEvYmluL2Jhc2gKIyBSYWlsd2F5IHN0YXJ0IGNvbW1hbmQgZm9yIHRoZSB0aHJlZSBVbnN0cmFjdCB3b3JrZXIgc2VydmljZXMgKHVuc3RyYWN0L3dvcmtlci11bmlmaWVkOnYwLjIwNC4wKS4KIyBTb3VyY2Ugb2YgdGhlIGJhc2U2NCBibG9iIGluIHNlcmlhbGl6ZWQtY29uZmlnLmpzb24gLT4gc2VydmljZXMuIldvcmtlciAqIi5kZXBsb3kuc3RhcnRDb21tYW5kCiMgKHRoZSBzYW1lIGJsb2IgZm9yIGFsbCB0aHJlZTsgVU5TVFJBQ1RfV09SS0VSX0dST1VQIHBpY2tzIHRoZSBncm91cCkuCiMgUmVnZW5lcmF0ZSB3aXRoOiBiYXNlNjQgPCB1bnN0cmFjdC1yYWlsd2F5L3N0YXJ0LXdvcmtlcnMuc2ggfCB0ciAtZCAnXG4nCiMKIyBVcHN0cmVhbSBkb2NrZXIvZG9ja2VyLWNvbXBvc2UueWFtbCBydW5zIGV2ZXJ5IFBHIHF1ZXVlIGNvbnN1bWVyIGFzIGl0cyBvd24gY29udGFpbmVyCiMgKDEyIHdvcmtlciBjb250YWluZXJzKS4gVGhpcyB0ZW1wbGF0ZSBncm91cHMgdGhlbSBpbnRvIHRocmVlIFJhaWx3YXkgc2VydmljZXMgc28gdGhlCiMgcHJvamVjdCBzdGF5cyBhdCAxMyBzZXJ2aWNlcy4gRWFjaCBwcm9jZXNzIGdldHMgZXhhY3RseSB0aGUgcGVyLWNvbnRhaW5lciBlbnZpcm9ubWVudAojIHVwc3RyZWFtIGNvbXBvc2Ugc2V0cyBmb3IgaXQgKHdvcmtlciB0eXBlLCBxdWV1ZXMsIHZpc2liaWxpdHkgdGltZW91dCwgaGVhbHRoLXN0YWxlCiMgYm91bmQsIGNvbmN1cnJlbmN5KS4gSWYgYW55IHByb2Nlc3MgZXhpdHMsIHRoZSBvdGhlcnMgYXJlIHN0b3BwZWQgYW5kIHRoZSBzZXJ2aWNlIGV4aXRzCiMgbm9uLXplcm8gc28gUmFpbHdheSdzIE9OX0ZBSUxVUkUgcG9saWN5IHJlc3RhcnRzIHRoZSB3aG9sZSBncm91cC4Kc2V0IC11CmNkIC9hcHAKCiMgVGhlIFBHIHF1ZXVlIHRhYmxlcyBjb21lIGZyb20gdGhlIGJhY2tlbmQncyBEamFuZ28gbWlncmF0aW9ucywgc28gd2FpdCBmb3IgdGhlIGJhY2tlbmQuCi9hcHAvLnZlbnYvYmluL3B5dGhvbiAtIDw8J1BZJwppbXBvcnQgb3MsIHRpbWUsIHVybGxpYi5yZXF1ZXN0CnVybCA9IG9zLmVudmlyb24uZ2V0KCJESkFOR09fQVBQX0JBQ0tFTkRfVVJMIiwgIiIpLnJzdHJpcCgiLyIpICsgIi9oZWFsdGgiCmZvciBhdHRlbXB0IGluIHJhbmdlKDQ1MCk6CiAgICB0cnk6CiAgICAgICAgdXJsbGliLnJlcXVlc3QudXJsb3Blbih1cmwsIHRpbWVvdXQ9NSkKICAgICAgICBwcmludChmImJhY2tlbmQgaXMgdXA6IHt1cmx9IiwgZmx1c2g9VHJ1ZSkKICAgICAgICBicmVhawogICAgZXhjZXB0IEV4Y2VwdGlvbiBhcyBlOgogICAgICAgIGlmIGF0dGVtcHQgJSAxNSA9PSAwOgogICAgICAgICAgICBwcmludChmIndhaXRpbmcgZm9yIHRoZSBiYWNrZW5kIGF0IHt1cmx9IChtaWdyYXRpb25zKSAoe2UuX19jbGFzc19fLl9fbmFtZV9ffSkiLCBmbHVzaD1UcnVlKQogICAgICAgIHRpbWUuc2xlZXAoMikKZWxzZToKICAgIHJhaXNlIFN5c3RlbUV4aXQoImJhY2tlbmQgbmV2ZXIgYmVjYW1lIGhlYWx0aHkiKQpQWQpbICQ/IC1lcSAwIF0gfHwgZXhpdCAxCgpwaWRzPSgpCiMgc3RhcnQgTkFNRSBbVkFSPXZhbHVlIC4uLl0gLS0gQ09NTUFORCBbQVJHUyAuLi5dCnN0YXJ0KCkgewogIGxvY2FsIG5hbWU9JDE7IHNoaWZ0CiAgbG9jYWwgZW52cz0oKQogIHdoaWxlIFsgIiQjIiAtZ3QgMCBdICYmIFsgIiQxIiAhPSAiLS0iIF07IGRvIGVudnMrPSgiJDEiKTsgc2hpZnQ7IGRvbmUKICBzaGlmdAogIGVjaG8gInN0YXJ0aW5nICRuYW1lIgogIGVudiBBUFBMSUNBVElPTl9OQU1FPSJ1bnN0cmFjdC0kbmFtZSIgRU5WSVJPTk1FTlQ9ZGV2ZWxvcG1lbnQgTE9HX1RSQU5TUE9SVD1yZWRpcyAiJHtlbnZzW0BdfSIgIiRAIiAmCiAgcGlkcys9KCIkISIpCn0KIyBwZyBOQU1FIFdPUktFUl9UWVBFIFFVRVVFUyBIRUFMVEhfUE9SVCBWVF9TRUNPTkRTIEhFQUxUSF9TVEFMRV9TRUNPTkRTIFtWQVI9dmFsdWUgLi4uXQpwZygpIHsKICBsb2NhbCBuYW1lPSQxIHR5cGU9JDIgcXVldWVzPSQzIHBvcnQ9JDQgdnQ9JDUgc3RhbGU9JDY7IHNoaWZ0IDYKICBzdGFydCAiJG5hbWUiIFwKICAgIFdPUktFUl9CQVJSSUVSX0JBQ0tFTkQ9cGcgXAogICAgV09SS0VSX1BHX1FVRVVFX0NPTlNVTUVSX1dPUktFUl9UWVBFPSIkdHlwZSIgXAogICAgV09SS0VSX1BHX1FVRVVFX0NPTlNVTUVSX1FVRVVFPSIkcXVldWVzIiBcCiAgICBXT1JLRVJfUEdfUVVFVUVfQ09OU1VNRVJfSEVBTFRIX1BPUlQ9IiRwb3J0IiBcCiAgICBXT1JLRVJfUEdfUVVFVUVfQ09OU1VNRVJfVlRfU0VDT05EUz0iJHZ0IiBcCiAgICBXT1JLRVJfUEdfUVVFVUVfQ09OU1VNRVJfSEVBTFRIX1NUQUxFX1NFQ09ORFM9IiRzdGFsZSIgXAogICAgIiRAIiAtLSAvYXBwL3J1bi13b3JrZXItZG9ja2VyLnNoIHBnLXF1ZXVlLWNvbnN1bWVyCn0KCmNhc2UgIiR7VU5TVFJBQ1RfV09SS0VSX0dST1VQOi19IiBpbgogIGV4ZWN1dG9yKQogICAgIyBUaGUgT05MWSBleGVjdXRvciBzaW5jZSBVTi00MDQ2OiBQcm9tcHQgU3R1ZGlvIHJ1bnMgYW5kIHdvcmtmbG93IGV4dHJhY3Rpb24gKExMTSBjYWxscykuCiAgICBwZyB3b3JrZXItcGctZXhlY3V0b3IgZXhlY3V0b3IgXAogICAgICBjZWxlcnlfZXhlY3V0b3JfbGVnYWN5LGNlbGVyeV9leGVjdXRvcl9hZ2VudGljLGNlbGVyeV9leGVjdXRvcl90YWJsZSxjZWxlcnlfZXhlY3V0b3Jfc21hcnRfdGFibGUsY2VsZXJ5X2V4ZWN1dG9yX3NpbXBsZV9wcm9tcHRfc3R1ZGlvLGNlbGVyeV9leGVjdXRvcl9hZ2VudGljX3RhYmxlLGNlbGVyeV9leGVjdXRvcl9sb29rdXBfdGVzdCBcCiAgICAgIDgwOTkgMzY2MCAzNzIwIFwKICAgICAgV09SS0VSX1BHX1FVRVVFX0NPTlNVTUVSX0NPTkNVUlJFTkNZPSIke1BHX0VYRUNVVE9SX0NPTkNVUlJFTkNZOi0yfSIgXAogICAgICBDRUxFUllfUVVFVUVTX0VYRUNVVE9SPWNlbGVyeV9leGVjdXRvcl9sZWdhY3ksY2VsZXJ5X2V4ZWN1dG9yX2FnZW50aWMsY2VsZXJ5X2V4ZWN1dG9yX2FnZW50aWNfdGFibGUKICAgIDs7CiAgcGlwZWxpbmUpCiAgICBwZyB3b3JrZXItcGctb3JjaGVzdHJhdG9yLWFwaSBhcGlfZGVwbG95bWVudCBjZWxlcnlfYXBpX2RlcGxveW1lbnRzIDgwOTMgNjAwIDY2MAogICAgcGcgd29ya2VyLXBnLW9yY2hlc3RyYXRvci1nZW5lcmFsIGdlbmVyYWwgY2VsZXJ5IDgwOTQgNjAwIDY2MAogICAgcGcgd29ya2VyLXBnLWZpbGVwcm9jIGZpbGVfcHJvY2Vzc2luZyBmaWxlX3Byb2Nlc3NpbmcsZmlsZV9wcm9jZXNzaW5nX3ByaW9yaXR5LGFwaV9maWxlX3Byb2Nlc3NpbmcgODA5NSAzNjYwIDM3MjAgXAogICAgICBXT1JLRVJfUEdfUVVFVUVfQ09OU1VNRVJfQ09OQ1VSUkVOQ1k9IiR7UEdfRklMRVBST0NfQ09OQ1VSUkVOQ1k6LTJ9IgogICAgcGcgd29ya2VyLXBnLWNhbGxiYWNrIGNhbGxiYWNrIGZpbGVfcHJvY2Vzc2luZ19jYWxsYmFjayxjZWxlcnlfY2FsbGJhY2ssYXBpX2ZpbGVfcHJvY2Vzc2luZ19jYWxsYmFjayA4MDk2IDM2NjAgMzcyMAogICAgcGcgd29ya2VyLXBnLXNjaGVkdWxlciBzY2hlZHVsZXIgc2NoZWR1bGVyIDgwOTggMTgwIDI0MAogICAgOzsKICBiYWNrZ3JvdW5kKQogICAgcGcgd29ya2VyLXBnLWlkZS1jYWxsYmFjayBpZGVfY2FsbGJhY2sgaWRlX2NhbGxiYWNrLGFnZW50X2t2X2NhbGxiYWNrIDgxMDAgMTIwIDE4MCBcCiAgICAgIFdPUktFUl9QR19RVUVVRV9DT05TVU1FUl9DT05DVVJSRU5DWT0yCiAgICBwZyB3b3JrZXItcGctbm90aWZpY2F0aW9uIG5vdGlmaWNhdGlvbiBub3RpZmljYXRpb25zLG5vdGlmaWNhdGlvbnNfd2ViaG9vayxub3RpZmljYXRpb25zX2VtYWlsLG5vdGlmaWNhdGlvbnNfc21zLG5vdGlmaWNhdGlvbnNfcHJpb3JpdHkgODEwNCAzMDAgMzYwIFwKICAgICAgV09SS0VSX1BHX1FVRVVFX0NPTlNVTUVSX0NPTkNVUlJFTkNZPTIKICAgIHBnIHdvcmtlci1wZy1tZXRyaWNzIHNjaGVkdWxlciBkYXNoYm9hcmRfbWV0cmljX2V2ZW50cyA4MTAxIDkwMCA5NjAgXAogICAgICBXT1JLRVJfUEdfUVVFVUVfQ09OU1VNRVJfQ09OQ1VSUkVOQ1k9MSBXT1JLRVJfUEdfUVVFVUVfQ09OU1VNRVJfTUFYX0FUVEVNUFRTPTEKICAgIHN0YXJ0IHdvcmtlci1wZy1yZWFwZXIgXAogICAgICBXT1JLRVJfUEdfUkVBUEVSX0lOVEVSVkFMX1NFQ09ORFM9NSBXT1JLRVJfUEdfUkVBUEVSX0hFQUxUSF9QT1JUPTgwOTcgXAogICAgICBXT1JLRVJfUEdfUkVBUEVSX1NXRUVQX1NFQ09ORFM9MzAwIFdPUktFUl9QR19ERURVUF9SRVRFTlRJT05fU0VDT05EUz04NjQwMCBcCiAgICAgIC0tIC9hcHAvcnVuLXdvcmtlci1kb2NrZXIuc2ggcGctcXVldWUtcmVhcGVyCiAgICBzdGFydCB3b3JrZXItbG9nLXN0cmVhbS1jb25zdW1lciBcCiAgICAgIFdPUktFUl9UWVBFPWxvZ19jb25zdW1lciBXT1JLRVJfTkFNRT1sb2ctc3RyZWFtLWNvbnN1bWVyIFwKICAgICAgTE9HX1NUUkVBTV9RVUVVRV9OQU1FPWxvZ19zdHJlYW1fcXVldWUgTE9HX0hJU1RPUllfUVVFVUVfTkFNRT1sb2dfaGlzdG9yeV9xdWV1ZSBFTkFCTEVfTE9HX0hJU1RPUlk9dHJ1ZSBcCiAgICAgIC0tIC9hcHAvcnVuLXdvcmtlci1kb2NrZXIuc2ggbG9nLXN0cmVhbS1jb25zdW1lcgogICAgc3RhcnQgd29ya2VyLWxvZy1oaXN0b3J5LXNjaGVkdWxlciBcCiAgICAgIExPR19ISVNUT1JZX0NPTlNVTUVSX0lOVEVSVkFMPTUgXAogICAgICAtLSAvYmluL2Jhc2ggL2FwcC9sb2dfY29uc3VtZXIvc2NoZWR1bGVyLnNoCiAgICA7OwogICopCiAgICBlY2hvICJVTlNUUkFDVF9XT1JLRVJfR1JPVVAgbXVzdCBiZSBleGVjdXRvciwgcGlwZWxpbmUgb3IgYmFja2dyb3VuZCAoZ290ICcke1VOU1RSQUNUX1dPUktFUl9HUk9VUDotfScpIgogICAgZXhpdCAxCiAgICA7Owplc2FjCgp0cmFwICdlY2hvICJzdG9wcGluZyB3b3JrZXJzIjsga2lsbCAiJHtwaWRzW0BdfSIgMj4vZGV2L251bGw7IHdhaXQ7IGV4aXQgMCcgVEVSTSBJTlQKd2FpdCAtbgpjb2RlPSQ/CmVjaG8gImEgd29ya2VyIHByb2Nlc3MgZXhpdGVkIChjb2RlICRjb2RlKTsgc3RvcHBpbmcgdGhlIHJlc3Qgc28gUmFpbHdheSByZXN0YXJ0cyB0aGUgc2VydmljZSIKa2lsbCAiJHtwaWRzW0BdfSIgMj4vZGV2L251bGwKd2FpdApleGl0IDEK | base64 -d > /tmp/start-workers.sh && exec bash /tmp/start-workers.sh'`
- **Healthcheck:** `/healthz`
- **Volume:** `/qdrant/storage`
- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*" -c max_connections=300`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'until .venv/bin/python -c "import sys,urllib.request as u; u.urlopen(sys.argv[1], timeout=5)" "$BACKEND_HEALTH_URL" 2>/dev/null; do echo waiting for backend migrations; sleep 5; done; exec .venv/bin/gunicorn --bind 0.0.0.0:3004 --timeout 930 run:app'`
- **Healthcheck:** `/api/v1/x2text/health`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --port 6379 --bind :: 0.0.0.0 --save "" --appendonly no'`
- **Healthcheck:** `/`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/unstract-llm-document-extraction)
