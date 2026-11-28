# Deploy Yente 5.5 + Elasticsearch on Railway

Sanctions and PEP screening API: OpenSanctions Yente with Elasticsearch

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/yente-55-elasticsearch)

## About

Yente is the open-source screening API from OpenSanctions. Send it a person or a company and it scores them against global sanctions lists, politically exposed persons (PEPs), wanted lists and other risk data. This template runs Yente 5.5.1 with its Elasticsearch index, both private, behind a bearer-token proxy.

**Data licence:** Yente's code is MIT, but the OpenSanctions data is free only for non-commercial use (CC BY-NC 4.0). Business use, including screening your own customers, needs a data licence from OpenSanctions. Making sure your use is covered is your responsibility.

Yente needs an Elasticsearch index, a manifest that tells it which data to load, and a schedule that keeps the data current. On the first start it downloads the OpenSanctions data and indexes it; after that it applies new releases every hour without downtime. Yente has no authentication of its own, so it must not be public.

In this template Yente and Elasticsearch have no public domain. A Caddy proxy is the only public service and requires a generated bearer token on every request. Elasticsearch runs with security on, a password, a volume, and the settings Railway needs (single node, no mmap, IPv6). The index survives redeploys, so Yente answers right away after a restart.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Token Proxy | `caddy:2.11.9-alpine` | Web service |
| Yente | `ghcr.io/opensanctions/yente:5.5.1` | Worker |
| Elasticsearch | `elastic/elasticsearch:9.5.7` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Token Proxy | 8080 | Port the proxy listens on; Railway routes the public domain and the healthcheck here |
| `CADDYFILE` | Token Proxy | {
	admin off
	auto_https off
	persist_config off
}

:{$PORT} {
	handle /healthz {
		respond "ok" 200
	}

	@authorized header_regexp Authorization "^[Bb][Ee][Aa][Rr][Ee][Rr] {$PROXY_TOKEN}$"
	handle @authorized {
		rewrite /mcp/ /mcp
		reverse_proxy {$UPSTREAM_URL} {
			flush_interval -1
			header_up -Authorization
		}
	}

	handle {
		header WWW-Authenticate "Bearer"
		respond "Unauthorized" 401
	}
} | Caddy configuration written to /etc/caddy/Caddyfile at every start. {$VAR} reads a variable of this service. Default: /healthz open, everything else needs the token, /mcp/ is rewritten to /mcp, responses are streamed (no buffering) |
| `PUBLIC_URL` | Token Proxy | - | Public HTTPS address of the proxy. Send requests here with the token |
| `SEARCH_URL` | Token Proxy | - | Example: GET this URL with ?q=<name> and the header Authorization: Bearer <PROXY_TOKEN>. Screening: POST /match/<scope> |
| `PROXY_TOKEN` | Token Proxy | (secret) | Bearer token every request must send as 'Authorization: Bearer <token>' (generated, 48 letters and digits). Change it to rotate; letters and digits only, at least 32 |
| `UPSTREAM_URL` | Token Proxy | - | Private address of the service behind the proxy, e.g. http://${{App.RAILWAY_PRIVATE_DOMAIN}}:8000. The proxy forwards every authorized request there |
| `PORT` | Yente | 8000 | Port the Yente API listens on (private network and healthcheck) |
| `YENTE_HOST` | Yente | 0.0.0.0 | Listen address. 0.0.0.0 so Railway's healthcheck (IPv4) passes. Yente has no public domain; other services reach it over the private network |
| `PRIVATE_URL` | Yente | - | Yente API for services in this project (private network, no token). Reference it as ${{Yente.PRIVATE_URL}} |
| `YENTE_MANIFEST` | Yente | /tmp/manifest.yml | Path of the manifest Yente reads. The start command writes YENTE_MANIFEST_YAML to /tmp/manifest.yml. Put an https:// URL here to use a hosted manifest instead |
| `YENTE_INDEX_URL` | Yente | - | Elasticsearch on the private network (auto-configured) |
| `YENTE_INDEX_TYPE` | Yente | elasticsearch | Search backend type. Do not change |
| `YENTE_AUTO_REINDEX` | Yente | true | Check for new OpenSanctions data every hour (random minute) and index it in the background; the current index keeps serving until the new one is ready |
| `YENTE_UPDATE_TOKEN` | Yente | (secret) | Secret for POST /updatez?token=<value>, which starts a re-index now (generated) |
| `OPENSANCTIONS_SCOPE` | Yente | default | OpenSanctions collection to index: default (sanctions, PEPs, crime and more, about 3.9M entities), sanctions (about 310k entities, smaller and faster) or peps. API paths use it: /search/<scope>, /match/<scope>. Changing it re-indexes on the next start |
| `YENTE_MANIFEST_YAML` | Yente | - | Which data Yente indexes: the OpenSanctions catalog at data.opensanctions.org (free for non-commercial use only) limited to OPENSANCTIONS_SCOPE. With a commercial data licence, change the URL to https://delivery.opensanctions.com/datasets/latest/index.json and add the line auth_token: "$OPENSANCTIONS_DELIVERY_TOKEN" |
| `YENTE_INDEX_PASSWORD` | Yente | (secret) | Elasticsearch password (copied from Elasticsearch) |
| `YENTE_INDEX_USERNAME` | Yente | (secret) | Elasticsearch user (copied from Elasticsearch) |
| `OPENSANCTIONS_DELIVERY_TOKEN` | Yente | (secret) | Optional. Delivery token from your OpenSanctions account; used only when YENTE_MANIFEST_YAML points at delivery.opensanctions.com (licensed commercial use) |
| `ES_HEAP_SIZE` | Elasticsearch | 2g | Java heap for Elasticsearch, e.g. 1g, 2g, 3g. The service uses about twice this in RAM. See the README for what each OpenSanctions scope needs |
| `ES_JAVA_OPTS` | Elasticsearch | - | JVM options; sets the heap from ES_HEAP_SIZE |
| `network.host` | Elasticsearch | ::0 | Listen on all IPv4 and IPv6 addresses so the private network can reach it |
| `discovery.type` | Elasticsearch | single-node | Run as a single node; also skips the vm.max_map_count bootstrap check |
| `ELASTIC_PASSWORD` | Elasticsearch | (secret) | Password of the elastic superuser (generated). Yente logs in with it. Changing it later only works if you never changed it inside Elasticsearch |
| `ELASTIC_USERNAME` | Elasticsearch | (secret) | Superuser name. Yente logs in with it. Reference it as ${{Elasticsearch.ELASTIC_USERNAME}} |
| `ELASTICSEARCH_URL` | Elasticsearch | - | Private URL of Elasticsearch for other services in this project (log in with ELASTIC_USERNAME and ELASTIC_PASSWORD) |
| `node.store.allow_mmap` | Elasticsearch | false | Railway cannot raise vm.max_map_count, so use NIO file access instead of mmap |
| `xpack.security.enabled` | Elasticsearch | true | Require a login for every request |
| `xpack.security.http.ssl.enabled` | Elasticsearch | false | Plain HTTP; traffic stays on Railway's encrypted private network |
| `xpack.security.enrollment.enabled` | Elasticsearch | false | No enrollment tokens; clients log in with the elastic user and password |
| `xpack.security.transport.ssl.enabled` | Elasticsearch | false | Single node, no node-to-node traffic |

## Configuration

- **Start command:** `sh -c 'if [ ${#PROXY_TOKEN} -lt 32 ]; then echo "Token Proxy: PROXY_TOKEN must be at least 32 characters" >&2; exit 1; fi; case "$PROXY_TOKEN" in *[!A-Za-z0-9]*) echo "Token Proxy: PROXY_TOKEN must contain letters and digits only" >&2; exit 1;; esac; if [ -z "$UPSTREAM_URL" ]; then echo "Token Proxy: UPSTREAM_URL is empty" >&2; exit 1; fi; printf "%s\n" "$CADDYFILE" > /etc/caddy/Caddyfile && echo "Token Proxy: forwarding to $UPSTREAM_URL" && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'printf "%s\n" "$YENTE_MANIFEST_YAML" > /tmp/manifest.yml; echo "Yente: wrote /tmp/manifest.yml, scope $OPENSANCTIONS_SCOPE"; i=0; until curl -sf -o /dev/null -u "$YENTE_INDEX_USERNAME:$YENTE_INDEX_PASSWORD" "$YENTE_INDEX_URL/_cluster/health?wait_for_status=yellow&timeout=5s"; do i=$((i+1)); if [ $i -ge 90 ]; then echo "Yente: Elasticsearch not reachable after $i tries, starting anyway"; break; fi; sleep 5; done; echo "Yente: Elasticsearch answered"; exec yente serve'`
- **Start command:** `/bin/bash -c "rm -rf /usr/share/elasticsearch/data/lost+found; chown -R 1000:0 /usr/share/elasticsearch/data; exec chroot --skip-chdir --userspec=1000:0 / /bin/tini -s -- /usr/local/bin/docker-entrypoint.sh eswrapper"`
- **Volume:** `/usr/share/elasticsearch/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/yente-55-elasticsearch)
