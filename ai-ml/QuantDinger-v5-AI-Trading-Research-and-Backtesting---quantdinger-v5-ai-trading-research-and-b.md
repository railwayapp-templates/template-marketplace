# Deploy QuantDinger v5 AI Trading Research and Backtesting on Railway

AI quant research, Python strategies, backtesting and paper trading

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/quantdinger-v5-ai-trading-research-and-b)

## About

QuantDinger is a self-hosted AI trading research platform: AI market analysis, Python strategies, factor research, backtesting, paper and live trading, monitoring and an MCP server for AI agents. This community template runs release v5.8.4 as upstream's full production stack, with paper trading only by default.

**Licence notice.** The QuantDinger web UI (and the H5 mobile client, not included here) is published by Open Byte Inc. under the QuantDinger Frontend Source-Available License. That licence is free only for non-commercial use, is revocable, and requires all "Powered by QuantDinger" branding to stay in place. If you run QuantDinger commercially, you need a commercial licence from Open Byte Inc. (support@quantdinger.com). The backend, workers and MCP server are Apache-2.0. This is a community template, not affiliated with or endorsed by Open Byte Inc. This is not legal advice; read the licences yourself.

**Not investment advice.** This template hosts software. Backtests, AI output and paper results do not predict real returns. Live trading can lose money, and that risk is entirely yours.

QuantDinger is not a single container. The API serves the web UI. Strategies run in a separate trading worker. Bar-driven strategies are dispatched and evaluated through Kafka. AI jobs and backtests go through Celery, with a durable Redis that never evicts jobs. A scheduler handles market data and portfolio monitoring. This template deploys that stack as upstream's docker-compose describes it: 15 Railway services, private networking, volumes for the database, the job queue and Kafka, and the database migration before the API starts. Only the web UI and the token-protected MCP endpoint are public. The first administrator is created from generated variables, so there is no default password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kafka | `apache/kafka:4.3.1@sha256:77e3df9054047a88b520d0cc46e16696d3b22022e1d580aeccd2632df6532837` | Database |
| Redis Jobs | `redis:8.2` | Database |
| Celery Backtest Worker | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Redis | `redis:8.2` | Database |
| MCP Server | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/mcp) | Web service |
| Scheduler | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Kafka Audit Worker | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Strategy Evaluator | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Celery Beat | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Web | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/web) | Web service |
| Backend | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Database |
| Strategy Dispatcher | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Trading Worker | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |
| Celery Worker | [baranberkay96/quantdinger-railway](https://github.com/baranberkay96/quantdinger-railway) (branch: main) (root: /services/backend) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CLUSTER_ID` | Kafka | MkU3OEVBNTcwNTJENDM2Qk | KRaft cluster id used to format the volume on first boot (upstream compose value; not a secret). Do not change it after the first deploy. |
| `KAFKA_NODE_ID` | Kafka | 1 | Node id (single combined broker/controller). |
| `KAFKA_LOG_DIRS` | Kafka | /var/lib/kafka/data/kraft-combined-logs | Data directory inside the volume (a subdirectory, so the volume's lost+found is not taken for a partition). |
| `KAFKA_HEAP_OPTS` | Kafka | -Xms256m -Xmx768m | JVM heap (upstream compose value). |
| `KAFKA_LISTENERS` | Kafka | PLAINTEXT://[::]:9092,CONTROLLER://[::]:9093 | Listeners on all IPv6 and IPv4 addresses (librdkafka clients try IPv6 first). |
| `KAFKA_PROCESS_ROLES` | Kafka | broker,controller | KRaft combined mode (no ZooKeeper). |
| `KAFKA_NUM_PARTITIONS` | Kafka | 6 | Partitions of auto-created topics (upstream compose value). |
| `KAFKA_ADVERTISED_LISTENERS` | Kafka | - | Address clients are told to use (private network only). |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | Kafka | 1@localhost:9093 | Controller quorum. localhost on purpose: a service cannot resolve its own private name while it boots. |
| `KAFKA_CONTROLLER_LISTENER_NAMES` | Kafka | CONTROLLER | Controller listener. |
| `KAFKA_INTER_BROKER_LISTENER_NAME` | Kafka | PLAINTEXT | Inter-broker listener. |
| `KAFKA_OFFSETS_TOPIC_NUM_PARTITIONS` | Kafka | 12 | Upstream compose value. |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR` | Kafka | 1 | Single node. |
| `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP` | Kafka | CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT | Listener protocols (private network, no TLS). |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS` | Kafka | 0 | Start consumer groups immediately. |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | Kafka | 1 | Single node. |
| `KAFKA_TRANSACTION_STATE_LOG_NUM_PARTITIONS` | Kafka | 12 | Upstream compose value. |
| `KAFKA_SHARE_COORDINATOR_STATE_TOPIC_MIN_ISR` | Kafka | 1 | Single node. |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` | Kafka | 1 | Single node. |
| `KAFKA_SHARE_COORDINATOR_STATE_TOPIC_REPLICATION_FACTOR` | Kafka | 1 | Single node. |
| `REDISHOST` | Redis Jobs | - | Private hostname of this Redis. |
| `REDISPORT` | Redis Jobs | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis Jobs | default | Redis user. |
| `REDIS_URL` | Redis Jobs | - | Private connection string. |
| `REDISPASSWORD` | Redis Jobs | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis Jobs | (secret) | Password, generated at deploy. |
| `REDIS_MAXMEMORY` | Redis Jobs | 512mb | Memory cap of the job queue. noeviction: when full, new jobs are refused instead of silently dropping queued ones (upstream: 512mb, AOF everysec). |
| `TZ` | Celery Backtest Worker | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Celery Backtest Worker | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Celery Backtest Worker | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Celery Backtest Worker | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Celery Backtest Worker | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Celery Backtest Worker | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Celery Backtest Worker | - | Cache Redis host (private network). |
| `REDIS_PORT` | Celery Backtest Worker | - | Cache Redis port. |
| `SECRET_KEY` | Celery Backtest Worker | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Celery Backtest Worker | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Celery Backtest Worker | 12 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Celery Backtest Worker | 2 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Celery Backtest Worker | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Celery Backtest Worker | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Celery Backtest Worker | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Celery Backtest Worker | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Celery Backtest Worker | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Celery Backtest Worker | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Celery Backtest Worker | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Celery Backtest Worker | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Celery Backtest Worker | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Celery Backtest Worker | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Celery Backtest Worker | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Celery Backtest Worker | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Celery Backtest Worker | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Celery Backtest Worker | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Celery Backtest Worker | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Celery Backtest Worker | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `MINIMAX_API_KEY` | Celery Backtest Worker | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Celery Backtest Worker | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Celery Backtest Worker | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Celery Backtest Worker | celery | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Celery Backtest Worker | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Celery Backtest Worker | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Celery Backtest Worker | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Celery Backtest Worker | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Celery Backtest Worker | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Celery Backtest Worker | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Celery Backtest Worker | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Celery Backtest Worker | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Celery Backtest Worker | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Celery Backtest Worker | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Celery Backtest Worker | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Celery Backtest Worker | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Celery Backtest Worker | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Celery Backtest Worker | quantdinger-celery-backtest-worker | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Celery Backtest Worker | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Celery Backtest Worker | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Celery Backtest Worker | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Celery Backtest Worker | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Celery Backtest Worker | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Celery Backtest Worker | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Celery Backtest Worker | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Celery Backtest Worker | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Celery Backtest Worker | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Celery Backtest Worker | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Celery Backtest Worker | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Celery Backtest Worker | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Celery Backtest Worker | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Celery Backtest Worker | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Celery Backtest Worker | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Celery Backtest Worker | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Celery Backtest Worker | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Celery Backtest Worker | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Celery Backtest Worker | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Celery Backtest Worker | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Celery Backtest Worker | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Celery Backtest Worker | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `CELERY_MAX_TASKS_PER_CHILD` | Celery Backtest Worker | 1 | Recycle the backtest process after every task (upstream setting). |
| `CELERY_BACKTEST_CONCURRENCY` | Celery Backtest Worker | 1 | Parallel backtests (each needs up to CELERY_BACKTEST_MAX_MEMORY_KB). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Celery Backtest Worker | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Celery Backtest Worker | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `CELERY_BACKTEST_MAX_MEMORY_KB` | Celery Backtest Worker | 1572864 | Memory limit per backtest process in KiB (1.5 GiB); the process is replaced after each task. |
| `BACKTEST_KLINE_CACHE_MAX_BYTES` | Celery Backtest Worker | 134217728 | Per-process candle cache (128 MiB). |
| `CELERY_MAX_MEMORY_PER_CHILD_KB` | Celery Backtest Worker | 1572864 | Same limit for the Celery app configuration. |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Celery Backtest Worker | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `STRATEGY_SHARED_FRAME_CACHE_MAX_BYTES` | Celery Backtest Worker | 268435456 | Per-process strategy frame cache (256 MiB). |
| `REDISHOST` | Redis | - | Private hostname of this Redis. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis user. |
| `REDIS_URL` | Redis | - | Private connection string. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated at deploy. |
| `REDIS_MAXMEMORY` | Redis | 128mb | Memory cap of the cache; least recently used keys are evicted (upstream: 128mb, allkeys-lru, no persistence). |
| `PORT` | MCP Server | 7800 | Port Railway health-checks (MCP endpoint: /mcp). |
| `QUANTDINGER_BASE_URL` | MCP Server | - | QuantDinger API on the private network. |
| `QUANTDINGER_MCP_HOST` | MCP Server | 0.0.0.0 | Bind address (IPv4; Railway's proxy and healthcheck connect over IPv4). |
| `QUANTDINGER_MCP_PORT` | MCP Server | 7800 | Port of the MCP server. |
| `QUANTDINGER_TIMEOUT_S` | MCP Server | 60 | Timeout for calls to the QuantDinger API, in seconds. |
| `QUANTDINGER_AGENT_TOKEN` | MCP Server | (secret) | Agent Token (qd_agent_...) the MCP server acts with. Empty until you issue one: QuantDinger -> Profile -> My Agent Token (paper-only recommended). Until then the endpoint answers 503. |
| `QUANTDINGER_MCP_TRANSPORT` | MCP Server | streamable-http | MCP transport (streamable-http on /mcp, or sse). |
| `QUANTDINGER_MCP_AUTH_TOKEN` | MCP Server | (secret) | Bearer token MCP clients must send (Authorization: Bearer ...), generated at deploy. Keep it secret. |
| `QUANTDINGER_MCP_PUBLIC_URL` | MCP Server | - | Public https origin of this service (change it when you add a custom domain). |
| `TZ` | Scheduler | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Scheduler | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Scheduler | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Scheduler | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Scheduler | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Scheduler | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Scheduler | - | Cache Redis host (private network). |
| `REDIS_PORT` | Scheduler | - | Cache Redis port. |
| `SECRET_KEY` | Scheduler | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Scheduler | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Scheduler | 12 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Scheduler | 2 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Scheduler | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Scheduler | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Scheduler | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Scheduler | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Scheduler | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Scheduler | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Scheduler | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Scheduler | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Scheduler | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Scheduler | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Scheduler | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Scheduler | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Scheduler | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Scheduler | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Scheduler | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Scheduler | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `MINIMAX_API_KEY` | Scheduler | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Scheduler | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Scheduler | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Scheduler | scheduler | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Scheduler | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Scheduler | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Scheduler | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Scheduler | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Scheduler | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Scheduler | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Scheduler | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Scheduler | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Scheduler | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Scheduler | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Scheduler | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Scheduler | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Scheduler | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Scheduler | quantdinger-scheduler | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Scheduler | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Scheduler | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Scheduler | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Scheduler | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Scheduler | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Scheduler | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Scheduler | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Scheduler | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Scheduler | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Scheduler | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Scheduler | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Scheduler | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Scheduler | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Scheduler | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Scheduler | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Scheduler | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Scheduler | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Scheduler | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Scheduler | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Scheduler | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Scheduler | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Scheduler | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Scheduler | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Scheduler | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Scheduler | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot (QuantDinger's tables live here). |
| `DATABASE_URL` | Postgres | - | Private connection string (Railway convention). |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only, safe in URLs). |
| `TZ` | Kafka Audit Worker | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Kafka Audit Worker | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Kafka Audit Worker | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Kafka Audit Worker | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Kafka Audit Worker | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Kafka Audit Worker | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Kafka Audit Worker | - | Cache Redis host (private network). |
| `REDIS_PORT` | Kafka Audit Worker | - | Cache Redis port. |
| `SECRET_KEY` | Kafka Audit Worker | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Kafka Audit Worker | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Kafka Audit Worker | 3 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Kafka Audit Worker | 1 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Kafka Audit Worker | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Kafka Audit Worker | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Kafka Audit Worker | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Kafka Audit Worker | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Kafka Audit Worker | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Kafka Audit Worker | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Kafka Audit Worker | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Kafka Audit Worker | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Kafka Audit Worker | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Kafka Audit Worker | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Kafka Audit Worker | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Kafka Audit Worker | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Kafka Audit Worker | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Kafka Audit Worker | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Kafka Audit Worker | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Kafka Audit Worker | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `MINIMAX_API_KEY` | Kafka Audit Worker | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Kafka Audit Worker | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Kafka Audit Worker | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Kafka Audit Worker | kafka-audit | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Kafka Audit Worker | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Kafka Audit Worker | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Kafka Audit Worker | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Kafka Audit Worker | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Kafka Audit Worker | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Kafka Audit Worker | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Kafka Audit Worker | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Kafka Audit Worker | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Kafka Audit Worker | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Kafka Audit Worker | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Kafka Audit Worker | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Kafka Audit Worker | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Kafka Audit Worker | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Kafka Audit Worker | quantdinger-kafka-audit | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Kafka Audit Worker | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Kafka Audit Worker | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Kafka Audit Worker | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Kafka Audit Worker | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_AUDIT_GROUP_ID` | Kafka Audit Worker | quantdinger-runtime-audit-v1 | Kafka consumer group. |
| `KAFKA_DLQ_PARTITIONS` | Kafka Audit Worker | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Kafka Audit Worker | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Kafka Audit Worker | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Kafka Audit Worker | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Kafka Audit Worker | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Kafka Audit Worker | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Kafka Audit Worker | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Kafka Audit Worker | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka Audit Worker | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Kafka Audit Worker | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Kafka Audit Worker | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Kafka Audit Worker | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Kafka Audit Worker | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Kafka Audit Worker | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Kafka Audit Worker | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Kafka Audit Worker | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Kafka Audit Worker | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Kafka Audit Worker | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Kafka Audit Worker | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Kafka Audit Worker | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Kafka Audit Worker | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `TZ` | Strategy Evaluator | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Strategy Evaluator | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Strategy Evaluator | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Strategy Evaluator | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Strategy Evaluator | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Strategy Evaluator | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Strategy Evaluator | - | Cache Redis host (private network). |
| `REDIS_PORT` | Strategy Evaluator | - | Cache Redis port. |
| `SECRET_KEY` | Strategy Evaluator | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Strategy Evaluator | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Strategy Evaluator | 16 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Strategy Evaluator | 2 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Strategy Evaluator | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Strategy Evaluator | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Strategy Evaluator | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Strategy Evaluator | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Strategy Evaluator | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Strategy Evaluator | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Strategy Evaluator | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Strategy Evaluator | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Strategy Evaluator | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Strategy Evaluator | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Strategy Evaluator | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Strategy Evaluator | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Strategy Evaluator | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Strategy Evaluator | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Strategy Evaluator | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Strategy Evaluator | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `KAFKA_CLIENT_ID` | Strategy Evaluator | quantdinger-strategy-evaluator | Kafka client id. |
| `MINIMAX_API_KEY` | Strategy Evaluator | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Strategy Evaluator | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Strategy Evaluator | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Strategy Evaluator | strategy-evaluator | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Strategy Evaluator | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Strategy Evaluator | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Strategy Evaluator | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Strategy Evaluator | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Strategy Evaluator | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Strategy Evaluator | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Strategy Evaluator | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Strategy Evaluator | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Strategy Evaluator | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Strategy Evaluator | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Strategy Evaluator | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Strategy Evaluator | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Strategy Evaluator | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Strategy Evaluator | quantdinger-strategy-evaluator | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Strategy Evaluator | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Strategy Evaluator | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Strategy Evaluator | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Strategy Evaluator | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Strategy Evaluator | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Strategy Evaluator | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Strategy Evaluator | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Strategy Evaluator | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Strategy Evaluator | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Strategy Evaluator | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Strategy Evaluator | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Strategy Evaluator | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Strategy Evaluator | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Strategy Evaluator | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Strategy Evaluator | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Strategy Evaluator | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Strategy Evaluator | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Strategy Evaluator | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Strategy Evaluator | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Strategy Evaluator | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Strategy Evaluator | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Strategy Evaluator | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Strategy Evaluator | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Strategy Evaluator | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Strategy Evaluator | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `KAFKA_STRATEGY_EVALUATOR_GROUP_ID` | Strategy Evaluator | quantdinger-strategy-evaluator-active-v1 | Kafka consumer group. |
| `TZ` | Celery Beat | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Celery Beat | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Celery Beat | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Celery Beat | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Celery Beat | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Celery Beat | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Celery Beat | - | Cache Redis host (private network). |
| `REDIS_PORT` | Celery Beat | - | Cache Redis port. |
| `SECRET_KEY` | Celery Beat | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Celery Beat | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Celery Beat | 2 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Celery Beat | 1 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Celery Beat | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Celery Beat | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Celery Beat | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Celery Beat | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Celery Beat | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Celery Beat | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Celery Beat | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Celery Beat | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Celery Beat | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Celery Beat | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Celery Beat | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Celery Beat | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Celery Beat | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Celery Beat | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Celery Beat | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Celery Beat | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `MINIMAX_API_KEY` | Celery Beat | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Celery Beat | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Celery Beat | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Celery Beat | celery | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Celery Beat | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Celery Beat | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Celery Beat | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Celery Beat | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Celery Beat | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Celery Beat | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Celery Beat | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Celery Beat | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Celery Beat | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Celery Beat | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Celery Beat | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Celery Beat | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Celery Beat | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Celery Beat | quantdinger-celery-beat | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Celery Beat | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Celery Beat | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Celery Beat | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Celery Beat | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Celery Beat | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Celery Beat | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Celery Beat | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Celery Beat | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Celery Beat | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Celery Beat | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Celery Beat | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Celery Beat | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Celery Beat | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Celery Beat | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Celery Beat | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Celery Beat | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Celery Beat | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Celery Beat | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Celery Beat | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Celery Beat | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Celery Beat | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Celery Beat | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Celery Beat | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Celery Beat | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Celery Beat | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `PORT` | Web | 80 | Port nginx listens on (public domain target and healthcheck). |
| `BACKEND_URL` | Web | - | Backend API on the private network; nginx proxies /api/ to it and re-resolves the name every 10 s. |
| `NGINX_RESOLVER` | Web | - | Optional DNS server for nginx. Empty = the container's resolver from /etc/resolv.conf (Railway private DNS). |
| `NGINX_TRUST_FORWARDED_FOR` | Web | true | Take the visitor IP from X-Forwarded-For sent by Railway's proxy (private addresses only), so login rate limits see real client IPs. |
| `QUANTDINGER_FRONTEND_IMAGE` | Web | ghcr.io/openbyteinc/quantdinger-frontend:5.8.4@sha256:fc993eb1eef5152097e95db8969691692b7c02272055fc801e2c603761c09b8d | Web UI image (build argument), pinned to QuantDinger 5.8.4 by digest. Keep it on the same release as QUANTDINGER_BACKEND_IMAGE on Backend. |
| `TZ` | Backend | UTC | Time zone of all backend processes and Celery schedules (upstream's compose default is Asia/Shanghai). |
| `PORT` | Backend | 5000 | Port Railway health-checks (gunicorn listens on [::]:5000). Never add a public domain: Web proxies /api. |
| `DB_TYPE` | Backend | postgresql | Database type. |
| `REDIS_DB` | Backend | 0 | Redis database of the cache. |
| `LOG_LEVEL` | Backend | INFO | Log level (DEBUG, INFO, WARNING, ERROR). |
| `ADMIN_USER` | Backend | (secret) | Username of the first administrator, created on the first start (3-50 letters, digits or underscores). |
| `LOG_FORMAT` | Backend | json | Log format (json or text). |
| `REDIS_HOST` | Backend | - | Cache Redis host (private network). |
| `REDIS_PORT` | Backend | - | Cache Redis port. |
| `SECRET_KEY` | Backend | (secret) | JWT/session signing key, generated at deploy and shared by every backend process. Changing it signs everyone out. |
| `ADMIN_EMAIL` | Backend | - | Optional email of the first administrator (password recovery, notifications). |
| `DB_POOL_MAX` | Backend | 12 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Backend | 2 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Backend | - | Optional. Model name for CUSTOM_API_URL. |
| `DATABASE_URL` | Backend | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Backend | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Backend | (secret) | Optional. xAI Grok API key (LLM_PROVIDER=grok). |
| `LLM_PROVIDER` | Backend | openrouter | AI provider: openrouter, openai, google, deepseek, grok, minimax, atlascloud or custom (any OpenAI-compatible API). Optional: the app runs without AI keys. |
| `OPENAI_MODEL` | Backend | gpt-5.4 | OpenAI model (upstream default). |
| `CACHE_ENABLED` | Backend | true | Use the Redis cache. |
| `QD_THREAD_CAP` | Backend | 4 | Template wrapper: upper limit for native thread pools (numpy/BLAS), also capped by the service's CPU quota. |
| `ADMIN_PASSWORD` | Backend | (secret) | Password of the first administrator, generated at deploy. Used once to create the account; change your password in the app afterwards. |
| `CUSTOM_API_KEY` | Backend | (secret) | Optional. API key for CUSTOM_API_URL. |
| `CUSTOM_API_URL` | Backend | - | Optional. Base URL of any OpenAI-compatible API, ending in /v1 (LLM_PROVIDER=custom). |
| `GOOGLE_API_KEY` | Backend | (secret) | Optional. Google Gemini API key (LLM_PROVIDER=google). |
| `OPENAI_API_KEY` | Backend | (secret) | Optional. OpenAI API key (LLM_PROVIDER=openai). |
| `REDIS_PASSWORD` | Backend | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Backend | false | Credits/membership billing module (upstream default off). |
| `FINNHUB_API_KEY` | Backend | (secret) | Optional. Finnhub key (US stock quotes, profiles, news). |
| `MINIMAX_API_KEY` | Backend | (secret) | Optional. MiniMax API key (LLM_PROVIDER=minimax). |
| `OPENAI_BASE_URL` | Backend | https://api.openai.com/v1 | OpenAI API base URL. |
| `OPENAPI_ENABLED` | Backend | false | Interactive API docs at /api/docs (off in production upstream). |
| `PYTHON_API_HOST` | Backend | [::] | Bind address of gunicorn (dual-stack IPv4/IPv6 for the private network). |
| `PYTHON_API_PORT` | Backend | 5000 | Port of the API (Web proxies to it). |
| `QD_PROCESS_ROLE` | Backend | api | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Backend | (secret) | Optional. Tavily key(s) for AI web/news search (comma-separated). |
| `CELERY_BROKER_DB` | Backend | 0 | Redis Jobs database of the Celery broker. |
| `CELERY_RESULT_DB` | Backend | 1 | Redis Jobs database of the Celery results. |
| `DEEPSEEK_API_KEY` | Backend | (secret) | Optional. DeepSeek API key (LLM_PROVIDER=deepseek). |
| `GUNICORN_THREADS` | Backend | 4 | Threads per gunicorn worker. |
| `GUNICORN_WORKERS` | Backend | 2 | Gunicorn worker processes. |
| `OPENROUTER_MODEL` | Backend | openai/gpt-5.4 | OpenRouter model id (upstream default). |
| `PYTHON_API_DEBUG` | Backend | false | Flask debug mode (never enable on a public instance). |
| `USDC_PAY_ENABLED` | Backend | false | USDC on-chain payment module (upstream default off). |
| `USDT_PAY_ENABLED` | Backend | false | USDT on-chain payment module (upstream default off). |
| `CELERY_REDIS_HOST` | Backend | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Backend | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Backend | true | Processes do not migrate on start; Backend's pre-deploy command runs the migration. |
| `OPENROUTER_API_KEY` | Backend | (secret) | Optional. OpenRouter API key (LLM_PROVIDER=openrouter). |
| `STRIPE_PAY_ENABLED` | Backend | false | Stripe payment module (upstream default off). |
| `DB_APPLICATION_NAME` | Backend | quantdinger-api | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Backend | false | Public sign-up. Off: only the administrator can create users. Sign-up also needs SMTP for verification codes. |
| `MARKETPLACE_ENABLED` | Backend | false | Strategy marketplace module (upstream default off). |
| `TWELVE_DATA_API_KEY` | Backend | (secret) | Optional. Twelve Data key (CN/HK stock candles from overseas servers). |
| `CELERY_TASKS_ENABLED` | Backend | true | Run AI jobs, backtests and maintenance through Celery (Redis Jobs). |
| `KAFKA_DLQ_PARTITIONS` | Backend | 3 | Partitions of the dead-letter topic. |
| `LIVE_TRADING_ENABLED` | Backend | false | Allows strategies in live execution mode (real orders). Off by default; paper/signal mode only. Manual Quick Trade orders are NOT covered by this switch. |
| `QUANTDINGER_ENV_FILE` | Backend | /app/data/.env | Settings file on the Backend volume (the Settings page writes here). Railway variables are written into it at every start. |
| `AGENT_GATEWAY_ENABLED` | Backend | true | Agent Gateway /api/agent/v1 (needed by the MCP Server). |
| `CELERY_REDIS_PASSWORD` | Backend | (secret) | Durable job Redis password. |
| `GUNICORN_MAX_REQUESTS` | Backend | 800 | Requests before a gunicorn worker is recycled. |
| `INDICATOR_PREVIEW_DIR` | Backend | /app/data/indicator_previews | Indicator preview images (on the volume). |
| `REDIS_CACHE_NAMESPACE` | Backend | quantdinger:cache:v1 | Key prefix of the cache. |
| `KAFKA_ORDER_PARTITIONS` | Backend | 12 | Partitions of the order topics. |
| `QD_SCHEMA_WAIT_SECONDS` | Backend | 900 | Template wrapper: how long workers wait for Backend's migration before starting anyway. |
| `BROKER_ACCOUNTS_ENABLED` | Backend | true | Shows exchange/broker account settings in the UI (upstream default). Nothing trades until you save exchange API keys yourself. |
| `DB_POOL_ACQUIRE_TIMEOUT` | Backend | 10 | Seconds to wait for a free database connection. |
| `KAFKA_BOOTSTRAP_SERVERS` | Backend | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Backend | 6 | Partitions of the market-bar topic (set before the first deploy; not changed later). |
| `MARKET_EXECUTOR_WORKERS` | Backend | 6 | Parallel market-data fetches per request. |
| `KAFKA_REPLICATION_FACTOR` | Backend | 1 | Topic replication factor (single Kafka node). |
| `MARKET_CATALOG_AUTO_SYNC` | Backend | true | Sync the market symbol catalog automatically. |
| `PROMETHEUS_MULTIPROC_DIR` | Backend | /tmp/quantdinger-prometheus | Prometheus multiprocess metrics directory (cleared on start). |
| `REFERRAL_PROGRAM_ENABLED` | Backend | false | Referral rewards (upstream default off). |
| `RESOURCE_FD_COOLDOWN_SEC` | Backend | 180 | Cooldown after file-descriptor pressure. |
| `CREDENTIAL_ENCRYPTION_KEY` | Backend | (secret) | Encrypts saved exchange/broker credentials and MFA secrets, generated at deploy. Never change it after saving credentials (they become unreadable). |
| `KAFKA_STRATEGY_PARTITIONS` | Backend | 12 | Partitions of the strategy topics. |
| `QUANTDINGER_BACKEND_IMAGE` | Backend | ghcr.io/openbyteinc/quantdinger-backend:v5.8.4@sha256:3878e94a1344a979e98b689369ed3fafe51ed065c3d51b11782b7f3dd52d4e26 | Backend image every backend-image service is built from (build argument). Pinned to QuantDinger v5.8.4 by digest; change it here to upgrade, then redeploy Backend and all workers. |
| `STRATEGY_COMMANDS_ENABLED` | Backend | true | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Backend | false | Allows live orders from Agent Tokens (MCP and the agent API). Off by default (paper orders only). |
| `PORTFOLIO_EXECUTOR_WORKERS` | Backend | 3 | Parallel portfolio fetches per request. |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Backend | true | Publish bar-close, strategy and order events to Kafka. |
| `QUANTDINGER_DEPLOYMENT_MODE` | Backend | self_hosted | Deployment mode (self_hosted, or saas for a multi-tenant service). |
| `GUNICORN_MAX_REQUESTS_JITTER` | Backend | 100 | Random jitter for the recycling above. |
| `BACKTEST_KLINE_CACHE_MAX_BYTES` | Backend | 134217728 | Per-process candle cache (128 MiB). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Backend | 86400 | Market catalog sync interval in seconds. |
| `PORTFOLIO_MONITOR_DUE_BATCH_LIMIT` | Backend | 5 | Portfolio monitor batch size. |
| `STRATEGY_SHARED_FRAME_CACHE_MAX_BYTES` | Backend | 268435456 | Per-process strategy frame cache (256 MiB). |
| `TZ` | Strategy Dispatcher | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Strategy Dispatcher | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Strategy Dispatcher | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Strategy Dispatcher | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Strategy Dispatcher | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Strategy Dispatcher | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Strategy Dispatcher | - | Cache Redis host (private network). |
| `REDIS_PORT` | Strategy Dispatcher | - | Cache Redis port. |
| `SECRET_KEY` | Strategy Dispatcher | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Strategy Dispatcher | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Strategy Dispatcher | 4 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Strategy Dispatcher | 1 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Strategy Dispatcher | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Strategy Dispatcher | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Strategy Dispatcher | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Strategy Dispatcher | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Strategy Dispatcher | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Strategy Dispatcher | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Strategy Dispatcher | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Strategy Dispatcher | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Strategy Dispatcher | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Strategy Dispatcher | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Strategy Dispatcher | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Strategy Dispatcher | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Strategy Dispatcher | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Strategy Dispatcher | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Strategy Dispatcher | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Strategy Dispatcher | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `KAFKA_CLIENT_ID` | Strategy Dispatcher | quantdinger-strategy-dispatcher | Kafka client id. |
| `MINIMAX_API_KEY` | Strategy Dispatcher | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Strategy Dispatcher | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Strategy Dispatcher | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Strategy Dispatcher | strategy-dispatcher | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Strategy Dispatcher | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Strategy Dispatcher | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Strategy Dispatcher | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Strategy Dispatcher | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Strategy Dispatcher | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Strategy Dispatcher | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Strategy Dispatcher | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Strategy Dispatcher | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Strategy Dispatcher | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Strategy Dispatcher | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Strategy Dispatcher | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Strategy Dispatcher | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Strategy Dispatcher | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Strategy Dispatcher | quantdinger-strategy-dispatcher | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Strategy Dispatcher | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Strategy Dispatcher | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Strategy Dispatcher | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Strategy Dispatcher | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Strategy Dispatcher | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Strategy Dispatcher | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Strategy Dispatcher | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Strategy Dispatcher | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Strategy Dispatcher | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Strategy Dispatcher | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Strategy Dispatcher | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Strategy Dispatcher | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Strategy Dispatcher | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Strategy Dispatcher | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Strategy Dispatcher | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Strategy Dispatcher | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Strategy Dispatcher | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Strategy Dispatcher | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Strategy Dispatcher | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Strategy Dispatcher | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Strategy Dispatcher | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Strategy Dispatcher | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Strategy Dispatcher | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Strategy Dispatcher | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `KAFKA_STRATEGY_DISPATCH_GROUP_ID` | Strategy Dispatcher | quantdinger-strategy-dispatch-v1 | Kafka consumer group. |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Strategy Dispatcher | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `TZ` | Trading Worker | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Trading Worker | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Trading Worker | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Trading Worker | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Trading Worker | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Trading Worker | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Trading Worker | - | Cache Redis host (private network). |
| `REDIS_PORT` | Trading Worker | - | Cache Redis port. |
| `SECRET_KEY` | Trading Worker | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Trading Worker | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Trading Worker | 32 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Trading Worker | 4 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Trading Worker | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Trading Worker | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Trading Worker | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Trading Worker | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Trading Worker | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Trading Worker | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Trading Worker | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Trading Worker | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Trading Worker | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Trading Worker | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Trading Worker | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Trading Worker | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Trading Worker | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Trading Worker | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Trading Worker | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Trading Worker | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `KAFKA_CLIENT_ID` | Trading Worker | quantdinger-trading | Kafka client id. |
| `MINIMAX_API_KEY` | Trading Worker | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Trading Worker | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Trading Worker | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Trading Worker | trading | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Trading Worker | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Trading Worker | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Trading Worker | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Trading Worker | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Trading Worker | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Trading Worker | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Trading Worker | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Trading Worker | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Trading Worker | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Trading Worker | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Trading Worker | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `OPENROUTER_API_KEY` | Trading Worker | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Trading Worker | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Trading Worker | quantdinger-trading | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Trading Worker | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Trading Worker | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Trading Worker | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Trading Worker | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Trading Worker | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Trading Worker | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Trading Worker | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Trading Worker | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Trading Worker | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Trading Worker | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Trading Worker | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Trading Worker | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Trading Worker | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Trading Worker | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Trading Worker | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Trading Worker | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Trading Worker | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Trading Worker | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Trading Worker | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Trading Worker | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Trading Worker | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Trading Worker | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Trading Worker | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Trading Worker | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Trading Worker | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |
| `TZ` | Celery Worker | - | Same as TZ on Backend (change it there). |
| `DB_TYPE` | Celery Worker | - | Same as DB_TYPE on Backend (change it there). |
| `REDIS_DB` | Celery Worker | - | Same as REDIS_DB on Backend (change it there). |
| `LOG_LEVEL` | Celery Worker | - | Same as LOG_LEVEL on Backend (change it there). |
| `ADMIN_USER` | Celery Worker | (secret) | Same as ADMIN_USER on Backend (change it there). |
| `LOG_FORMAT` | Celery Worker | - | Same as LOG_FORMAT on Backend (change it there). |
| `REDIS_HOST` | Celery Worker | - | Cache Redis host (private network). |
| `REDIS_PORT` | Celery Worker | - | Cache Redis port. |
| `SECRET_KEY` | Celery Worker | (secret) | Same as SECRET_KEY on Backend (change it there). |
| `ADMIN_EMAIL` | Celery Worker | - | Same as ADMIN_EMAIL on Backend (change it there). |
| `DB_POOL_MAX` | Celery Worker | 12 | Connection pool limit of this process (keep the sum of all pools below Postgres max_connections=200). |
| `DB_POOL_MIN` | Celery Worker | 2 | Connections this process keeps open. |
| `CUSTOM_MODEL` | Celery Worker | - | Same as CUSTOM_MODEL on Backend (change it there). |
| `DATABASE_URL` | Celery Worker | - | Postgres connection string (private network). |
| `FRONTEND_URL` | Celery Worker | - | Public web origin (CORS, OAuth redirects). Change it when you add a custom domain to Web. |
| `GROK_API_KEY` | Celery Worker | (secret) | Same as GROK_API_KEY on Backend (change it there). |
| `LLM_PROVIDER` | Celery Worker | - | Same as LLM_PROVIDER on Backend (change it there). |
| `OPENAI_MODEL` | Celery Worker | - | Same as OPENAI_MODEL on Backend (change it there). |
| `CACHE_ENABLED` | Celery Worker | - | Same as CACHE_ENABLED on Backend (change it there). |
| `QD_THREAD_CAP` | Celery Worker | - | Same as QD_THREAD_CAP on Backend (change it there). |
| `ADMIN_PASSWORD` | Celery Worker | (secret) | Same as ADMIN_PASSWORD on Backend (change it there). |
| `CUSTOM_API_KEY` | Celery Worker | (secret) | Same as CUSTOM_API_KEY on Backend (change it there). |
| `CUSTOM_API_URL` | Celery Worker | - | Same as CUSTOM_API_URL on Backend (change it there). |
| `GOOGLE_API_KEY` | Celery Worker | (secret) | Same as GOOGLE_API_KEY on Backend (change it there). |
| `OPENAI_API_KEY` | Celery Worker | (secret) | Same as OPENAI_API_KEY on Backend (change it there). |
| `REDIS_PASSWORD` | Celery Worker | (secret) | Cache Redis password. |
| `BILLING_ENABLED` | Celery Worker | - | Same as BILLING_ENABLED on Backend (change it there). |
| `FINNHUB_API_KEY` | Celery Worker | (secret) | Same as FINNHUB_API_KEY on Backend (change it there). |
| `MINIMAX_API_KEY` | Celery Worker | (secret) | Same as MINIMAX_API_KEY on Backend (change it there). |
| `OPENAI_BASE_URL` | Celery Worker | - | Same as OPENAI_BASE_URL on Backend (change it there). |
| `OPENAPI_ENABLED` | Celery Worker | - | Same as OPENAPI_ENABLED on Backend (change it there). |
| `QD_PROCESS_ROLE` | Celery Worker | celery | Process role (the start command enforces it). |
| `TAVILY_API_KEYS` | Celery Worker | (secret) | Same as TAVILY_API_KEYS on Backend (change it there). |
| `CELERY_BROKER_DB` | Celery Worker | - | Same as CELERY_BROKER_DB on Backend (change it there). |
| `CELERY_RESULT_DB` | Celery Worker | - | Same as CELERY_RESULT_DB on Backend (change it there). |
| `DEEPSEEK_API_KEY` | Celery Worker | (secret) | Same as DEEPSEEK_API_KEY on Backend (change it there). |
| `OPENROUTER_MODEL` | Celery Worker | - | Same as OPENROUTER_MODEL on Backend (change it there). |
| `PYTHON_API_DEBUG` | Celery Worker | - | Same as PYTHON_API_DEBUG on Backend (change it there). |
| `USDC_PAY_ENABLED` | Celery Worker | - | Same as USDC_PAY_ENABLED on Backend (change it there). |
| `USDT_PAY_ENABLED` | Celery Worker | - | Same as USDT_PAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_HOST` | Celery Worker | - | Durable job Redis host (Celery broker and results). |
| `CELERY_REDIS_PORT` | Celery Worker | - | Durable job Redis port. |
| `SKIP_AUTO_MIGRATE` | Celery Worker | - | Same as SKIP_AUTO_MIGRATE on Backend (change it there). |
| `CELERY_CONCURRENCY` | Celery Worker | 2 | Celery processes for the ai and maintenance queues. |
| `OPENROUTER_API_KEY` | Celery Worker | (secret) | Same as OPENROUTER_API_KEY on Backend (change it there). |
| `STRIPE_PAY_ENABLED` | Celery Worker | - | Same as STRIPE_PAY_ENABLED on Backend (change it there). |
| `DB_APPLICATION_NAME` | Celery Worker | quantdinger-celery-worker | Name shown in pg_stat_activity. |
| `ENABLE_REGISTRATION` | Celery Worker | - | Same as ENABLE_REGISTRATION on Backend (change it there). |
| `MARKETPLACE_ENABLED` | Celery Worker | - | Same as MARKETPLACE_ENABLED on Backend (change it there). |
| `TWELVE_DATA_API_KEY` | Celery Worker | (secret) | Same as TWELVE_DATA_API_KEY on Backend (change it there). |
| `CELERY_TASKS_ENABLED` | Celery Worker | - | Same as CELERY_TASKS_ENABLED on Backend (change it there). |
| `KAFKA_DLQ_PARTITIONS` | Celery Worker | - | Same as KAFKA_DLQ_PARTITIONS on Backend (change it there). |
| `LIVE_TRADING_ENABLED` | Celery Worker | - | Same as LIVE_TRADING_ENABLED on Backend (change it there). |
| `AGENT_GATEWAY_ENABLED` | Celery Worker | - | Same as AGENT_GATEWAY_ENABLED on Backend (change it there). |
| `CELERY_REDIS_PASSWORD` | Celery Worker | (secret) | Durable job Redis password. |
| `REDIS_CACHE_NAMESPACE` | Celery Worker | - | Same as REDIS_CACHE_NAMESPACE on Backend (change it there). |
| `KAFKA_ORDER_PARTITIONS` | Celery Worker | - | Same as KAFKA_ORDER_PARTITIONS on Backend (change it there). |
| `QD_SCHEMA_WAIT_SECONDS` | Celery Worker | - | Same as QD_SCHEMA_WAIT_SECONDS on Backend (change it there). |
| `BROKER_ACCOUNTS_ENABLED` | Celery Worker | - | Same as BROKER_ACCOUNTS_ENABLED on Backend (change it there). |
| `KAFKA_BOOTSTRAP_SERVERS` | Celery Worker | - | Kafka broker (private network). |
| `KAFKA_MARKET_PARTITIONS` | Celery Worker | - | Same as KAFKA_MARKET_PARTITIONS on Backend (change it there). |
| `KAFKA_REPLICATION_FACTOR` | Celery Worker | - | Same as KAFKA_REPLICATION_FACTOR on Backend (change it there). |
| `MARKET_CATALOG_AUTO_SYNC` | Celery Worker | - | Same as MARKET_CATALOG_AUTO_SYNC on Backend (change it there). |
| `REFERRAL_PROGRAM_ENABLED` | Celery Worker | - | Same as REFERRAL_PROGRAM_ENABLED on Backend (change it there). |
| `CREDENTIAL_ENCRYPTION_KEY` | Celery Worker | (secret) | Same as CREDENTIAL_ENCRYPTION_KEY on Backend (change it there). |
| `KAFKA_STRATEGY_PARTITIONS` | Celery Worker | - | Same as KAFKA_STRATEGY_PARTITIONS on Backend (change it there). |
| `QUANTDINGER_BACKEND_IMAGE` | Celery Worker | - | Same as QUANTDINGER_BACKEND_IMAGE on Backend (change it there). |
| `STRATEGY_COMMANDS_ENABLED` | Celery Worker | false | Accepts strategy start/stop commands (API process only). |
| `AGENT_LIVE_TRADING_ENABLED` | Celery Worker | - | Same as AGENT_LIVE_TRADING_ENABLED on Backend (change it there). |
| `KAFKA_EVENT_PUBLISH_ENABLED` | Celery Worker | - | Same as KAFKA_EVENT_PUBLISH_ENABLED on Backend (change it there). |
| `QUANTDINGER_DEPLOYMENT_MODE` | Celery Worker | - | Same as QUANTDINGER_DEPLOYMENT_MODE on Backend (change it there). |
| `MARKET_CATALOG_SYNC_INTERVAL_SEC` | Celery Worker | - | Same as MARKET_CATALOG_SYNC_INTERVAL_SEC on Backend (change it there). |

## Configuration

- **Volume:** `/var/lib/kafka/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --dir $RAILWAY_VOLUME_MOUNT_PATH --appendonly yes --appendfsync everysec --save 60 1000 --maxmemory $REDIS_MAXMEMORY --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Start command:** `/usr/local/bin/railway-quantdinger celery-backtest`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save '' --appendonly no --maxmemory $REDIS_MAXMEMORY --maxmemory-policy allkeys-lru"`
- **Healthcheck:** `/.well-known/oauth-protected-resource`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/usr/local/bin/railway-quantdinger scheduler`
- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=* -c max_connections=200 -c shared_buffers=256MB`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/usr/local/bin/railway-quantdinger kafka-audit`
- **Start command:** `/usr/local/bin/railway-quantdinger strategy-evaluator`
- **Start command:** `/usr/local/bin/railway-quantdinger celery-beat`
- **Healthcheck:** `/health`
- **Start command:** `/usr/local/bin/railway-quantdinger api`
- **Healthcheck:** `/api/health/ready`
- **Volume:** `/app/data`
- **Start command:** `/usr/local/bin/railway-quantdinger strategy-dispatcher`
- **Start command:** `/usr/local/bin/railway-quantdinger trading`
- **Start command:** `/usr/local/bin/railway-quantdinger celery`

**Category:** AI/ML · **Tags:** quantdinger, quant, trading, backtesting, algorithmic-trading · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/quantdinger-v5-ai-trading-research-and-b)
