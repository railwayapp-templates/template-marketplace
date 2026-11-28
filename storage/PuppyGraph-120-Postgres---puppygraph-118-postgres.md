# Deploy PuppyGraph 1.20 + Postgres on Railway

PuppyGraph graph query engine: openCypher & Gremlin on Postgres, no ETL

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/puppygraph-118-postgres)

## About

PuppyGraph is a graph query engine that runs openCypher and Gremlin queries directly on your existing SQL tables, with no ETL and no separate graph database. This template runs the free PuppyGraph Developer edition next to a Postgres 18 database that already holds a demo graph, so your first graph query works right after deploy.

PuppyGraph needs a data source, a graph schema that maps tables to nodes and edges, a login, and a place to keep schemas and users. Out of the box the image uses a public default password, and its Gremlin and Bolt endpoints accept queries without any login. Its query engine also refuses to start when its storage has less than 5 GB free, more than a 5 GB Railway volume ever has.

This template sets all of that up. Postgres starts with the demo tables (people, software, who knows whom, who created what). PuppyGraph uploads a matching schema on its first start, signs in with a generated password, and requires that login on the web UI, the REST API, Gremlin and Bolt. PuppyGraph's own storage stays on the container disk; the template saves your graph schema, with its data source connections, to a volume every 30 seconds and loads it back on every start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:0.8.7-pg18` | Database |
| PuppyGraph | `puppygraph/puppygraph:1.20.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | app | Database created on first start. Holds the demo graph tables (schema modern); put your own tables here or in another database |
| `DATABASE_URL` | Postgres | - | Private connection string for other services in the project (no TLS; Railway's private network is already encrypted) |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser created on first start |
| `PGVECTOR_INIT_SQL` | Postgres | CREATE EXTENSION IF NOT EXISTS vector;
CREATE SCHEMA IF NOT EXISTS modern;
CREATE TABLE modern.person (id text PRIMARY KEY, name text, age integer);
CREATE TABLE modern.software (id text PRIMARY KEY, name text, lang text);
CREATE TABLE modern.knows (id text PRIMARY KEY, from_id text, to_id text, weight double precision);
CREATE TABLE modern.created (id text PRIMARY KEY, from_id text, to_id text, weight double precision);
INSERT INTO modern.person VALUES ('v1','marko',29),('v2','vadas',27),('v4','josh',32),('v6','peter',35);
INSERT INTO modern.software VALUES ('v3','lop','java'),('v5','ripple','java');
INSERT INTO modern.knows VALUES ('e7','v1','v2',0.5),('e8','v1','v4',1.0);
INSERT INTO modern.created VALUES ('e9','v1','v3',0.4),('e10','v4','v5',1.0),('e11','v4','v3',0.4),('e12','v6','v3',0.2);
\c template1
CREATE EXTENSION IF NOT EXISTS vector;
 | SQL run once when the data directory is first created: enables the vector extension (here and in template1) and creates the demo graph tables in schema modern (person, software, knows, created) that PuppyGraph's demo schema reads |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password of the database superuser (generated) |
| `PORT` | PuppyGraph | 8081 | Port of the web UI and REST API |
| `BOLT_URL` | PuppyGraph | - | openCypher over Bolt on the private network, for Neo4j drivers in this project (PUPPYGRAPH_USERNAME and PUPPYGRAPH_PASSWORD) |
| `GREMLIN_URL` | PuppyGraph | - | Gremlin server on the private network, for services in this project |
| `QUERY_TIMEOUT` | PuppyGraph | 5m | Per-query timeout |
| `PUPPYGRAPH_URL` | PuppyGraph | - | Public web UI and REST API URL |
| `STORAGE_PATH_ROOT` | PuppyGraph | /var/lib/puppygraph | PuppyGraph's own storage, on the container disk (its query engine needs 5 GB free there). The schema is kept on the volume, see PUPPYGRAPH_SCHEMA_BACKUP |
| `CLUSTER_SECURITYKEY` | PuppyGraph | - | Authenticates traffic between PuppyGraph processes (generated; upstream default is the public value puppygraph) |
| `PUPPYGRAPH_PASSWORD` | PuppyGraph | (secret) | Password for PUPPYGRAPH_USERNAME (generated). Read it here after deploy |
| `PUPPYGRAPH_USERNAME` | PuppyGraph | (secret) | Login for the web UI, the REST API, Gremlin and Bolt |
| `PUPPYGRAPH_BOOT_SCRIPT` | PuppyGraph | #!/bin/bash
# PuppyGraph on Railway: start script (runs as root, RAILWAY_RUN_UID=0).
# PuppyGraph's storage (STORAGE_PATH_ROOT) is on the container disk: its query
# engine (a StarRocks FE inside the image) refuses to start with less than 5 GB
# free next to its metadata, a fixed check, and Railway volumes are often 5 GB in
# total. The volume at /data keeps the graph schema (saved by the schema script)
# and uploaded JDBC drivers (/data/data-drivers).
mkdir -p /data/railway && chown puppy:puppy /data/railway
printenv PUPPYGRAPH_SEED_SCRIPT > /tmp/puppygraph-schema.py
su puppy -s /bin/bash -c "python3 /tmp/puppygraph-schema.py" &
exec bash /home/ubuntu/entrypoint.sh
 | Start script: prepares the volume, starts the schema script, then runs the upstream entrypoint. Don't change |
| `PUPPYGRAPH_SEED_SCHEMA` | PuppyGraph | true | Upload the demo schema on the first start, when no schema has been saved yet (true/false). Never replaces a schema |
| `PUPPYGRAPH_SEED_SCRIPT` | PuppyGraph | # PuppyGraph on Railway: keeps the graph schema across redeploys.
#
# PuppyGraph's own storage (STORAGE_PATH_ROOT) is on the container disk, because
# its query engine refuses to start with less than 5 GB free next to its
# metadata, and that metadata must survive with the rest of the storage. So this
# script, running next to PuppyGraph:
#   1. waits for /readyz;
#   2. uploads the saved schema from the volume (PUPPYGRAPH_SCHEMA_BACKUP) if
#      there is one, otherwise the demo schema (PUPPYGRAPH_SEED_SCHEMA_JSON, when
#      PUPPYGRAPH_SEED_SCHEMA is true);
#   3. then reads the full schema (with catalogs) every PUPPYGRAPH_SCHEMA_SYNC_SECONDS and saves the
#      current schema to the volume whenever it changes. A deleted schema is saved
#      as {} so it stays deleted after the next redeploy.
# It never uploads over a schema that is already loaded.
import base64, json, os, time, urllib.error, urllib.request

BASE = "http://127.0.0.1:8081"
BACKUP = os.environ.get("PUPPYGRAPH_SCHEMA_BACKUP", "/data/railway/schema.json")
INTERVAL = int(os.environ.get("PUPPYGRAPH_SCHEMA_SYNC_SECONDS", "30"))
auth = base64.b64encode(f"{os.environ['PUPPYGRAPH_USERNAME']}:{os.environ['PUPPYGRAPH_PASSWORD']}".encode()).decode()


def log(msg):
    print(f"[puppygraph-schema] {msg}", flush=True)


def call(method, path, body=None):
    req = urllib.request.Request(BASE + path, data=body, method=method,
                                 headers={"Authorization": "Basic " + auth, "Content-Type": "application/json"})
    try:
        with urllib.request.urlopen(req, timeout=30) as r:
            return r.status, r.read().decode()
    except urllib.error.HTTPError as e:
        return e.code, e.read().decode()
    except Exception as e:  # not listening yet
        return 0, str(e)


def has_schema(text):
    try:
        d = json.loads(text)
    except ValueError:
        return False
    return isinstance(d, dict) and bool(d.get("node") or d.get("edge") or d.get("vertices") or d.get("edges"))


def canonical(text):
    return json.dumps(json.loads(text), sort_keys=True, indent=1)


def current():
    """(known, text): the full schema including catalogs (the UI's backup export),
    "" when none is loaded; known is False when PuppyGraph gave no definite answer."""
    for _ in range(30):
        code, text = call("GET", "/ui-api/schema/backup")
        if code == 200:
            return True, canonical(text) if has_schema(text) else ""
        if code == 404:
            return True, ""
        time.sleep(10)
    return False, ""


def save(text):
    os.makedirs(os.path.dirname(BACKUP), exist_ok=True)
    tmp = BACKUP + ".tmp"
    with open(tmp, "w") as f:
        f.write(text)
    os.replace(tmp, BACKUP)


for _ in range(180):
    if call("GET", "/readyz")[0] == 200:
        break
    time.sleep(5)
else:
    log("PuppyGraph did not become ready in 15 minutes; giving up")
    raise SystemExit

saved = open(BACKUP).read() if os.path.exists(BACKUP) else None
known, now = current()
if not known:
    log("could not read the current schema; not uploading, not syncing")
    raise SystemExit
if now:
    log("a schema is already loaded; keeping it")
elif saved is not None:
    if has_schema(saved):
        source, schema = "saved schema from the volume", saved
    else:
        source, schema = None, None
        log("the saved schema is empty (deleted before the last redeploy); starting without a schema")
elif os.environ.get("PUPPYGRAPH_SEED_SCHEMA", "true").lower() == "true" and os.environ.get("PUPPYGRAPH_SEED_SCHEMA_JSON", "").strip():
    source, schema = "demo schema", os.environ["PUPPYGRAPH_SEED_SCHEMA_JSON"]
else:
    source, schema = None, None
    log("no saved schema and the demo schema is off; starting without a schema")
# An empty schema is saved only after PuppyGraph itself has reported a real one in
# this run (an upload takes a few seconds to show up), so a failed upload or a
# slow start can't record "deleted" by mistake.
seen = bool(now) or (saved is not None and not has_schema(saved))
if not now and schema:
    for attempt in range(1, 31):
        code, text = call("POST", "/schema", schema.encode())
        if code == 200:
            log(f"uploaded the {source}")
            break
        log(f"upload attempt {attempt} -> {code}: {text[:300]}")
        time.sleep(10)

last = saved
while True:
    known, now = current()
    if known and (now or seen):
        seen = seen or bool(now)
        text = now or "{}"
        if text != last:
            save(text)
            log("schema saved to the volume" if now else "schema removed; saved as empty")
            last = text
    time.sleep(INTERVAL)
 | Schema script: restores the saved schema (or the demo schema on the first start) and saves schema changes to the volume. Don't change |
| `PUPPYGRAPH_SCHEMA_BACKUP` | PuppyGraph | /data/railway/schema.json | File on the volume where the current schema is saved and restored from on every start |
| `PUPPYGRAPH_SEED_SCHEMA_JSON` | PuppyGraph | - | Demo graph schema: the Postgres catalog (connection filled in from the Postgres service) and the person/software graph over schema modern |
| `AUTHENTICATION_JWT_SECRETKEY` | PuppyGraph | (secret) | Signs PuppyGraph's internal identity tokens (generated). Unset, it derives from a public default |
| `PUPPYGRAPH_SCHEMA_SYNC_SECONDS` | PuppyGraph | 30 | How often the schema is checked and saved to the volume |
| `BOLTSERVER_AUTHENTICATION_ENABLED` | PuppyGraph | true | Require the login on Bolt (7687). Upstream default is off: any client could query. Keep it equal to the Gremlin setting |
| `GREMLINSERVER_AUTHENTICATION_ENABLED` | PuppyGraph | true | Require the login on the Gremlin server (8182). Upstream default is off: any client could query |

## Configuration

- **Start command:** `/bin/sh -c "printenv PGVECTOR_INIT_SQL > /docker-entrypoint-initdb.d/10-vector.sql && exec docker-entrypoint.sh postgres"`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/bash -c "printenv PUPPYGRAPH_BOOT_SCRIPT > /tmp/puppygraph-boot.sh && exec /bin/bash /tmp/puppygraph-boot.sh"`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/puppygraph-118-postgres)
