# Deploy HydraDB Graph Database on Object Storage on Railway

Cypher graph database that keeps its data in S3-compatible object storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hydradb-v03-graph-database-on-object-sto)

## About

HydraDB is an open-source graph database, written in Rust, that keeps its data in S3-compatible object storage. You query it with OpenCypher through Neo4j drivers over Bolt, or through a JSON HTTP API. This community template runs HydraDB 0.3 with its query node and index builder, and uses a Railway Bucket as the store.

HydraDB treats object storage as the source of truth: graph records, write-ahead logs, writer leases and traversal indexes all live in a bucket, and the query node and indexer keep only rebuildable caches. This template connects a Railway Bucket with the addressing HydraDB's S3 client expects, generates the shared token, and sizes RAM, disk cache and threads from the service's limits. The node reports healthy only after HydraDB has checked that the bucket is safe for writes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HydraDB Indexer | [baranberkay96/hydradb-railway](https://github.com/baranberkay96/hydradb-railway) (branch: main) (root: /services/hydradb) | Worker |
| HydraDB | [baranberkay96/hydradb-railway](https://github.com/baranberkay96/hydradb-railway) (branch: main) (root: /services/hydradb) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | HydraDB Indexer | 9091 | Indexer admin port. Railway's healthcheck GETs /readyz here. |
| `GRAPH_ID` | HydraDB Indexer | - | Same graph id as the node. |
| `RUST_LOG` | HydraDB Indexer | info | Log filter (JSON logs). |
| `AWS_REGION` | HydraDB Indexer | - | Same region as the node. |
| `GRAPH_CELLS` | HydraDB Indexer | - | Same cells as the node. |
| `HYDRADB_ROLE` | HydraDB Indexer | indexer | Program this service runs: indexer = graph-indexer (builds traversal indexes; admin 9091). |
| `CLOUD_PROVIDER` | HydraDB Indexer | - | Same object store as the node. |
| `AWS_BUCKET_NAME` | HydraDB Indexer | - | Same bucket as the node. |
| `GRAPH_DATA_PATH` | HydraDB Indexer | - | Same data prefix as the node. |
| `GRAPH_NAMESPACE` | HydraDB Indexer | - | Same namespace as the node. |
| `AWS_ACCESS_KEY_ID` | HydraDB Indexer | - | Same bucket access key as the node. |
| `HYDRADB_CPU_LIMIT` | HydraDB Indexer | auto | Cores for thread pools. auto = the container CPU quota (else nproc), capped at 8; or a number. |
| `GRAPHBLAS_NTHREADS` | HydraDB Indexer | auto | SuiteSparse GraphBLAS threads. auto = HYDRADB_CPU_LIMIT's core count. |
| `HYDRADB_AUTH_TOKEN` | HydraDB Indexer | (secret) | The node's token. The indexer accepts change notifications only with it. |
| `HYDRADB_S3_ENDPOINT` | HydraDB Indexer | - | Same S3 endpoint as the node. |
| `TOKIO_WORKER_THREADS` | HydraDB Indexer | auto | Async runtime worker threads. auto = the core count, at least 2. |
| `AWS_SECRET_ACCESS_KEY` | HydraDB Indexer | (secret) | Same bucket secret key as the node. |
| `HYDRADB_S3_ADDRESSING` | HydraDB Indexer | - | Same addressing style as the node. |
| `HYDRADB_MEMORY_LIMIT_MB` | HydraDB Indexer | auto | Memory budget for the auto sizes. auto = the container limit (2 GiB if none is visible); or MiB. |
| `GRAPH_INDEXER_BUILD_MODE` | HydraDB Indexer | full | full rebuilds each index generation (upstream default); incremental reuses the previous one. |
| `GRAPH_INDEXER_INTERVAL_MS` | HydraDB Indexer | 5000 | Full sweep interval over all graph scopes (upstream default). |
| `GRAPH_SLATE_DB_CACHE_BYTES` | HydraDB Indexer | auto | SlateDB RAM cache. auto = 5/16 of the memory budget, 64 MiB to 2 GiB; or bytes. |
| `GRAPH_INDEXER_RETAIN_PREVIOUS` | HydraDB Indexer | 1 | Older index generations kept in the Bucket for readers still using them. |
| `GRAPH_INDEXER_DIRTY_POLL_INTERVAL_MS` | HydraDB Indexer | 1000 | Poll for changed graphs (50-60000). 1000 instead of upstream's 250: the node already wakes the indexer. |
| `PORT` | HydraDB | 9090 | Admin port. Railway's healthcheck GETs /readyz here; ready once the Bucket passes the write probe. |
| `GRAPH_ID` | HydraDB | default | Graph id, used in the HTTP path /v1/graphs/{id}/query. |
| `RUST_LOG` | HydraDB | info | Log filter (JSON logs). e.g. info,hydradb=debug for more detail. |
| `NEO4J_URI` | HydraDB | - | Same as HYDRADB_BOLT_URL, under the name Neo4j-driver apps usually read. |
| `AWS_REGION` | HydraDB | - | Bucket region used to sign S3 requests. |
| `GRAPH_CELLS` | HydraDB | - | All cells of the graph, comma-separated. Must contain GRAPH_CELL_ID. |
| `HYDRADB_TLS` | HydraDB | off | off = plaintext behind Railway's HTTPS edge. self-signed = TLS on Bolt and HTTP (breaks the public domain). |
| `HYDRADB_URL` | HydraDB | - | HTTP query API base URL on the private network. Reference it as ${{HydraDB.HYDRADB_URL}}. |
| `HYDRADB_HOST` | HydraDB | - | Private host name for clients that take host and port separately. |
| `HYDRADB_ROLE` | HydraDB | node | Program this service runs: node = graph-node (Bolt 7687, HTTP query API 8443, admin 9090). |
| `GRAPH_CELL_ID` | HydraDB | cell-0 | Partition (cell) this node owns. Every HTTP query must send it as cell_id. |
| `GRAPH_NODE_ID` | HydraDB | hydradb-0 | Stable node id used for heartbeats, writer leases and Bolt routing tables. |
| `CLOUD_PROVIDER` | HydraDB | aws | Object store type read by SlateDB. aws = any S3-compatible store, here the Railway Bucket. |
| `GRAPH_DATABASE` | HydraDB | default | Bolt database name: pass it as the session database in Neo4j drivers. |
| `NEO4J_DATABASE` | HydraDB | - | Bolt session database. |
| `NEO4J_PASSWORD` | HydraDB | (secret) | Bolt password = the bearer token. |
| `NEO4J_USERNAME` | HydraDB | (secret) | Bolt user name. HydraDB ignores it; any value works. |
| `AWS_BUCKET_NAME` | HydraDB | - | Bucket that holds the graph (records, WALs, leases, indexes). The source of truth for all data. |
| `GRAPH_DATA_PATH` | HydraDB | hydradb | Prefix inside the Bucket for all HydraDB objects. Do not change after the first write. |
| `GRAPH_NAMESPACE` | HydraDB | default | Namespace of the graph. With 'default' the X-Graph-Namespace HTTP header is optional. |
| `HYDRADB_BOLT_URL` | HydraDB | - | Bolt URL for Neo4j drivers on the private network. |
| `AWS_ACCESS_KEY_ID` | HydraDB | - | Bucket access key. |
| `HYDRADB_CPU_LIMIT` | HydraDB | auto | Cores for thread pools. auto = the container CPU quota (else nproc), capped at 8; or a number. |
| `HYDRADB_QUERY_URL` | HydraDB | - | POST endpoint for queries (JSON body with cell_id and query; bearer token). |
| `GRAPHBLAS_NTHREADS` | HydraDB | auto | SuiteSparse GraphBLAS threads. auto = HYDRADB_CPU_LIMIT's core count. |
| `HYDRADB_AUTH_TOKEN` | HydraDB | (secret) | Bearer token for the HTTP API and the Bolt password (any user name). 32+ chars of A-Z a-z 0-9 . _ ~ -. |
| `HYDRADB_PUBLIC_URL` | HydraDB | - | HTTPS query API on the public domain (token required). Egress-billed; prefer the private URL. |
| `GRAPH_CYPHER_ENGINE` | HydraDB | legacy | legacy = the documented OpenCypher subset. experimental = upstream's newer engine (not for production). |
| `HYDRADB_CACHE_RESET` | HydraDB | false | true empties the disk cache at every start. Use once after emptying or replacing the Bucket's data. |
| `HYDRADB_METRICS_URL` | HydraDB | - | Prometheus scrape URL on the private network (no auth, never public). |
| `HYDRADB_S3_ENDPOINT` | HydraDB | - | S3 endpoint without the bucket name. The start script derives AWS_ENDPOINT from it. |
| `TOKIO_WORKER_THREADS` | HydraDB | auto | Async runtime worker threads. auto = the core count, at least 2. |
| `AWS_SECRET_ACCESS_KEY` | HydraDB | (secret) | Bucket secret key. |
| `HYDRADB_S3_ADDRESSING` | HydraDB | virtual | virtual = https://{bucket}.{endpoint host} (new Railway Buckets); path for older buckets (see Credentials tab). |
| `GRAPH_DATA_CACHE_BYTES` | HydraDB | auto | SlateDB disk cache on the volume. auto = 75% of the volume, 64 MiB to 8 GiB; or a number of bytes. |
| `HYDRADB_MEMORY_LIMIT_MB` | HydraDB | auto | Memory budget for the auto sizes. auto = the container limit (2 GiB if none is visible); or MiB. |
| `GRAPH_INDEXER_NOTIFY_URL` | HydraDB | - | Wakes the indexer after writes (sent with the bearer token). Empty = the indexer only polls. |
| `GRAPH_MAX_GRAPHBLAS_BYTES` | HydraDB | auto | Memory for compiled GraphBLAS matrices. auto = 1/16 of the memory budget, 32 to 512 MiB; or bytes. |
| `GRAPH_ADVERTISED_BOLT_ADDR` | HydraDB | - | Bolt address this node puts in routing tables (neo4j:// URIs). Private network by default. |
| `GRAPH_SLATE_DB_CACHE_BYTES` | HydraDB | auto | SlateDB RAM cache. auto = 5/16 of the memory budget, 64 MiB to 2 GiB; or bytes (0 disables it). |

## Configuration

- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/cache/slatedb`

**Category:** Storage · **Tags:** hydradb, graph-database, cypher, opencypher, bolt · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hydradb-v03-graph-database-on-object-sto)
