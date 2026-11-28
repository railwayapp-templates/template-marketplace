# Deploy NVIDIA Auto Ontology 1.2 on Railway

Semantic layer over your databases: ask in plain English, get SQL

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nvidia-auto-ontology-12)

## About

NVIDIA Auto Ontology builds a semantic layer over your databases. It reads their schemas, works out what tables, columns and joins mean, and keeps a glossary of business terms. You ask questions in plain language and get answers with the SQL behind them. AI agents get the same layer through an MCP server, so they ask your data questions with your definitions instead of guessing at raw tables.

Auto Ontology is four services on PostgreSQL:

- **Web app:** login, the UI and the public API.
- **Python API:** text-to-SQL and the catalog.
- **Ingestion service:** reads your databases and builds embeddings.
- **MCP server:** for agents.

Hosting it yourself means running two schema migrations before the apps start, keeping the Python API off the internet, and pointing four kinds of model (reasoning, extraction, embeddings, rerank) at an endpoint. NVIDIA's images also listen on IPv4 only.

This template runs NVIDIA's official 1.2.0 images and loads a sample database so you can try it right away. It creates your admin account at deploy and turns sign-up off. Only the web app and the MCP server are public, and both require a login. The migrations run on start, and the API and ingestion service work on Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Auto Ontology | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/auto-ontology/web) | Web service |
| API | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/auto-ontology/api) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Ingestion | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/auto-ontology/api) | Worker |
| MCP | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/auto-ontology/mcp) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Auto Ontology | 3000 | Port the web app listens on |
| `APP_URL` | Auto Ontology | - | Public URL of the web app. Change it when you add a custom domain |
| `HOSTNAME` | Auto Ontology | :: | Listen on IPv6 and IPv4 |
| `WEB_RUN_SH` | Auto Ontology | set -e
cd /app/migrate
n=0
until sh prisma/migrate.sh; do
  n=$((n+1))
  if [ "$n" -ge 40 ]; then echo "frontend-setup: schema sync failed"; exit 1; fi
  echo "frontend-setup: schema sync failed, retrying in 5 s"
  sleep 5
done
cd /app
echo "frontend-setup: starting the web app on port ${PORT:-3000}"
exec node app/server.js
 | Start script: sync the web app's schema, then start |
| `AUTH_SECRET` | Auto Ontology | (secret) | Secret that signs sessions and tokens (generated) |
| `POSTGRES_HOST` | Auto Ontology | - | Postgres host (private network) |
| `POSTGRES_PORT` | Auto Ontology | 5432 | Postgres port |
| `POSTGRES_USER` | Auto Ontology | (secret) | Postgres user |
| `PYTHON_API_URL` | Auto Ontology | - | Auto Ontology API (private network) |
| `POSTGRES_DATABASE` | Auto Ontology | - | Database holding Auto Ontology's catalog, semantic layer and users |
| `POSTGRES_PASSWORD` | Auto Ontology | (secret) | Postgres password |
| `AUTO_ONTOLOGY_ADMIN_EMAIL` | Auto Ontology | - | Email of the admin account. You log in with it; sign-up is disabled and others join by invite |
| `AUTO_ONTOLOGY_ADMIN_PASSWORD` | Auto Ontology | (secret) | Admin password (generated). Read it here after deploy. It is re-applied on every start, so change it here, not in the app |
| `AUTO_ONTOLOGY_MCP_PUBLIC_URL` | Auto Ontology | - | Public URL of the MCP server, without /mcp. Access tokens are issued for this address |
| `PORT` | API | 3001 | Port the API listens on (fixed by the app) |
| `API_RUN_SH` | API | set -e
python - <<'PY'
# api-setup: wait for Postgres, then load the Chinook sample database once.
import hashlib, os, sys, time, urllib.request
import psycopg
from psycopg import sql

h, p = os.environ["POSTGRES_HOST"], os.environ.get("POSTGRES_PORT", "5432")
u, pw = os.environ["POSTGRES_USER"], os.environ["POSTGRES_PASSWORD"]
db = os.environ["POSTGRES_DATABASE"]

def connect(name):
    return psycopg.connect(host=h, port=p, user=u, password=pw, dbname=name,
                           autocommit=True, connect_timeout=5)

for attempt in range(100):
    try:
        connect(db).close()
        break
    except Exception as e:
        print(f"api-setup: waiting for Postgres ({e.__class__.__name__})", flush=True)
        time.sleep(3)
else:
    sys.exit("api-setup: Postgres did not become reachable")

if os.environ.get("SAMPLE_DATA", "true").lower() != "true":
    print("api-setup: SAMPLE_DATA is not true, skipping the sample database", flush=True)
    sys.exit(0)

name = os.environ.get("SAMPLE_DB_NAME", "chinook")
reader = os.environ.get("SAMPLE_DB_USER", "chinook_reader")
reader_pw = os.environ["SAMPLE_DB_PASSWORD"]
admin = connect("postgres")
if not admin.execute("SELECT 1 FROM pg_database WHERE datname = %s", (name,)).fetchone():
    url = os.environ["SAMPLE_DB_SQL_URL"]
    print(f"api-setup: loading sample database {name} from {url}", flush=True)
    body = urllib.request.urlopen(url, timeout=120).read()
    want = os.environ.get("SAMPLE_DB_SQL_SHA256", "")
    if want and hashlib.sha256(body).hexdigest() != want:
        sys.exit("api-setup: sample SQL checksum mismatch")
    text = body.decode("utf-8")
    marker = "\\c chinook;"
    if marker in text:
        text = text.split(marker, 1)[1]
    admin.execute(sql.SQL("CREATE DATABASE {}").format(sql.Identifier(name + "_loading")))
    with connect(name + "_loading") as c:
        c.execute(text)
    admin.execute(sql.SQL("ALTER DATABASE {} RENAME TO {}").format(
        sql.Identifier(name + "_loading"), sql.Identifier(name)))
    print(f"api-setup: sample database {name} loaded", flush=True)
if not admin.execute("SELECT 1 FROM pg_roles WHERE rolname = %s", (reader,)).fetchone():
    admin.execute(sql.SQL("CREATE ROLE {} LOGIN").format(sql.Identifier(reader)))
admin.execute(sql.SQL("ALTER ROLE {} WITH LOGIN PASSWORD {}").format(
    sql.Identifier(reader), sql.Literal(reader_pw)))
admin.execute(sql.SQL("GRANT CONNECT ON DATABASE {} TO {}").format(
    sql.Identifier(name), sql.Identifier(reader)))
with connect(name) as c:
    c.execute(sql.SQL("GRANT USAGE ON SCHEMA public TO {}").format(sql.Identifier(reader)))
    c.execute(sql.SQL("GRANT SELECT ON ALL TABLES IN SCHEMA public TO {}").format(sql.Identifier(reader)))
print(f"api-setup: read-only user {reader} ready on {name}", flush=True)
PY
echo "api-setup: running database migrations"
alembic upgrade head
echo "api-setup: starting the API on port 3001 (IPv6 and IPv4)"
exec python -c "
import runpy, socket, uvicorn
def dual(app, **k):
    port = int(k.pop('port', 3001)); k.pop('host', None)
    s = socket.socket(socket.AF_INET6, socket.SOCK_STREAM)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.setsockopt(socket.IPPROTO_IPV6, socket.IPV6_V6ONLY, 0)
    s.bind(('::', port))
    uvicorn.Server(uvicorn.Config(app, **k)).run(sockets=[s])
uvicorn.run = dual
runpy.run_module('auto_ontology.server', run_name='__main__')
"
 | Start script: sample data, migrations, then the API on IPv6 and IPv4 |
| `EMBED_MODEL` | API | nvidia/nemotron-3.5-embed-1b | Embedding model. Ingestion and questions must use the same one: changing it later means re-ingesting |
| `SAMPLE_DATA` | API | true | Load the Chinook sample database (music store) into Postgres on first start, so there is something to ask about right away |
| `RERANK_MODEL` | API | nvidia/nemotron-3.5-rerank-8b | Rerank model |
| `POSTGRES_HOST` | API | - | Postgres host (private network) |
| `POSTGRES_PORT` | API | 5432 | Postgres port |
| `POSTGRES_USER` | API | (secret) | Postgres user |
| `EMBED_ENDPOINT` | API | https://integrate.api.nvidia.com/v1 | OpenAI-compatible embeddings endpoint |
| `SAMPLE_DB_NAME` | API | chinook | Name of the sample database |
| `SAMPLE_DB_USER` | API | (secret) | Read-only user Auto Ontology uses for the sample database |
| `RERANK_ENDPOINT` | API | https://ai.api.nvidia.com/v1/retrieval/nvidia/nemotron-3.5-rerank-8b/reranking | Rerank endpoint. URLs ending in /reranking or /ranking use NVIDIA NIM's format, URLs ending in /rerank the Cohere/Jina-style format |
| `LLM_MAX_INFLIGHT` | API | 6 | Max concurrent model requests (hosted endpoints return 503 above their limit) |
| `POSTGRES_DATABASE` | API | - | Database holding Auto Ontology's catalog, semantic layer and users |
| `POSTGRES_PASSWORD` | API | (secret) | Postgres password |
| `SAMPLE_DB_SQL_URL` | API | https://github.com/lerocha/chinook-database/releases/download/v1.4.5/Chinook_PostgreSql.sql | Where the sample data comes from (Chinook 1.4.5) |
| `CONNECTION_STRINGS` | API | - | Databases Auto Ontology models and answers questions about, comma-separated (postgresql://, mysql://, snowflake://, clickhouse://, trino:// ...). Defaults to the bundled Chinook sample database. Clear it to manage connections in Settings > Connections instead |
| `SAMPLE_DB_PASSWORD` | API | (secret) | Password of the read-only sample user (generated) |
| `DEFAULT_MODELS_MODEL` | API | nvidia/nemotron-3.5-lightning-30b-a3b | Chat model used for reasoning and extraction. Models without an openai/, azure/ or aws/ prefix use NVIDIA's client |
| `SAMPLE_DB_SQL_SHA256` | API | e3fde5c1a5b51a2a91429a702c9ca6e69ba56e6c7f5e112724d70c3d03db695e | Checksum of the sample SQL file |
| `INGESTION_SERVICE_URL` | API | - | Ingestion service (private network) |
| `DEFAULT_MODELS_API_KEY` | API | (secret) | API key for the model endpoints. The defaults use NVIDIA's hosted models: get a free nvapi- key at https://build.nvidia.com. Used for every model (chat, embeddings, rerank) unless you override it |
| `DEFAULT_MODELS_ENDPOINT` | API | https://integrate.api.nvidia.com/v1 | OpenAI-compatible endpoint for the chat models |
| `POSTGRES_DB` | Postgres | auto_ontology | Database for Auto Ontology |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `PORT` | Ingestion | 3002 | Port the ingestion service listens on |
| `EMBED_MODEL` | Ingestion | - | Embedding model. Ingestion and questions must use the same one: changing it later means re-ingesting (from the API service) |
| `RERANK_MODEL` | Ingestion | - | Rerank model (from the API service) |
| `POSTGRES_HOST` | Ingestion | - | Postgres host (private network) |
| `POSTGRES_PORT` | Ingestion | 5432 | Postgres port |
| `POSTGRES_USER` | Ingestion | (secret) | Postgres user |
| `API_HEALTH_URL` | Ingestion | - | The ingestion service waits for this before starting, so migrations are done |
| `EMBED_ENDPOINT` | Ingestion | - | OpenAI-compatible embeddings endpoint (from the API service) |
| `INGESTION_PORT` | Ingestion | 3002 | Port the ingestion service listens on |
| `RERANK_ENDPOINT` | Ingestion | - | Rerank endpoint. URLs ending in /reranking or /ranking use NVIDIA NIM's format, URLs ending in /rerank the Cohere/Jina-style format (from the API service) |
| `INGESTION_RUN_SH` | Ingestion | set -e
echo "ingestion-setup: waiting for the API (it runs the migrations)"
python - <<'PY'
import os, sys, time, urllib.request
url = os.environ["API_HEALTH_URL"]
for attempt in range(200):
    try:
        if urllib.request.urlopen(url, timeout=5).status == 200:
            sys.exit(0)
    except Exception as e:
        print(f"ingestion-setup: API not ready ({e})", flush=True)
    time.sleep(5)
sys.exit("ingestion-setup: API did not become ready")
PY
echo "ingestion-setup: starting the ingestion service on port ${INGESTION_PORT:-3002} (IPv6 and IPv4)"
exec python -c "
import runpy, socket, uvicorn
def dual(app, **k):
    port = int(k.pop('port', 3001)); k.pop('host', None)
    s = socket.socket(socket.AF_INET6, socket.SOCK_STREAM)
    s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
    s.setsockopt(socket.IPPROTO_IPV6, socket.IPV6_V6ONLY, 0)
    s.bind(('::', port))
    uvicorn.Server(uvicorn.Config(app, **k)).run(sockets=[s])
uvicorn.run = dual
runpy.run_module('auto_ontology.ingestion_service', run_name='__main__')
"
 | Start script: wait for the API, then start on IPv6 and IPv4 |
| `LLM_MAX_INFLIGHT` | Ingestion | - | Max concurrent model requests (hosted endpoints return 503 above their limit) (from the API service) |
| `POSTGRES_DATABASE` | Ingestion | - | Database holding Auto Ontology's catalog, semantic layer and users |
| `POSTGRES_PASSWORD` | Ingestion | (secret) | Postgres password |
| `CONNECTION_STRINGS` | Ingestion | - | Databases Auto Ontology models and answers questions about, comma-separated (postgresql://, mysql://, snowflake://, clickhouse://, trino:// ...). Defaults to the bundled Chinook sample database. Clear it to manage connections in Settings > Connections instead (from the API service) |
| `DEFAULT_MODELS_MODEL` | Ingestion | - | Chat model used for reasoning and extraction. Models without an openai/, azure/ or aws/ prefix use NVIDIA's client (from the API service) |
| `INGEST_INTERVAL_HOURS` | Ingestion | 24 | Hours between automatic ingestion runs (one also runs at start) |
| `DEFAULT_MODELS_API_KEY` | Ingestion | (secret) | API key for the model endpoints. The defaults use NVIDIA's hosted models: get a free nvapi- key at https://build.nvidia.com. Used for every model (chat, embeddings, rerank) unless you override it (from the API service) |
| `DEFAULT_MODELS_ENDPOINT` | Ingestion | - | OpenAI-compatible endpoint for the chat models (from the API service) |
| `PORT` | MCP | 3003 | Port the MCP server listens on |
| `AUTO_ONTOLOGY_API_URL` | MCP | - | Public URL of the Auto Ontology web app; MCP clients sign in there |
| `AUTO_ONTOLOGY_MCP_PORT` | MCP | 3003 | Port the MCP server listens on |
| `AUTO_ONTOLOGY_MCP_PUBLIC_URL` | MCP | - | Public URL of this MCP server, without /mcp. Must match the web app's AUTO_ONTOLOGY_MCP_PUBLIC_URL |

## Configuration

- **Start command:** `/bin/sh -c "printenv WEB_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "printenv API_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/health/live`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv INGESTION_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/health/live`
- **Healthcheck:** `/.well-known/oauth-protected-resource/mcp`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/nvidia-auto-ontology-12)
