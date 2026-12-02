# Deploy KB - Private Knowledge Base on Railway

A private knowledge base for AI tools.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kb-private-knowledge-base)

## About

KB gives your AI tools a private memory they can build on. Keep useful decisions, findings, and their sources from AI sessions and other material, then retrieve relevant context when work resumes. Each deployment starts with its own storage and credentials.

The template provisions an HTTPS API, a private background worker, and a private Neo4j graph with persistent storage. Separate private object buckets hold evidence, the deletion journal, and backups. Deploy into a fresh Railway project, supply an archive keyring for that installation, and run the KB installer from a source checkout. The installer sets up your first KB project and verifies access using a project-scoped credential. You can rerun it after an interruption.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker | `ghcr.io/justinbeaudry/kb-worker@sha256:7cbf258cac509cdd6a620ee9ffffd5acf30c45d85fe7e98fe34d34a4dedf0fae` | Worker |
| api | `ghcr.io/justinbeaudry/kb-api@sha256:e58cb52a4871355bbc7cb590ff27b24b1be8508f82016b3624ab2f5284ad2110` | Web service |
| graph | `ghcr.io/justinbeaudry/kb-graph@sha256:9ef1a92a7a38d15d3bfcdc5f86e73d5cc173a96d8581e269792f2126e6631729` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | worker | 8081 | Port Railway uses to check the private worker's health. |
| `KB_GRAPH_URI` | worker | - | Bolt address for the private Neo4j database. |
| `KB_S3_BUCKET` | worker | - | Bucket name for source evidence. |
| `KB_S3_REGION` | worker | - | S3 region for the source evidence bucket. |
| `KB_WORKER_ID` | worker | - | Logical worker identifier scoped to this Railway project. |
| `KB_GRAPH_USER` | worker | (secret) | Neo4j username shared by the graph, API, and worker. |
| `KB_S3_ENDPOINT` | worker | - | S3-compatible endpoint for the source evidence bucket. |
| `KB_GRAPH_DATABASE` | worker | neo4j | Neo4j database name used to store KB records. |
| `KB_JOURNAL_BUCKET` | worker | - | Bucket name for the deletion journal. |
| `KB_JOURNAL_KEY_ID` | worker | journal-1 | Active encryption key ID in the deletion journal keyring. |
| `KB_JOURNAL_PREFIX` | worker | deletions | Object key prefix for deletion journal records. |
| `KB_JOURNAL_REGION` | worker | - | S3 region for the deletion journal bucket. |
| `KB_JOURNAL_ENDPOINT` | worker | - | S3-compatible endpoint for the deletion journal bucket. |
| `KB_JOURNAL_NAMESPACE` | worker | - | Installation-specific identifier for the deletion journal. |
| `KB_S3_ADDRESSING_STYLE` | worker | virtual | S3 URL addressing mode for the source evidence bucket. Railway buckets use virtual-hosted addressing. |
| `KB_MAINTENANCE_ENDPOINT` | worker | - | Private HTTP address of the graph supervisor used by the API and worker. |
| `KB_WORKER_HEALTH_LISTEN` | worker | [::]:8081 | Bind address for the worker's private health endpoint. |
| `KB_GRAPH_SECRET_CONTENTS` | worker | (secret) | Neo4j password shared by the graph, API, and worker. |
| `KB_S3_ACCESS_KEY_CONTENTS` | worker | - | S3 access key ID scoped to the source evidence bucket. |
| `KB_S3_SECRET_KEY_CONTENTS` | worker | (secret) | S3 secret access key scoped to the source evidence bucket. |
| `KB_JOURNAL_ADDRESSING_STYLE` | worker | virtual | S3 URL addressing mode for the deletion journal bucket. Railway buckets use virtual-hosted addressing. |
| `KB_JOURNAL_KEYRING_CONTENTS` | worker | - | JSON keyring for the deletion journal. The graph generates the key on fresh deployment. |
| `KB_JOURNAL_ACCESS_KEY_CONTENTS` | worker | - | S3 access key ID scoped to the deletion journal bucket. |
| `KB_JOURNAL_SECRET_KEY_CONTENTS` | worker | (secret) | S3 secret access key scoped to the deletion journal bucket. |
| `KB_MAINTENANCE_SECRET_CONTENTS` | worker | (secret) | Shared secret that authenticates maintenance requests to the graph supervisor. |
| `PORT` | api | 8080 | Port Railway routes HTTPS traffic to on the KB API. |
| `KB_LISTEN` | api | [::]:8080 | Bind address for the KB HTTP API. |
| `KB_GRAPH_URI` | api | - | Bolt address for the private Neo4j database. |
| `KB_S3_BUCKET` | api | - | Bucket name for source evidence. |
| `KB_S3_REGION` | api | - | S3 region for the source evidence bucket. |
| `KB_GRAPH_USER` | api | (secret) | Neo4j username shared by the graph, API, and worker. |
| `KB_S3_ENDPOINT` | api | - | S3-compatible endpoint for the source evidence bucket. |
| `KB_GRAPH_DATABASE` | api | neo4j | Neo4j database name used to store KB records. |
| `KB_JOURNAL_BUCKET` | api | - | Bucket name for the deletion journal. |
| `KB_JOURNAL_KEY_ID` | api | journal-1 | Active encryption key ID in the deletion journal keyring. |
| `KB_JOURNAL_PREFIX` | api | deletions | Object key prefix for deletion journal records. |
| `KB_JOURNAL_REGION` | api | - | S3 region for the deletion journal bucket. |
| `KB_JOURNAL_ENDPOINT` | api | - | S3-compatible endpoint for the deletion journal bucket. |
| `KB_INGRESS_TRANSPORT` | api | railway-edge | HTTP ingress mode for requests received through Railway's HTTPS edge. |
| `KB_JOURNAL_NAMESPACE` | api | - | Installation-specific identifier for the deletion journal. |
| `KB_S3_ADDRESSING_STYLE` | api | virtual | S3 URL addressing mode for the source evidence bucket. Railway buckets use virtual-hosted addressing. |
| `KB_MAINTENANCE_ENDPOINT` | api | - | Private HTTP address of the graph supervisor used by the API and worker. |
| `KB_GRAPH_SECRET_CONTENTS` | api | (secret) | Neo4j password shared by the graph, API, and worker. |
| `KB_S3_ACCESS_KEY_CONTENTS` | api | - | S3 access key ID scoped to the source evidence bucket. |
| `KB_S3_SECRET_KEY_CONTENTS` | api | (secret) | S3 secret access key scoped to the source evidence bucket. |
| `KB_JOURNAL_ADDRESSING_STYLE` | api | virtual | S3 URL addressing mode for the deletion journal bucket. Railway buckets use virtual-hosted addressing. |
| `KB_JOURNAL_KEYRING_CONTENTS` | api | - | JSON keyring for the deletion journal. The graph generates the key on fresh deployment. |
| `KB_JOURNAL_ACCESS_KEY_CONTENTS` | api | - | S3 access key ID scoped to the deletion journal bucket. |
| `KB_JOURNAL_SECRET_KEY_CONTENTS` | api | (secret) | S3 secret access key scoped to the deletion journal bucket. |
| `KB_MAINTENANCE_SECRET_CONTENTS` | api | (secret) | Shared secret that authenticates maintenance requests to the graph supervisor. |
| `KB_RETRIEVAL_HMAC_KEY_CONTENTS` | api | - | Shared signing key for retrieval authorization. The graph generates it for each installation. |
| `PORT` | graph | 8091 | Port Railway uses to check the private graph supervisor's health. |
| `KB_GRAPH_URI` | graph | bolt://127.0.0.1:7687 | Bolt address for the private Neo4j database. |
| `KB_S3_BUCKET` | graph | - | Bucket name for source evidence. |
| `KB_S3_REGION` | graph | - | S3 region for the source evidence bucket. |
| `KB_GRAPH_USER` | graph | (secret) | Neo4j username shared by the graph, API, and worker. |
| `KB_S3_ENDPOINT` | graph | - | S3-compatible endpoint for the source evidence bucket. |
| `KB_BACKUP_BUCKET` | graph | - | Bucket name for backup archives. |
| `KB_BACKUP_REGION` | graph | - | S3 region for the backup archives bucket. |
| `KB_GRAPH_DATABASE` | graph | neo4j | Neo4j database name used to store KB records. |
| `KB_JOURNAL_BUCKET` | graph | - | Bucket name for the deletion journal. |
| `KB_JOURNAL_KEY_ID` | graph | journal-1 | Active encryption key ID in the deletion journal keyring. |
| `KB_JOURNAL_PREFIX` | graph | deletions | Object key prefix for deletion journal records. |
| `KB_JOURNAL_REGION` | graph | - | S3 region for the deletion journal bucket. |
| `KB_BACKUP_ENDPOINT` | graph | - | S3-compatible endpoint for the backup archives bucket. |
| `KB_INSTALLATION_ID` | graph | - | Railway project ID used to confirm that bootstrap targets this installation. |
| `KB_SUPERVISOR_ROOT` | graph | /data/kb | Directory on the mounted volume for graph supervisor state. |
| `KB_BACKUP_MAX_BYTES` | graph | 4294967296 | Maximum backup archive size in bytes. The template default is 4 GiB. |
| `KB_BACKUP_NAMESPACE` | graph | - | Installation-specific identifier for graph backup archives. |
| `KB_JOURNAL_ENDPOINT` | graph | - | S3-compatible endpoint for the deletion journal bucket. |
| `KB_JOURNAL_NAMESPACE` | graph | - | Installation-specific identifier for the deletion journal. |
| `KB_EVIDENCE_NAMESPACE` | graph | - | Installation-specific identifier for stored source evidence. |
| `KB_S3_ADDRESSING_STYLE` | graph | virtual | S3 URL addressing mode for the source evidence bucket. Railway buckets use virtual-hosted addressing. |
| `KB_GRAPH_SECRET_CONTENTS` | graph | (secret) | Neo4j password shared by the graph, API, and worker. |
| `KB_S3_ACCESS_KEY_CONTENTS` | graph | - | S3 access key ID scoped to the source evidence bucket. |
| `KB_S3_SECRET_KEY_CONTENTS` | graph | (secret) | S3 secret access key scoped to the source evidence bucket. |
| `KB_BACKUP_ADDRESSING_STYLE` | graph | virtual | S3 URL addressing mode for the backup archives bucket. Railway buckets use virtual-hosted addressing. |
| `KB_BACKUP_KEYRING_CONTENTS` | graph | - | Provide a new archive keyring JSON for this installation through the shared Railway variable. Keep an independent recovery copy. |
| `KB_INITIALIZE_GRAPH_VOLUME` | graph | 1 | Enables ownership initialization for a fresh graph data volume. |
| `KB_JOURNAL_ADDRESSING_STYLE` | graph | virtual | S3 URL addressing mode for the deletion journal bucket. Railway buckets use virtual-hosted addressing. |
| `KB_JOURNAL_KEYRING_CONTENTS` | graph | - | JSON keyring for the deletion journal. The graph generates the key on fresh deployment. |
| `KB_SUPERVISOR_CONTROL_LISTEN` | graph | [::]:8091 | Bind address for the graph supervisor's private HTTP control endpoint. |
| `KB_BACKUP_ACCESS_KEY_CONTENTS` | graph | - | S3 access key ID scoped to the backup archives bucket. |
| `KB_BACKUP_SECRET_KEY_CONTENTS` | graph | (secret) | S3 secret access key scoped to the backup archives bucket. |
| `KB_JOURNAL_ACCESS_KEY_CONTENTS` | graph | - | S3 access key ID scoped to the deletion journal bucket. |
| `KB_JOURNAL_SECRET_KEY_CONTENTS` | graph | (secret) | S3 secret access key scoped to the deletion journal bucket. |
| `KB_MAINTENANCE_SECRET_CONTENTS` | graph | (secret) | Shared secret that authenticates maintenance requests to the graph supervisor. |
| `KB_RETRIEVAL_HMAC_KEY_CONTENTS` | graph | - | Shared signing key for retrieval authorization. The graph generates it for each installation. |

## Configuration

- **Healthcheck:** `/livez`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/kb-private-knowledge-base)
