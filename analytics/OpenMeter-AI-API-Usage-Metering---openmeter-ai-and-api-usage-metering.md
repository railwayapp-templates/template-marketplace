# Deploy OpenMeter — AI & API Usage Metering on Railway

Open-source usage-based metering & billing for AI and SaaS APIs.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmeter-ai-and-api-usage-metering)

## About

OpenMeter (openmeterio/openmeter) is the open-source usage-based metering and billing engine built for AI, LLM token tracking, API products, and DevOps SaaS. Collect, deduplicate, and aggregate millions of real-time CloudEvents in milliseconds without building custom metering pipelines from scratch.

Running OpenMeter in production requires coordinating a real-time event streaming and analytical stack: the OpenMeter Go HTTP API (openmeter-api), a dedicated background Sink Worker (openmeter-sink-worker) that flushes events into ClickHouse, a KRaft-mode Apache Kafka broker (no ZooKeeper required) for durable event ingestion, ClickHouse for real-time analytical aggregation, and PostgreSQL for meters, entitlements, customers, and billing state. This Railway template provisions all five services pre-wired over Railway's private network, pinned to OpenMeter v1.0.0-beta.241, with automatic database migrations and health checks configured out of the box.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openmeter-sink-worker | `ghcr.io/openmeterio/openmeter:v1.0.0-beta.241` | Worker |
| ClickHouse | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |
| Redpanda | `apache/kafka:3.9.0` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| openmeter-api | `ghcr.io/openmeterio/openmeter:v1.0.0-beta.241` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_URL` | openmeter-sink-worker | - | PostgreSQL connection URL referenced from Postgres service |
| `SINK_KAFKA_BROKERS` | openmeter-sink-worker | - | Kafka brokers list for sink worker consumer |
| `INGEST_KAFKA_BROKER` | openmeter-sink-worker | - | Kafka broker address on Railway private network |
| `POSTGRES_AUTOMIGRATE` | openmeter-sink-worker | false | Skip migrations in sink worker (handled by openmeter-api) |
| `AGGREGATION_CLICKHOUSE_ADDRESS` | openmeter-sink-worker | - | ClickHouse native protocol host and port |
| `SINK_KAFKA_BROKERADDRESSFAMILY` | openmeter-sink-worker | any | IP address family for Kafka sink worker consumer |
| `AGGREGATION_CLICKHOUSE_DATABASE` | openmeter-sink-worker | - | ClickHouse database name referenced from ClickHouse service |
| `AGGREGATION_CLICKHOUSE_PASSWORD` | openmeter-sink-worker | (secret) | ClickHouse password referenced from ClickHouse service |
| `AGGREGATION_CLICKHOUSE_USERNAME` | openmeter-sink-worker | (secret) | ClickHouse username referenced from ClickHouse service |
| `INGEST_KAFKA_BROKERADDRESSFAMILY` | openmeter-sink-worker | any | IP address family for Kafka ingest client |
| `DATABASE_URL` | ClickHouse | - | Private URL for ClickHouse HTTP interface |
| `CLICKHOUSE_DB` | ClickHouse | railway | Database created on first boot |
| `CLICKHOUSE_HOST` | ClickHouse | - | Railway private domain name for ClickHouse |
| `CLICKHOUSE_PORT` | ClickHouse | 8123 | ClickHouse HTTP interface port |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse username created at boot |
| `DATABASE_TCP_URL` | ClickHouse | - | Private URL for ClickHouse native protocol |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Auto-generated ClickHouse password |
| `CLICKHOUSE_NATIVE_PORT` | ClickHouse | 9000 | ClickHouse native TCP protocol port |
| `CLICKHOUSE_EXTRA_CONFIG_XML` | ClickHouse | - | Extra ClickHouse server configuration with log retention |
| `CLICKHOUSE_LOG_RETENTION_DAYS` | ClickHouse | 7 | Days ClickHouse keeps system log table rows |
| `CLUSTER_ID` | Redpanda | MkU3OEVBNTcwNTJENDM2Qk | KRaft cluster identifier for Apache Kafka |
| `KAFKA_NODE_ID` | Redpanda | 1 | Unique KRaft node ID |
| `KAFKA_LISTENERS` | Redpanda | PLAINTEXT://:9092,CONTROLLER://:9093 | Dual-stack IPv6/IPv4 listener ports for Kafka broker and controller |
| `KAFKA_PROCESS_ROLES` | Redpanda | broker,controller | Combined KRaft broker and controller roles (no ZooKeeper) |
| `KAFKA_NUM_PARTITIONS` | Redpanda | 3 | Default partition count for newly created topics |
| `KAFKA_ADVERTISED_LISTENERS` | Redpanda | - | Kafka advertised listener address on Railway private network |
| `KAFKA_CONTROLLER_QUORUM_VOTERS` | Redpanda | 1@localhost:9093 | Single-node KRaft controller voter configuration |
| `KAFKA_AUTO_CREATE_TOPICS_ENABLE` | Redpanda | true | Allow OpenMeter to automatically create required topics |
| `KAFKA_CONTROLLER_LISTENER_NAMES` | Redpanda | CONTROLLER | Listener name for KRaft controller quorum |
| `KAFKA_TRANSACTION_STATE_LOG_MIN_ISR` | Redpanda | 1 | Minimum in-sync replicas for transaction log |
| `KAFKA_LISTENER_SECURITY_PROTOCOL_MAP` | Redpanda | CONTROLLER:PLAINTEXT,PLAINTEXT:PLAINTEXT | Security protocol mapping for Kafka listeners |
| `KAFKA_GROUP_INITIAL_REBALANCE_DELAY_MS` | Redpanda | 0 | Initial consumer group rebalance delay in milliseconds |
| `KAFKA_OFFSETS_TOPIC_REPLICATION_FACTOR` | Redpanda | 1 | Replication factor for internal offsets topic |
| `KAFKA_TRANSACTION_STATE_LOG_REPLICATION_FACTOR` | Redpanda | 1 | Replication factor for transaction state log |
| `POSTGRES_DB` | Postgres | railway | Default database created when PostgreSQL initializes |
| `DATABASE_URL` | Postgres | - | Private network connection URL for PostgreSQL |
| `POSTGRES_USER` | Postgres | (secret) | Superuser username for PostgreSQL |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated superuser password for PostgreSQL |
| `PORT` | openmeter-api | 8888 | HTTP port for OpenMeter API server |
| `ADDRESS` | openmeter-api | :8888 | Bind address for OpenMeter HTTP API server |
| `POSTGRES_URL` | openmeter-api | - | PostgreSQL connection URL referenced from Postgres service |
| `PORTAL_TOKENSECRET` | openmeter-api | (secret) | Auto-generated secret for signing OpenMeter consumer portal tokens |
| `SINK_KAFKA_BROKERS` | openmeter-api | - | Kafka brokers list for sink processing |
| `INGEST_KAFKA_BROKER` | openmeter-api | - | Kafka broker address on Railway private network |
| `POSTGRES_AUTOMIGRATE` | openmeter-api | migration | Automatically run database migrations on startup |
| `AGGREGATION_CLICKHOUSE_ADDRESS` | openmeter-api | - | ClickHouse native protocol host and port |
| `SINK_KAFKA_BROKERADDRESSFAMILY` | openmeter-api | any | IP address family for Kafka sink client (any for IPv6/IPv4) |
| `AGGREGATION_CLICKHOUSE_DATABASE` | openmeter-api | - | ClickHouse database name referenced from ClickHouse service |
| `AGGREGATION_CLICKHOUSE_PASSWORD` | openmeter-api | (secret) | ClickHouse password referenced from ClickHouse service |
| `AGGREGATION_CLICKHOUSE_USERNAME` | openmeter-api | (secret) | ClickHouse username referenced from ClickHouse service |
| `INGEST_KAFKA_BROKERADDRESSFAMILY` | openmeter-api | any | IP address family for Kafka ingest client (any for IPv6/IPv4) |

## Configuration

- **Start command:** `openmeter-sink-worker`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `openmeter --address 0.0.0.0:8888`
- **Healthcheck:** `/api/v1/debug/metrics`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/openmeter-ai-and-api-usage-metering)
