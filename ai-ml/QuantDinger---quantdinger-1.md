# Deploy QuantDinger on Railway

AI quant trading with backtests, live trading, Postgres, Redis, and Kafka

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/quantdinger-1)

## About

QuantDinger is an open-source AI platform for quantitative trading. You can develop strategies, run historical backtests, and manage live trading through its web interface.

This template deploys 16 services: PostgreSQL, two Redis services, Kafka, the backend API, the frontend, migration, Kafka initialization, and eight workers. The workers handle trading, audits, strategy dispatch, strategy evaluation, scheduling, and Celery tasks.

The frontend is the public service. Its HTTP domain connects to port 80. The API, workers, and databases use Railway private networking. Each deployment generates its own database and application secrets. The workers reference the backend secrets.

### Administrator login

After deployment, the frontend domain opens the web interface. The administrator username is `quantdinger`. The login password is the generated `ADMIN_PASSWORD` in the backend service's **Variables** tab.

### Expected Railway cost

Railway charges for actual resource use. This template has no fixed monthly price. The prices checked on 4 December 2026 are approximately:

- Memory: $10 per GB-month.
- CPU: $20 per vCPU-month.
- Volume storage: $0.16 per GB-month.
- Service egress: $0.05 per GB.

A 30-day example costs about $51 with these totals across all services:

- Average memory use of 4 GB.
- Average CPU use of 0.5 vCPU.
- Volume storage of 5 GB.
- Egress of 10 GB.

These totals are assumptions, not measurements of this template. Backtests and concurrent strategies can increase costs. Hobby has a $5 monthly minimum that includes $5 of usage. The Free plan allows three services, so it cannot host this 16-service template. [Railway pricing](https://railway.com/pricing) lists the current rates. Your deployment's **Usage** page shows its charges.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| celery-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| scheduler-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| kafka-audit-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| backend | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| celery-beat | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| kafka-init | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| migration | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| postgres | `postgres:18.3-alpine` | Database |
| redis | `redis:8-alpine` | Database |
| trading-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| strategy-evaluator-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| redis-jobs | `redis:8-alpine` | Database |
| strategy-dispatcher-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| celery-backtest-worker | `ghcr.io/openbyteinc/quantdinger-backend:latest` | Worker |
| kafka | `apache/kafka:4.3.1` | Database |
| frontend | `ghcr.io/openbyteinc/quantdinger-frontend:latest` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ADMIN_USER` | celery-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | celery-worker | json | Format of application logs. An empty value uses the application default. |
| `REDIS_HOST` | celery-worker | redis.railway.internal | Hostname of the cache Redis service on the Railway private network. |
| `REDIS_PORT` | celery-worker | 6379 | Port of the cache Redis service on the private network. |
| `SECRET_KEY` | celery-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | celery-worker | 12 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | celery-worker | 2 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | celery-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `ADMIN_PASSWORD` | celery-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `QD_PROCESS_ROLE` | celery-worker | celery | Role of this application process. The supplied role identifies this service. |
| `CELERY_BROKER_DB` | celery-worker | 0 | Redis database number used for Celery task messages. |
| `CELERY_RESULT_DB` | celery-worker | 1 | Redis database number used for Celery task results. |
| `CELERY_BROKER_URL` | celery-worker | - | Override for the Celery broker URL. An empty value uses the Redis host, port, and database settings. |
| `CELERY_REDIS_HOST` | celery-worker | redis-jobs.railway.internal | Hostname of the Redis jobs service on the Railway private network. |
| `CELERY_REDIS_PORT` | celery-worker | 6379 | Port of the Redis jobs service used by Celery. |
| `SKIP_AUTO_MIGRATE` | celery-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | celery-worker | quantdinger-celery-worker | Service name reported in PostgreSQL connections and diagnostics. |
| `CELERY_TASKS_ENABLED` | celery-worker | true | Controls Celery tasks in this process. The value is true or false. |
| `CELERY_REDIS_PASSWORD` | celery-worker | (secret) | Password for Redis jobs. This private service uses an empty password. |
| `CELERY_RESULT_BACKEND` | celery-worker | - | Override for the Celery result backend URL. An empty value uses the supplied Redis settings. |
| `CREDENTIAL_ENCRYPTION_KEY` | celery-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `ADMIN_USER` | scheduler-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | scheduler-worker | json | Format of application logs. An empty value uses the application default. |
| `REDIS_HOST` | scheduler-worker | redis.railway.internal | Hostname of the cache Redis service on the Railway private network. |
| `REDIS_PORT` | scheduler-worker | 6379 | Port of the cache Redis service on the private network. |
| `SECRET_KEY` | scheduler-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | scheduler-worker | 12 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | scheduler-worker | 2 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | scheduler-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `CACHE_ENABLED` | scheduler-worker | true | Controls the application cache. The value is true or false. |
| `ADMIN_PASSWORD` | scheduler-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `REDIS_PASSWORD` | scheduler-worker | (secret) | Password for cache Redis. This private service uses an empty password. |
| `QD_PROCESS_ROLE` | scheduler-worker | scheduler | Role of this application process. The supplied role identifies this service. |
| `SKIP_AUTO_MIGRATE` | scheduler-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | scheduler-worker | quantdinger-scheduler | Service name reported in PostgreSQL connections and diagnostics. |
| `REDIS_CACHE_NAMESPACE` | scheduler-worker | quantdinger:cache:v1 | Prefix that separates this deployment's cache keys from other application keys. |
| `CREDENTIAL_ENCRYPTION_KEY` | scheduler-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `DB_TYPE` | kafka-audit-worker | postgresql | Database engine used by this process. The default is PostgreSQL. |
| `ADMIN_USER` | kafka-audit-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | kafka-audit-worker | json | Format of application logs. An empty value uses the application default. |
| `SECRET_KEY` | kafka-audit-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | kafka-audit-worker | 3 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | kafka-audit-worker | 1 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | kafka-audit-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `ADMIN_PASSWORD` | kafka-audit-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `QD_PROCESS_ROLE` | kafka-audit-worker | kafka-audit | Role of this application process. The supplied role identifies this service. |
| `SKIP_AUTO_MIGRATE` | kafka-audit-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | kafka-audit-worker | quantdinger-kafka-audit | Service name reported in PostgreSQL connections and diagnostics. |
| `KAFKA_AUDIT_GROUP_ID` | kafka-audit-worker | quantdinger-runtime-audit-v1 | Consumer group used by the Kafka audit worker. |
| `KAFKA_BOOTSTRAP_SERVERS` | kafka-audit-worker | kafka.railway.internal:9092 | Hostname and port of the Kafka broker on the private network. |
| `CREDENTIAL_ENCRYPTION_KEY` | kafka-audit-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `TZ` | backend | UTC | Timezone for service timestamps. The default is UTC. |
| `DB_TYPE` | backend | postgresql | Database engine used by this process. The default is PostgreSQL. |
| `GIT_TAG` | backend | - | Application image tag setting. The supplied value matches the template images. |
| `ADMIN_USER` | backend | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | backend | json | Format of application logs. An empty value uses the application default. |
| `REDIS_HOST` | backend | redis.railway.internal | Hostname of the cache Redis service on the Railway private network. |
| `REDIS_PORT` | backend | 6379 | Port of the cache Redis service on the private network. |
| `SECRET_KEY` | backend | (secret) | Application signing secret generated for this deployment. Workers reference backend.SECRET_KEY. |
| `DB_POOL_MAX` | backend | 12 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | backend | 2 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | backend | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `FRONTEND_URL` | backend | http://localhost:8888,http://localhost:8889 | Frontend origin used by the backend. A different frontend origin requires a corresponding value. |
| `CACHE_ENABLED` | backend | true | Controls the application cache. The value is true or false. |
| `ADMIN_PASSWORD` | backend | (secret) | Administrator login password generated for this deployment. The backend Variables tab shows the value. |
| `REDIS_PASSWORD` | backend | (secret) | Password for cache Redis. This private service uses an empty password. |
| `PYTHON_API_HOST` | backend | [::] | Backend listen address inside the container. The supplied address supports Railway networking. |
| `PYTHON_API_PORT` | backend | 5000 | Backend HTTP listen port. Port 5000 matches the frontend private API URL. |
| `QD_PROCESS_ROLE` | backend | api | Role of this application process. The supplied role identifies this service. |
| `CELERY_BROKER_DB` | backend | 0 | Redis database number used for Celery task messages. |
| `CELERY_RESULT_DB` | backend | 1 | Redis database number used for Celery task results. |
| `GUNICORN_THREADS` | backend | 4 | Number of threads in each backend Gunicorn worker. |
| `GUNICORN_WORKERS` | backend | 2 | Number of Gunicorn processes that serve the backend. |
| `CELERY_BROKER_URL` | backend | - | Override for the Celery broker URL. An empty value uses the Redis host, port, and database settings. |
| `CELERY_REDIS_HOST` | backend | redis-jobs.railway.internal | Hostname of the Redis jobs service on the Railway private network. |
| `CELERY_REDIS_PORT` | backend | 6379 | Port of the Redis jobs service used by Celery. |
| `SKIP_AUTO_MIGRATE` | backend | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | backend | quantdinger-api | Service name reported in PostgreSQL connections and diagnostics. |
| `CELERY_TASKS_ENABLED` | backend | true | Controls Celery tasks in this process. The value is true or false. |
| `DB_POOL_HEALTH_CHECK` | backend | true | Controls health checks for connections in the database pool. |
| `CELERY_REDIS_PASSWORD` | backend | (secret) | Password for Redis jobs. This private service uses an empty password. |
| `CELERY_RESULT_BACKEND` | backend | - | Override for the Celery result backend URL. An empty value uses the supplied Redis settings. |
| `GUNICORN_MAX_REQUESTS` | backend | 800 | Number of requests a Gunicorn worker handles before restart. |
| `INDICATOR_PREVIEW_DIR` | backend | /app/data/indicator_previews | Directory in the container that stores indicator preview files. |
| `REDIS_CACHE_NAMESPACE` | backend | quantdinger:cache:v1 | Prefix that separates this deployment's cache keys from other application keys. |
| `DB_POOL_ACQUIRE_TIMEOUT` | backend | 10 | Timeout for a request to obtain a connection from the database pool. |
| `MARKET_EXECUTOR_WORKERS` | backend | 6 | Number of workers in the market executor. |
| `PROMETHEUS_MULTIPROC_DIR` | backend | /tmp/quantdinger-prometheus | Directory in the container that stores metrics shared by backend processes. |
| `RESOURCE_FD_COOLDOWN_SEC` | backend | 180 | Cooldown for the application file-descriptor guard, in seconds. |
| `CREDENTIAL_ENCRYPTION_KEY` | backend | (secret) | Key that encrypts stored integration credentials. This deployment generates the key. |
| `STRATEGY_COMMANDS_ENABLED` | backend | true | Controls strategy command processing for this service. |
| `PORTFOLIO_EXECUTOR_WORKERS` | backend | 3 | Number of workers in the portfolio executor. |
| `GUNICORN_MAX_REQUESTS_JITTER` | backend | 100 | Random request-count offset that spreads Gunicorn worker restarts over time. |
| `BACKTEST_KLINE_CACHE_MAX_BYTES` | backend | 134217728 | Maximum cache size for historical candlestick data used by backtests, in bytes. |
| `PORTFOLIO_MONITOR_DUE_BATCH_LIMIT` | backend | 5 | Maximum number of due items in a portfolio monitor batch. |
| `STRATEGY_SHARED_FRAME_CACHE_MAX_BYTES` | backend | 268435456 | Maximum size of the shared strategy data-frame cache, in bytes. |
| `ADMIN_USER` | celery-beat | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | celery-beat | json | Format of application logs. An empty value uses the application default. |
| `REDIS_HOST` | celery-beat | redis.railway.internal | Hostname of the cache Redis service on the Railway private network. |
| `REDIS_PORT` | celery-beat | 6379 | Port of the cache Redis service on the private network. |
| `SECRET_KEY` | celery-beat | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | celery-beat | 12 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | celery-beat | 2 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | celery-beat | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `ADMIN_PASSWORD` | celery-beat | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `QD_PROCESS_ROLE` | celery-beat | celery | Role of this application process. The supplied role identifies this service. |
| `CELERY_BROKER_DB` | celery-beat | 0 | Redis database number used for Celery task messages. |
| `CELERY_RESULT_DB` | celery-beat | 1 | Redis database number used for Celery task results. |
| `CELERY_BROKER_URL` | celery-beat | - | Override for the Celery broker URL. An empty value uses the Redis host, port, and database settings. |
| `CELERY_REDIS_HOST` | celery-beat | redis-jobs.railway.internal | Hostname of the Redis jobs service on the Railway private network. |
| `CELERY_REDIS_PORT` | celery-beat | 6379 | Port of the Redis jobs service used by Celery. |
| `SKIP_AUTO_MIGRATE` | celery-beat | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | celery-beat | quantdinger-celery-beat | Service name reported in PostgreSQL connections and diagnostics. |
| `CELERY_REDIS_PASSWORD` | celery-beat | (secret) | Password for Redis jobs. This private service uses an empty password. |
| `CELERY_RESULT_BACKEND` | celery-beat | - | Override for the Celery result backend URL. An empty value uses the supplied Redis settings. |
| `CREDENTIAL_ENCRYPTION_KEY` | celery-beat | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `ADMIN_USER` | kafka-init | (secret) | Administrator username. The default is quantdinger. |
| `SECRET_KEY` | kafka-init | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `ADMIN_PASSWORD` | kafka-init | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `KAFKA_DLQ_PARTITIONS` | kafka-init | 24 | Number of partitions in the dead-letter topics created by kafka-init. |
| `KAFKA_ORDER_PARTITIONS` | kafka-init | 96 | Number of partitions in the order topics created by kafka-init. |
| `KAFKA_BOOTSTRAP_SERVERS` | kafka-init | kafka.railway.internal:9092 | Hostname and port of the Kafka broker on the private network. |
| `KAFKA_MARKET_PARTITIONS` | kafka-init | 48 | Number of partitions in the market-data topics created by kafka-init. |
| `KAFKA_REPLICATION_FACTOR` | kafka-init | 1 | Topic replication factor. The value is 1 for this single-broker deployment. |
| `CREDENTIAL_ENCRYPTION_KEY` | kafka-init | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `KAFKA_STRATEGY_PARTITIONS` | kafka-init | 128 | Number of partitions in the strategy topics created by kafka-init. |
| `DB_TYPE` | migration | postgresql | Database engine used by this process. The default is PostgreSQL. |
| `ADMIN_USER` | migration | (secret) | Administrator username. The default is quantdinger. |
| `SECRET_KEY` | migration | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | migration | 2 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | migration | 1 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | migration | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `ADMIN_PASSWORD` | migration | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `DB_APPLICATION_NAME` | migration | quantdinger-migration | Service name reported in PostgreSQL connections and diagnostics. |
| `CREDENTIAL_ENCRYPTION_KEY` | migration | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `TZ` | postgres | UTC | Timezone for service timestamps. The default is UTC. |
| `POSTGRES_DB` | postgres | quantdinger | Database created at startup. The quantdinger name matches the application connection URL. |
| `POSTGRES_USER` | postgres | (secret) | PostgreSQL user created at startup. The quantdinger username matches the application connection URL. |
| `POSTGRES_PASSWORD` | postgres | (secret) | PostgreSQL password generated for each deployment. Application connection URLs reference this value. |
| `REDIS_PASSWORD` | redis | (secret) | Password for cache Redis. This private service uses an empty password. |
| `ADMIN_USER` | trading-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | trading-worker | json | Format of application logs. An empty value uses the application default. |
| `REDIS_HOST` | trading-worker | redis.railway.internal | Hostname of the cache Redis service on the Railway private network. |
| `REDIS_PORT` | trading-worker | 6379 | Port of the cache Redis service on the private network. |
| `SECRET_KEY` | trading-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | trading-worker | 32 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | trading-worker | 4 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | trading-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `CACHE_ENABLED` | trading-worker | true | Controls the application cache. The value is true or false. |
| `ADMIN_PASSWORD` | trading-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `REDIS_PASSWORD` | trading-worker | (secret) | Password for cache Redis. This private service uses an empty password. |
| `KAFKA_CLIENT_ID` | trading-worker | quantdinger-trading | Identifier that Kafka uses for this service. |
| `QD_PROCESS_ROLE` | trading-worker | trading | Role of this application process. The supplied role identifies this service. |
| `SKIP_AUTO_MIGRATE` | trading-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | trading-worker | quantdinger-trading | Service name reported in PostgreSQL connections and diagnostics. |
| `REDIS_CACHE_NAMESPACE` | trading-worker | quantdinger:cache:v1 | Prefix that separates this deployment's cache keys from other application keys. |
| `KAFKA_BOOTSTRAP_SERVERS` | trading-worker | kafka.railway.internal:9092 | Hostname and port of the Kafka broker on the private network. |
| `CREDENTIAL_ENCRYPTION_KEY` | trading-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `STRATEGY_COMMANDS_ENABLED` | trading-worker | false | Controls strategy command processing for this service. |
| `DB_TYPE` | strategy-evaluator-worker | postgresql | Database engine used by this process. The default is PostgreSQL. |
| `ADMIN_USER` | strategy-evaluator-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | strategy-evaluator-worker | json | Format of application logs. An empty value uses the application default. |
| `SECRET_KEY` | strategy-evaluator-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | strategy-evaluator-worker | 4 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | strategy-evaluator-worker | 1 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | strategy-evaluator-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `ADMIN_PASSWORD` | strategy-evaluator-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `KAFKA_CLIENT_ID` | strategy-evaluator-worker | quantdinger-strategy-evaluator | Identifier that Kafka uses for this service. |
| `QD_PROCESS_ROLE` | strategy-evaluator-worker | strategy-evaluator | Role of this application process. The supplied role identifies this service. |
| `SKIP_AUTO_MIGRATE` | strategy-evaluator-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | strategy-evaluator-worker | quantdinger-strategy-evaluator | Service name reported in PostgreSQL connections and diagnostics. |
| `KAFKA_BOOTSTRAP_SERVERS` | strategy-evaluator-worker | kafka.railway.internal:9092 | Hostname and port of the Kafka broker on the private network. |
| `CREDENTIAL_ENCRYPTION_KEY` | strategy-evaluator-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `KAFKA_STRATEGY_EVALUATOR_GROUP_ID` | strategy-evaluator-worker | quantdinger-strategy-evaluator-active-v1 | Kafka consumer group identifier for the strategy evaluator. |
| `REDIS_PASSWORD` | redis-jobs | (secret) | Password for cache Redis. This private service uses an empty password. |
| `DB_TYPE` | strategy-dispatcher-worker | postgresql | Database engine used by this process. The default is PostgreSQL. |
| `ADMIN_USER` | strategy-dispatcher-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | strategy-dispatcher-worker | json | Format of application logs. An empty value uses the application default. |
| `SECRET_KEY` | strategy-dispatcher-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | strategy-dispatcher-worker | 4 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | strategy-dispatcher-worker | 1 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | strategy-dispatcher-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `ADMIN_PASSWORD` | strategy-dispatcher-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `KAFKA_CLIENT_ID` | strategy-dispatcher-worker | quantdinger-strategy-dispatcher | Identifier that Kafka uses for this service. |
| `QD_PROCESS_ROLE` | strategy-dispatcher-worker | strategy-dispatcher | Role of this application process. The supplied role identifies this service. |
| `SKIP_AUTO_MIGRATE` | strategy-dispatcher-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | strategy-dispatcher-worker | quantdinger-strategy-dispatcher | Service name reported in PostgreSQL connections and diagnostics. |
| `KAFKA_BOOTSTRAP_SERVERS` | strategy-dispatcher-worker | kafka.railway.internal:9092 | Hostname and port of the Kafka broker on the private network. |
| `CREDENTIAL_ENCRYPTION_KEY` | strategy-dispatcher-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `KAFKA_STRATEGY_DISPATCH_GROUP_ID` | strategy-dispatcher-worker | quantdinger-strategy-dispatch-v1 | Kafka consumer group identifier for the strategy dispatcher. |
| `ADMIN_USER` | celery-backtest-worker | (secret) | Administrator username. The default is quantdinger. |
| `LOG_FORMAT` | celery-backtest-worker | json | Format of application logs. An empty value uses the application default. |
| `REDIS_HOST` | celery-backtest-worker | redis.railway.internal | Hostname of the cache Redis service on the Railway private network. |
| `REDIS_PORT` | celery-backtest-worker | 6379 | Port of the cache Redis service on the private network. |
| `SECRET_KEY` | celery-backtest-worker | (secret) | Application signing secret shared through backend.SECRET_KEY. |
| `DB_POOL_MAX` | celery-backtest-worker | 12 | Maximum number of connections in the database pool for this process. |
| `DB_POOL_MIN` | celery-backtest-worker | 2 | Minimum number of connections in the database pool for this process. |
| `DATABASE_URL` | celery-backtest-worker | - | PostgreSQL connection URL on the private network. It uses postgres.POSTGRES_PASSWORD and the quantdinger user and database. |
| `CACHE_ENABLED` | celery-backtest-worker | true | Controls the application cache. The value is true or false. |
| `ADMIN_PASSWORD` | celery-backtest-worker | (secret) | Administrator password shared through backend.ADMIN_PASSWORD. The backend Variables tab shows the generated login password. |
| `REDIS_PASSWORD` | celery-backtest-worker | (secret) | Password for cache Redis. This private service uses an empty password. |
| `QD_PROCESS_ROLE` | celery-backtest-worker | celery | Role of this application process. The supplied role identifies this service. |
| `CELERY_BROKER_DB` | celery-backtest-worker | 0 | Redis database number used for Celery task messages. |
| `CELERY_RESULT_DB` | celery-backtest-worker | 1 | Redis database number used for Celery task results. |
| `CELERY_BROKER_URL` | celery-backtest-worker | - | Override for the Celery broker URL. An empty value uses the Redis host, port, and database settings. |
| `CELERY_REDIS_HOST` | celery-backtest-worker | redis-jobs.railway.internal | Hostname of the Redis jobs service on the Railway private network. |
| `CELERY_REDIS_PORT` | celery-backtest-worker | 6379 | Port of the Redis jobs service used by Celery. |
| `SKIP_AUTO_MIGRATE` | celery-backtest-worker | true | Controls database migration at process startup. This template has a separate migration service. |
| `DB_APPLICATION_NAME` | celery-backtest-worker | quantdinger-celery-backtest-worker | Service name reported in PostgreSQL connections and diagnostics. |
| `CELERY_TASKS_ENABLED` | celery-backtest-worker | true | Controls Celery tasks in this process. The value is true or false. |
| `CELERY_REDIS_PASSWORD` | celery-backtest-worker | (secret) | Password for Redis jobs. This private service uses an empty password. |
| `CELERY_RESULT_BACKEND` | celery-backtest-worker | - | Override for the Celery result backend URL. An empty value uses the supplied Redis settings. |
| `REDIS_CACHE_NAMESPACE` | celery-backtest-worker | quantdinger:cache:v1 | Prefix that separates this deployment's cache keys from other application keys. |
| `CREDENTIAL_ENCRYPTION_KEY` | celery-backtest-worker | (secret) | Key that encrypts stored integration credentials, shared through backend.CREDENTIAL_ENCRYPTION_KEY. |
| `CELERY_MAX_TASKS_PER_CHILD` | celery-backtest-worker | 1 | Number of tasks a Celery child process handles before replacement. |
| `BACKTEST_KLINE_CACHE_MAX_BYTES` | celery-backtest-worker | 134217728 | Maximum cache size for historical candlestick data used by backtests, in bytes. |
| `CELERY_MAX_MEMORY_PER_CHILD_KB` | celery-backtest-worker | 1572864 | Memory threshold for replacement of a Celery child process, in kilobytes. |
| `STRATEGY_SHARED_FRAME_CACHE_MAX_BYTES` | celery-backtest-worker | 268435456 | Maximum size of the shared strategy data-frame cache, in bytes. |
| `CLUSTER_ID` | kafka | MkU3OEVBNTcwNTJENDM2Qk | Kafka storage cluster identifier. The value must remain consistent with the Kafka volume. |
| `KAFKA_NODE_ID` | kafka | 1 | Identifier of this Kafka node in the single-node cluster. |
| `KAFKA_LOG_DIRS` | kafka | /var/lib/kafka/data/logs | Kafka data directory within its persistent volume. |
| `KAFKA_LISTENERS` | kafka | CONTROLLER://:9093,PLAINTEXT://:9092 | Kafka broker and controller listen addresses configured for Railway. |
| `KAFKA_PROCESS_ROLES` | kafka | broker,controller | Roles of the Kafka node. This deployment uses the broker and controller roles. |
| `KAFKA_ADVERTISED_LISTENERS` | kafka | PLAINTEXT://kafka.railway.internal:9092 | Broker hostname and port advertised to Kafka clients on the private network. |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | kafka | 1@localhost:9093 | Kafka controller quorum membership for this single-node deployment. |
| `KAFKA_CONTROLLER_LISTENER_NAMES` | kafka | CONTROLLER | Name of the listener used by the Kafka controller. |
| `KAFKA_INTER_BROKER_LISTENER_NAME` | kafka | PLAINTEXT | Name of the listener used for communication between Kafka brokers. |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR` | kafka | 1 | Minimum number of in-sync replicas for the Kafka transaction state log. |
| `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP` | kafka | CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT | Mapping of Kafka listeners to protocols on the private network. |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS` | kafka | 0 | Initial delay before a Kafka consumer-group rebalance, in milliseconds. |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | kafka | 1 | Replication factor for Kafka consumer offsets. The value is 1 for the single broker. |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` | kafka | 1 | Replication factor for the Kafka transaction state log. The value is 1 for the single broker. |
| `PORT` | frontend | 80 | Frontend HTTP listen port. Port 80 matches the public domain target. |
| `BACKEND_URL` | frontend | http://backend.railway.internal:5000 | Private API URL used by the frontend proxy. The value is http://backend.railway.internal:5000. |

## Configuration

- **Start command:** `/usr/local/bin/docker-entrypoint.sh celery -A app.celery_app:celery_app worker --loglevel=INFO -Q ai,maintenance --concurrency=2`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.scheduler`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.kafka_audit_worker`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh celery -A app.celery_app:celery_app beat --loglevel=INFO --schedule=/app/data/celerybeat-schedule`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.kafka_topics`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.migrate`
- **Start command:** `docker-entrypoint.sh postgres -c max_connections=150 -c shared_buffers=256MB`
- **Volume:** `/var/lib/postgresql/18`
- **Start command:** `redis-server --maxmemory 128mb --maxmemory-policy allkeys-lru`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.trading_worker`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.strategy_evaluator_worker`
- **Start command:** `redis-server --appendonly yes --appendfsync everysec --maxmemory 512mb --maxmemory-policy noeviction`
- **Volume:** `/data`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh python -m app.commands.strategy_dispatcher_worker`
- **Start command:** `/usr/local/bin/docker-entrypoint.sh celery -A app.celery_app:celery_app worker --loglevel=INFO -Q backtest --concurrency=1 --max-tasks-per-child=1 --max-memory-per-child=1572864`
- **Volume:** `/var/lib/kafka/data`
- **Start command:** `sh -c 'NS=$(awk "/^nameserver/{print \$2; exit}" /etc/resolv.conf); case $NS in *:*) NS="[$NS]";; esac; sed -i "s/resolver 127.0.0.11/resolver $NS/" /etc/nginx/templates/default.conf.template; exec /docker-entrypoint.sh nginx -g "daemon off;"'`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/quantdinger-1)
