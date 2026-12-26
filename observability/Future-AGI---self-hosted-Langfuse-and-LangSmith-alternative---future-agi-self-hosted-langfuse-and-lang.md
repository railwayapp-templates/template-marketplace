# Deploy Future AGI - self-hosted Langfuse and LangSmith alternative on Railway

Trace, test and improve your AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/future-agi-self-hosted-langfuse-and-lang)

## About

Future AGI shows you what your AI agents did, step by step, and scores if the answers were good. You can then test a fix before your users see it. It is an open-source, self-hosted alternative to Langfuse and LangSmith, so your prompts and customer data stay in your own project.

To host Future AGI yourself, you normally need a server with Docker, a web app, an API, a job queue, Postgres for app data and ClickHouse for traces. This template starts all of it as four services and connects them. Only the **Gateway** has a public address. The databases, the file storage and the queue stay private. All passwords are new for each deploy.

This is a community template. The Future AGI team did not make it and does not support it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:16` | Database |
| Future AGI | `futureagi/standalone:latest` | Database |
| Gateway | `caddy:2-alpine` | Web service |
| ClickHouse | `clickhouse/clickhouse-server:25.3-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | futureagi | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Made for you. |
| `PORT` | Future AGI | 8000 | Port Railway uses for the health check. Do not change. |
| `DEBUG` | Future AGI | false | Keep it false. |
| `PG_DB` | Future AGI | - | Postgres database. |
| `APP_URL` | Future AGI | - | Address used in invite and reset links. |
| `CH_HOST` | Future AGI | - | ClickHouse host on the private network. |
| `CH_PORT` | Future AGI | 9000 | ClickHouse port. |
| `CH_USER` | Future AGI | (secret) | ClickHouse user. |
| `PG_HOST` | Future AGI | - | Postgres host on the private network. |
| `PG_PORT` | Future AGI | 5432 | Postgres port. |
| `PG_USER` | Future AGI | (secret) | Postgres user. |
| `BASE_URL` | Future AGI | - | Public address of the API. |
| `ENV_TYPE` | Future AGI | local | Setting from the project's own install. |
| `FI_CH_URL` | Future AGI | - | ClickHouse address for the trace collector. |
| `MINIO_URL` | Future AGI | - | Address for file downloads. |
| `REDIS_URL` | Future AGI | - | Built-in Redis address. |
| `S3_BUCKET` | Future AGI | futureagi | Storage bucket. The Gateway route /futureagi uses this name. |
| `ADMIN_NAME` | Future AGI | Owner | Name on the first account. |
| `CH_ENABLED` | Future AGI | true | Traces are stored in ClickHouse. |
| `FI_PG_READ` | Future AGI | - | Postgres address for the trace collector. |
| `REDIS_HOST` | Future AGI | 127.0.0.1 | Built-in Redis host. |
| `REDIS_PORT` | Future AGI | 6379 | Built-in Redis port. |
| `SECRET_KEY` | Future AGI | (secret) | Signs logins and tokens. A change signs everyone out. |
| `ADMIN_EMAIL` | Future AGI | - | Your email address. You sign in with it. Your password is made for you: after the deploy, copy it from ADMIN_PASSWORD in the Future AGI service. |
| `CH_DATABASE` | Future AGI | default | ClickHouse database. |
| `CH_PASSWORD` | Future AGI | (secret) | ClickHouse password. |
| `CH_USERNAME` | Future AGI | (secret) | ClickHouse user. |
| `ENABLE_GRPC` | Future AGI | false | Setting from the project's own install. |
| `FI_CDC_MODE` | Future AGI | outbox | Copies data to ClickHouse without extra services. |
| `FI_PG_WRITE` | Future AGI | - | Postgres address for the trace collector. |
| `PG_PASSWORD` | Future AGI | (secret) | Postgres password. |
| `CH_HTTP_PORT` | Future AGI | 8123 | ClickHouse HTTP port. |
| `FI_GRPC_ADDR` | Future AGI | :4317 | Trace port (gRPC), private network only. |
| `FI_HTTP_ADDR` | Future AGI | :4318 | Trace port (HTTP). The Gateway sends /v1/traces here. |
| `FRONTEND_URL` | Future AGI | - | Public address of the web page. |
| `OTEL_ENABLED` | Future AGI | false | The app does not trace itself. |
| `CH25_DATABASE` | Future AGI | default | ClickHouse database. |
| `FI_ADMIN_ADDR` | Future AGI | 127.0.0.1:9464 | Collector status port, inside the container. |
| `S3_ACCESS_KEY` | Future AGI | - | Built-in storage user. |
| `S3_SECRET_KEY` | Future AGI | (secret) | Built-in storage password. |
| `TEMPORAL_HOST` | Future AGI | 127.0.0.1:7233 | Built-in job queue. |
| `VITE_HOST_API` | Future AGI | - | Address the web page uses for the API. |
| `ADMIN_PASSWORD` | Future AGI | (secret) | Password for your first sign-in. Made for you. Change it in the app after you sign in. |
| `FI_CH_DATABASE` | Future AGI | default | ClickHouse database for the trace collector. |
| `FI_CH_PASSWORD` | Future AGI | (secret) | ClickHouse password for the trace collector. |
| `FI_CH_USERNAME` | Future AGI | (secret) | ClickHouse user for the trace collector. |
| `GOOGLE_API_KEY` | Future AGI | (secret) | Optional. Gemini key for AI evals. Get one at aistudio.google.com. |
| `OPENAI_API_KEY` | Future AGI | (secret) | Optional. OpenAI key for AI evals and the LLM gateway. Get one at platform.openai.com/api-keys. You can also add keys for any provider in the app. |
| `PGBOUNCER_HOST` | Future AGI | - | Same Postgres host. No pooler is needed. |
| `PGBOUNCER_PORT` | Future AGI | 5432 | Same Postgres port. |
| `REDIS_LOCK_URL` | Future AGI | - | Built-in Redis address. |
| `REDIS_PASSWORD` | Future AGI | (secret) | Password for the built-in Redis. |
| `GRANIAN_THREADS` | Future AGI | 2 | API threads. |
| `MAILGUN_API_KEY` | Future AGI | (secret) | Optional. Mailgun key to send invites by email. Without it, the app gives you an invite link to share. |
| `MINIO_ROOT_USER` | Future AGI | (secret) | Built-in storage user. |
| `REDIS_CACHE_URL` | Future AGI | - | Built-in Redis address. |
| `REDIS_STATE_URL` | Future AGI | - | Built-in Redis address. |
| `S3_ENDPOINT_URL` | Future AGI | http://127.0.0.1:9005 | Built-in storage, inside the container. |
| `STORAGE_BACKEND` | Future AGI | minio | Files are kept in the built-in storage. |
| `STORAGE_BUNDLED` | Future AGI | true | Uses the built-in storage. |
| `FI_AUTH_REDIS_DB` | Future AGI | 0 | Redis database for the trace collector. |
| `AGENTCC_ADMIN_URL` | Future AGI | http://127.0.0.1:8081 | LLM gateway admin port, inside the container. |
| `ANTHROPIC_API_KEY` | Future AGI | (secret) | Optional. Anthropic key for AI evals. Get one at console.anthropic.com. |
| `CHANNEL_REDIS_URL` | Future AGI | - | Built-in Redis address. |
| `CODE_EXECUTOR_URL` | Future AGI | http://127.0.0.1:8060 | Built-in sandbox for code evals. |
| `FI_COLLECTOR_HOST` | Future AGI | 127.0.0.1 | Collector host, inside the container. |
| `DEFAULT_FROM_EMAIL` | Future AGI | - | Optional. Sender address for emails. |
| `FI_AUTH_REDIS_ADDR` | Future AGI | 127.0.0.1:6379 | Redis for the trace collector. |
| `LLM_GATEWAY_CONFIG` | Future AGI | server:
  port: 8080
  host: "0.0.0.0"
  read_timeout: 60s
  write_timeout: 300s
  default_request_timeout: 60s
  max_request_timeout: 300s
  trusted_proxies: ["10.0.0.0/8", "100.64.0.0/10", "fc00::/7"]
providers:
  openai:
    base_url: "https://api.openai.com"
    api_key: "${OPENAI_API_KEY}"
    api_format: "openai"
    default_timeout: 60s
    models:
      - gpt-4o
      - gpt-4o-mini
managed:
  grant_only_credits: true
logging:
  level: info
 | Models of the LLM gateway. You can add providers here or in the app. |
| `TEMPORAL_NAMESPACE` | Future AGI | default | Job queue name. |
| `WEBSOCKET_ENDPOINT` | Future AGI | http://127.0.0.1:8000/call-websocket/ | Live updates, inside the container. |
| `FI_DEAD_LETTER_FILE` | Future AGI | /data/collector/dead_letter.jsonl | File for traces that could not be saved. |
| `MINIO_ROOT_PASSWORD` | Future AGI | (secret) | Built-in storage password. |
| `AGENTCC_INTERNAL_URL` | Future AGI | http://127.0.0.1:8080 | LLM gateway, inside the container. |
| `USAGE_EVENTS_ENABLED` | Future AGI | false | Billing events are for the hosted cloud only. |
| `AGENTCC_SYNC_INTERVAL` | Future AGI | 60s | How often the LLM gateway loads new keys. |
| `CHANNEL_LAYER_BACKEND` | Future AGI | redis | Live updates run through Redis. |
| `MAILGUN_SENDER_DOMAIN` | Future AGI | - | Optional. Your Mailgun sending domain. |
| `CH25_EVAL_LOGGER_TABLE` | Future AGI | tracer_eval_logger | Database setting from the project's own install. |
| `DJANGO_SETTINGS_MODULE` | Future AGI | tfc.settings.settings | Setting from the project's own install. |
| `FI_AUTH_REDIS_PASSWORD` | Future AGI | (secret) | Redis password for the trace collector. |
| `FI_COLLECTOR_OTLP_PORT` | Future AGI | 4317 | Collector port, inside the container. |
| `FI_SKIP_CH25_MIGRATION` | Future AGI | 1 | Setting from the project's own install. |
| `SPAN_LIST_PAGE_WALL_MS` | Future AGI | 15000 | Time limit for list pages, in milliseconds. |
| `AGENTCC_SYNC_ON_STARTUP` | Future AGI | true | The LLM gateway loads your keys when it starts. |
| `ERROR_LOCALIZER_BACKEND` | Future AGI | legacy | Setting from the project's own install. |
| `FI_COLLECTOR_PUBLIC_URL` | Future AGI | - | Address your SDKs send traces to. |
| `GATEWAY_POOL_MASTER_KEY` | Future AGI | - | Encrypts the provider accounts that you save in the LLM gateway. Keep it the same, or you must connect them again. |
| `NO_STARTUP_DB_MUTATIONS` | Future AGI | true | Setting from the project's own install. |
| `OSS_ALLOW_PUBLIC_SIGNUP` | Future AGI | false | Keeps public sign-up closed. Set to true to let anyone with the link make an account. |
| `TRACE_LIST_PAGE_WALL_MS` | Future AGI | 15000 | Time limit for list pages, in milliseconds. |
| `CH25_QUERY_TYPES_V2_ONLY` | Future AGI | span_list,trace_list,session_list,voice_call_list,dashboard,monitor_metrics,eval_metrics,filter_builder,trace_detail,annotation_labels | Database setting from the project's own install. |
| `FI_OBSERVED_CATALOG_MODE` | Future AGI | direct | Filter suggestions without Kafka. |
| `FI_PROPERTY_CATALOG_MODE` | Future AGI | disabled | Old setting. Keep it disabled. |
| `PROPERTY_CATALOG_CH_HOST` | Future AGI | - | ClickHouse host for filter suggestions. |
| `PROPERTY_CATALOG_CH_PORT` | Future AGI | 9000 | ClickHouse port for filter suggestions. |
| `PROPERTY_CATALOG_CH_USER` | Future AGI | (secret) | Read-only user for filter suggestions. |
| `TEMPORAL_EXCLUDED_QUEUES` | Future AGI | simulation_runner | The simulation runner is not part of this template. |
| `AGENTCC_ADMIN_LISTEN_ADDR` | Future AGI | 127.0.0.1:8081 | Keeps the LLM gateway admin port private. |
| `AGENTCC_CONTROL_PLANE_URL` | Future AGI | http://127.0.0.1:8000 | API address for the LLM gateway. |
| `CH_USE_REPLICATED_ENGINES` | Future AGI | false | One ClickHouse server, no replicas. |
| `PROPERTY_CATALOG_DATABASE` | Future AGI | property_catalog | Database for filter suggestions. |
| `SESSION_LIST_PAGE_WALL_MS` | Future AGI | 15000 | Time limit for list pages, in milliseconds. |
| `CH25_DROP_LEGACY_CDC_CHAIN` | Future AGI | true | Database setting from the project's own install. |
| `FI_OBSERVED_CATALOG_CH_URL` | Future AGI | - | ClickHouse address for filter suggestions. |
| `FUTURE_AGI_DEPLOYMENT_TYPE` | Future AGI | docker | Setting from the project's own install. |
| `AGENTCC_GATEWAY_INTERNAL_URL` | Future AGI | http://127.0.0.1:8080 | LLM gateway, inside the container. |
| `CODE_EXECUTOR_LOCAL_FALLBACK` | Future AGI | false | Code evals run only in the sandbox. |
| `EXACT_AGGREGATION_TASK_QUEUE` | Future AGI | exact_aggregation | Job queue for exact totals. |
| `PROPERTY_CATALOG_CH_PASSWORD` | Future AGI | (secret) | Password for the read-only user. |
| `FI_OBSERVED_CATALOG_SPOOL_DIR` | Future AGI | /data/collector/observed-catalog | Folder for filter suggestions. |
| `FUTURE_AGI_TELEMETRY_DISABLED` | Future AGI | true | Keeps usage reports to the Future AGI team off. Nothing is sent. |
| `FI_OBSERVED_CATALOG_CH_DATABASE` | Future AGI | property_catalog | Database for filter suggestions. |
| `FI_OBSERVED_CATALOG_CH_PASSWORD` | Future AGI | (secret) | Password for that user. |
| `FI_OBSERVED_CATALOG_CH_USERNAME` | Future AGI | (secret) | User that writes filter suggestions. |
| `FUTURE_AGI_TELEMETRY_BUFFER_DIR` | Future AGI | /data/telemetry | Folder for usage reports, if you turn them on. |
| `PROPERTY_CATALOG_CONSUMER_PASSWORD` | Future AGI | (secret) | Password for the user that writes filter suggestions. |
| `TEMPORAL_MAX_CONCURRENT_ACTIVITIES` | Future AGI | 8 | Jobs that run at the same time. A higher number uses more RAM. |
| `AGENTCC_ALLOW_PRIVATE_PROVIDER_URLS` | Future AGI | false | Blocks LLM addresses on the private network. Set to true to use an Ollama service in this project. |
| `TEMPORAL_MAX_CONCURRENT_WORKFLOW_TASKS` | Future AGI | 8 | Job steps that run at the same time. |
| `PORT` | Gateway | 8080 | Port the Gateway listens on. |
| `APP_HOST` | Gateway | - | Private host of the Future AGI service. |
| `CADDYFILE` | Gateway | {
	admin off
	servers {
		trusted_proxies static private_ranges 100.64.0.0/10
	}
}
:{$PORT} {
	handle /edgehealth {
		respond "ok" 200
	}

	# Public sign-up is closed unless ALLOW_SIGNUP is true
	@signup {
		path /accounts/signup /accounts/signup/*
		expression `"{$ALLOW_SIGNUP}" != "true"`
	}
	handle @signup {
		header Content-Type application/json
		respond `{"detail":"Sign-up is closed. Ask the owner for an invite."}` 403
	}

	# Traces from SDKs and OpenTelemetry (OTLP over HTTP)
	@otlp path /v1/traces /v1/logs /v1/metrics
	handle @otlp {
		reverse_proxy {$APP_HOST}:4318
	}

	# Stored files
	handle /futureagi/* {
		header Content-Security-Policy sandbox
		header X-Content-Type-Options nosniff
		reverse_proxy {$APP_HOST}:9005
	}

	# Pages of the web UI that share a prefix with the API
	handle /mcp/authorize {
		reverse_proxy {$APP_HOST}:3000
	}

	# API, websockets, MCP and MCP sign-in
	@api path /accounts/* /model-hub/* /simulate/* /agent-playground/* /omega-hub/* /workspace-config/* /swagger* /docs /docs/* /sdk/* /tracer/* /api/* /integrations/* /webhooks/* /agentcc/* /ai-tools/* /mcp /mcp/* /falcon-ai/* /saml2_auth/* /call-websocket/* /health /health/* /usage/* /ws/* /static/* /admin /admin/* /v1/health /.well-known/* /register /authorize /token /revoke
	handle @api {
		reverse_proxy {$APP_HOST}:8000
	}

	# LLM gateway, OpenAI-compatible
	handle /v1/* {
		reverse_proxy {$APP_HOST}:8080
	}

	# Web UI
	handle {
		reverse_proxy {$APP_HOST}:3000
	}

	# Waiting page while the Future AGI service starts
	handle_errors 502 503 504 {
		header Retry-After 15
		header Cache-Control no-store
		@page header Accept *text/html*
		handle @page {
			header Content-Type "text/html; charset=utf-8"
			respond `<!doctype html><html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1"><meta http-equiv="refresh" content="15"><meta name="robots" content="noindex"><title>Future AGI is starting</title></head><body style="margin:0;min-height:100vh;display:grid;place-items:center;background:#0c0b12;color:#f3f1fb;font:16px/1.6 system-ui,-apple-system,Segoe UI,Roboto,Arial,sans-serif"><main style="max-width:460px;padding:32px 20px"><h1 style="margin:0 0 12px;font-size:26px;font-weight:600">Future AGI is starting</h1><p style="margin:0 0 12px;color:#c9c5dc">The first start builds the databases. This usually takes 5 to 15 minutes.</p><p style="margin:0;color:#c9c5dc">You do not need to do anything. This page opens the app when it is ready. If it takes longer than 30 minutes, read the deploy logs of the Future AGI service on Railway.</p></main></body></html>` 503
		}
		handle {
			header Content-Type application/json
			respond `{"detail":"Future AGI is starting. Try again in a few minutes."}` 503
		}
	}
}
 | Routes one public address to the web page, the API, traces, files and the LLM gateway. |
| `ALLOW_SIGNUP` | Gateway | - | Follows OSS_ALLOW_PUBLIC_SIGNUP on the Future AGI service. |
| `PORT` | ClickHouse | 8123 | Port Railway uses for the health check. |
| `USERS_CONFIG` | ClickHouse | <clickhouse>
    <users>
        <default>
            <password from_env="CLICKHOUSE_PASSWORD"/>
        </default>
    </users>
    <profiles>
        <default>
            <max_threads>2</max_threads>
            <max_block_size>8192</max_block_size>
            <input_format_parallel_parsing>0</input_format_parallel_parsing>
            <output_format_parallel_formatting>0</output_format_parallel_formatting>
            <log_queries>0</log_queries>
        </default>
    </profiles>
</clickhouse>
 | User settings from the project. |
| `SERVER_CONFIG` | ClickHouse | <clickhouse>
  <access_control_improvements>
    <users_without_row_policies_can_read_rows>true</users_without_row_policies_can_read_rows>
    <on_cluster_queries_require_cluster_grant>true</on_cluster_queries_require_cluster_grant>
    <select_from_system_db_requires_grant>true</select_from_system_db_requires_grant>
    <select_from_information_schema_requires_grant>true</select_from_information_schema_requires_grant>
  </access_control_improvements>
  <storage_configuration>
    <disks>
      <cold_local>
        <path>/var/lib/clickhouse/cold/</path>
        <keep_free_space_bytes>536870912</keep_free_space_bytes>   
      </cold_local>
    </disks>
    <policies>
      <tiered>
        <volumes>
          <hot>
            <disk>default</disk>
            <max_data_part_size_bytes>10737418240</max_data_part_size_bytes>  
          </hot>
          <cold>
            <disk>cold_local</disk>
          </cold>
        </volumes>
        <move_factor>0.05</move_factor>
      </tiered>
    </policies>
  </storage_configuration>
    <logger>
        <level>warning</level>
        <console>1</console>
        <size>10M</size>
        <count>1</count>
    </logger>
    <max_server_memory_usage_to_ram_ratio>0.75</max_server_memory_usage_to_ram_ratio>
    <mark_cache_size>268435456</mark_cache_size>
    <index_mark_cache_size>67108864</index_mark_cache_size>
    <uncompressed_cache_size>16777216</uncompressed_cache_size>
    <background_pool_size>4</background_pool_size>
    <background_merges_mutations_concurrency_ratio>2</background_merges_mutations_concurrency_ratio>
    <background_schedule_pool_size>16</background_schedule_pool_size>
    <background_common_pool_size>4</background_common_pool_size>
    <background_move_pool_size>2</background_move_pool_size>
    <background_fetches_pool_size>2</background_fetches_pool_size>
    <background_buffer_flush_schedule_pool_size>2</background_buffer_flush_schedule_pool_size>
    <background_message_broker_schedule_pool_size>2</background_message_broker_schedule_pool_size>
    <background_distributed_schedule_pool_size>2</background_distributed_schedule_pool_size>
    <merge_tree>
        <number_of_free_entries_in_pool_to_lower_max_size_of_merge>4</number_of_free_entries_in_pool_to_lower_max_size_of_merge>
        <number_of_free_entries_in_pool_to_execute_mutation>4</number_of_free_entries_in_pool_to_execute_mutation>
        <number_of_free_entries_in_pool_to_execute_optimize_entire_partition>4</number_of_free_entries_in_pool_to_execute_optimize_entire_partition>
        <merge_max_block_size>1024</merge_max_block_size>
    </merge_tree>
    <query_log remove="1"/>
    <query_thread_log remove="1"/>
    <query_views_log remove="1"/>
    <query_metric_log remove="1"/>
    <part_log remove="1"/>
    <trace_log remove="1"/>
    <text_log remove="1"/>
    <metric_log remove="1"/>
    <latency_log remove="1"/>
    <error_log remove="1"/>
    <asynchronous_metric_log remove="1"/>
    <asynchronous_insert_log remove="1"/>
    <processors_profile_log remove="1"/>
    <opentelemetry_span_log remove="1"/>
    <session_log remove="1"/>
    <backup_log remove="1"/>
    <s3queue_log remove="1"/>
    <blob_storage_log remove="1"/>
</clickhouse>
 | Server settings from the project, sized for a small host. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Database password. Made for you. |
| `CLICKHOUSE_SKIP_USER_SETUP` | ClickHouse | 1 | The user is set in USERS_CONFIG. |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c max_connections=200 -c shared_buffers=64MB -c effective_cache_size=256MB -c work_mem=4MB -c maintenance_work_mem=32MB -c wal_buffers=4MB -c max_wal_size=512MB -c min_wal_size=64MB -c wal_level=logical -c max_replication_slots=25`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c 'install -d -m 0750 -o root -g appuser /etc/futureagi/secrets; printf "%s" "$LLM_GATEWAY_CONFIG" > /etc/futureagi/secrets/agentcc.yaml; rm -f /data/.bootstrap-ok /run/owner-done; grep -q sqlite-pragma /etc/futureagi/supervisord.conf || sed -i "/^command=temporal server start-dev/ s/$/ --sqlite-pragma journal_mode=wal --sqlite-pragma synchronous=normal/" /etc/futureagi/supervisord.conf; grep -q owner-done /opt/futureagi/bin/after-bootstrap || sed -i "2i until [ -f /run/owner-done ]; do sleep 1; done" /opt/futureagi/bin/after-bootstrap; ( until [ -f /data/.bootstrap-ok ]; do sleep 1; done; cd /app/backend; if [ "$(cat /data/.owner 2>/dev/null)" = "$ADMIN_EMAIL" ]; then echo "[owner] account $ADMIN_EMAIL is ready."; elif printf "%s\n" "$ADMIN_PASSWORD" | timeout 300 python manage.py create_user --email "$ADMIN_EMAIL" --name "$ADMIN_NAME" >/tmp/owner.log 2>&1; then printf "%s" "$ADMIN_EMAIL" > /data/.owner; echo "[owner] account created for $ADMIN_EMAIL. The password is in the ADMIN_PASSWORD variable."; elif grep -q "already exists" /tmp/owner.log; then printf "%s" "$ADMIN_EMAIL" > /data/.owner; echo "[owner] account $ADMIN_EMAIL is ready."; else echo "[owner] account not created: $(tail -n 1 /tmp/owner.log)"; fi; touch /run/owner-done ) & exec /opt/futureagi/bin/start'`
- **Healthcheck:** `/health/`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'printf "%s" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/edgehealth`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'if [ -e /proc/net/if_inet6 ]; then sed -i "/0.0.0.0/d" /etc/clickhouse-server/config.d/docker_related_config.xml; fi; printf "%s" "$SERVER_CONFIG" > /etc/clickhouse-server/config.d/zz-server.xml; printf "%s" "$USERS_CONFIG" > /etc/clickhouse-server/users.d/zz-users.xml; exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/future-agi-self-hosted-langfuse-and-lang)
