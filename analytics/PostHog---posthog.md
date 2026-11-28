# Deploy PostHog on Railway

Self-hosted PostHog: product analytics, replay, flags, surveys

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/posthog)

## About

PostHog is an open-source product analytics platform, an alternative to Mixpanel, Amplitude, Hotjar and LaunchDarkly in one tool. It records events from your website and apps, and gives you trends, funnels, retention, user paths, session replay, feature flags, A/B experiments, surveys and a SQL editor over your own data.

Self-hosted PostHog is a large system. Events come in through a capture service, pass through Kafka to an ingestion pipeline that resolves people and properties, and land in ClickHouse, where every chart is queried. Postgres holds the app data, Redis caches, Temporal and Celery run background jobs, and S3 storage keeps session recordings and exports. ClickHouse needs PostHog's own configuration, Kafka topics must exist before consumers start, and a fresh instance lets the first visitor sign up as the owner.

This template runs PostHog's official images as 23 services behind one public Caddy entry point, the same routing PostHog's Docker setup uses. It creates your admin account at deploy, configures ClickHouse, Kafka and storage for Railway's private network, and pins every image to one tested PostHog commit.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Storage | `chrislusf/seaweedfs:4.53` | Database |
| PersonHog Router | `ghcr.io/posthog/posthog/personhog-router:sha-99e258d` | Worker |
| ZooKeeper | `zookeeper:3.9.7` | Database |
| PostHog | `caddy:2.10.2-alpine` | Web service |
| Temporal | `temporalio/auto-setup:1.29.7` | Worker |
| Ingestion | `ghcr.io/posthog/posthog-node:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:15` | Database |
| Replay Ingestion | `ghcr.io/posthog/posthog-node:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| Recording API | `ghcr.io/posthog/posthog-node:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| Worker | `posthog/posthog:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| Property Defs | `ghcr.io/posthog/posthog/property-defs-rs:sha-99e258d` | Worker |
| Hypercache | `ghcr.io/posthog/posthog/hypercache-server:sha-99e258d` | Worker |
| Redis | `redis:7.2-alpine` | Database |
| ClickHouse | `ghcr.io/posthog/clickhouse-posthog:26.9.5.2-posthog-aca5bdabb92f` | Database |
| Capture | `ghcr.io/posthog/posthog/capture:sha-99e258d` | Worker |
| Kafka | `redpandadata/redpanda:v25.1.9` | Database |
| Temporal Worker | `posthog/posthog:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| Feature Flags | `ghcr.io/posthog/posthog/feature-flags:sha-99e258d` | Worker |
| Livestream | `ghcr.io/posthog/posthog/livestream:sha-7ca4279acf0843fc331ac2176fe2e03809b604d2` | Worker |
| Replay Capture | `ghcr.io/posthog/posthog/capture:sha-99e258d` | Worker |
| Plugins | `ghcr.io/posthog/posthog-node:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| Web | `posthog/posthog:sha-1a3b1f82566f2fa562aaf96c7e394239cab61ba9` | Worker |
| PersonHog Replica | `ghcr.io/posthog/posthog/personhog-replica:sha-99e258d` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `S3_ACCESS_KEY` | Storage | - | S3 access key (generated) |
| `S3_SECRET_KEY` | Storage | (secret) | S3 secret key (generated) |
| `STORAGE_RUN_SH` | Storage | # SeaweedFS S3 storage for PostHog on Railway: exports, uploads and session
# recordings. Credentials come from S3_ACCESS_KEY / S3_SECRET_KEY.
set -eu
log() { echo "storage-setup: $*"; }
rm -rf /data/lost+found
/usr/bin/weed server -dir=/data -ip=127.0.0.1 -ip.bind=:: -master.port=9333 -volume.port=8080 \
  -master.volumeSizeLimitMB=1024 -master.volumePreallocate=false -volume.max=200 \
  -s3 -s3.port=19000 &
PID=$!
i=0
while :; do
  i=$((i + 1)); [ "$i" -gt 120 ] && { log "SeaweedFS did not start"; exit 1; }
  kill -0 "$PID" 2>/dev/null || { log "SeaweedFS exited"; exit 1; }
  printf 's3.configure -access_key=%s -secret_key=%s -user=posthog -actions=Admin -apply\ns3.bucket.create -name posthog\ns3.bucket.create -name ai-blobs\ns3.bucket.create -name ducklake-dev\n' \
    "$S3_ACCESS_KEY" "$S3_SECRET_KEY" | /usr/bin/weed shell -master=127.0.0.1:9333 >/dev/null 2>&1 || true
  if echo 's3.bucket.list' | /usr/bin/weed shell -master=127.0.0.1:9333 2>/dev/null | grep -q posthog; then break; fi
  sleep 2
done
log "S3 ready on port 19000"
wait "$PID"
 | Start script: SeaweedFS S3 with buckets and credentials |
| `RUST_LOG` | PersonHog Router | info | Log level |
| `REPLICA_URL` | PersonHog Router | - | PersonHog replica |
| `GRPC_ADDRESS` | PersonHog Router | [::]:50052 | Listen address |
| `BACKEND_TIMEOUT_MS` | PersonHog Router | 5000 | Backend timeout |
| `JVMFLAGS` | ZooKeeper | -Xmx256m | ZooKeeper heap |
| `ZOO_DATA_DIR` | ZooKeeper | /data/data | Snapshots on the volume |
| `ZOO_DATA_LOG_DIR` | ZooKeeper | /data/datalog | Transaction log on the volume |
| `ZOO_4LW_COMMANDS_WHITELIST` | ZooKeeper | ruok,srvr,mntr | Allowed admin commands |
| `ZOO_AUTOPURGE_PURGEINTERVAL` | ZooKeeper | 1 | Purge old snapshots hourly |
| `ZOO_AUTOPURGE_SNAPRETAINCOUNT` | ZooKeeper | 3 | Snapshots to keep |
| `PORT` | PostHog | 8000 | Port Caddy listens on |
| `CADDYFILE` | PostHog | {
	admin off
	auto_https off
	servers {
		trusted_proxies static private_ranges 100.0.0.0/8
	}
}

:{$PORT} {
	handle /proxy-health {
		respond "ok" 200
	}

	@replay path /s /s/ /s/*
	@capture path /e /e/ /e/* /i/v0 /i/v0/ /i/v0/* /i/v1/analytics/events /i/v1/analytics/events/ /batch /batch/ /batch/* /capture /capture/ /capture/*
	@flags path /flags /flags/ /flags/* /api/feature_flag/local_evaluation /api/feature_flag/local_evaluation/ /api/feature_flag/local_evaluation/*
	@hypercache path /surveys /surveys/ /api/surveys /api/surveys/ /array/*
	@webhooks path /public/webhooks /public/webhooks/ /public/webhooks/* /public/m/ /public/m/*
	@livestream path /livestream /livestream/ /livestream/*
	@storage path /posthog /posthog/ /posthog/*

	handle @livestream {
		uri strip_prefix /livestream
		reverse_proxy {$LIVESTREAM_UPSTREAM} {
			flush_interval -1
		}
	}
	handle @capture {
		reverse_proxy {$CAPTURE_UPSTREAM}
	}
	handle @replay {
		reverse_proxy {$REPLAY_CAPTURE_UPSTREAM}
	}
	handle @flags {
		reverse_proxy {$FEATURE_FLAGS_UPSTREAM}
	}
	handle @hypercache {
		reverse_proxy {$HYPERCACHE_UPSTREAM}
	}
	handle @webhooks {
		reverse_proxy {$PLUGINS_UPSTREAM}
	}
	handle @storage {
		reverse_proxy {$STORAGE_UPSTREAM}
	}
	handle {
		reverse_proxy {$WEB_UPSTREAM} {
			header_up X-Forwarded-Proto https
		}
	}
}
 | Caddy routes: capture, flags, recordings to the Rust services, the rest to Web |
| `PROXY_RUN_SH` | PostHog | # Public entry point: routes event capture, feature flags and recordings to the
# Rust services, everything else to the PostHog web app (which has its own login).
set -eu
mkdir -p /etc/caddy
printenv CADDYFILE > /etc/caddy/Caddyfile
exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile
 | Start script |
| `WEB_UPSTREAM` | PostHog | - | PostHog web app |
| `CAPTURE_UPSTREAM` | PostHog | - | Event capture |
| `PLUGINS_UPSTREAM` | PostHog | - | Webhooks |
| `STORAGE_UPSTREAM` | PostHog | - | Presigned storage links |
| `HYPERCACHE_UPSTREAM` | PostHog | - | Surveys and remote config |
| `LIVESTREAM_UPSTREAM` | PostHog | - | Live events |
| `FEATURE_FLAGS_UPSTREAM` | PostHog | - | Feature flags |
| `REPLAY_CAPTURE_UPSTREAM` | PostHog | - | Session recording capture |
| `DB` | Temporal | postgres12 | Temporal persistence driver |
| `DB_PORT` | Temporal | 5432 | Postgres port |
| `ENABLE_ES` | Temporal | false | Workflow search uses Postgres, no Elasticsearch |
| `BIND_ON_IP` | Temporal | :: | Listen on the private network (IPv4 and IPv6) |
| `POSTGRES_PWD` | Temporal | - | Postgres password |
| `POSTGRES_USER` | Temporal | (secret) | Postgres user |
| `POSTGRES_SEEDS` | Temporal | - | Postgres host |
| `TEMPORAL_ADDRESS` | Temporal | 127.0.0.1:7233 | Used by the setup scripts inside the container |
| `DYNAMIC_CONFIG_FILE_PATH` | Temporal | config/dynamicconfig/docker.yaml | Temporal dynamic config (the image default) |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | 127.0.0.1 | Single-node cluster address |
| `SITE_URL` | Ingestion | - | Public URL of this PostHog |
| `REDIS_URL` | Ingestion | - | Redis connection |
| `SECRET_KEY` | Ingestion | (secret) | Django secret key (generated in Web) |
| `KAFKA_HOSTS` | Ingestion | - | Kafka (Redpanda) broker |
| `NODE_RUN_SH` | Ingestion | # PostHog Node.js services on Railway. They need MaxMind's GeoLite2 City database
# for GeoIP; the image doesn't ship it, so it is downloaded from PostHog's CDN on
# start, as PostHog's own installer does. The service won't start without it.
set -eu
cd /code
export MMDB_FILE_LOCATION=/tmp/GeoLite2-City.mmdb
node -e '
const fs = require("fs");
fetch("https://mmdbcdn.posthog.net/").then(async (r) => {
  if (!r.ok) throw new Error("HTTP " + r.status);
  // The CDN serves it brotli-encoded; fetch decodes it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION, Buffer.from(await r.arrayBuffer()));
  // The service also reads the download date from a JSON file next to it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION.replace(/\.mmdb$/, ".json"), JSON.stringify({ date: new Date().toISOString().slice(0, 10) }));
  console.log("geoip: GeoLite2 City database downloaded");
}).catch((e) => { console.log("geoip: download failed: " + e.message); process.exit(1); });
'
# Web creates the plugin server's job queue database on its first start; wait for it.
(cd /code/nodejs && node -e '
const { Client } = require("pg");
const deadline = Date.now() + 15 * 60 * 1000;
(async function wait() {
  for (;;) {
    const c = new Client({ connectionString: process.env.CYCLOTRON_NODE_DATABASE_URL });
    try { await c.connect(); await c.query("select 1 from cyclotron_jobs limit 1"); await c.end(); return; }
    catch (e) { await c.end().catch(() => {}); }
    if (Date.now() > deadline) { console.log("job queue database not ready, starting anyway"); return; }
    console.log("waiting for the job queue database (created by Web)");
    await new Promise((r) => setTimeout(r, 10000));
  }
})();
')
exec node nodejs/dist/index.js
 | Start script: download the GeoIP database, start the service |
| `DATABASE_URL` | Ingestion | - | Postgres connection |
| `NODE_OPTIONS` | Ingestion | --max-old-space-size=1024 | Node.js heap limit |
| `CDP_REDIS_HOST` | Ingestion | - | Redis host |
| `CDP_REDIS_PORT` | Ingestion | 6379 | Redis port |
| `LOGS_REDIS_TLS` | Ingestion | false | Plain Redis on the private network |
| `PERSONHOG_ADDR` | Ingestion | - | PersonHog router |
| `CDP_VALKEY_HOST` | Ingestion | - | Redis host (used instead of a separate Valkey) |
| `CDP_VALKEY_PORT` | Ingestion | 6379 | Redis port |
| `CLICKHOUSE_HOST` | Ingestion | - | ClickHouse private host |
| `LOGS_REDIS_HOST` | Ingestion | - | Redis host |
| `LOGS_REDIS_PORT` | Ingestion | 6379 | Redis port |
| `TRACES_REDIS_TLS` | Ingestion | false | Plain Redis on the private network |
| `AI_BLOB_S3_BUCKET` | Ingestion | ai-blobs | Bucket for LLM analytics blobs |
| `AI_BLOB_S3_PREFIX` | Ingestion | aio/ | Prefix for LLM blobs |
| `AI_BLOB_S3_REGION` | Ingestion | us-east-1 | S3 region name |
| `CLICKHOUSE_SECURE` | Ingestion | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Ingestion | false | No TLS verification on the private network |
| `PERSONHOG_ENABLED` | Ingestion | true | Read persons through PersonHog (required by the plugin server) |
| `TRACES_REDIS_HOST` | Ingestion | - | Redis host |
| `TRACES_REDIS_PORT` | Ingestion | 6379 | Redis port |
| `PLUGIN_SERVER_MODE` | Ingestion | ingestion-v2-combined | Event ingestion pipeline |
| `AI_BLOB_S3_ENDPOINT` | Ingestion | - | S3 endpoint for LLM analytics blobs |
| `CLICKHOUSE_DATABASE` | Ingestion | posthog | ClickHouse database |
| `ENCRYPTION_SALT_KEYS` | Ingestion | - | Encryption salt (generated in Web) |
| `PERSONS_DATABASE_URL` | Ingestion | - | Persons database (same Postgres) |
| `AI_BLOB_OFFLOAD_TEAMS` | Ingestion | * | Offload large LLM payloads to storage |
| `COOKIELESS_REDIS_HOST` | Ingestion | - | Redis host |
| `COOKIELESS_REDIS_PORT` | Ingestion | 6379 | Redis port |
| `CYCLOTRON_DATABASE_URL` | Ingestion | - | Job queue database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Ingestion | true | S3 storage enabled |
| `OBJECT_STORAGE_ENDPOINT` | Ingestion | - | S3 storage endpoint (private) |
| `AI_BLOB_S3_ACCESS_KEY_ID` | Ingestion | - | S3 access key |
| `CYCLOTRON_NODE_DATABASE_URL` | Ingestion | - | Plugin server job queue database (created by Web) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Ingestion | - | No OpenTelemetry export |
| `AI_BLOB_S3_SECRET_ACCESS_KEY` | Ingestion | (secret) | S3 secret key |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Ingestion | - | S3 access key |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Ingestion | - | Public URL for presigned storage links |
| `BEHAVIORAL_COHORTS_DATABASE_URL` | Ingestion | - | Cohorts database (same Postgres) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Ingestion | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Ingestion | (secret) | S3 secret key |
| `SESSION_RECORDING_API_REDIS_HOST` | Ingestion | - | Redis host |
| `SESSION_RECORDING_API_REDIS_PORT` | Ingestion | 6379 | Redis port |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Ingestion | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_TIMEOUT_MS` | Ingestion | 120000 | S3 timeout for recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Ingestion | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Ingestion | (secret) | S3 secret key for recordings |
| `POSTGRES_DB` | Postgres | posthog | Database name |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `SITE_URL` | Replay Ingestion | - | Public URL of this PostHog |
| `REDIS_URL` | Replay Ingestion | - | Redis connection |
| `SECRET_KEY` | Replay Ingestion | (secret) | Django secret key (generated in Web) |
| `KAFKA_HOSTS` | Replay Ingestion | - | Kafka (Redpanda) broker |
| `NODE_RUN_SH` | Replay Ingestion | # PostHog Node.js services on Railway. They need MaxMind's GeoLite2 City database
# for GeoIP; the image doesn't ship it, so it is downloaded from PostHog's CDN on
# start, as PostHog's own installer does. The service won't start without it.
set -eu
cd /code
export MMDB_FILE_LOCATION=/tmp/GeoLite2-City.mmdb
node -e '
const fs = require("fs");
fetch("https://mmdbcdn.posthog.net/").then(async (r) => {
  if (!r.ok) throw new Error("HTTP " + r.status);
  // The CDN serves it brotli-encoded; fetch decodes it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION, Buffer.from(await r.arrayBuffer()));
  // The service also reads the download date from a JSON file next to it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION.replace(/\.mmdb$/, ".json"), JSON.stringify({ date: new Date().toISOString().slice(0, 10) }));
  console.log("geoip: GeoLite2 City database downloaded");
}).catch((e) => { console.log("geoip: download failed: " + e.message); process.exit(1); });
'
# Web creates the plugin server's job queue database on its first start; wait for it.
(cd /code/nodejs && node -e '
const { Client } = require("pg");
const deadline = Date.now() + 15 * 60 * 1000;
(async function wait() {
  for (;;) {
    const c = new Client({ connectionString: process.env.CYCLOTRON_NODE_DATABASE_URL });
    try { await c.connect(); await c.query("select 1 from cyclotron_jobs limit 1"); await c.end(); return; }
    catch (e) { await c.end().catch(() => {}); }
    if (Date.now() > deadline) { console.log("job queue database not ready, starting anyway"); return; }
    console.log("waiting for the job queue database (created by Web)");
    await new Promise((r) => setTimeout(r, 10000));
  }
})();
')
exec node nodejs/dist/index.js
 | Start script: download the GeoIP database, start the service |
| `DATABASE_URL` | Replay Ingestion | - | Postgres connection |
| `NODE_OPTIONS` | Replay Ingestion | --max-old-space-size=1024 | Node.js heap limit |
| `CDP_REDIS_HOST` | Replay Ingestion | - | Redis host |
| `CDP_REDIS_PORT` | Replay Ingestion | 6379 | Redis port |
| `LOGS_REDIS_TLS` | Replay Ingestion | false | Plain Redis on the private network |
| `PERSONHOG_ADDR` | Replay Ingestion | - | PersonHog router |
| `CDP_VALKEY_HOST` | Replay Ingestion | - | Redis host (used instead of a separate Valkey) |
| `CDP_VALKEY_PORT` | Replay Ingestion | 6379 | Redis port |
| `CLICKHOUSE_HOST` | Replay Ingestion | - | ClickHouse private host |
| `LOGS_REDIS_HOST` | Replay Ingestion | - | Redis host |
| `LOGS_REDIS_PORT` | Replay Ingestion | 6379 | Redis port |
| `TRACES_REDIS_TLS` | Replay Ingestion | false | Plain Redis on the private network |
| `AI_BLOB_S3_BUCKET` | Replay Ingestion | ai-blobs | Bucket for LLM analytics blobs |
| `AI_BLOB_S3_REGION` | Replay Ingestion | us-east-1 | S3 region name |
| `CLICKHOUSE_SECURE` | Replay Ingestion | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Replay Ingestion | false | No TLS verification on the private network |
| `PERSONHOG_ENABLED` | Replay Ingestion | true | Read persons through PersonHog (required by the plugin server) |
| `TRACES_REDIS_HOST` | Replay Ingestion | - | Redis host |
| `TRACES_REDIS_PORT` | Replay Ingestion | 6379 | Redis port |
| `PLUGIN_SERVER_MODE` | Replay Ingestion | recordings-blob-ingestion-v2 | Session recording ingestion |
| `AI_BLOB_S3_ENDPOINT` | Replay Ingestion | - | S3 endpoint for LLM analytics blobs |
| `CLICKHOUSE_DATABASE` | Replay Ingestion | posthog | ClickHouse database |
| `ENCRYPTION_SALT_KEYS` | Replay Ingestion | - | Encryption salt (generated in Web) |
| `PERSONS_DATABASE_URL` | Replay Ingestion | - | Persons database (same Postgres) |
| `COOKIELESS_REDIS_HOST` | Replay Ingestion | - | Redis host |
| `COOKIELESS_REDIS_PORT` | Replay Ingestion | 6379 | Redis port |
| `CYCLOTRON_DATABASE_URL` | Replay Ingestion | - | Job queue database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Replay Ingestion | true | S3 storage enabled |
| `OBJECT_STORAGE_ENDPOINT` | Replay Ingestion | - | S3 storage endpoint (private) |
| `AI_BLOB_S3_ACCESS_KEY_ID` | Replay Ingestion | - | S3 access key |
| `CYCLOTRON_NODE_DATABASE_URL` | Replay Ingestion | - | Plugin server job queue database (created by Web) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Replay Ingestion | - | No OpenTelemetry export |
| `AI_BLOB_S3_SECRET_ACCESS_KEY` | Replay Ingestion | (secret) | S3 secret key |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Replay Ingestion | - | S3 access key |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Replay Ingestion | - | Public URL for presigned storage links |
| `BEHAVIORAL_COHORTS_DATABASE_URL` | Replay Ingestion | - | Cohorts database (same Postgres) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Replay Ingestion | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Replay Ingestion | (secret) | S3 secret key |
| `SESSION_RECORDING_API_REDIS_HOST` | Replay Ingestion | - | Redis host |
| `SESSION_RECORDING_API_REDIS_PORT` | Replay Ingestion | 6379 | Redis port |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Replay Ingestion | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_TIMEOUT_MS` | Replay Ingestion | 120000 | S3 timeout for recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Replay Ingestion | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Replay Ingestion | (secret) | S3 secret key for recordings |
| `SITE_URL` | Recording API | - | Public URL of this PostHog |
| `REDIS_URL` | Recording API | - | Redis connection |
| `SECRET_KEY` | Recording API | (secret) | Django secret key (generated in Web) |
| `KAFKA_HOSTS` | Recording API | - | Kafka (Redpanda) broker |
| `NODE_RUN_SH` | Recording API | # PostHog Node.js services on Railway. They need MaxMind's GeoLite2 City database
# for GeoIP; the image doesn't ship it, so it is downloaded from PostHog's CDN on
# start, as PostHog's own installer does. The service won't start without it.
set -eu
cd /code
export MMDB_FILE_LOCATION=/tmp/GeoLite2-City.mmdb
node -e '
const fs = require("fs");
fetch("https://mmdbcdn.posthog.net/").then(async (r) => {
  if (!r.ok) throw new Error("HTTP " + r.status);
  // The CDN serves it brotli-encoded; fetch decodes it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION, Buffer.from(await r.arrayBuffer()));
  // The service also reads the download date from a JSON file next to it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION.replace(/\.mmdb$/, ".json"), JSON.stringify({ date: new Date().toISOString().slice(0, 10) }));
  console.log("geoip: GeoLite2 City database downloaded");
}).catch((e) => { console.log("geoip: download failed: " + e.message); process.exit(1); });
'
# Web creates the plugin server's job queue database on its first start; wait for it.
(cd /code/nodejs && node -e '
const { Client } = require("pg");
const deadline = Date.now() + 15 * 60 * 1000;
(async function wait() {
  for (;;) {
    const c = new Client({ connectionString: process.env.CYCLOTRON_NODE_DATABASE_URL });
    try { await c.connect(); await c.query("select 1 from cyclotron_jobs limit 1"); await c.end(); return; }
    catch (e) { await c.end().catch(() => {}); }
    if (Date.now() > deadline) { console.log("job queue database not ready, starting anyway"); return; }
    console.log("waiting for the job queue database (created by Web)");
    await new Promise((r) => setTimeout(r, 10000));
  }
})();
')
exec node nodejs/dist/index.js
 | Start script: download the GeoIP database, start the service |
| `DATABASE_URL` | Recording API | - | Postgres connection |
| `NODE_OPTIONS` | Recording API | --max-old-space-size=1024 | Node.js heap limit |
| `CDP_REDIS_HOST` | Recording API | - | Redis host |
| `CDP_REDIS_PORT` | Recording API | 6379 | Redis port |
| `LOGS_REDIS_TLS` | Recording API | false | Plain Redis on the private network |
| `PERSONHOG_ADDR` | Recording API | - | PersonHog router |
| `CDP_VALKEY_HOST` | Recording API | - | Redis host (used instead of a separate Valkey) |
| `CDP_VALKEY_PORT` | Recording API | 6379 | Redis port |
| `CLICKHOUSE_HOST` | Recording API | - | ClickHouse private host |
| `LOGS_REDIS_HOST` | Recording API | - | Redis host |
| `LOGS_REDIS_PORT` | Recording API | 6379 | Redis port |
| `TRACES_REDIS_TLS` | Recording API | false | Plain Redis on the private network |
| `AI_BLOB_S3_BUCKET` | Recording API | ai-blobs | Bucket for LLM analytics blobs |
| `AI_BLOB_S3_REGION` | Recording API | us-east-1 | S3 region name |
| `CLICKHOUSE_SECURE` | Recording API | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Recording API | false | No TLS verification on the private network |
| `PERSONHOG_ENABLED` | Recording API | true | Read persons through PersonHog (required by the plugin server) |
| `TRACES_REDIS_HOST` | Recording API | - | Redis host |
| `TRACES_REDIS_PORT` | Recording API | 6379 | Redis port |
| `PLUGIN_SERVER_MODE` | Recording API | recording-api | Serves session recordings to the web app |
| `AI_BLOB_S3_ENDPOINT` | Recording API | - | S3 endpoint for LLM analytics blobs |
| `CLICKHOUSE_DATABASE` | Recording API | posthog | ClickHouse database |
| `INTERNAL_API_SECRET` | Recording API | (secret) | Secret for internal service calls |
| `ENCRYPTION_SALT_KEYS` | Recording API | - | Encryption salt (generated in Web) |
| `PERSONS_DATABASE_URL` | Recording API | - | Persons database (same Postgres) |
| `COOKIELESS_REDIS_HOST` | Recording API | - | Redis host |
| `COOKIELESS_REDIS_PORT` | Recording API | 6379 | Redis port |
| `CYCLOTRON_DATABASE_URL` | Recording API | - | Job queue database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Recording API | true | S3 storage enabled |
| `OBJECT_STORAGE_ENDPOINT` | Recording API | - | S3 storage endpoint (private) |
| `AI_BLOB_S3_ACCESS_KEY_ID` | Recording API | - | S3 access key |
| `RECORDING_API_JWT_SECRET` | Recording API | (secret) | Recording API token secret |
| `CYCLOTRON_NODE_DATABASE_URL` | Recording API | - | Plugin server job queue database (created by Web) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Recording API | - | No OpenTelemetry export |
| `AI_BLOB_S3_SECRET_ACCESS_KEY` | Recording API | (secret) | S3 secret key |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Recording API | - | S3 access key |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Recording API | - | Public URL for presigned storage links |
| `BEHAVIORAL_COHORTS_DATABASE_URL` | Recording API | - | Cohorts database (same Postgres) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Recording API | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Recording API | (secret) | S3 secret key |
| `SESSION_RECORDING_API_REDIS_HOST` | Recording API | - | Redis host |
| `SESSION_RECORDING_API_REDIS_PORT` | Recording API | 6379 | Redis port |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Recording API | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_TIMEOUT_MS` | Recording API | 120000 | S3 timeout for recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Recording API | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Recording API | (secret) | S3 secret key for recordings |
| `SITE_URL` | Worker | - | Public URL of this PostHog |
| `REDIS_URL` | Worker | - | Redis connection |
| `DEPLOYMENT` | Worker | hobby | PostHog self-hosted mode |
| `SECRET_KEY` | Worker | (secret) | Django secret key (generated in Web) |
| `CDP_API_URL` | Worker | - | Plugin server API |
| `KAFKA_HOSTS` | Worker | - | Kafka (Redpanda) broker |
| `DATABASE_URL` | Worker | - | Postgres connection |
| `TEMPORAL_HOST` | Worker | - | Temporal server |
| `PERSONHOG_ADDR` | Worker | - | PersonHog router |
| `CLICKHOUSE_HOST` | Worker | - | ClickHouse private host |
| `IS_BEHIND_PROXY` | Worker | true | Requests come through the PostHog proxy |
| `LIVESTREAM_HOST` | Worker | - | Live events stream |
| `OPT_OUT_CAPTURE` | Worker | false | Set to true to stop sending anonymous usage stats to PostHog Inc. |
| `WEB_CONCURRENCY` | Worker | 2 | Celery worker processes |
| `CLICKHOUSE_SECURE` | Worker | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Worker | false | No TLS verification on the private network |
| `OTEL_SDK_DISABLED` | Worker | true | No OpenTelemetry export |
| `PERSONHOG_ENABLED` | Worker | true | Read persons through PersonHog |
| `RECORDING_API_URL` | Worker | - | Recording API |
| `CLICKHOUSE_API_USER` | Worker | (secret) | ClickHouse user for API queries (PostHog default) |
| `CLICKHOUSE_APP_USER` | Worker | (secret) | ClickHouse user for app queries (PostHog default) |
| `CLICKHOUSE_DATABASE` | Worker | posthog | ClickHouse database |
| `INTERNAL_API_SECRET` | Worker | (secret) | Secret for internal service calls |
| `API_QUERIES_PER_TEAM` | Worker | {"1": 100} | Concurrent query limit for the first project |
| `ENCRYPTION_SALT_KEYS` | Worker | - | Encryption salt (generated in Web) |
| `PERSONS_DB_READER_URL` | Worker | - | Persons database (same Postgres) |
| `PERSONS_DB_WRITER_URL` | Worker | - | Persons database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Worker | true | Store exports and uploads in S3 storage |
| `CLICKHOUSE_API_PASSWORD` | Worker | (secret) | ClickHouse API user password (PostHog default; ClickHouse is private) |
| `CLICKHOUSE_APP_PASSWORD` | Worker | (secret) | ClickHouse app user password (PostHog default; ClickHouse is private) |
| `OBJECT_STORAGE_ENDPOINT` | Worker | - | S3 storage endpoint (private) |
| `RECORDING_API_JWT_SECRET` | Worker | (secret) | Recording API token secret (generated in Web) |
| `FEATURE_FLAGS_SERVICE_URL` | Worker | - | Feature flags service |
| `DISABLE_SECURE_SSL_REDIRECT` | Worker | true | TLS ends at Railway's edge |
| `CLICKHOUSE_LOGS_CLUSTER_HOST` | Worker | - | ClickHouse host for logs queries |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Worker | - | S3 access key |
| `POSTHOG_SKIP_MIGRATION_CHECKS` | Worker | 1 | Web runs the migrations |
| `CLICKHOUSE_LOGS_CLUSTER_SECURE` | Worker | false | Plain connection on the private network |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Worker | - | Public URL for presigned storage links |
| `TEMPORAL_USE_SINGLE_TASK_QUEUE` | Worker | true | One Temporal task queue (self-hosted) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Worker | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Worker | (secret) | S3 secret key |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Worker | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Worker | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Worker | (secret) | S3 secret key for recordings |
| `RUST_LOG` | Property Defs | info | Log level |
| `SKIP_READS` | Property Defs | false | Read existing definitions |
| `FILTER_MODE` | Property Defs | opt-out | Process all projects |
| `KAFKA_HOSTS` | Property Defs | - | Kafka broker |
| `SKIP_WRITES` | Property Defs | false | Write new definitions |
| `DATABASE_URL` | Property Defs | - | Postgres |
| `ADDRESS` | Hypercache | [::]:3002 | Listen address |
| `RUST_LOG` | Hypercache | info | Log level |
| `REDIS_URL` | Hypercache | - | Redis connection |
| `AWS_ACCESS_KEY_ID` | Hypercache | - | S3 access key |
| `AWS_SECRET_ACCESS_KEY` | Hypercache | (secret) | S3 secret key |
| `OBJECT_STORAGE_ENDPOINT` | Hypercache | - | S3 storage |
| `KAFKA_HOSTS` | ClickHouse | - | Kafka broker for Kafka engine tables |
| `ZOOKEEPER_HOST` | ClickHouse | - | ZooKeeper private host |
| `POSTHOG_REPO_REF` | ClickHouse | 1a3b1f82566f2fa562aaf96c7e394239cab61ba9 | PostHog commit whose ClickHouse config is used (keep in step with the Web image) |
| `CLICKHOUSE_RUN_SH` | ClickHouse | # ClickHouse for PostHog on Railway. PostHog's ClickHouse needs config files,
# Kafka schemas and UDF binaries from the PostHog repository. They are fetched
# once per POSTHOG_REPO_REF into the volume, then copied into place on every start.
set -eu
log() { echo "clickhouse-setup: $*"; }
REF="$POSTHOG_REPO_REF"
RAW="https://raw.githubusercontent.com/PostHog/posthog/$REF"
DIR="/var/lib/clickhouse/posthog-files/$REF"
rm -rf /var/lib/clickhouse/lost+found
fetch() {
  mkdir -p "$(dirname "$DIR/$2")"
  n=0
  until wget -q -O "$DIR/$2" "$RAW/$1"; do
    n=$((n + 1)); [ "$n" -ge 5 ] && { log "failed to download $1"; exit 1; }
    sleep 3
  done
}
if [ ! -f "$DIR/.complete" ]; then
  log "downloading PostHog ClickHouse files for $REF"
  rm -rf "$DIR"; mkdir -p "$DIR"
  for f in config.xml config.d/default.xml users.xml user_defined_function.xml; do fetch "docker/clickhouse/$f" "etc/$f"; done
  for f in idl/events_dead_letter_queue.json idl/events_json.json idl/groups.json idl/person.json idl/person_distinct_id.json idl/person_distinct_id2.json idl/plugin_log_entries.json user_scripts/aggregate_funnel user_scripts/aggregate_funnel_x86_64 user_scripts/decompress_udf user_scripts/decompress_udf_x86_64 user_scripts/json_clean_posthog_event_properties_udf user_scripts/json_clean_posthog_event_properties_udf_x86_64 user_scripts/json_drop_keys_udf user_scripts/json_drop_keys_udf_x86_64 user_scripts/json_strip_empty_strings_and_nulls_udf user_scripts/json_strip_empty_strings_and_nulls_udf_x86_64 user_scripts/latest_user_defined_function.xml user_scripts/run_udf.sh user_scripts/v10/aggregate_funnel user_scripts/v10/aggregate_funnel_x86_64 user_scripts/v10/user_defined_function.xml user_scripts/v11/aggregate_funnel user_scripts/v11/aggregate_funnel_x86_64 user_scripts/v11/run_udf.sh user_scripts/v11/user_defined_function.xml user_scripts/v12/aggregate_funnel user_scripts/v12/aggregate_funnel_x86_64 user_scripts/v12/json_drop_keys_udf user_scripts/v12/json_drop_keys_udf_x86_64 user_scripts/v12/run_udf.sh user_scripts/v12/user_defined_function.xml user_scripts/v13/aggregate_funnel user_scripts/v13/aggregate_funnel_x86_64 user_scripts/v13/json_drop_keys_udf user_scripts/v13/json_drop_keys_udf_x86_64 user_scripts/v13/run_udf.sh user_scripts/v13/user_defined_function.xml user_scripts/v5/aggregate_funnel user_scripts/v5/aggregate_funnel_x86_64 user_scripts/v5/user_defined_function.xml user_scripts/v6/aggregate_funnel user_scripts/v6/aggregate_funnel_x86_64 user_scripts/v6/user_defined_function.xml user_scripts/v7/aggregate_funnel user_scripts/v7/aggregate_funnel_x86_64 user_scripts/v7/user_defined_function.xml user_scripts/v8/aggregate_funnel user_scripts/v8/aggregate_funnel_x86_64 user_scripts/v8/user_defined_function.xml user_scripts/v9/aggregate_funnel user_scripts/v9/aggregate_funnel_x86_64 user_scripts/v9/user_defined_function.xml ; do fetch "posthog/$f" "$f"; done
  touch "$DIR/.complete"
  # keep only the current version
  for old in /var/lib/clickhouse/posthog-files/*; do [ "$old" = "$DIR" ] || rm -rf "$old"; done
fi
cp "$DIR/etc/config.xml" "$DIR/etc/users.xml" "$DIR/etc/user_defined_function.xml" /etc/clickhouse-server/
cp "$DIR/etc/config.d/default.xml" /etc/clickhouse-server/config.d/default.xml
# Railway has no "clickhouse"/"zookeeper" hostnames. The cluster replica is this
# server under its private domain (PostHog's migrations connect to every host
# listed in system.clusters), and ZooKeeper is the ZooKeeper service.
sed -i "s#<host>clickhouse</host>#<host>$RAILWAY_PRIVATE_DOMAIN</host>#g" /etc/clickhouse-server/config.d/default.xml
# ClickHouse marks a cluster replica as "this server" (is_local) only when its host
# resolves to a local address, and PostHog's migrations need that. Inside this
# container, resolve the private domain to loopback; other services use DNS.
if ! grep -q " $RAILWAY_PRIVATE_DOMAIN\$" /etc/hosts 2>/dev/null; then
  printf '127.0.0.1 %s\n::1 %s\n' "$RAILWAY_PRIVATE_DOMAIN" "$RAILWAY_PRIVATE_DOMAIN" >> /etc/hosts || log "could not write /etc/hosts"
fi
sed -i "s#<host>zookeeper</host>#<host>$ZOOKEEPER_HOST</host>#g" /etc/clickhouse-server/config.xml
rm -rf /var/lib/clickhouse/user_scripts
cp -r "$DIR/user_scripts" /var/lib/clickhouse/user_scripts
find /var/lib/clickhouse/user_scripts -type f ! -name '*.xml' ! -name '*.sh' -exec chmod +x {} +
mkdir -p /var/lib/clickhouse/format_schemas
cp "$DIR"/idl/*.json /var/lib/clickhouse/format_schemas/
chown -R clickhouse:clickhouse /var/lib/clickhouse 2>/dev/null || true
log "starting ClickHouse"
(
  i=0
  until clickhouse-client -q "select 1" >/dev/null 2>&1; do i=$((i + 1)); [ "$i" -gt 60 ] && exit 0; sleep 2; done
  # Create the system log tables now (PostHog's init script does the same);
  # its migrations read system.crash_log.
  clickhouse-client -q "system flush logs" || true
  log "cluster check: $(clickhouse-client -q "select host_name, is_local from system.clusters where cluster = 'posthog' format TSV" | tr '\t\n' ' ;')"
) &
exec /entrypoint.sh
 | Start script: fetch PostHog config, start ClickHouse |
| `CLICKHOUSE_SKIP_USER_SETUP` | ClickHouse | 1 | Users come from PostHog's users.xml |
| `ADDRESS` | Capture | [::]:3000 | Listen address |
| `RUST_LOG` | Capture | info,rdkafka=warn | Log level |
| `REDIS_URL` | Capture | - | Redis connection |
| `KAFKA_HOSTS` | Capture | - | Kafka broker |
| `KAFKA_TOPIC` | Capture | events_plugin_ingestion | Topic for events |
| `CAPTURE_MODE` | Capture | events | Capture analytics events |
| `KAFKA_ERROR_TRACKING_TOPIC` | Capture | ingestion-errortracking-main | Topic for exceptions |
| `CAPTURE_OUTPUT_ANALYTICS_MAIN_TOPIC` | Capture | events_plugin_ingestion | Topic for events |
| `CAPTURE_OUTPUT_ERROR_TRACKING_TOPIC` | Capture | ingestion-errortracking-main | Topic for exceptions |
| `KAFKA_INGESTION_PRODUCER_METADATA_BROKER_LIST` | Capture | - | Kafka broker |
| `KAFKA_RUN_SH` | Kafka | # Redpanda (Kafka API) for PostHog on Railway: one broker, data on the volume.
# Creates the topics PostHog's consumers expect before any producer writes.
# Listens on IPv6 ("::"): Railway's private DNS can answer with IPv6 addresses only.
set -eu
log() { echo "kafka-setup: $*"; }
rm -rf /var/lib/redpanda/data/lost+found
rpk redpanda start \
  --kafka-addr "internal://[::]:9092" \
  --advertise-kafka-addr "internal://$RAILWAY_PRIVATE_DOMAIN:9092" \
  --rpc-addr 0.0.0.0:33145 --advertise-rpc-addr 127.0.0.1:33145 \
  --pandaproxy-addr internal://127.0.0.1:8082 --schema-registry-addr internal://127.0.0.1:8081 \
  --mode dev-container --smp 1 --memory "${REDPANDA_MEMORY:-1G}" --reserve-memory 200M --overprovisioned \
  --set redpanda.auto_create_topics_enabled=true \
  --set redpanda.log_retention_ms="${KAFKA_LOG_RETENTION_MS:-3600000}" &
PID=$!
i=0
until rpk topic list -X brokers=127.0.0.1:9092 >/dev/null 2>&1; do
  i=$((i + 1)); [ "$i" -gt 120 ] && { log "broker did not start"; exit 1; }
  kill -0 "$PID" 2>/dev/null || { log "redpanda exited"; exit 1; }
  sleep 2
done
for t in clickhouse_ai_events_json clickhouse_app_metrics clickhouse_app_metrics2 clickhouse_billing_usage_records clickhouse_document_embeddings clickhouse_email_status clickhouse_error_tracking_fingerprint_issue_state clickhouse_error_tracking_issue_fingerprint clickhouse_events_json clickhouse_flag_evaluations clickhouse_groups clickhouse_heatmap_events clickhouse_hog_invocation_results clickhouse_ingestion_events_duplicates clickhouse_ingestion_warnings clickhouse_logs clickhouse_message_assets clickhouse_metrics clickhouse_performance_events clickhouse_person clickhouse_person_distinct_id clickhouse_person_override clickhouse_person_unique_id clickhouse_precalculated_person_properties clickhouse_prefiltered_events clickhouse_property_values clickhouse_session_replay_events clickhouse_session_replay_features clickhouse_tophog clickhouse_traces cohort_membership_changed distinct_id_usage_events_json document_embedding_results document_embeddings_input error_tracking_ingestion_notifications events_dead_letter_queue events_plugin_ingestion_ai events_plugin_ingestion_async events_plugin_ingestion_dlq events_plugin_ingestion_overflow heatmaps_ingestion ingestion-clientwarnings-main-1 log_entries plugin_log_entries realtime_only_events_json ; do
  rpk topic create "$t" -p 1 -r 1 -X brokers=127.0.0.1:9092 >/dev/null 2>&1 || true
done
log "broker ready, $(rpk topic list -X brokers=127.0.0.1:9092 | tail -n +2 | wc -l) topics"
wait "$PID"
 | Start script: start Redpanda, create topics |
| `REDPANDA_MEMORY` | Kafka | 1G | Memory Redpanda reserves |
| `KAFKA_LOG_RETENTION_MS` | Kafka | 3600000 | Keep messages for 1 hour (they are consumed within seconds) |
| `SITE_URL` | Temporal Worker | - | Public URL of this PostHog |
| `REDIS_URL` | Temporal Worker | - | Redis connection |
| `DEPLOYMENT` | Temporal Worker | hobby | PostHog self-hosted mode |
| `SECRET_KEY` | Temporal Worker | (secret) | Django secret key (generated in Web) |
| `CDP_API_URL` | Temporal Worker | - | Plugin server API |
| `KAFKA_HOSTS` | Temporal Worker | - | Kafka (Redpanda) broker |
| `DATABASE_URL` | Temporal Worker | - | Postgres connection |
| `TEMPORAL_HOST` | Temporal Worker | - | Temporal server |
| `PERSONHOG_ADDR` | Temporal Worker | - | PersonHog router |
| `CLICKHOUSE_HOST` | Temporal Worker | - | ClickHouse private host |
| `IS_BEHIND_PROXY` | Temporal Worker | true | Requests come through the PostHog proxy |
| `LIVESTREAM_HOST` | Temporal Worker | - | Live events stream |
| `OPT_OUT_CAPTURE` | Temporal Worker | false | Set to true to stop sending anonymous usage stats to PostHog Inc. |
| `CLICKHOUSE_SECURE` | Temporal Worker | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Temporal Worker | false | No TLS verification on the private network |
| `OTEL_SDK_DISABLED` | Temporal Worker | true | No OpenTelemetry export |
| `PERSONHOG_ENABLED` | Temporal Worker | true | Read persons through PersonHog |
| `RECORDING_API_URL` | Temporal Worker | - | Recording API |
| `CLICKHOUSE_API_USER` | Temporal Worker | (secret) | ClickHouse user for API queries (PostHog default) |
| `CLICKHOUSE_APP_USER` | Temporal Worker | (secret) | ClickHouse user for app queries (PostHog default) |
| `CLICKHOUSE_DATABASE` | Temporal Worker | posthog | ClickHouse database |
| `INTERNAL_API_SECRET` | Temporal Worker | (secret) | Secret for internal service calls |
| `API_QUERIES_PER_TEAM` | Temporal Worker | {"1": 100} | Concurrent query limit for the first project |
| `ENCRYPTION_SALT_KEYS` | Temporal Worker | - | Encryption salt (generated in Web) |
| `PERSONS_DB_READER_URL` | Temporal Worker | - | Persons database (same Postgres) |
| `PERSONS_DB_WRITER_URL` | Temporal Worker | - | Persons database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Temporal Worker | true | Store exports and uploads in S3 storage |
| `CLICKHOUSE_API_PASSWORD` | Temporal Worker | (secret) | ClickHouse API user password (PostHog default; ClickHouse is private) |
| `CLICKHOUSE_APP_PASSWORD` | Temporal Worker | (secret) | ClickHouse app user password (PostHog default; ClickHouse is private) |
| `OBJECT_STORAGE_ENDPOINT` | Temporal Worker | - | S3 storage endpoint (private) |
| `RECORDING_API_JWT_SECRET` | Temporal Worker | (secret) | Recording API token secret (generated in Web) |
| `FEATURE_FLAGS_SERVICE_URL` | Temporal Worker | - | Feature flags service |
| `DISABLE_SECURE_SSL_REDIRECT` | Temporal Worker | true | TLS ends at Railway's edge |
| `CLICKHOUSE_LOGS_CLUSTER_HOST` | Temporal Worker | - | ClickHouse host for logs queries |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Temporal Worker | - | S3 access key |
| `POSTHOG_SKIP_MIGRATION_CHECKS` | Temporal Worker | 1 | Web runs the migrations |
| `CLICKHOUSE_LOGS_CLUSTER_SECURE` | Temporal Worker | false | Plain connection on the private network |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Temporal Worker | - | Public URL for presigned storage links |
| `TEMPORAL_USE_SINGLE_TASK_QUEUE` | Temporal Worker | true | One Temporal task queue (self-hosted) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Temporal Worker | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Temporal Worker | (secret) | S3 secret key |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Temporal Worker | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Temporal Worker | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Temporal Worker | (secret) | S3 secret key for recordings |
| `ADDRESS` | Feature Flags | [::]:3001 | Listen address |
| `RUST_LOG` | Feature Flags | info | Log level |
| `REDIS_URL` | Feature Flags | - | Redis connection |
| `MAXMIND_DB_PATH` | Feature Flags | /app/share/GeoLite2-City.mmdb | GeoIP database shipped in the image |
| `AWS_ACCESS_KEY_ID` | Feature Flags | - | S3 access key |
| `READ_DATABASE_URL` | Feature Flags | - | Postgres |
| `WRITE_DATABASE_URL` | Feature Flags | - | Postgres |
| `AWS_SECRET_ACCESS_KEY` | Feature Flags | (secret) | S3 secret key |
| `COOKIELESS_REDIS_HOST` | Feature Flags | - | Redis host |
| `COOKIELESS_REDIS_PORT` | Feature Flags | 6379 | Redis port |
| `OBJECT_STORAGE_ENDPOINT` | Feature Flags | - | S3 storage |
| `PERSONS_READ_DATABASE_URL` | Feature Flags | - | Postgres |
| `PERSONS_WRITE_DATABASE_URL` | Feature Flags | - | Postgres |
| `LIVESTREAM_CONFIG` | Livestream | - | Livestream configuration |
| `LIVESTREAM_JWT_SECRET` | Livestream | (secret) | Token secret shared with Web |
| `ADDRESS` | Replay Capture | [::]:3000 | Listen address |
| `RUST_LOG` | Replay Capture | info,rdkafka=warn | Log level |
| `REDIS_URL` | Replay Capture | - | Redis connection |
| `KAFKA_HOSTS` | Replay Capture | - | Kafka broker |
| `KAFKA_TOPIC` | Replay Capture | session_recording_snapshot_item_events | Topic for recordings |
| `CAPTURE_MODE` | Replay Capture | recordings | Capture session recordings |
| `CAPTURE_OUTPUT_SESSION_REPLAY_MAIN_TOPIC` | Replay Capture | session_recording_snapshot_item_events | Topic for recordings |
| `KAFKA_INGESTION_PRODUCER_METADATA_BROKER_LIST` | Replay Capture | - | Kafka broker |
| `SITE_URL` | Plugins | - | Public URL of this PostHog |
| `REDIS_URL` | Plugins | - | Redis connection |
| `SECRET_KEY` | Plugins | (secret) | Django secret key (generated in Web) |
| `KAFKA_HOSTS` | Plugins | - | Kafka (Redpanda) broker |
| `NODE_RUN_SH` | Plugins | # PostHog Node.js services on Railway. They need MaxMind's GeoLite2 City database
# for GeoIP; the image doesn't ship it, so it is downloaded from PostHog's CDN on
# start, as PostHog's own installer does. The service won't start without it.
set -eu
cd /code
export MMDB_FILE_LOCATION=/tmp/GeoLite2-City.mmdb
node -e '
const fs = require("fs");
fetch("https://mmdbcdn.posthog.net/").then(async (r) => {
  if (!r.ok) throw new Error("HTTP " + r.status);
  // The CDN serves it brotli-encoded; fetch decodes it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION, Buffer.from(await r.arrayBuffer()));
  // The service also reads the download date from a JSON file next to it.
  fs.writeFileSync(process.env.MMDB_FILE_LOCATION.replace(/\.mmdb$/, ".json"), JSON.stringify({ date: new Date().toISOString().slice(0, 10) }));
  console.log("geoip: GeoLite2 City database downloaded");
}).catch((e) => { console.log("geoip: download failed: " + e.message); process.exit(1); });
'
# Web creates the plugin server's job queue database on its first start; wait for it.
(cd /code/nodejs && node -e '
const { Client } = require("pg");
const deadline = Date.now() + 15 * 60 * 1000;
(async function wait() {
  for (;;) {
    const c = new Client({ connectionString: process.env.CYCLOTRON_NODE_DATABASE_URL });
    try { await c.connect(); await c.query("select 1 from cyclotron_jobs limit 1"); await c.end(); return; }
    catch (e) { await c.end().catch(() => {}); }
    if (Date.now() > deadline) { console.log("job queue database not ready, starting anyway"); return; }
    console.log("waiting for the job queue database (created by Web)");
    await new Promise((r) => setTimeout(r, 10000));
  }
})();
')
exec node nodejs/dist/index.js
 | Start script: download the GeoIP database, start the service |
| `DATABASE_URL` | Plugins | - | Postgres connection |
| `NODE_OPTIONS` | Plugins | --max-old-space-size=1024 | Node.js heap limit |
| `CDP_REDIS_HOST` | Plugins | - | Redis host |
| `CDP_REDIS_PORT` | Plugins | 6379 | Redis port |
| `LOGS_REDIS_TLS` | Plugins | false | Plain Redis on the private network |
| `PERSONHOG_ADDR` | Plugins | - | PersonHog router |
| `CDP_VALKEY_HOST` | Plugins | - | Redis host (used instead of a separate Valkey) |
| `CDP_VALKEY_PORT` | Plugins | 6379 | Redis port |
| `CLICKHOUSE_HOST` | Plugins | - | ClickHouse private host |
| `LOGS_REDIS_HOST` | Plugins | - | Redis host |
| `LOGS_REDIS_PORT` | Plugins | 6379 | Redis port |
| `TRACES_REDIS_TLS` | Plugins | false | Plain Redis on the private network |
| `AI_BLOB_S3_BUCKET` | Plugins | ai-blobs | Bucket for LLM analytics blobs |
| `AI_BLOB_S3_REGION` | Plugins | us-east-1 | S3 region name |
| `CLICKHOUSE_SECURE` | Plugins | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Plugins | false | No TLS verification on the private network |
| `PERSONHOG_ENABLED` | Plugins | true | Read persons through PersonHog (required by the plugin server) |
| `TRACES_REDIS_HOST` | Plugins | - | Redis host |
| `TRACES_REDIS_PORT` | Plugins | 6379 | Redis port |
| `AI_BLOB_S3_ENDPOINT` | Plugins | - | S3 endpoint for LLM analytics blobs |
| `CLICKHOUSE_DATABASE` | Plugins | posthog | ClickHouse database |
| `TEMPORAL_SECRET_KEY` | Plugins | (secret) | Temporal payload key |
| `ENCRYPTION_SALT_KEYS` | Plugins | - | Encryption salt (generated in Web) |
| `PERSONS_DATABASE_URL` | Plugins | - | Persons database (same Postgres) |
| `COOKIELESS_REDIS_HOST` | Plugins | - | Redis host |
| `COOKIELESS_REDIS_PORT` | Plugins | 6379 | Redis port |
| `CYCLOTRON_DATABASE_URL` | Plugins | - | Job queue database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Plugins | true | S3 storage enabled |
| `OBJECT_STORAGE_ENDPOINT` | Plugins | - | S3 storage endpoint (private) |
| `AI_BLOB_S3_ACCESS_KEY_ID` | Plugins | - | S3 access key |
| `CYCLOTRON_NODE_DATABASE_URL` | Plugins | - | Plugin server job queue database (created by Web) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Plugins | - | No OpenTelemetry export |
| `AI_BLOB_S3_SECRET_ACCESS_KEY` | Plugins | (secret) | S3 secret key |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Plugins | - | S3 access key |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Plugins | - | Public URL for presigned storage links |
| `BEHAVIORAL_COHORTS_DATABASE_URL` | Plugins | - | Cohorts database (same Postgres) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Plugins | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Plugins | (secret) | S3 secret key |
| `SESSION_RECORDING_API_REDIS_HOST` | Plugins | - | Redis host |
| `SESSION_RECORDING_API_REDIS_PORT` | Plugins | 6379 | Redis port |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Plugins | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_TIMEOUT_MS` | Plugins | 120000 | S3 timeout for recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Plugins | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Plugins | (secret) | S3 secret key for recordings |
| `PORT` | Web | 8000 | Web server port |
| `SITE_URL` | Web | - | Public URL of this PostHog |
| `REDIS_URL` | Web | - | Redis connection |
| `DEPLOYMENT` | Web | hobby | PostHog self-hosted mode |
| `SECRET_KEY` | Web | (secret) | Django secret key (generated). Don't change it after deploy |
| `WEB_RUN_SH` | Web | # PostHog web on Railway: waits for Postgres and ClickHouse, runs migrations,
# creates the admin from POSTHOG_ADMIN_EMAIL / POSTHOG_ADMIN_PASSWORD on the
# first start (so nobody else can claim the instance) with session replay on,
# then starts the server.
set -eu
cd /code
log() { echo "posthog-setup: $*"; }
python3 - <<'PY'
import os, socket, time
for host, port in ((os.environ["CLICKHOUSE_HOST"], 9000), (os.environ["PGHOST"], 5432)):
    for i in range(300):
        try:
            socket.create_connection((host, port), timeout=3).close()
            print(f"posthog-setup: {host}:{port} is up", flush=True)
            break
        except OSError:
            time.sleep(2)
    else:
        raise SystemExit(f"posthog-setup: {host}:{port} not reachable")
PY
log "preparing the cyclotron_node job queue database"
CYCLOTRON_MIGRATIONS="20260303000001_initial_schema.sql 20260417000001_add_lookup_columns.sql 20260417000002_add_distinct_id_index.sql 20260417000003_add_person_id_index.sql 20260519000001_replace_person_id_with_text.sql 20260519000002_add_person_id_index.sql 20260616000001_add_email_fair_dequeue_columns.sql 20260616000002_add_email_fair_dequeue_index.sql 20260622000001_add_email_fair_dequeue_composite_index.sql 20260622000002_drop_legacy_email_fair_dequeue_index.sql 20260716000001_add_action_reschedule_index.sql 20260731000001_add_null_person_anchor_index.sql 20260813000001_add_cancel_requested_at_column.sql 20260820000001_add_email_priority_fair_dequeue_index.sql 20260821000001_add_conversion_watchers.sql 20261016000001_add_batch_resolver_parent_index.sql 20261103000001_add_email_attachments.sql" python3 - <<'PY'
# The plugin server's job queue lives in its own database (cyclotron_node). PostHog
# applies its SQL migrations with a Rust tool that is not in the web image, so they
# are applied here from the PostHog repository at POSTHOG_REPO_REF.
import os, urllib.request
import psycopg
target = os.environ["CYCLOTRON_NODE_DATABASE_URL"]
dbname = target.rsplit("/", 1)[1].split("?")[0]
with psycopg.connect(os.environ["DATABASE_URL"], autocommit=True) as c:
    if not c.execute("select 1 from pg_database where datname = %s", (dbname,)).fetchone():
        c.execute(f'create database "{dbname}"')
        print(f"posthog-setup: created database {dbname}", flush=True)
ref = os.environ["POSTHOG_REPO_REF"]
with psycopg.connect(target, autocommit=True) as c:
    c.execute("create table if not exists railway_applied_migrations (version text primary key, applied_at timestamptz default now())")
    done = {r[0] for r in c.execute("select version from railway_applied_migrations")}
    for name in os.environ["CYCLOTRON_MIGRATIONS"].split():
        if name in done:
            continue
        url = f"https://raw.githubusercontent.com/PostHog/posthog/{ref}/rust/cyclotron-node-migrations/{name}"
        sql = urllib.request.urlopen(url, timeout=30).read().decode()
        if sql.lstrip().startswith("-- no-transaction"):
            c.execute(sql)
        else:
            with c.transaction():
                c.execute(sql)
        c.execute("insert into railway_applied_migrations (version) values (%s)", (name,))
        print(f"posthog-setup: applied {name}", flush=True)
PY
log "running migrations"
./bin/migrate
python3 - <<'PY'
# The squashed initial migration (2026-09) dropped the database default that migration
# 1013 set on posthog_eventdefinition.enforcement_mode. property-defs-rs inserts without
# that column, so on a fresh install every event definition write fails with a NOT NULL
# error and the events list stays empty. Restore the default (idempotent).
import os, psycopg
with psycopg.connect(os.environ["DATABASE_URL"], autocommit=True) as c:
    c.execute("ALTER TABLE posthog_eventdefinition ALTER COLUMN enforcement_mode SET DEFAULT 'allow'")
print("posthog-setup: event definition defaults checked", flush=True)
PY
log "checking admin account"
python manage.py shell <<'PY'
import os
from posthog.models import User
email = os.environ["POSTHOG_ADMIN_EMAIL"].strip().lower()
if User.objects.exists():
    print("posthog-setup: users exist, admin setup skipped", flush=True)
else:
    org, team, user = User.objects.bootstrap(
        organization_name=os.environ.get("POSTHOG_ORGANIZATION_NAME") or "PostHog",
        email=email,
        password=os.environ["POSTHOG_ADMIN_PASSWORD"],
        first_name=os.environ.get("POSTHOG_ADMIN_NAME") or "Admin",
        is_staff=True,
        is_email_verified=True,
    )
    # Session replay is off for new projects by default; turn it on so recordings
    # from posthog-js are stored without an extra settings step.
    team.session_recording_opt_in = True
    team.save(update_fields=["session_recording_opt_in"])
    print(f"posthog-setup: admin {email} created (organization {org.name}, project api key {team.api_token})", flush=True)
PY
log "starting web server"
exec ./bin/docker-server
 | Start script: wait, migrate, create admin, serve |
| `CDP_API_URL` | Web | - | Plugin server API |
| `KAFKA_HOSTS` | Web | - | Kafka (Redpanda) broker |
| `DATABASE_URL` | Web | - | Postgres connection |
| `GRANIAN_HOST` | Web | :: | Listen on IPv4 and IPv6 |
| `TEMPORAL_HOST` | Web | - | Temporal server |
| `PERSONHOG_ADDR` | Web | - | PersonHog router |
| `CLICKHOUSE_HOST` | Web | - | ClickHouse private host |
| `GRANIAN_WORKERS` | Web | 2 | Web server worker processes |
| `IS_BEHIND_PROXY` | Web | true | Requests come through the PostHog proxy |
| `LIVESTREAM_HOST` | Web | - | Live events stream |
| `OPT_OUT_CAPTURE` | Web | false | Set to true to stop sending anonymous usage stats to PostHog Inc. |
| `POSTHOG_REPO_REF` | Web | 1a3b1f82566f2fa562aaf96c7e394239cab61ba9 | PostHog commit of the Web image; job queue migrations are read from it |
| `CLICKHOUSE_SECURE` | Web | false | Plain connection on the private network |
| `CLICKHOUSE_VERIFY` | Web | false | No TLS verification on the private network |
| `OTEL_SDK_DISABLED` | Web | true | No OpenTelemetry export |
| `PERSONHOG_ENABLED` | Web | true | Read persons through PersonHog |
| `RECORDING_API_URL` | Web | - | Recording API |
| `POSTHOG_ADMIN_NAME` | Web | Admin | First name of the admin account |
| `CLICKHOUSE_API_USER` | Web | (secret) | ClickHouse user for API queries (PostHog default) |
| `CLICKHOUSE_APP_USER` | Web | (secret) | ClickHouse user for app queries (PostHog default) |
| `CLICKHOUSE_DATABASE` | Web | posthog | ClickHouse database |
| `INTERNAL_API_SECRET` | Web | (secret) | Secret for internal service calls |
| `POSTHOG_ADMIN_EMAIL` | Web | - | Email of the admin account, created on first start. You log in with it |
| `API_QUERIES_PER_TEAM` | Web | {"1": 100} | Concurrent query limit for the first project |
| `ENCRYPTION_SALT_KEYS` | Web | - | Encryption salt for stored secrets (generated). Don't change it after deploy |
| `PERSONS_DB_READER_URL` | Web | - | Persons database (same Postgres) |
| `PERSONS_DB_WRITER_URL` | Web | - | Persons database (same Postgres) |
| `OBJECT_STORAGE_ENABLED` | Web | true | Store exports and uploads in S3 storage |
| `POSTHOG_ADMIN_PASSWORD` | Web | (secret) | Admin password (generated). Read it here after deploy |
| `CLICKHOUSE_API_PASSWORD` | Web | (secret) | ClickHouse API user password (PostHog default; ClickHouse is private) |
| `CLICKHOUSE_APP_PASSWORD` | Web | (secret) | ClickHouse app user password (PostHog default; ClickHouse is private) |
| `OBJECT_STORAGE_ENDPOINT` | Web | - | S3 storage endpoint (private) |
| `RECORDING_API_JWT_SECRET` | Web | (secret) | Recording API token secret (generated) |
| `FEATURE_FLAGS_SERVICE_URL` | Web | - | Feature flags service |
| `POSTHOG_ORGANIZATION_NAME` | Web | PostHog | Name of the organization created with the admin |
| `CYCLOTRON_NODE_DATABASE_URL` | Web | - | Plugin server job queue database, created on start |
| `DISABLE_SECURE_SSL_REDIRECT` | Web | true | TLS ends at Railway's edge |
| `CLICKHOUSE_LOGS_CLUSTER_HOST` | Web | - | ClickHouse host for logs queries |
| `OBJECT_STORAGE_ACCESS_KEY_ID` | Web | - | S3 access key |
| `CLICKHOUSE_LOGS_CLUSTER_SECURE` | Web | false | Plain connection on the private network |
| `OBJECT_STORAGE_PUBLIC_ENDPOINT` | Web | - | Public URL for presigned storage links |
| `TEMPORAL_USE_SINGLE_TASK_QUEUE` | Web | true | One Temporal task queue (self-hosted) |
| `OBJECT_STORAGE_FORCE_PATH_STYLE` | Web | true | Path-style S3 URLs |
| `OBJECT_STORAGE_SECRET_ACCESS_KEY` | Web | (secret) | S3 secret key |
| `SESSION_RECORDING_V2_S3_ENDPOINT` | Web | - | S3 endpoint for session recordings |
| `SESSION_RECORDING_V2_S3_ACCESS_KEY_ID` | Web | - | S3 access key for recordings |
| `SESSION_RECORDING_V2_S3_SECRET_ACCESS_KEY` | Web | (secret) | S3 secret key for recordings |
| `RUST_LOG` | PersonHog Replica | info | Log level |
| `GRPC_ADDRESS` | PersonHog Replica | [::]:50051 | Listen address |
| `PRIMARY_DATABASE_URL` | PersonHog Replica | - | Postgres (persons tables) |

## Configuration

- **Start command:** `/bin/sh -c 'printenv STORAGE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found; mkdir -p /data/data /data/datalog; chown -R zookeeper:zookeeper /data; exec /docker-entrypoint.sh zkServer.sh start-foreground'`
- **Start command:** `/bin/sh -c 'printenv PROXY_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh'`
- **Healthcheck:** `/proxy-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'printenv NODE_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh'`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `./bin/docker-worker-celery --with-scheduler`
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found; exec redis-server --dir /data --appendonly yes --maxmemory 512mb --maxmemory-policy allkeys-lru'`
- **Start command:** `/bin/bash -c 'printenv CLICKHOUSE_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh'`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c 'printenv KAFKA_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh'`
- **Volume:** `/var/lib/redpanda/data`
- **Start command:** `./bin/temporal-django-worker`
- **Start command:** `/bin/sh -c 'mkdir -p /configs && printenv LIVESTREAM_CONFIG > /configs/configs.yml && exec /livestream'`
- **Start command:** `/bin/sh -c 'printenv WEB_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh'`
- **Healthcheck:** `/_health`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/posthog)
