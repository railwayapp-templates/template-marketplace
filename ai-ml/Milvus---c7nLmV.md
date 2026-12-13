# Deploy Milvus on Railway

Milvus v3 with authenticated REST and gRPC, private etcd and MinIO.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/c7nLmV)

## About

Milvus is an open-source vector database for similarity search, embeddings, retrieval-augmented generation, recommendation, and other high-dimensional workloads.

This template deploys Milvus Standalone `v3.0.7` with persistent etcd `v3.7.3`, MinIO `RELEASE.2025-10-15T17-29-55Z`, and a Caddy `2.11.4` proxy. Only the REST proxy receives a public domain; Milvus, etcd, and MinIO communicate through Railway private networking.

Milvus authentication is enabled with a generated root password. Milvus data, etcd metadata, and MinIO objects each use a separate persistent volume, and generated MinIO credentials are passed through Railway references.

The MinIO image is served from the `ghcr.io/coollabsio/minio` mirror of the official release and pinned by an immutable digest: `quay.io/minio/minio` no longer permits anonymous pulls, which broke fresh deployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| milvus-rest-proxy | `ghcr.io/monotykamary/grpc-reverse-proxy:v2.11.4-r3@sha256:9b2f53b986dbb773043ca1fef5de79ca8cb73925e31a5ee80848397d9ede7a4f` | Web service |
| minio | `ghcr.io/coollabsio/minio:RELEASE.2025-10-15T17-29-55Z@sha256:69b55a1c1c5dc285ce04db96689f5b2102317fc77a50680a1874ca6efd1c87f9` | Database |
| etcd | `quay.io/coreos/etcd:v3.7.3@sha256:8d1b6c24f08e12ed7623d1df421832b3cafabe221aa6b658b97288d07807582f` | Database |
| standalone | `milvusdb/milvus:v3.0.7@sha256:bbfb5fbf0883e7479579af448328f1da3e5f5c61faf80e3387ce307fa86cee5c` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | milvus-rest-proxy | 8080 | Internal Caddy REST proxy port. |
| `SERVICE_URL` | milvus-rest-proxy | - | Private Milvus HTTP/gRPC endpoint used for REST forwarding. |
| `PORT` | minio | 9000 | Private MinIO API and health port. |
| `MINIO_ROOT_USER` | minio | (secret) | Generated MinIO access key. |
| `MINIO_ROOT_PASSWORD` | minio | (secret) | Generated MinIO secret key. |
| `PORT` | etcd | 2379 | Private etcd API and health port. |
| `ETCD_SNAPSHOT_COUNT` | etcd | 50000 | Number of etcd transactions after which a snapshot of the data is taken. |
| `ETCD_QUOTA_BACKEND_BYTES` | etcd | 4294967296 | Maximum size (in bytes) of the etcd database; 4GB in this case. |
| `ETCD_AUTO_COMPACTION_MODE` | etcd | revision | Etcd auto-compaction mode, set to 'revision' to compact based on historical revisions. |
| `ETCD_AUTO_COMPACTION_RETENTION` | etcd | 1000 | Number of historical revisions to retain when auto-compaction mode is 'revision'. |
| `PORT` | standalone | 9091 | Private Milvus health port. |
| `LOG_LEVEL` | standalone | warn | Keep warnings and errors visible during startup and operation. |
| `MINIO_REGION` | standalone | us-east-1 | MinIO S3 region. |
| `MINIO_ADDRESS` | standalone | - | Private MinIO endpoint. |
| `MINIO_USE_SSL` | standalone | false | Use Railway private HTTP for MinIO. |
| `ETCD_ENDPOINTS` | standalone | - | Private etcd endpoint. |
| `MINIO_ACCESS_KEY_ID` | standalone | - | MinIO access key reference. |
| `MINIO_SECRET_ACCESS_KEY` | standalone | (secret) | MinIO secret key reference. |
| `COMMON_SECURITY_DEFAULTROOTPASSWORD` | standalone | (secret) | Generated password for the Milvus root user. |
| `COMMON_SECURITY_AUTHORIZATIONENABLED` | standalone | true | Require credentials for Milvus API requests. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `minio server /minio_data --console-address ":9001"`
- **Healthcheck:** `/minio/health/live`
- **Volume:** `/minio_data`
- **Start command:** `etcd -advertise-client-urls=http://etcd.railway.internal:2379 -listen-client-urls http://0.0.0.0:2379 --data-dir /etcd`
- **Volume:** `/etcd`
- **Start command:** `milvus run standalone`
- **Healthcheck:** `/healthz`
- **Volume:** `/var/lib/milvus`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/c7nLmV)
