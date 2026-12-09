# Deploy Trigger.dev (Official Image) on Railway

Background jobs and AI agents in TypeScript. Task runs execute on Railway.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/triggerdev-official-image)

## About

Trigger.dev is an open source platform for background jobs and AI agent workflows in TypeScript: long-running tasks with no timeouts, retries, queues, schedules, waits and realtime run updates. This template runs the full self-hosted stack (Apache-2.0, v4.9.4), **including the worker that executes your tasks**, inside one Railway project. No Trigger.dev Cloud account, no external server and no Kubernetes cluster are needed.

A self-hosted Trigger.dev has two halves. The webapp is the dashboard, API and run engine. The supervisor executes each task run in its own container, which upstream expects to get from a host Docker socket or Kubernetes. Railway provides neither, so other Railway templates either leave tasks unable to run or rent a separate server for them. Here the supervisor runs its own Docker engine inside its Railway service, so runs start right next to the webapp on the private network.

Services:

- **webapp**: dashboard, API and run engine (upstream image, public). Applies Postgres and ClickHouse migrations on every start.
- **supervisor**: dequeues runs and starts one container per run, with the machine size you pick per task enforced as a memory and CPU limit (private).
- **registry**: a password-protected Docker registry that `trigger.dev deploy` pushes your task images to (public).
- **Postgres**, **Redis**, **ClickHouse** and **Electric**: state, queues, run analytics and realtime sync (private).
- **trigger-packets** bucket: large payloads and outputs.

Every secret is generated per deploy. You type one value: your email address.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| registry | `ghcr.io/hmseeb/trigger-dev-railway-registry:v4.9.4-r3` | Web service |
| ClickHouse | `clickhouse/clickhouse-server:26.2` | Database |
| supervisor | `ghcr.io/hmseeb/trigger-dev-railway-supervisor:v4.9.4-r3` | Worker |
| Electric | `electricsql/electric:1.2.4` | Worker |
| Redis | `redis:7.4` | Database |
| webapp | `ghcr.io/triggerdotdev/trigger.dev:v4.9.4` | Web service |
| Postgres | `postgres:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | registry | 5000 | Registry port. |
| `REGISTRY_PASSWORD` | registry | (secret) | Password for docker login. |
| `REGISTRY_USERNAME` | registry | (secret) | Username for docker login. |
| `CH_DATA_PATHS` | ClickHouse | <!--
    Keeps ClickHouse's on-disk layout compatible with data volumes created by
    the previous Bitnami-based setup, which stored everything under a data/
    subdirectory of the volume. Fresh installs get the same layout. tmp lives
    outside data/ because old volumes contain a dangling tmp symlink there.
-->
<clickhouse>
    <path>/var/lib/clickhouse/data/</path>
    <tmp_path>/var/lib/clickhouse/tmp/</tmp_path>
    <user_files_path>/var/lib/clickhouse/data/user_files/</user_files_path>
    <format_schema_path>/var/lib/clickhouse/data/format_schemas/</format_schema_path>
    <user_directories>
        <local_directory>
            <path>/var/lib/clickhouse/data/access/</path>
        </local_directory>
    </user_directories>
</clickhouse>
 | Data layout under the volume. |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user. |
| `CH_USERS_OVERRIDE` | ClickHouse | <clickhouse>
    <profiles>
        <default>
            <max_threads>1</max_threads>
            <max_block_size>8192</max_block_size>
            <max_download_threads>1</max_download_threads>
            <input_format_parallel_parsing>0</input_format_parallel_parsing>
            <output_format_parallel_formatting>0</output_format_parallel_formatting>
            <!-- Samplers only feed trace_log, which is disabled -->
            <memory_profiler_step>0</memory_profiler_step>
            <memory_profiler_sample_probability>0</memory_profiler_sample_probability>
            <query_profiler_real_time_period_ns>0</query_profiler_real_time_period_ns>
            <query_profiler_cpu_time_period_ns>0</query_profiler_cpu_time_period_ns>
        </default>
    </profiles>
</clickhouse>
 | Query profile for small machines. |
| `CH_CONFIG_OVERRIDE` | ClickHouse | <clickhouse>
    <logger>
        <!--
            Possible levels: ["none", "fatal", "critical", "error", "warning", "notice", "information", "debug", "trace", "test"]
            See: https://github.com/pocoproject/poco/blob/poco-1.9.4-release/Foundation/include/Poco/Logger.h#L105-L114
        -->
        <level>warning</level>
    </logger>
    <!-- Official recommendations for systems with <16GB RAM -->
    <mark_cache_size>524288000</mark_cache_size> <!-- 500MB -->
    <concurrent_threads_soft_limit_num>1</concurrent_threads_soft_limit_num>

    <!-- ClickHouse's own telemetry, too heavy for the recommended machine size -->
    <metric_log remove="1"/>
    <asynchronous_metric_log remove="1"/>
    <trace_log remove="1"/>
    <query_thread_log remove="1"/>
    <session_log remove="1"/>
    <text_log remove="1"/>
    <zookeeper_log remove="1"/>
    <processors_profile_log remove="1"/>
    <asynchronous_insert_log remove="1"/>
    <backup_log remove="1"/>
    <latency_log remove="1"/>
    <query_metric_log remove="1"/>
    <opentelemetry_span_log remove="1"/>
    <query_views_log remove="1"/>

    <!-- A config-level ttl survives log-table recreation, unlike ALTER ... MODIFY TTL -->
    <part_log>
        <ttl>event_date + INTERVAL 7 DAY DELETE</ttl>
    </part_log>
    <query_log>
        <ttl>event_date + INTERVAL 7 DAY DELETE</ttl>
    </query_log>
    <error_log>
        <ttl>event_date + INTERVAL 30 DAY DELETE</ttl>
    </error_log>

    <!-- Profile settings only apply from users.d, see users-override.xml -->
</clickhouse>
 | Server config: small-machine limits, no telemetry tables. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password. |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Let the default user manage access. |
| `TRIGGER_API_URL` | supervisor | - | Webapp on the private network. |
| `DOCKER_REGISTRY_URL` | supervisor | - | Registry task images are pulled from. |
| `TRIGGER_WORKER_TOKEN` | supervisor | (secret) | Worker group token. |
| `MANAGED_WORKER_SECRET` | supervisor | (secret) | Shared with the webapp. |
| `DOCKER_REGISTRY_PASSWORD` | supervisor | (secret) | Registry password. |
| `DOCKER_REGISTRY_USERNAME` | supervisor | (secret) | Registry username. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | supervisor | - | Where task runs send traces and logs. |
| `TRIGGER_WORKER_INSTANCE_NAME` | supervisor | - | Name this worker reports to the webapp. |
| `PORT` | Electric | 3000 | Electric HTTP port. |
| `DATABASE_URL` | Electric | - | Postgres to replicate from. |
| `ELECTRIC_PORT` | Electric | 3000 | Electric HTTP port. |
| `ELECTRIC_INSECURE` | Electric | true | No API secret; Electric is private. |
| `ELECTRIC_LISTEN_ON_IPV6` | Electric | true | Listen on Railway's IPv6 private network. |
| `ELECTRIC_USAGE_REPORTING` | Electric | false | No telemetry. |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. |
| `PORT` | webapp | 3000 | Port the dashboard and API listen on. |
| `API_ORIGIN` | webapp | - | Public URL the SDK and CLI call. |
| `APP_ORIGIN` | webapp | - | Public URL of the dashboard. |
| `DIRECT_URL` | webapp | - | Postgres for migrations. |
| `REDIS_HOST` | webapp | - | Redis host. |
| `REDIS_PORT` | webapp | 6379 | Redis port. |
| `ADMIN_EMAIL` | webapp | - | Your email address. Only this address can sign in, and it becomes the instance admin. |
| `DATABASE_URL` | webapp | - | Postgres on the private network. |
| `LOGIN_ORIGIN` | webapp | (secret) | Public URL used in magic links. |
| `APP_LOG_LEVEL` | webapp | info | Webapp log level. |
| `CLICKHOUSE_URL` | webapp | - | ClickHouse for run analytics and logs. |
| `ENCRYPTION_KEY` | webapp | - | Encrypts environment variables you store. Never change it. |
| `REDIS_PASSWORD` | webapp | (secret) | Redis password. |
| `SESSION_SECRET` | webapp | (secret) | Signs session cookies. |
| `ELECTRIC_ORIGIN` | webapp | - | Electric sync service for realtime run updates. |
| `PROVIDER_SECRET` | webapp | (secret) | Control-plane secret. |
| `MAGIC_LINK_SECRET` | webapp | (secret) | Signs magic links. |
| `COORDINATOR_SECRET` | webapp | (secret) | Control-plane secret. |
| `REDIS_TLS_DISABLED` | webapp | true | Private network Redis has no TLS. |
| `OBJECT_STORE_REGION` | webapp | - | Bucket region. |
| `DEPLOY_REGISTRY_HOST` | webapp | - | Registry your CLI pushes task images to. |
| `TRIGGER_WORKER_TOKEN` | webapp | (secret) | Worker group token the supervisor authenticates with. |
| `MANAGED_WORKER_SECRET` | webapp | (secret) | Shared with the supervisor. |
| `OBJECT_STORE_BASE_URL` | webapp | - | Bucket for large payloads and outputs. |
| `NODE_MAX_OLD_SPACE_SIZE` | webapp | 2048 | Node heap limit in MB. |
| `RUN_REPLICATION_ENABLED` | webapp | 1 | Replicate runs from Postgres to ClickHouse. |
| `DEPLOY_REGISTRY_PASSWORD` | webapp | (secret) | Registry password. |
| `DEPLOY_REGISTRY_USERNAME` | webapp | (secret) | Registry username. |
| `DEPLOY_REGISTRY_NAMESPACE` | webapp | trigger | Image namespace in the registry. |
| `GRACEFUL_SHUTDOWN_TIMEOUT` | webapp | 1000 | Shutdown grace period in ms. |
| `TRIGGER_BOOTSTRAP_ENABLED` | webapp | 1 | Create the default worker group on first boot. |
| `OBJECT_STORE_ACCESS_KEY_ID` | webapp | - | Bucket access key. |
| `EVENT_REPOSITORY_DEFAULT_STORE` | webapp | clickhouse_v2 | Store run logs and traces in ClickHouse. |
| `OBJECT_STORE_SECRET_ACCESS_KEY` | webapp | (secret) | Bucket secret key. |
| `RUN_REPLICATION_CLICKHOUSE_URL` | webapp | - | ClickHouse target for run replication. |
| `DEV_OTEL_EXPORTER_OTLP_ENDPOINT` | webapp | - | Where `trigger dev` sends traces. |
| `REALTIME_STREAMS_DEFAULT_VERSION` | webapp | v1 | Redis-backed realtime streams (v2 needs a separate S2 server). |
| `TRIGGER_BOOTSTRAP_WORKER_GROUP_NAME` | webapp | bootstrap | Name of the default worker group. |
| `POSTGRES_DB` | Postgres | trigger | Database Trigger.dev uses. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/registry`
- **Start command:** `/bin/sh -c "printenv CH_CONFIG_OVERRIDE > /etc/clickhouse-server/config.d/override.xml && printenv CH_DATA_PATHS > /etc/clickhouse-server/config.d/data-paths.xml && printenv CH_USERS_OVERRIDE > /etc/clickhouse-server/users.d/override.xml && exec /entrypoint.sh"`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/v1/health`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --save 60 1"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv RAILWAY_WEBAPP_BOOT > /tmp/railway-boot.sh && exec /bin/sh /tmp/railway-boot.sh"`
- **Healthcheck:** `/healthcheck`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh postgres -c wal_level=logical -c max_connections=200"`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/triggerdev-official-image)
