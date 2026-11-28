# Deploy AiSOC v20 AI Security Operations Center on Railway

Ingest security alerts, correlate threats and triage them with AI agents.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/aisoc-v20-ai-security-operations-center)

## About

AiSOC is an open-source, self-hostable AI Security Operations Center. This template deploys its full v20.3.0 production stack on Railway in one step. It covers telemetry ingest, detection, correlation, an event lake, an entity graph and threat intel. AI triage runs on a bundled local model, and actions that change vendor systems wait for human approval. No API key is required.

AiSOC takes security telemetry from your tools through an authenticated ingest API or 80+ connectors and normalizes it. Fusion matches it against a large detection library and groups what fires into incidents. AI agents then triage those incidents and record every prompt and tool call. Proposed responses go to an approval queue.

Hosting it means running about twenty cooperating services: the console, API and workers, a Kafka-API broker, Postgres, Redis, ClickHouse, OpenSearch, Neo4j, Qdrant, and an LLM gateway with a local model. This template wires them on Railway's private network. It generates every secret and creates the first administrator. Only the console and the ingest endpoint are public. This is a community template and is not affiliated with or endorsed by the AiSOC project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| connectors | `ghcr.io/beenuar/aisoc-connectors:v20.3.0` | Worker |
| qdrant | `qdrant/qdrant:v1.19.2` | Database |
| opensearch | [baranberkay96/aisoc-railway](https://github.com/baranberkay96/aisoc-railway) (branch: main) (root: /services/opensearch) | Database |
| ollama | [baranberkay96/aisoc-railway](https://github.com/baranberkay96/aisoc-railway) (branch: main) (root: /services/ollama) | Database |
| neo4j | `neo4j:5.15.0-community` | Database |
| threatintel | `ghcr.io/beenuar/aisoc-threatintel:v20.3.0` | Worker |
| web | `ghcr.io/beenuar/aisoc-web:v20.3.0` | Web service |
| fusion | `ghcr.io/beenuar/aisoc-fusion:v20.3.0` | Database |
| enrichment | `ghcr.io/beenuar/aisoc-enrichment:v20.3.0` | Worker |
| actions | `ghcr.io/beenuar/aisoc-actions:v20.3.0` | Worker |
| clickhouse | [baranberkay96/aisoc-railway](https://github.com/baranberkay96/aisoc-railway) (branch: main) (root: /services/clickhouse) | Database |
| agents | `ghcr.io/beenuar/aisoc-agents:v20.3.0` | Database |
| litellm | [baranberkay96/aisoc-railway](https://github.com/baranberkay96/aisoc-railway) (branch: main) (root: /services/litellm) | Worker |
| Redis | `redis:8.2.11` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| api | `ghcr.io/beenuar/aisoc-core-api:v20.3.0` | Worker |
| ueba | `ghcr.io/beenuar/aisoc-ueba:v20.3.0` | Worker |
| kafka | `redpandadata/redpanda:v24.3.18` | Database |
| realtime | `ghcr.io/beenuar/aisoc-realtime:v20.3.0` | Worker |
| ingest | `ghcr.io/beenuar/aisoc-ingest:v20.3.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | connectors | 8003 | Port the connectors service listens on (dual-stack); the API's connectors URL points here. |
| `REDIS_URL` | connectors | - | Redis (database 6). |
| `SECRET_KEY` | connectors | (secret) | Console token key (the API forwards console tokens here). |
| `ENVIRONMENT` | connectors | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `CORE_API_URL` | connectors | - | Core API. |
| `DATABASE_URL` | connectors | - | Postgres as aisoc_app. |
| `AISOC_DEV_MODE` | connectors | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `INGEST_SERVICE_URL` | connectors | - | Ingest service on the private network (polled events are pushed here). |
| `AISOC_SERVICE_TOKEN` | connectors | (secret) | Shared service token (also used to push polled events to ingest). |
| `AISOC_CREDENTIAL_KEY` | connectors | (secret) | Decrypts stored connector credentials at poll time (the scheduler refuses to start without it). |
| `KAFKA_BOOTSTRAP_SERVERS` | connectors | - | Kafka-API broker. |
| `AISOC_PUBLISHED_BIND_ADDRS` | connectors | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | connectors | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `PORT` | qdrant | 6333 | Qdrant HTTP port; Railway's healthcheck probes /readyz here. |
| `QDRANT__SERVICE__HOST` | qdrant | :: | Listen on IPv4 and IPv6. |
| `QDRANT__TELEMETRY_DISABLED` | qdrant | true | No usage telemetry. |
| `PORT` | opensearch | 9200 | OpenSearch HTTP port; Railway's healthcheck probes it. |
| `node.name` | opensearch | aisoc-node-1 | Node name (as upstream). |
| `cluster.name` | opensearch | aisoc-cluster | Cluster name (as upstream). |
| `network.host` | opensearch | 0.0.0.0 | Bind address (Java listens dual-stack). 0.0.0.0, not '::' (Rule: settings are passed through unquoted). |
| `discovery.type` | opensearch | single-node | Single-node cluster (also skips the production bootstrap checks). |
| `OPENSEARCH_JAVA_OPTS` | opensearch | -Xms512m -Xmx512m | JVM heap (as upstream). The process settles near 1 GB RSS with this heap. |
| `bootstrap.memory_lock` | opensearch | false | memlock ulimits cannot be raised on Railway (upstream sets true with an unlimited memlock). |
| `node.store.allow_mmap` | opensearch | false | Do not depend on the host's vm.max_map_count. |
| `DISABLE_SECURITY_PLUGIN` | opensearch | true | Security plugin off as upstream: reachable only on the private network, and the threatintel client connects without credentials. |
| `DISABLE_INSTALL_DEMO_CONFIG` | opensearch | true | No demo certificates or users (as upstream). |
| `DISABLE_PERFORMANCE_ANALYZER_AGENT_CLI` | opensearch | true | Skip the performance-analyzer side process (saves memory; AiSOC does not use it). |
| `PORT` | ollama | 11434 | Port Ollama listens on; Railway's healthcheck probes it. |
| `OLLAMA_HOST` | ollama | [::]:11434 | Listen on IPv4 and IPv6. |
| `OLLAMA_BASE_MODEL` | ollama | llama3.2:3b-instruct-q4_K_M | Model the CPU-tuned copy is created from. |
| `OLLAMA_KEEP_ALIVE` | ollama | 30m | Unload the model after 30 idle minutes (frees about 2.5 GB). |
| `OLLAMA_NUM_THREAD` | ollama | - | Optional override for the inference thread count. Empty = the service's CPU quota, capped at 8. |
| `OLLAMA_PULL_MODELS` | ollama | llama3.2:3b-instruct-q4_K_M | Models pulled on first boot (comma-separated). Upstream's pinned CPU model, about 2 GB. |
| `OLLAMA_NUM_PARALLEL` | ollama | 1 | One generation at a time (CPU); other requests queue. |
| `OLLAMA_DEFAULT_MODEL` | ollama | aisoc-llama3.2:3b | CPU-tuned copy (explicit thread count and context) that the LiteLLM aliases use. Recreated on every start. |
| `OLLAMA_KV_CACHE_TYPE` | ollama | q8_0 | 8-bit KV cache (about half the memory of f16). |
| `OLLAMA_CONTEXT_LENGTH` | ollama | 8192 | Context window of the tuned model (tokens). |
| `OLLAMA_FLASH_ATTENTION` | ollama | 1 | Flash attention on (smaller KV cache). |
| `OLLAMA_MAX_LOADED_MODELS` | ollama | 1 | Keep at most one model in memory. |
| `PORT` | neo4j | 7474 | Neo4j HTTP port; Railway's healthcheck probes it. |
| `NEO4J_AUTH` | neo4j | - | Initial credentials, applied on first boot. |
| `NEO4J_PLUGINS` | neo4j | ["apoc"] | APOC core (bundled in the image, as upstream). |
| `AISOC_NEO4J_PASSWORD` | neo4j | (secret) | Password of the neo4j user (generated). |
| `NEO4J_server_memory_heap_max__size` | neo4j | 512m | JVM heap limit. |
| `NEO4J_server_memory_pagecache_size` | neo4j | 256m | Page cache (Neo4j would otherwise size it from host memory). |
| `NEO4J_server_memory_heap_initial__size` | neo4j | 256m | JVM heap start (upstream values, Neo4j 5 setting names). |
| `NEO4J_dbms_security_procedures_unrestricted` | neo4j | apoc.* | Allow APOC procedures (as upstream). |
| `PORT` | threatintel | 8005 | Port the threat-intel service listens on (fixed in the image's command). |
| `MISP_URL` | threatintel | - | Optional: MISP base URL to pull indicators from. |
| `NEO4J_URI` | threatintel | - | Neo4j entity graph. |
| `REDIS_URL` | threatintel | - | Redis (database 7). |
| `NEO4J_USER` | threatintel | (secret) | Neo4j user. |
| `SECRET_KEY` | threatintel | (secret) | Console token key. |
| `ENVIRONMENT` | threatintel | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `OTX_API_KEY` | threatintel | (secret) | Optional: AlienVault OTX key for an additional indicator feed. The CISA KEV feed needs no key. |
| `QDRANT_HOST` | threatintel | - | Qdrant host (this service reads host and port, not a URL). |
| `QDRANT_PORT` | threatintel | 6333 | Qdrant HTTP port. |
| `MISP_API_KEY` | threatintel | (secret) | Optional: MISP API key. |
| `AISOC_DEV_MODE` | threatintel | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `NEO4J_PASSWORD` | threatintel | (secret) | Neo4j password. |
| `OPENSEARCH_HOST` | threatintel | - | OpenSearch host (IOC and actor full-text index). |
| `OPENSEARCH_PORT` | threatintel | 9200 | OpenSearch HTTP port. |
| `AISOC_SERVICE_TOKEN` | threatintel | (secret) | Shared service token (the API presents it when it proxies indicators). |
| `KAFKA_BOOTSTRAP_SERVERS` | threatintel | - | Kafka-API broker. |
| `AISOC_PUBLISHED_BIND_ADDRS` | threatintel | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | threatintel | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `PORT` | web | 3000 | Port the Next.js console listens on (the image starts it with -p 3000); Railway routes the public domain and its healthcheck here. |
| `API_URL` | web | - | Core API on the private network. The console proxies /api/v1/* and /auth/* here server-side, so the API needs no public domain. |
| `NODE_ENV` | web | production | Next.js production mode. |
| `AGENTS_URL` | web | - | Agents service on the private network (copilot, hunts, playbooks routes). |
| `REALTIME_URL` | web | - | Realtime gateway on the private network (WebSocket /ws and SSE /sse are proxied here). |
| `ENRICHMENT_URL` | web | http://127.0.0.1:9 | Deliberately unreachable. The console has no caller of /api/v1/enrichment/*, and that rewrite would otherwise expose the unauthenticated enrichment service through the public console. |
| `AISOC_DEMO_MODE` | web | false | Demo mode off: the console never shows seeded demo data or the demo banner. Keep false. |
| `PORT` | fusion | 8003 | Port fusion listens on (fixed in the image's command); Railway's healthcheck probes it. |
| `REDIS_URL` | fusion | - | Redis (database 3). |
| `SECRET_KEY` | fusion | (secret) | Console token key (verifies console callers). |
| `ENVIRONMENT` | fusion | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `DATABASE_URL` | fusion | - | Postgres as aisoc_app (alerts, outbox). |
| `AISOC_DEV_MODE` | fusion | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `CLICKHOUSE_HOST` | fusion | - | ClickHouse host. |
| `CLICKHOUSE_PORT` | fusion | 9000 | ClickHouse native port. |
| `CLICKHOUSE_USER` | fusion | (secret) | ClickHouse user. |
| `AISOC_SERVICE_TOKEN` | fusion | (secret) | Shared service token. |
| `CLICKHOUSE_DATABASE` | fusion | aisoc | ClickHouse database. |
| `CLICKHOUSE_PASSWORD` | fusion | (secret) | ClickHouse password. |
| `AISOC_LAKE_SPOOL_DIR` | fusion | /data/lake-spool | On-disk spool for lake rows not yet written (on the volume, so committed Kafka offsets are never lost on redeploy). |
| `ENRICHMENT_SERVICE_URL` | fusion | - | Enrichment service for fuse-time IOC enrichment. |
| `KAFKA_BOOTSTRAP_SERVERS` | fusion | - | Kafka-API broker (Redpanda). |
| `AISOC_LAKE_WRITER_ENABLED` | fusion | true | Archive every event to the ClickHouse lake (upstream 'full' profile). |
| `AISOC_PUBLISHED_BIND_ADDRS` | fusion | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | fusion | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `PORT` | enrichment | 8082 | Port Railway's healthcheck probes (same as HTTP_PORT). |
| `HTTP_PORT` | enrichment | 8082 | Enrichment HTTP port (private only; this service has no authentication of its own). |
| `REDIS_URL` | enrichment | - | Redis (database 2) for the enrichment cache. |
| `SHODAN_API_KEY` | enrichment | (secret) | Optional: Shodan key for host context. |
| `ABUSEIPDB_API_KEY` | enrichment | (secret) | Optional: AbuseIPDB key for IP reputation. |
| `GREYNOISE_API_KEY` | enrichment | (secret) | Optional: GreyNoise key for IP context. |
| `VIRUSTOTAL_API_KEY` | enrichment | (secret) | Optional: VirusTotal key for IOC enrichment. |
| `KAFKA_BOOTSTRAP_SERVERS` | enrichment | - | Kafka-API broker. |
| `PORT` | actions | 8085 | Port the actions service listens on (fixed in the image's command). |
| `REDIS_URL` | actions | - | Redis (database 5). |
| `SECRET_KEY` | actions | (secret) | Console token key. |
| `ENVIRONMENT` | actions | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `CORE_API_URL` | actions | - | Core API. |
| `DATABASE_URL` | actions | - | Postgres as aisoc_app (action records). |
| `AISOC_DEV_MODE` | actions | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `AISOC_API_BASE_URL` | actions | - | Core API (name read by the actions settings). |
| `AISOC_MATURITY_TIER` | actions | L1 | Autonomy tier L1-Notify (upstream default, set explicitly): anything above read-only impact waits for a human approval. |
| `AISOC_SERVICE_TOKEN` | actions | (secret) | Shared service token. |
| `AISOC_CREDENTIAL_KEY` | actions | (secret) | Decrypts vault-encrypted connector credentials in action payloads. |
| `KAFKA_BOOTSTRAP_SERVERS` | actions | - | Kafka-API broker. |
| `AISOC_PUBLISHED_BIND_ADDRS` | actions | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ACTIONS_SERVICE_TOKEN` | actions | (secret) | Bearer required on POST /actions and approve/reject; without it every mutating route answers 503. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | actions | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `AISOC_ALLOW_HIGH_BLAST_AUTO` | actions | false | Break-glass for unattended high-blast-radius actions. Keep false. |
| `AISOC_ACTIONS_DEFAULT_DRY_RUN` | actions | true | Dry-run by default unless an operator opts out (upstream default, set explicitly). |
| `AISOC_ACTIONS_REQUIRE_APPROVER` | actions | true | Approve/reject calls must carry a resolvable approver identity (separation of duties). |
| `AISOC_FEATURE_MAILBOX_REMEDIATION` | actions | false | Mailbox purge/restore/block verbs off (upstream default). |
| `PORT` | clickhouse | 8123 | ClickHouse HTTP port; Railway's healthcheck probes /ping here. |
| `CLICKHOUSE_DB` | clickhouse | aisoc | Database created on first boot. |
| `CLICKHOUSE_USER` | clickhouse | (secret) | User created on first boot; replaces the passwordless default user. |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) | Password of the ClickHouse user (generated). |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | clickhouse | 1 | Allow the user to manage access (as upstream). |
| `PORT` | agents | 8084 | Port the agents service listens on (dual-stack). |
| `API_URL` | agents | - | Core API (name read by the playbook engine). |
| `NEO4J_URI` | agents | - | Neo4j entity graph. |
| `REDIS_URL` | agents | - | Redis (database 4). |
| `NEO4J_USER` | agents | (secret) | Neo4j user. |
| `QDRANT_URL` | agents | - | Qdrant vector store. |
| `SECRET_KEY` | agents | (secret) | Console token key. |
| `ENVIRONMENT` | agents | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `CORE_API_URL` | agents | - | Core API. |
| `DATABASE_URL` | agents | - | Postgres as aisoc_app. |
| `OPENAI_MODEL` | agents | aisoc-summary | Model alias for the 'explain this alert' path (resolved by the gateway). |
| `REALTIME_URL` | agents | - | Realtime gateway. |
| `AISOC_API_URL` | agents | - | Core API (name read by hunts, MCP registry and customer tools). |
| `METRICS_TOKEN` | agents | (secret) | Bearer required on this service's /metrics. |
| `OTEL_EXPORTER` | agents | none | Tracing exporter off (no OpenTelemetry collector in this template). |
| `AISOC_DEV_MODE` | agents | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `AISOC_UEBA_URL` | agents | - | UEBA service. |
| `NEO4J_PASSWORD` | agents | (secret) | Neo4j password. |
| `OPENAI_API_KEY` | agents | (secret) | Optional hosted-provider key; set on the litellm service. |
| `API_SERVICE_URL` | agents | - | Core API (name read by the context and tool modules). |
| `ATTCK_DATA_PATH` | agents | /data/attack/enterprise-attack.json | Where the full MITRE ATT&CK bundle is cached (on the volume). The image does not ship it. |
| `CLICKHOUSE_HOST` | agents | - | ClickHouse host (hunting agent). |
| `CLICKHOUSE_PORT` | agents | 9000 | ClickHouse native port. |
| `CLICKHOUSE_USER` | agents | (secret) | ClickHouse user. |
| `LLM_GATEWAY_URL` | agents | - | LiteLLM gateway for every aisoc-* model alias. |
| `ANTHROPIC_API_KEY` | agents | (secret) | Optional hosted-provider key; set on the litellm service. |
| `FUSION_SERVICE_URL` | agents | - | Fusion service. |
| `LITELLM_MASTER_KEY` | agents | - | Bearer for the LiteLLM gateway. |
| `PLAYBOOK_STORE_DIR` | agents | /data/playbooks | Where playbooks created in the console are saved (on the volume; upstream writes them into the container). The service creates the directory. |
| `AISOC_SERVICE_TOKEN` | agents | (secret) | Shared service token. |
| `CLICKHOUSE_DATABASE` | agents | aisoc | ClickHouse database. |
| `CLICKHOUSE_PASSWORD` | agents | (secret) | ClickHouse password. |
| `AISOC_ATTCK_CDN_FETCH` | agents | 1 | Download the public MITRE ATT&CK bundle from MITRE's GitHub once and cache it at ATTCK_DATA_PATH (upstream default is off, for air-gapped installs; without it the agents use a small built-in technique list). Set 0 to keep the service from fetching it. |
| `AISOC_THREATINTEL_URL` | agents | - | Threat-intel service. |
| `CONNECTORS_SERVICE_URL` | agents | - | Connectors service. |
| `ENRICHMENT_SERVICE_URL` | agents | - | Enrichment service. |
| `AISOC_API_SERVICE_TOKEN` | agents | (secret) | Bearer presented to the API. |
| `CONSOLE_PUBLIC_BASE_URL` | agents | - | Console origin for links. |
| `KAFKA_BOOTSTRAP_SERVERS` | agents | - | Kafka-API broker (auto-triage consumes aisoc.alerts.fused). |
| `REALTIME_INTERNAL_TOKEN` | agents | (secret) | Bearer for realtime's /internal/* (playbook progress). |
| `KAFKA_TOPIC_ALERTS_FUSED` | agents | aisoc.alerts.fused | Topic of fused alerts to triage. |
| `AISOC_AGENTS_SERVICE_TOKEN` | agents | (secret) | This service's own credential (both directions with the API). |
| `AISOC_PUBLISHED_BIND_ADDRS` | agents | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ACTIONS_SERVICE_TOKEN` | agents | (secret) | Bearer for the actions service (submits proposals; execution still needs approval). |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | agents | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `AISOC_PLAYBOOK_HTTP_EXECUTE` | agents | 0 | Playbook HTTP steps are previewed, not sent (upstream default). |
| `AISOC_PLAYBOOK_NOTIFY_EXECUTE` | agents | 0 | Playbook notify steps are previewed, not sent (upstream default). |
| `AISOC_PLAYBOOK_VERIFY_EXECUTE` | agents | 0 | Playbook user-verification prompts are previewed, not sent (upstream default). |
| `AISOC_PLAYBOOK_ACTIONS_EXECUTE` | agents | 0 | Playbook action steps submit to the actions service as previews only (upstream default). Approval rules still apply when enabled. |
| `AISOC_INVESTIGATION_MAX_SECONDS` | agents | 120 | Wall-clock budget of one investigation (upstream default). |
| `PORT` | litellm | 4000 | Port the gateway listens on; Railway's healthcheck probes it. |
| `OPENAI_API_KEY` | litellm | (secret) | Optional: hosted-provider key (OpenAI or any OpenAI-compatible provider). Empty = the bundled local model answers. |
| `ANTHROPIC_API_KEY` | litellm | (secret) | Optional: Anthropic key, for anthropic/<model> strings. |
| `AISOC_LLM_API_BASE` | litellm | - | API base for both models (the bundled Ollama). Set it to an empty value when you switch to a hosted provider. |
| `LITELLM_MASTER_KEY` | litellm | - | Bearer every AiSOC service presents to the gateway (generated; upstream's compose default is a published literal). |
| `AISOC_LLM_MODEL_DEEP` | litellm | - | Model behind the investigation and report aliases. |
| `AISOC_LLM_MODEL_FAST` | litellm | - | Model behind the high-volume aliases (triage, summary, copilot, NL, hunt, detection). Any LiteLLM model string, e.g. openai/<model> with OPENAI_API_KEY set and AISOC_LLM_API_BASE emptied. |
| `AISOC_LITELLM_REQUEST_TIMEOUT` | litellm | 300 | Seconds the gateway waits for one generation. 300 suits CPU-only inference (upstream default 60, raised per upstream issue #1241 guidance). |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Connection string on the private network. |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `POSTGRES_DB` | Postgres | aisoc | Database created on first boot (AiSOC's name for it). |
| `DATABASE_URL` | Postgres | - | Owner connection URL (for the Data panel and admin work). |
| `POSTGRES_USER` | Postgres | (secret) | Owner/superuser role. Only the API's migration step and UEBA's migrations connect as it; every service runs as aisoc_app. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the owner role (generated). |
| `PORT` | api | 8000 | Port the API listens on (dual-stack); Railway's healthcheck probes it. |
| `LOG_LEVEL` | api | info | Log level. |
| `NEO4J_URI` | api | - | Neo4j entity graph (direct Bolt). |
| `REDIS_URL` | api | - | Redis (database 0) on the private network. |
| `JWT_SECRET` | api | (secret) | HS256 key for SAML/OIDC session tokens, shared with ingest (generated; required in production). |
| `NEO4J_USER` | api | (secret) | Neo4j user. |
| `QDRANT_URL` | api | - | Qdrant vector store. |
| `SECRET_KEY` | api | (secret) | HS256 key for console sessions, shared by every service that verifies a console token (generated). |
| `ENVIRONMENT` | api | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `DATABASE_URL` | api | - | Runtime connection as aisoc_app, TLS required (Railway Postgres serves TLS). |
| `METRICS_TOKEN` | api | (secret) | Bearer required on /metrics outside development (generated). |
| `OTEL_EXPORTER` | api | none | Tracing exporter off (no OpenTelemetry collector in this template). |
| `PASSKEY_RP_ID` | api | - | WebAuthn relying-party id: the console host name. Update after adding a custom domain. |
| `AISOC_DEV_MODE` | api | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `NEO4J_PASSWORD` | api | (secret) | Neo4j password. |
| `OPENAI_API_KEY` | api | (secret) | Optional hosted-provider key (empty = local model only). Set it on the litellm service; this references it. |
| `CLICKHOUSE_HOST` | api | - | ClickHouse event lake host (native protocol). |
| `CLICKHOUSE_PORT` | api | 9000 | ClickHouse native port. |
| `CLICKHOUSE_USER` | api | (secret) | ClickHouse user. |
| `LLM_GATEWAY_URL` | api | - | LiteLLM gateway that resolves every aisoc-* model alias. |
| `AISOC_OLLAMA_URL` | api | - | Local Ollama server, probed by the console's 'Deployment & AI' page. |
| `AISOC_ADMIN_EMAIL` | api | admin@aisoc.internal | Sign-in e-mail of the first administrator, created by the pre-deploy step on the first deploy. Change it before deploying if you like (must be a syntactically valid address; .local/.test are rejected). |
| `AISOC_CONSOLE_URL` | api | - | Console origin printed by the admin bootstrap and used in links. |
| `INGEST_PUBLIC_URL` | api | - | Public ingest URL shown in the setup wizard's push-URL examples. The sample-data button also posts here. Update after adding a custom domain to ingest. |
| `REALTIME_BASE_URL` | api | - | Realtime gateway for /internal/* fan-out. |
| `AGENTS_SERVICE_URL` | api | - | Agents service (investigations, playbooks). |
| `AISOC_CORS_ORIGINS` | api | - | Allowed browser origin (the console). |
| `FUSION_SERVICE_URL` | api | - | Fusion service behind the API's authenticated fusion gateway (entity risk, ML status). |
| `INGEST_SERVICE_URL` | api | - | Ingest service on the private network. |
| `LITELLM_MASTER_KEY` | api | - | Bearer the API presents to the LiteLLM gateway. |
| `PASSKEY_RP_ORIGINS` | api | - | WebAuthn origins as a JSON list (the console origin). |
| `RETRO_HUNT_ENABLED` | api | false | Retro-hunt sweeps over stored history (cost and privacy decision; off as upstream). |
| `AISOC_SERVICE_TOKEN` | api | (secret) | Shared bearer for service-to-service calls and connector pushes to ingest (generated). |
| `CLICKHOUSE_DATABASE` | api | aisoc | ClickHouse database. |
| `CLICKHOUSE_PASSWORD` | api | (secret) | ClickHouse password. |
| `AISOC_ADMIN_PASSWORD` | api | (secret) | Password of the first administrator (generated, 24 characters). Copy it from here to sign in; changing this variable later does not change an existing account (reset with `python -m app.scripts.bootstrap_admin --reset-password` in the api service shell). |
| `AISOC_CREDENTIAL_KEY` | api | (secret) | Fernet key (32 bytes, url-safe base64) that encrypts connector credentials at rest; shared with connectors and actions (generated). Never change it after connectors are saved; rotate with AISOC_CREDENTIAL_KEY_ROTATION_FROM. |
| `AISOC_APP_DB_PASSWORD` | api | (secret) | Password of the aisoc_app runtime database role (DML only, row-level security applies). The pre-deploy migration step creates the role and sets this password (generated). |
| `OAUTH_PUBLIC_BASE_URL` | api | - | Base URL advertised as the OAuth redirect for connector sign-in (the console proxies /api/v1/oauth/callback to the API). |
| `AISOC_ACTIONS_BASE_URL` | api | - | Actions service, where an approved response action is executed. |
| `AISOC_RAILWAY_WAIT_FOR` | api | - | Template helper: the pre-deploy step waits (up to 5 minutes in total, non-fatal) until these host:port pairs accept connections, so the API starts with its graph and lake connections available on a first deploy. |
| `CONNECTORS_SERVICE_URL` | api | - | Connectors service (catalog, test connection, federated search). |
| `DATABASE_MIGRATION_URL` | api | - | Owner connection used only by the pre-deploy migration runner for DDL, TLS required. |
| `AISOC_API_SERVICE_TOKEN` | api | (secret) | Bearer a peer service presents to the API (agent customer tools, lake pivots, hunts) (generated). |
| `AISOC_MIGRATIONS_STRICT` | api | 1 | Fail the deploy if any SQL migration fails, instead of booting on a partial schema. |
| `CONSOLE_PUBLIC_BASE_URL` | api | - | Console origin for share/invite links and OAuth return URLs. Update after adding a custom domain to web. |
| `KAFKA_BOOTSTRAP_SERVERS` | api | - | Kafka-API broker (Redpanda) on the private network. |
| `REALTIME_INTERNAL_TOKEN` | api | (secret) | Bearer for realtime's /internal/* fan-out routes (generated). |
| `THREATINTEL_SERVICE_URL` | api | - | Threat-intel service (serves /api/v1/threat-intel/indicators). |
| `AISOC_REALTIME_JWT_SECRET` | api | (secret) | HS256 key for realtime WebSocket/SSE tickets; the API mints, realtime verifies (generated). |
| `AISOC_AGENTS_SERVICE_TOKEN` | api | (secret) | Bearer between the API and the agents service (triage context, MCP tools, SIEM writeback) (generated). |
| `AISOC_PUBLISHED_BIND_ADDRS` | api | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ACTIONS_SERVICE_TOKEN` | api | (secret) | Bearer that gates every response action on the actions service (generated). Kept separate from the shared token on purpose. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | api | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `PORT` | ueba | 8004 | Port the UEBA service listens on (fixed in the image's command). |
| `REDIS_URL` | ueba | - | Redis (database 8). |
| `ENVIRONMENT` | ueba | production | Production posture: the development auth bypass is unreachable and insecure defaults refuse to boot. Do not change. |
| `CORE_API_URL` | ueba | - | Core API. |
| `DATABASE_URL` | ueba | - | Postgres as aisoc_app (runtime). |
| `AISOC_DEV_MODE` | ueba | 0 | Development mode off: routes never fall back to an anonymous or demo principal. Do not change. |
| `CLICKHOUSE_URL` | ueba | - | ClickHouse HTTP URL for baselines. |
| `OTEL_SDK_DISABLED` | ueba | true | Tracing off (no OpenTelemetry collector in this template). |
| `AISOC_SERVICE_TOKEN` | ueba | (secret) | Shared service token. |
| `AISOC_APP_DB_PASSWORD` | ueba | (secret) | Runtime role password (as upstream passes it). |
| `DATABASE_MIGRATION_URL` | ueba | - | Owner connection for this service's own Alembic chain, applied at start. |
| `KAFKA_BOOTSTRAP_SERVERS` | ueba | - | Kafka-API broker (consumes aisoc.raw_events, publishes ueba.anomalies). |
| `AISOC_PUBLISHED_BIND_ADDRS` | ueba | 0.0.0.0 | Tells the service it is reachable from other hosts, so the developer auth shim stays refused even if dev mode were switched on. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | ueba | 1 | Allow PLAINTEXT Kafka in production: the broker is reachable only over Railway's private network, which Railway encrypts. Set KAFKA_SECURITY_PROTOCOL instead if you bring a TLS broker. |
| `PORT` | kafka | 9644 | Redpanda admin API port; Railway's healthcheck probes /v1/status/ready here. |
| `REDPANDA_MEMORY` | kafka | 1G | Memory Redpanda may use (Seastar would otherwise size itself to the host). Raise with the service's RAM. |
| `PORT` | realtime | 8086 | Port the realtime gateway listens on (dual-stack). |
| `REDIS_URL` | realtime | - | Redis (fan-out). |
| `ENVIRONMENT` | realtime | production | Production posture (refuses a wildcard CORS origin). Do not change. |
| `REDIS_PASSWORD` | realtime | (secret) | Redis password. |
| `AISOC_CORS_ORIGINS` | realtime | - | Allowed browser origin (the console). |
| `KAFKA_BOOTSTRAP_SERVERS` | realtime | - | Kafka-API broker (fused alerts, graph updates). |
| `REALTIME_INTERNAL_TOKEN` | realtime | (secret) | Guards /internal/*; unset answers 503. |
| `AISOC_REALTIME_JWT_SECRET` | realtime | (secret) | Verifies realtime tickets minted by the API; unset rejects every connection. |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | realtime | 1 | Allow PLAINTEXT Kafka on Railway's encrypted private network. |
| `ENV` | ingest | production | Read before ENVIRONMENT by ingest's mode check. Production requires JWT_SECRET and disables development shortcuts. Do not change. |
| `PORT` | ingest | 8080 | Port Railway routes the public domain and healthcheck to (same as HTTP_PORT). |
| `HTTP_PORT` | ingest | 8080 | Ingest HTTP port. |
| `JWT_SECRET` | ingest | (secret) | Same JWT secret as the API (ingest refuses to start without one in production). |
| `ENVIRONMENT` | ingest | production | Production posture. Do not change. |
| `DATABASE_DSN` | ingest | - | Postgres (pgx DSN, TLS required) used to resolve minted push tokens and mount the /v1/inbox/* webhook routes. |
| `METRICS_PORT` | ingest | 9090 | Separate metrics listener port (private). |
| `AISOC_NEO4J_URI` | ingest | - | Neo4j entity graph. |
| `ATTCK_DATA_PATH` | ingest | /app/data/enterprise-attack.json | Upstream's path for the ATT&CK bundle. The published image does not contain it, so technique enrichment at ingest is off (upstream behaviour, logged as a warning); detections and the agents still map techniques. |
| `AISOC_NEO4J_USER` | ingest | (secret) | Neo4j user. |
| `AISOC_CORS_ORIGINS` | ingest | - | Allowed browser origin (the console). Telemetry senders are not browsers and are unaffected. |
| `AISOC_GRAPH_ENABLED` | ingest | true | Write entities to the Neo4j graph at ingest (upstream 'full' profile). |
| `AISOC_SERVICE_TOKEN` | ingest | (secret) | Shared service token; accepted on /v1/ingest only together with an X-Tenant-ID header naming an active tenant. |
| `AISOC_NEO4J_PASSWORD` | ingest | (secret) | Neo4j password. |
| `AISOC_RAILWAY_WAIT_URL` | ingest | - | Template helper: ingest waits up to 3 minutes for Neo4j at start, because its graph writer disables itself for the life of the process if Neo4j is not reachable within 60 s. |
| `KAFKA_BOOTSTRAP_SERVERS` | ingest | - | Kafka-API broker (Redpanda). |
| `AISOC_ALLOW_CLEARTEXT_KAFKA` | ingest | 1 | Allow PLAINTEXT Kafka on Railway's encrypted private network. |

## Configuration

- **Healthcheck:** `/readyz`
- **Volume:** `/qdrant/storage`
- **Healthcheck:** `/_cluster/health`
- **Volume:** `/usr/share/opensearch/data`
- **Healthcheck:** `/`
- **Volume:** `/root/.ollama`
- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/health/liveliness`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf /var/lib/redpanda/data/lost+found && exec rpk redpanda start --kafka-addr internal://[::]:9092 --advertise-kafka-addr internal://$RAILWAY_PRIVATE_DOMAIN:9092 --pandaproxy-addr internal://[::]:8082 --advertise-pandaproxy-addr internal://$RAILWAY_PRIVATE_DOMAIN:8082 --schema-registry-addr internal://[::]:8081 --rpc-addr 0.0.0.0:33145 --advertise-rpc-addr $RAILWAY_PRIVATE_DOMAIN:33145 --mode dev-container --smp 1 --memory $REDPANDA_MEMORY --reserve-memory 0M --default-log-level=info"`
- **Healthcheck:** `/v1/status/ready`
- **Volume:** `/var/lib/redpanda/data`
- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -c 'i=0; while [ "$i" -lt 36 ]; do wget -q -T 3 -O /dev/null "$AISOC_RAILWAY_WAIT_URL" && break; i=$((i+1)); sleep 5; done; exec ./ingest-service'`

**Category:** AI/ML · **Tags:** aisoc, soc, security, siem, threat-detection · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/aisoc-v20-ai-security-operations-center)
