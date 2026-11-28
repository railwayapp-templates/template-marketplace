# Deploy ELK Stack (Elasticsearch, Logstash, Kibana) on Railway

One-click ELK Stack: Elasticsearch, Logstash, and Kibana

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/elk-stack-elasticsearch-logstash-kibana)

## About

WHAT IT IS: A one-click ELK Stack on Railway — Elasticsearch 8.17, Logstash 8.17, and Kibana 8.17, deployed as separate services that talk over Railway's private network, with X-Pack security enabled and a persistent volume for your data.

WHAT IT DOES: Logstash takes in your logs (Beats input on port 5044 and an HTTP input on port 8080), parses them, and ships them to Elasticsearch, which indexes and stores them; Kibana gives you the web dashboard to search, explore, and visualize everything in one place. Secrets are generated fresh for every deploy, so no two deployments share credentials.

WHO IT'S FOR: Developers and small teams who want real log search and dashboards without running and patching their own ELK servers — indie hackers, small SaaS teams, and anyone shipping on Railway who needs to see what their apps are doing. Verified end-to-end before publishing: a log posted to Logstash's HTTP input was indexed by Elasticsearch and visible in Kibana.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kibana | `kibana:8.17.0` | Web service |
| Logstash | `logstash:8.17.0` | Worker |
| Elasticsearch | `elasticsearch:8.17.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ELASTICSEARCH_HOSTS` | Kibana | - | Address Kibana uses to reach Elasticsearch over Railway's private network. |
| `SERVER_PUBLICBASEURL` | Kibana | - | Public URL Kibana uses as its base URL (the deploy's own public domain). |
| `ELASTICSEARCH_PASSWORD` | Kibana | (secret) | Password Kibana uses to connect to Elasticsearch. Wired to the Elasticsearch service's generated kibana_system password. |
| `ELASTICSEARCH_USERNAME` | Kibana | (secret) | Username Kibana uses to connect to Elasticsearch (the built-in kibana_system user). |
| `XPACK_SECURITY_ENCRYPTIONKEY` | Kibana | - | Encryption key Kibana uses to encrypt session data and other sensitive values. Generated fresh on every deploy. |
| `XPACK_REPORTING_ENCRYPTIONKEY` | Kibana | - | Encryption key for Kibana's reporting features. Generated fresh on every deploy. |
| `XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY` | Kibana | - | Encryption key for Kibana's encrypted saved objects. Generated fresh on every deploy. |
| `LS_JAVA_OPTS` | Logstash | -Xms512m -Xmx512m | JVM heap settings for Logstash: initial and maximum heap size. |
| `ELASTIC_PASSWORD` | Logstash | (secret) | Password Logstash uses to connect to Elasticsearch. Wired to the Elasticsearch service's generated elastic password. |
| `ES_PRIVATE_DOMAIN` | Logstash | - | Private address Logstash uses to reach Elasticsearch over Railway's private network. |
| `ES_JAVA_OPTS` | Elasticsearch | -Xms512m -Xmx512m | JVM heap settings for Elasticsearch: initial and maximum heap size. |
| `cluster.name` | Elasticsearch | elk-cluster | Name of the Elasticsearch cluster. |
| `discovery.type` | Elasticsearch | single-node | Runs Elasticsearch as a single-node cluster with no discovery of other nodes. |
| `ELASTIC_PASSWORD` | Elasticsearch | (secret) | Password for the built-in elastic superuser. Generated fresh on every deploy — you will need it to log in to Kibana. |
| `KIBANA_SYSTEM_PASSWORD` | Elasticsearch | (secret) | Password for the built-in kibana_system user that Kibana uses to connect to Elasticsearch. Generated fresh on every deploy. |
| `xpack.security.enabled` | Elasticsearch | true | Enables X-Pack security (authentication and authorization) for Elasticsearch. |
| `xpack.security.http.ssl.enabled` | Elasticsearch | false | TLS for Elasticsearch's HTTP layer. Off because all traffic stays on Railway's private network. |
| `xpack.security.transport.ssl.enabled` | Elasticsearch | false | TLS for Elasticsearch's internal transport layer. Off because all traffic stays on Railway's private network. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'mkdir -p /usr/share/logstash/elk-pipeline && echo aW5wdXQgewogIGJlYXRzIHsKICAgIHBvcnQgPT4gNTA0NAogIH0KICBodHRwIHsKICAgIHBvcnQgPT4gODA4MAogIH0KfQoKZmlsdGVyIHsKICAjIFBhc3N0aHJvdWdoIGJ5IGRlZmF1bHQuIEFkZCBncm9rL211dGF0ZSBydWxlcyBoZXJlIGZvciB5b3VyIGxvZyBmb3JtYXRzLgp9CgpvdXRwdXQgewogIGVsYXN0aWNzZWFyY2ggewogICAgaG9zdHMgPT4gWyJodHRwOi8vJHtFU19QUklWQVRFX0RPTUFJTn06OTIwMCJdCiAgICB1c2VyID0+ICJlbGFzdGljIgogICAgcGFzc3dvcmQgPT4gIiR7RUxBU1RJQ19QQVNTV09SRH0iCiAgICBpbmRleCA9PiAibG9ncy0leytZWVlZLk1NLmRkfSIKICB9CiAgIyBNaXJyb3IgZXZlbnRzIHRvIHRoZSBjb250YWluZXIgbG9nIHNvIGByYWlsd2F5IGxvZ3NgIHNob3dzIHRoZSBwaXBlbGluZSBpcyBhbGl2ZS4KICBzdGRvdXQgewogICAgY29kZWMgPT4gcnVieWRlYnVnCiAgfQp9Cg== | base64 -d > /usr/share/logstash/elk-pipeline/main.conf && echo IyBQb2ludCB0aGUgbWFpbiBwaXBlbGluZSBhdCBvdXIgb3duIGRpcmVjdG9yeSBvbmx5LiBUaGUgc3RvY2sgaW1hZ2UKIyAocmUpY3JlYXRlcyBhIGRlZmF1bHQgcGlwZWxpbmUvbG9nc3Rhc2guY29uZiBhdCBjb250YWluZXIgc3RhcnQsIHdoaWNoCiMgb3RoZXJ3aXNlIGdldHMgbWVyZ2VkIHdpdGggb3VycyBhbmQgY29sbGlkZXMgb24gdGhlIEJlYXRzIHBvcnQuCi0gcGlwZWxpbmUuaWQ6IG1haW4KICBwYXRoLmNvbmZpZzogIi91c3Ivc2hhcmUvbG9nc3Rhc2gvZWxrLXBpcGVsaW5lLyouY29uZiIK | base64 -d > /usr/share/logstash/config/pipelines.yml; echo "xpack.monitoring.enabled: false" >> /usr/share/logstash/config/logstash.yml; chmod -R a+rX /usr/share/logstash/elk-pipeline 2>/dev/null; exec /usr/local/bin/docker-entrypoint logstash'`
- **Start command:** `sh -c 'mkdir -p /usr/share/elasticsearch/data && chown -R elasticsearch:elasticsearch /usr/share/elasticsearch/data; ( for i in $(seq 1 90); do if curl -sf -u "elastic:${ELASTIC_PASSWORD}" http://localhost:9200/_cluster/health >/dev/null 2>&1; then curl -sf -u "elastic:${ELASTIC_PASSWORD}" -X POST "http://localhost:9200/_security/user/kibana_system/_password" -H "Content-Type: application/json" -d "{\"password\":\"${KIBANA_SYSTEM_PASSWORD}\"}" >/dev/null 2>&1 || true; break; fi; sleep 5; done ) & exec /usr/local/bin/docker-entrypoint.sh elasticsearch'`
- **Volume:** `/usr/share/elasticsearch/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/elk-stack-elasticsearch-logstash-kibana)
