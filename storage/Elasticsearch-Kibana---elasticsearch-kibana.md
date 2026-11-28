# Deploy Elasticsearch + Kibana on Railway

Elasticsearch 9 + Kibana, security on, private ES, Kibana login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/elasticsearch-kibana)

## About

Elasticsearch is a distributed search and analytics engine for full-text search, logs, metrics and vector search. Kibana is its web UI: explore data in Discover, build dashboards, manage indices and send queries from the Dev Tools console. This template runs Elasticsearch 9 and Kibana 9 with security on.

Elasticsearch needs a persistent volume, a sized Java heap and, normally, a raised `vm.max_map_count` kernel setting, which Railway can't change. With security on, Kibana also needs the built-in `kibana_system` user and its own password, which you usually set by hand after the first start. Many quick setups skip all this by turning security off and exposing Elasticsearch publicly, leaving the data open to anyone.

This template keeps Elasticsearch private and password-protected, makes Kibana the only public service with its login page, and sets up the Kibana connection automatically.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Elasticsearch | `elastic/elasticsearch:9.5.7` | Database |
| Kibana | `elastic/kibana:9.5.7` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ES_SETUP_SH` | Elasticsearch | u="http://127.0.0.1:9200"; a="elastic:$ELASTIC_PASSWORD"; for i in $(seq 1 180); do c=$(curl -s -o /tmp/kibana-setup.out -w '%{http_code}' -u "$a" -X POST "$u/_security/user/kibana_system/_password" -H 'content-type: application/json' -d "{\"password\":\"$KIBANA_SYSTEM_PASSWORD\"}"); [ "$c" = 200 ] && break; sleep 5; done; echo "kibana-setup: kibana_system password: HTTP $c after $i tries $(head -c 300 /tmp/kibana-setup.out)" | Sets the kibana_system password once Elasticsearch is up, on every start. Do not change |
| `ES_HEAP_SIZE` | Elasticsearch | 1g | Java heap for Elasticsearch, e.g. 512m, 1g, 2g. Keep it at about half of the RAM you want the service to use |
| `ES_JAVA_OPTS` | Elasticsearch | - | JVM options; sets the heap from ES_HEAP_SIZE |
| `network.host` | Elasticsearch | ::0 | Listen on all IPv4 and IPv6 addresses so the private network can reach it |
| `discovery.type` | Elasticsearch | single-node | Run as a single node; also skips the vm.max_map_count bootstrap check |
| `ELASTIC_PASSWORD` | Elasticsearch | (secret) | Password of the elastic superuser (generated). Log in to Kibana with it. Changing it later only works if you never changed it inside Elasticsearch |
| `ELASTIC_USERNAME` | Elasticsearch | (secret) | Superuser name. Log in to Kibana with it |
| `ELASTICSEARCH_URL` | Elasticsearch | - | Private URL of Elasticsearch for other services in this project (auto-configured) |
| `node.store.allow_mmap` | Elasticsearch | false | Railway cannot raise vm.max_map_count, so use NIO file access instead of mmap |
| `KIBANA_SYSTEM_PASSWORD` | Elasticsearch | (secret) | Password Kibana uses to talk to Elasticsearch (generated). Set automatically on every start |
| `xpack.security.enabled` | Elasticsearch | true | Require a login for every request |
| `xpack.security.http.ssl.enabled` | Elasticsearch | false | Plain HTTP; traffic stays on Railway's encrypted private network |
| `xpack.security.enrollment.enabled` | Elasticsearch | false | No enrollment tokens; Kibana is configured by variables |
| `xpack.security.transport.ssl.enabled` | Elasticsearch | false | Single node, no node-to-node traffic |
| `PORT` | Kibana | 5601 | Port Kibana listens on |
| `LOGIN_PASSWORD` | Kibana | (secret) | Log in to Kibana with this password (copied from Elasticsearch) |
| `LOGIN_USERNAME` | Kibana | (secret) | Log in to Kibana with this user (copied from Elasticsearch) |
| `TELEMETRY_OPTIN` | Kibana | false | Do not send usage data to Elastic |
| `ELASTICSEARCH_HOSTS` | Kibana | - | Elasticsearch over the private network (auto-configured) |
| `SERVER_PUBLICBASEURL` | Kibana | - | Public URL of Kibana (auto-configured) |
| `ELASTICSEARCH_PASSWORD` | Kibana | (secret) | Password of kibana_system (auto-configured) |
| `ELASTICSEARCH_USERNAME` | Kibana | (secret) | Built-in user Kibana connects as. Do not change |
| `XPACK_SECURITY_ENCRYPTIONKEY` | Kibana | - | Encrypts login sessions (generated) |
| `XPACK_REPORTING_ENCRYPTIONKEY` | Kibana | - | Encrypts reporting jobs (generated) |
| `XPACK_ENCRYPTEDSAVEDOBJECTS_ENCRYPTIONKEY` | Kibana | - | Encrypts saved secrets such as connector credentials (generated). Never change after first deploy |

## Configuration

- **Start command:** `/bin/bash -c "rm -rf /usr/share/elasticsearch/data/lost+found; chown -R 1000:0 /usr/share/elasticsearch/data; printenv ES_SETUP_SH > /tmp/kibana-setup.sh; bash /tmp/kibana-setup.sh & exec chroot --skip-chdir --userspec=1000:0 / /bin/tini -s -- /usr/local/bin/docker-entrypoint.sh eswrapper"`
- **Volume:** `/usr/share/elasticsearch/data`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/elasticsearch-kibana)
