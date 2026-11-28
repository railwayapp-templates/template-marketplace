# Deploy Elasticsearch on Railway

Distributed search and analytics engine, single node with a password

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/elasticsearch-2)

## About

[Elasticsearch](https://github.com/elastic/elasticsearch) is a distributed search and analytics engine for full-text search, logs and vector search.

This template runs the official `elasticsearch:8.19.23` image as a single node with a persistent volume at the data directory and a 768 MB heap sized for Railway. Security is on: the `elastic` user has a random `ELASTIC_PASSWORD` generated into the service variables (read it in the Variables tab). Anonymous visitors can only read basic cluster info at `/`; everything else needs the password, for example `curl -u elastic: https:///_cluster/health`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Elasticsearch | `elasticsearch:8.19.23` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ELASTIC_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'chown -R 1000:0 /usr/share/elasticsearch/data; export ES_JAVA_OPTS="-Xms768m -Xmx768m"; exec setpriv --reuid=1000 --regid=0 --clear-groups /usr/local/bin/docker-entrypoint.sh eswrapper -Ediscovery.type=single-node -Expack.security.http.ssl.enabled=false -Expack.security.authc.anonymous.roles=monitoring_user -Ecluster.routing.allocation.disk.threshold_enabled=false'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/share/elasticsearch/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/elasticsearch-2)
