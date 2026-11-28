# Deploy RAGFlow 1.0.0 on Railway

RAGFlow 1.0 GraphRAG engine: knowledge graph, deep document parsing, chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ragflow-100)

## About

RAGFlow is an open-source RAG engine from InfiniFlow for deep document understanding. It parses PDFs, Office files, scans and tables, chunks and embeds them, and answers questions with citations. Version 1.0 is a Go rewrite and adds knowledge compilation: knowledge graphs (GraphRAG), trees, mind maps, timelines and wikis built by an LLM from your documents.

This template runs the official `infiniflow/ragflow:v1.0.0` image with the same backends as upstream's Docker Compose setup:

- Elasticsearch 8.11.3 for chunks, vectors and graphs
- MySQL 8.0.40 for metadata
- Kvrocks 2.17.0 as the cache
- NATS 2.15.3 with JetStream for the ingestion queue
- A Railway Bucket instead of MinIO, so uploaded files are kept in S3 storage

Only RAGFlow has a public domain. Everything else is private, with a volume and generated passwords. Public sign-up is closed. Your first user is created for you, and its password is generated at deploy. You add your LLM key (OpenAI or any of 50+ providers) in the RAGFlow UI.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kvrocks | `apache/kvrocks:2.17.0` | Database |
| Elasticsearch | `elasticsearch:8.11.3` | Database |
| NATS | `nats:2.15.3` | Database |
| RAGFlow | `infiniflow/ragflow:v1.0.0` | Web service |
| MySQL | `mysql:8.0.40` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `KVROCKS_PASSWORD` | Kvrocks | (secret) | Password of the Kvrocks cache (generated). RAGFlow reads it from here |
| `KVROCKS_START_SH` | Kvrocks | set -eu
mkdir -p /var/lib/kvrocks/db
printf 'bind ::\nport 6379\ndir /var/lib/kvrocks/db\nrequirepass %s\n' "$KVROCKS_PASSWORD" > /var/lib/kvrocks/kvrocks.conf
exec kvrocks -c /var/lib/kvrocks/kvrocks.conf
 | Writes kvrocks.conf (IPv6 bind, password) on the volume and starts Kvrocks. Kvrocks has no env or CLI password option |
| `ES_HEAP_SIZE` | Elasticsearch | 1g | JVM heap. 1g is enough for small and medium knowledge bases; raise it (and the service memory) for millions of chunks |
| `ES_JAVA_OPTS` | Elasticsearch | - | JVM options built from ES_HEAP_SIZE |
| `network.host` | Elasticsearch | ::0 | Listen on IPv6 too (Railway private network) |
| `discovery.type` | Elasticsearch | single-node | Single-node cluster |
| `ELASTIC_PASSWORD` | Elasticsearch | (secret) | Password of the elastic user (generated). RAGFlow reads it from here |
| `bootstrap.memory_lock` | Elasticsearch | false | No memory locking in containers |
| `node.store.allow_mmap` | Elasticsearch | false | Off because Railway does not allow raising vm.max_map_count |
| `xpack.security.enabled` | Elasticsearch | true | Password authentication on |
| `xpack.security.http.ssl.enabled` | Elasticsearch | false | No TLS: private network only |
| `xpack.security.transport.ssl.enabled` | Elasticsearch | false | No TLS between nodes: single node |
| `TZ` | RAGFlow | Etc/UTC | Time zone of the server logs |
| `PORT` | RAGFlow | 80 | Port of RAGFlow's built-in nginx (web UI and API). Railway's domain and healthcheck use it |
| `DEVICE` | RAGFlow | cpu | cpu: no GPU on Railway |
| `DB_TYPE` | RAGFlow | mysql | Metadata database type (MySQL service) |
| `ES_HOST` | RAGFlow | - | Elasticsearch host on the private network |
| `ES_USER` | RAGFlow | (secret) | Elasticsearch user |
| `NATS_HOST` | RAGFlow | - | NATS (ingestion queue) host on the private network |
| `NATS_PORT` | RAGFlow | 4222 | NATS port |
| `S3_BUCKET` | RAGFlow | - | Railway Bucket name |
| `S3_REGION` | RAGFlow | - | Railway Bucket region |
| `DOC_ENGINE` | RAGFlow | elasticsearch | Document engine for chunks, vectors and the knowledge graph (Elasticsearch service) |
| `MYSQL_HOST` | RAGFlow | - | MySQL host on the private network |
| `MYSQL_PORT` | RAGFlow | 3306 | MySQL port |
| `MYSQL_USER` | RAGFlow | (secret) | MySQL user |
| `S3_ENDPOINT` | RAGFlow | - | Railway Bucket S3 endpoint |
| `KVROCKS_HOST` | RAGFlow | - | Kvrocks (Redis-protocol cache) host on the private network |
| `KVROCKS_PORT` | RAGFlow | 6379 | Kvrocks port |
| `MYSQL_DBNAME` | RAGFlow | - | MySQL database for RAGFlow's metadata |
| `STORAGE_IMPL` | RAGFlow | s3 | Object storage for uploaded files: s3 = the Railway Bucket |
| `S3_ACCESS_KEY` | RAGFlow | - | Railway Bucket access key |
| `S3_SECRET_KEY` | RAGFlow | (secret) | Railway Bucket secret key |
| `MYSQL_PASSWORD` | RAGFlow | (secret) | MySQL password, from the MySQL service |
| `REDIS_PASSWORD` | RAGFlow | (secret) | Kvrocks password, from the Kvrocks service |
| `S3_PREFIX_PATH` | RAGFlow | ragflow | Folder inside the bucket for RAGFlow's files |
| `ENABLE_REGISTER` | RAGFlow | 0 | Public sign-up on the login page. 0 = closed (only the superuser creates users in /admin), 1 = anyone with the URL can register |
| `ELASTIC_PASSWORD` | RAGFlow | (secret) | Elasticsearch password, from the Elasticsearch service |
| `RAGFLOW_SECRET_KEY` | RAGFlow | (secret) | Secret that signs login tokens (generated) |
| `RAGFLOW_USER_EMAIL` | RAGFlow | user@ragflow.io | Email of the first RAGFlow user, created automatically on first start. Log in with it at the RAGFlow URL. Change it before deploy if you like |
| `S3_ADDRESSING_STYLE` | RAGFlow | virtual | S3 URL style for the bucket (virtual or path) |
| `RAGFLOW_SERVICE_CONF` | RAGFlow | general:
  heartbeat_interval: 3s
  storage_engine: '${STORAGE_IMPL:-s3}'
api:
  host: ${RAGFLOW_HOST:-0.0.0.0}
  http_port: 9380
admin:
  host: ${RAGFLOW_HOST:-0.0.0.0}
  http_port: 9381
mysql:
  name: '${MYSQL_DBNAME:-rag_flow}'
  user: '${MYSQL_USER:-root}'
  password: '${MYSQL_PASSWORD:-infini_rag_flow}'
  host: '${MYSQL_HOST:-mysql}'
  port: ${MYSQL_PORT:-3306}
  max_connections: 900
  stale_timeout: 300
  max_allowed_packet: ${MYSQL_MAX_PACKET:-1073741824}
minio:
  user: '${MINIO_USER:-rag_flow}'
  password: '${MINIO_PASSWORD:-infini_rag_flow}'
  host: '${MINIO_HOST:-minio}:9000'
  bucket: '${MINIO_BUCKET:-}'
  prefix_path: '${MINIO_PREFIX_PATH:-}'
es:
  hosts: 'http://${ES_HOST:-es01}:9200'
  username: '${ES_USER:-elastic}'
  password: '${ELASTIC_PASSWORD:-infini_rag_flow}'
os:
  hosts: 'http://${OS_HOST:-opensearch01}:9201'
  username: '${OS_USER:-admin}'
  password: '${OPENSEARCH_PASSWORD:-infini_rag_flow_OS_01}'
infinity:
  uri: '${INFINITY_HOST:-infinity}:23817'
  postgres_port: 5432
  db_name: 'default_db'
serenedb:
  host: '${SERENEDB_HOST:-serenedb}'
  port: 7890
  user: '${SERENEDB_USER:-postgres}'
  password: '${SERENEDB_PASSWORD:-infini_rag_flow}'
  db_name: '${SERENEDB_DBNAME:-postgres}'
oceanbase:
  scheme: 'oceanbase' # set 'mysql' to create connection using mysql config
  config:
    db_name: '${OCEANBASE_DOC_DBNAME:-test}'
    user: '${OCEANBASE_USER:-root@ragflow}'
    password: '${OCEANBASE_PASSWORD:-infini_rag_flow}'
    host: '${OCEANBASE_HOST:-oceanbase}'
    port: ${OCEANBASE_PORT:-2881}
gaussdb:
  host: '${GAUSSDB_HOST}'
  port: ${GAUSSDB_PORT}
  database: '${GAUSSDB_DATABASE:-postgres}'
  user: '${GAUSSDB_USER}'
  password: '${GAUSSDB_PASSWORD}'
  schema: '${GAUSSDB_SCHEMA:-public}'
seekdb:
  scheme: 'oceanbase' # SeekDB is the lite version of OceanBase
  config:
    db_name: '${SEEKDB_DOC_DBNAME:-ragflow_doc}'
    user: '${SEEKDB_USER:-root}'
    password: '${SEEKDB_PASSWORD:-infini_rag_flow}'
    host: '${SEEKDB_HOST:-seekdb}'
    port: ${SEEKDB_PORT:-2881}
vastbase:
  host: '${VB_HOST:-vastbase}'
  port: ${VB_PORT:-5432}
  user: '${VB_USERNAME:-ragflow}'
  password: '${VB_PASSWORD:-Infini_Rag@123}'
  db_name: '${VB_VEC_DBNAME:-ragflow}'
  name: '${VB_META_DBNAME:-rag_flow}'
  max_connections: 50
  stale_timeout: 300
  dbcompatibility: '${VB_DBCOMPATIBILITY:-B}'
  ssl_mode: '${VB_SSL_MODE:-}'
kvrocks:
  db: 1
  username: '${KVROCKS_USERNAME:-}'
  password: '${REDIS_PASSWORD:-infini_rag_flow}'
  host: '${KVROCKS_HOST:-kvrocks}:${KVROCKS_PORT:-6379}'
nats:
  host: ${NATS_HOST:-0.0.0.0}
  port: ${NATS_PORT:-4222}
clickhouse:
  host: '${CLICKHOUSE_HOST:-clickhouse}'
  port: ${CLICKHOUSE_TCP_PORT:-9000}
  user: '${CLICKHOUSE_USER:-ragflow}'
  password: '${CLICKHOUSE_PASSWORD:-infini_rag_flow}'
  database: '${CLICKHOUSE_DATABASE:-ragflow}'
otel:
  host: ${OTEL_HOST:-0.0.0.0}
  port: ${OTEL_PORT:-4318}
  secure: false
  sample_ratio: 1.0
  stdout: false
  enable: false
ingestor:
  mq_type: 'nats'
  concurrent_workers: 1
  page_concurrency: 2
  compiler_pool_size: 0
file_syncer:
  max_concurrent_syncs: 5
s3:
  access_key: '${S3_ACCESS_KEY}'
  secret_key: '${S3_SECRET_KEY}'
  region_name: '${S3_REGION}'
  endpoint_url: '${S3_ENDPOINT}'
  bucket: '${S3_BUCKET}'
  prefix_path: '${S3_PREFIX_PATH}'
  signature_version: 'v4'
  addressing_style: '${S3_ADDRESSING_STYLE:-virtual}'
 | RAGFlow's service_conf.yaml.template: upstream's v1.0.0 template with the Railway Bucket as S3 storage. Written over the image's copy on every start; values come from the variables above |
| `RAGFLOW_FIRST_USER_SH` | RAGFlow | #!/bin/bash
[ -n "$RAGFLOW_USER_EMAIL" ] && [ -n "$RAGFLOW_USER_PASSWORD" ] || exit 0
b64() { printf '%s' "$1" | base64 -w0; }
api=http://127.0.0.1:9381/api/v1/admin
for i in $(seq 1 180); do
  sleep 5
  tok=$(curl -s -m 10 -D - -o /dev/null -H 'Content-Type: application/json' \
    -d "{\"email\":\"$DEFAULT_SUPERUSER_EMAIL\",\"password\":\"$(b64 "$DEFAULT_SUPERUSER_PASSWORD")\"}" \
    "$api/login" | tr -d '\r' | sed -n 's/^[Aa]uthorization: //p')
  [ -n "$tok" ] || continue
  if curl -s -m 10 -H "Authorization: $tok" "$api/users/$RAGFLOW_USER_EMAIL" | grep -q '"code":0'; then
    echo "first-user: $RAGFLOW_USER_EMAIL already exists"; exit 0
  fi
  r=$(curl -s -m 30 -H "Authorization: $tok" -H 'Content-Type: application/json' \
    -d "{\"username\":\"$RAGFLOW_USER_EMAIL\",\"password\":\"$(b64 "$RAGFLOW_USER_PASSWORD")\",\"role\":\"user\"}" \
    "$api/users")
  echo "first-user: $(printf '%s' "$r" | grep -o '"message":"[^"]*"')"
  exit 0
done
echo "first-user: admin API not reachable, create the user in /admin"
 | Start-up helper that creates RAGFLOW_USER_EMAIL once through the local admin API |
| `RAGFLOW_USER_PASSWORD` | RAGFlow | (secret) | Password of the first RAGFlow user (generated, letters and digits). Read it here after deploy |
| `DEFAULT_SUPERUSER_EMAIL` | RAGFlow | admin@ragflow.io | Email of the RAGFlow superuser, created on first start. It logs in only at /admin (user management, service status), not in the main UI |
| `DEFAULT_SUPERUSER_PASSWORD` | RAGFlow | (secret) | Password of the superuser (generated, letters and digits). Used only for the first start; change it in /admin afterwards |
| `MYSQL_DATABASE` | MySQL | rag_flow | Database created on first start for RAGFlow's metadata |
| `MYSQL_BUFFER_POOL` | MySQL | 256M | InnoDB buffer pool size. 256M fits a small install; upstream uses 1G for large ones |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | MySQL root password (generated). RAGFlow reads it from here |

## Configuration

- **Start command:** `/bin/sh -c "printenv KVROCKS_START_SH > /tmp/start.sh && exec /bin/sh /tmp/start.sh"`
- **Volume:** `/var/lib/kvrocks`
- **Start command:** `/bin/bash -c "rm -rf /usr/share/elasticsearch/data/lost+found; chown -R 1000:0 /usr/share/elasticsearch/data; exec chroot --skip-chdir --userspec=1000:0 / /bin/tini -s -- /usr/local/bin/docker-entrypoint.sh eswrapper"`
- **Volume:** `/usr/share/elasticsearch/data`
- **Start command:** `/nats-server -js -sd /data -a :: -m 8222`
- **Volume:** `/data`
- **Start command:** `/bin/bash -c "printenv RAGFLOW_SERVICE_CONF > /ragflow/conf/service_conf.yaml.template && printenv RAGFLOW_FIRST_USER_SH > /tmp/first-user.sh && (bash /tmp/first-user.sh &) && exec /ragflow/entrypoint.sh --enable-adminserver --init-superuser"`
- **Healthcheck:** `/api/v1/system/ping`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c "exec docker-entrypoint.sh mysqld --datadir=/var/lib/mysql/data --max_connections=1000 --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --default-authentication-plugin=mysql_native_password --binlog_expire_logs_seconds=604800 --max_allowed_packet=1073741824 --innodb-buffer-pool-size=${MYSQL_BUFFER_POOL:-256M} --performance-schema=OFF"`
- **Volume:** `/var/lib/mysql`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ragflow-100)
