# Deploy Sentry 26.11 (self-hosted, errors) on Railway

Self-hosted Sentry error tracking: Relay, Snuba, ClickHouse, Kafka

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sentry-2610-self-hosted-errors)

## About

Sentry is the open-source error tracking platform used by millions of developers. It groups crashes and exceptions from your apps into issues, with stack traces, breadcrumbs, release and environment tags, and alerts. Its SDKs cover JavaScript, Python, Go, Java, Ruby, PHP, .NET, mobile and more. This template runs Sentry's official self-hosted release in its errors-only mode.

Self-hosted Sentry is a stack of about 20 containers: the Django web app, Relay (which receives events), Kafka, Snuba (Sentry's query service) with several consumers, ClickHouse, Postgres, Redis, Taskbroker and background workers. The official install is a docker-compose script that needs bind-mounted config files, a generated Relay keypair and a setup wizard. None of that maps to Railway directly, and the first visitor to an unfinished install can create the admin account.

This template groups the stack into 9 Railway services. The Sentry web app, its consumers and task workers share one service, and the Snuba query API and its consumers share another. All config is generated from variables. On first start the database and ClickHouse are migrated, Kafka topics are created and your admin account is created from a generated password, with public sign-up turned off. Relay creates its own credentials and registers over the private network, so nothing has to be copied by hand.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Taskbroker | `ghcr.io/getsentry/taskbroker:26.11.0` | Database |
| Snuba | `ghcr.io/getsentry/snuba:26.11.0` | Worker |
| Redis | `redis:8.12` | Database |
| Relay | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/sentry/relay) | Worker |
| Sentry | `ghcr.io/getsentry/sentry:26.11.0` | Database |
| Gateway | `nginx:1.31.8-alpine` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Kafka | `apache/kafka:4.4.0` | Database |
| ClickHouse | `clickhouse/clickhouse-server:26.8` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TASKBROKER_RUN_SH` | Taskbroker | # Taskbroker on Railway: Sentry's task queue (reads Kafka, serves task workers
# over gRPC on port 50051). The config comes from TASKBROKER_CONFIG_YML.
# Taskbroker exits cleanly while the Kafka topics Sentry creates on first start
# don't exist yet, so it is retried until they do.
mkdir -p /opt/sqlite /tmp/taskbroker
printenv TASKBROKER_CONFIG_YML > /tmp/taskbroker/config.yml
while true; do
  /opt/taskbroker -c /tmp/taskbroker/config.yml
  echo "taskbroker: exited (Kafka topics not created yet?), retrying in 10s"
  sleep 10
done
 | Start script: writes the config, retries until Sentry has created the Kafka topics |
| `TASKBROKER_DB_PATH` | Taskbroker | /opt/sqlite/taskbroker-activations.sqlite | Queue database on the volume |
| `TASKBROKER_CONFIG_YML` | Taskbroker | # Taskbroker settings (from getsentry/self-hosted taskbroker/config.yml).
# Listen on IPv6 and IPv4 (Railway's private network is IPv6).
grpc_addr: "[::]"
kafka_session_timeout_ms: 60000

kafka_deadletter_topic: taskworker-dlq
kafka_retry_topic: taskworker

kafka_topics:
  taskworker:
    cluster: default
    consumer_group: taskworker
  taskworker-dlq:
    cluster: default
    consumer_group: taskworker
    produce_only: true
  events-subscription-results:
    cluster: default
    consumer_group: query-subscription-consumer
    raw:
      namespace: snuba.subscriptions.events.raw
      application: sentry
      taskname: sentry.snuba.query_subscriptions.run.process_events_subscription_from_kafka
      processing_deadline_duration: 60
 | Taskbroker topics (from getsentry/self-hosted) |
| `TASKBROKER_KAFKA_CLUSTERS__DEFAULT__ADDRESS` | Taskbroker | - | Kafka broker (private network) |
| `REDIS_HOST` | Snuba | - | Redis host (private network) |
| `REDIS_PORT` | Snuba | 6379 | Redis port |
| `SNUBA_RUN_PY` | Snuba | # Snuba on Railway: Sentry's query API plus the errors-only consumers that
# write events from Kafka into ClickHouse, in one container. Written in Python
# because the Snuba image has no shell.
#   1. settings file: self-hosted defaults, API on IPv6 + IPv4,
#   2. wait for ClickHouse, Kafka and Redis,
#   3. `snuba bootstrap --force`: Kafka topics and ClickHouse migrations,
#   4. run the API and consumers; if one exits, stop all so Railway restarts.
import os, signal, socket, subprocess, sys, threading, time

def log(msg):
    print("snuba-setup: " + msg, flush=True)

with open("/tmp/snuba_settings.py", "w") as f:
    f.write("from snuba.settings.settings_self_hosted import *  # noqa\nHOST = '::'\n")
os.environ["SNUBA_SETTINGS"] = "/tmp/snuba_settings.py"
E = os.environ

def wait_tcp(host, port, name):
    for i in range(180):
        try:
            socket.create_connection((host, int(port)), 3).close()
            return
        except OSError:
            if i % 10 == 0:
                log(f"waiting for {name} ({host}:{port})")
            time.sleep(5)
    log(f"{name} ({host}:{port}) not reachable"); sys.exit(1)

broker = E["DEFAULT_BROKERS"]
wait_tcp(E["CLICKHOUSE_HOST"], E.get("CLICKHOUSE_HTTP_PORT", "8123"), "ClickHouse")
wait_tcp(broker.rsplit(":", 1)[0], broker.rsplit(":", 1)[1], "Kafka")
wait_tcp(E["REDIS_HOST"], E.get("REDIS_PORT", "6379"), "Redis")

log("bootstrapping (Kafka topics, ClickHouse migrations)")
for attempt in range(10):
    if subprocess.call(["snuba", "bootstrap", "--force"]) == 0:
        break
    log("bootstrap failed, retrying in 15s"); time.sleep(15)
else:
    log("bootstrap failed"); sys.exit(1)

mp = ["--max-poll-interval-ms", E.get("SENTRY_KAFKA_MAX_POLL_INTERVAL_MS", "300000")]
rc = ["rust-consumer", "--max-batch-time-ms", "750", "--no-strict-offset-reset"]
CMDS = {
    "api": ["api"],
    "errors": rc + ["--storage", "errors", "--consumer-group", "snuba-consumers", "--auto-offset-reset=latest"] + mp,
    "outcomes": rc + ["--storage", "outcomes_raw", "--consumer-group", "snuba-consumers", "--auto-offset-reset=earliest"] + mp,
    "outcomes-billing": rc + ["--storage", "outcomes_raw", "--consumer-group", "snuba-consumers", "--auto-offset-reset=earliest",
                              "--raw-events-topic", "outcomes-billing"] + mp,
    "group-attributes": rc + ["--storage", "group_attributes", "--consumer-group", "snuba-group-attributes-consumers",
                              "--auto-offset-reset=latest"] + mp,
    "replacer": ["replacer", "--storage", "errors", "--auto-offset-reset=latest", "--no-strict-offset-reset"] + mp,
    "subscriptions": ["subscriptions-scheduler-executor", "--dataset", "events", "--entity", "events",
                      "--auto-offset-reset=latest", "--no-strict-offset-reset",
                      "--consumer-group=snuba-events-subscriptions-consumers",
                      "--followed-consumer-group=snuba-consumers", "--schedule-ttl=60", "--stale-threshold-seconds=900"],
}

def pump(name, proc):
    for line in proc.stdout:
        sys.stdout.write(f"[{name}] {line.decode(errors='replace')}")
        sys.stdout.flush()

procs = {}
for name, args in CMDS.items():
    p = subprocess.Popen(["snuba"] + args, stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
    procs[name] = p
    threading.Thread(target=pump, args=(name, p), daemon=True).start()
    log(f"started {name}")

def stop(*_):
    for p in procs.values():
        if p.poll() is None:
            p.terminate()
    time.sleep(5)
    sys.exit(0)
signal.signal(signal.SIGTERM, stop)
signal.signal(signal.SIGINT, stop)

while True:
    for name, p in procs.items():
        if p.poll() is not None:
            log(f"{name} exited with {p.returncode}, stopping the others so Railway restarts the service")
            for q in procs.values():
                if q.poll() is None:
                    q.terminate()
            time.sleep(5)
            sys.exit(1)
    time.sleep(2)
 | Start script (Python; the Snuba image has no shell): migrations, then the query API and the errors consumers |
| `REDIS_PASSWORD` | Snuba | (secret) | Redis password |
| `SNUBA_SETTINGS` | Snuba | self_hosted | Snuba settings profile (the start script extends it) |
| `CLICKHOUSE_HOST` | Snuba | - | ClickHouse host (private network) |
| `CLICKHOUSE_USER` | Snuba | (secret) | ClickHouse user |
| `DEFAULT_BROKERS` | Snuba | - | Kafka broker (private network) |
| `CLICKHOUSE_PASSWORD` | Snuba | (secret) | ClickHouse password |
| `CLICKHOUSE_HTTP_PORT` | Snuba | 8123 | ClickHouse HTTP port |
| `CLICKHOUSE_TRACE_USER` | Snuba | (secret) | ClickHouse user for query tracing |
| `CLICKHOUSE_READONLY_USER` | Snuba | (secret) | ClickHouse user for read-only queries |
| `CLICKHOUSE_TRACE_PASSWORD` | Snuba | (secret) | Its password |
| `SENTRY_EVENT_RETENTION_DAYS` | Snuba | 90 | Days events are kept in ClickHouse; keep it equal to the Sentry service's value |
| `CLICKHOUSE_READONLY_PASSWORD` | Snuba | (secret) | Its password |
| `REDIS_PORT` | Redis | 6379 | Redis port (private network) |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `REDIS_HOST` | Relay | - | Redis host (private network) |
| `REDIS_PORT` | Relay | 6379 | Redis port |
| `SENTRY_HOST` | Relay | - | Sentry web host (private network); Relay registers here |
| `RELAY_RUN_SH` | Relay | # Relay on Railway: receives events from SDKs (through the gateway) and
# forwards them to Kafka. Runs under busybox (the Relay image has no shell).
# A new Relay keypair is generated on every start; Sentry trusts Relays that
# connect over the private network, so nothing has to be copied by hand.
B=/bin/busybox
CONF=/tmp/relay
$B mkdir -p "$CONF"
$B printenv RELAY_CONFIG_YML > "$CONF/config.yml"
/bin/relay credentials generate --config "$CONF" --overwrite >/dev/null || exit 1
for hp in "$REDIS_HOST:$REDIS_PORT" "$KAFKA_BROKERS" "$SENTRY_HOST:9000"; do
  i=0
  until $B nc -z -w 3 "${hp%:*}" "${hp##*:}" 2>/dev/null; do
    i=$((i + 1)); [ "$i" -gt 360 ] && { echo "relay: $hp not reachable"; exit 1; }
    [ $((i % 12)) -eq 1 ] && echo "relay: waiting for $hp"
    $B sleep 5
  done
done
echo "relay: credentials generated, starting"
exec /bin/relay run --config "$CONF"
 | Start script: writes the config, generates Relay credentials, waits for Redis, Kafka and Sentry |
| `KAFKA_BROKERS` | Relay | - | Kafka broker (private network) |
| `RELAY_REDIS_URL` | Relay | - | Redis URL for Relay's rate limits and project configs |
| `RELAY_CONFIG_YML` | Relay | # Relay config. Upstream (Sentry), Kafka and Redis addresses come from the
# RELAY_UPSTREAM_URL, RELAY_KAFKA_BROKER_URL and RELAY_REDIS_URL variables.
relay:
  host: "::"
  port: 3000
logging:
  level: WARN
processing:
  enabled: true
  kafka_config:
    - {name: "message.max.bytes", value: 50000000}
health:
  max_memory_percent: 1.0
spool:
  envelopes:
    path: "/tmp/relay-spool-envelopes"
    max_backpressure_memory_percent: 1.0
 | Relay config (config.yml); addresses come from the RELAY_* variables |
| `RELAY_UPSTREAM_URL` | Relay | - | Sentry web app Relay forwards to (private network) |
| `RELAY_KAFKA_BROKER_URL` | Relay | - | Kafka broker Relay writes events to |
| `SNUBA` | Sentry | - | Snuba query API (private network) |
| `REDIS_HOST` | Sentry | - | Redis host (private network) |
| `REDIS_PORT` | Sentry | 6379 | Redis port |
| `KAFKA_BROKERS` | Sentry | - | Kafka broker (private network) |
| `SENTRY_RUN_SH` | Sentry | #!/bin/bash
# Sentry on Railway: web UI plus the errors-only background processes in one
# container (they share the /data volume for uploaded files).
#   1. write the config from SENTRY_CONF_PY,
#   2. wait for Postgres, Redis, Kafka and Snuba (Snuba creates its tables first),
#   3. migrate the database and create Kafka topics,
#   4. create the admin user once,
#   5. run web, consumers, task worker and scheduler; if one exits, restart all.
set -uo pipefail
log() { echo "sentry-setup: $*"; }
export SENTRY_CONF=/tmp/sentry
mkdir -p "$SENTRY_CONF" /data/files /data/dsym-cache /data/releasefile-cache
printenv SENTRY_CONF_PY > "$SENTRY_CONF/sentry.conf.py"
printf '{}\n' > "$SENTRY_CONF/config.yml"

wait_tcp() { # host port name
  local i=0
  until python3 -c "import socket,sys; socket.create_connection((sys.argv[1], int(sys.argv[2])), 3).close()" "$1" "$2" 2>/dev/null; do
    i=$((i + 1)); [ "$i" -gt 180 ] && { log "$3 ($1:$2) not reachable"; exit 1; }
    [ $((i % 10)) -eq 1 ] && log "waiting for $3 ($1:$2)"
    sleep 5
  done
}
wait_tcp "$PGHOST" "$PGPORT" Postgres
wait_tcp "$REDIS_HOST" "$REDIS_PORT" Redis
wait_tcp "${KAFKA_BROKERS%:*}" "${KAFKA_BROKERS##*:}" Kafka
i=0
until python3 -c "import urllib.request,sys; urllib.request.urlopen(sys.argv[1] + '/health', timeout=5)" "$SNUBA" 2>/dev/null; do
  i=$((i + 1)); [ "$i" -gt 240 ] && { log "Snuba ($SNUBA) not ready"; exit 1; }
  [ $((i % 10)) -eq 1 ] && log "waiting for Snuba ($SNUBA)"
  sleep 5
done

log "migrating database and creating Kafka topics"
sentry upgrade --noinput --create-kafka-topics || { log "sentry upgrade failed"; exit 1; }

if [ -n "${SENTRY_ADMIN_EMAIL:-}" ] && [ -n "${SENTRY_ADMIN_PASSWORD:-}" ]; then
  out=$(sentry createuser --email "$SENTRY_ADMIN_EMAIL" --password "$SENTRY_ADMIN_PASSWORD" --superuser --no-input 2>&1)
  rc=$?
  # An existing user is left alone (createuser prints "exists" and changes nothing),
  # so a password changed in Sentry survives redeploys.
  if echo "$out" | grep -qi "exists"; then log "admin $SENTRY_ADMIN_EMAIL already exists"
  elif [ $rc -eq 0 ]; then log "admin $SENTRY_ADMIN_EMAIL created"
  else echo "$out" | tail -5; log "could not create the admin"; fi
fi

TB="${TASKBROKER_HOST}:50051"
MP="--max-poll-interval-ms ${SENTRY_KAFKA_MAX_POLL_INTERVAL_MS:-300000}"
declare -A CMDS=(
  [web]="sentry run web"
  [events]="sentry run consumer ingest-events --consumer-group ingest-consumer --auto-offset-reset=earliest --no-strict-offset-reset $MP"
  [attachments]="sentry run consumer ingest-attachments --consumer-group ingest-consumer --auto-offset-reset=earliest --no-strict-offset-reset $MP"
  [postprocess]="sentry run consumer post-process-forwarder-errors --auto-offset-reset=earliest --no-strict-offset-reset --consumer-group post-process-forwarder --synchronize-commit-log-topic=snuba-commit-log --synchronize-commit-group=snuba-consumers $MP"
  [taskworker]="sentry run taskworker --concurrency=${SENTRY_TASKWORKER_CONCURRENCY:-2} --rpc-host=$TB --max-child-task-count=10000"
  [scheduler]="sentry run taskworker-scheduler"
  [cleanup]="bash -c 'while sleep 86400; do sentry cleanup --days ${SENTRY_EVENT_RETENTION_DAYS:-90}; done'"
)
PIDS=()
for name in "${!CMDS[@]}"; do
  bash -c "${CMDS[$name]} 2>&1 | sed -u 's/^/[$name] /'" &
  PIDS+=($!)
  log "started $name"
done
trap 'kill "${PIDS[@]}" 2>/dev/null; exit 0' TERM INT
wait -n
log "a process exited, stopping the others so Railway restarts the service"
kill "${PIDS[@]}" 2>/dev/null
sleep 5
exit 1
 | Start script: migrations, admin user, then web, consumers and task workers |
| `REDIS_PASSWORD` | Sentry | (secret) | Redis password |
| `SENTRY_CONF_PY` | Sentry | # Sentry settings for Railway (errors-only self-hosted setup).
# Based on getsentry/self-hosted sentry.conf.example.py; every address and
# secret comes from environment variables set by the Railway template.
from sentry.conf.server import *  # NOQA

import os

env = os.environ.get

# Relays on Railway's private network are trusted (they register directly
# with this service, never through the public gateway, which blocks
# /api/0/relays/). Railway's private network uses IPv6 ULA addresses.
INTERNAL_SYSTEM_IPS = tuple(
    x.strip() for x in env("SENTRY_INTERNAL_IPS", "fc00::/7").split(",") if x.strip()
)
# The gateway sets X-Forwarded-For to the real client address.
SENTRY_USE_X_FORWARDED_FOR = True

# Railway serves the public domain over HTTPS and the gateway forwards
# X-Forwarded-Proto: https, so cookies are secure and CSRF checks accept it.
SECURE_PROXY_SSL_HEADER = ("HTTP_X_FORWARDED_PROTO", "https")
USE_X_FORWARDED_HOST = True
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
SOCIAL_AUTH_REDIRECT_IS_HTTPS = True
if env("SENTRY_URL_PREFIX"):
    CSRF_TRUSTED_ORIGINS = [env("SENTRY_URL_PREFIX").rstrip("/")]

DATABASES = {
    "default": {
        "ENGINE": "sentry.db.postgres",
        "NAME": env("PGDATABASE", "sentry"),
        "USER": env("PGUSER", "postgres"),
        "PASSWORD": env("PGPASSWORD", ""),
        "HOST": env("PGHOST", "postgres"),
        "PORT": env("PGPORT", "5432"),
    }
}

SENTRY_SINGLE_ORGANIZATION = True
SENTRY_SELF_HOSTED_ERRORS_ONLY = True
SENTRY_AIR_GAP = False
SENTRY_BEACON = env("SENTRY_BEACON", "false").lower() in ("1", "true")

SENTRY_OPTIONS["system.event-retention-days"] = int(env("SENTRY_EVENT_RETENTION_DAYS", "90"))
SENTRY_OPTIONS["system.secret-key"] = env("SENTRY_SYSTEM_SECRET_KEY", "")
SENTRY_OPTIONS["system.url-prefix"] = env("SENTRY_URL_PREFIX", "")
SENTRY_OPTIONS["system.internal-url-prefix"] = "http://[::1]:9000"
if env("SENTRY_ADMIN_EMAIL"):
    SENTRY_OPTIONS["system.admin-email"] = env("SENTRY_ADMIN_EMAIL")

# No public sign-up: the admin is created on first start, others are invited.
SENTRY_FEATURES["auth:register"] = False
SENTRY_OPTIONS["auth.allow-registration"] = False

# Events are stored in Postgres (nodestore), files on the Sentry volume.
SENTRY_NODESTORE = "sentry.nodestore.django.DjangoNodeStorage"
SENTRY_OPTIONS["filestore.backend"] = "filesystem"
SENTRY_OPTIONS["filestore.options"] = {"location": "/data/files"}
SENTRY_OPTIONS["dsym.cache-path"] = "/data/dsym-cache"
SENTRY_OPTIONS["releasefile.cache-path"] = "/data/releasefile-cache"
SENTRY_OPTIONS["symbolicator.enabled"] = False

_redis = {"host": env("REDIS_HOST", "redis"), "port": env("REDIS_PORT", "6379"), "db": "0"}
if env("REDIS_PASSWORD"):
    _redis["password"] = env("REDIS_PASSWORD")
SENTRY_OPTIONS["redis.clusters"] = {"default": {"hosts": {0: _redis}}}

_redis_url = "redis://%s%s:%s/2" % (
    (":%s@" % env("REDIS_PASSWORD")) if env("REDIS_PASSWORD") else "",
    env("REDIS_HOST", "redis"),
    env("REDIS_PORT", "6379"),
)
CACHES = {
    "default": {
        "BACKEND": "django.core.cache.backends.redis.RedisCache",
        "LOCATION": _redis_url,
        "TIMEOUT": 3600,
    }
}
SENTRY_CACHE = "sentry.cache.redis.RedisCache"

DEFAULT_KAFKA_OPTIONS = {
    "bootstrap.servers": env("KAFKA_BROKERS", "kafka:9092"),
    "message.max.bytes": 50000000,
    "socket.timeout.ms": 1000,
}
SENTRY_EVENTSTREAM = "sentry.eventstream.kafka.KafkaEventStream"
SENTRY_EVENTSTREAM_OPTIONS = {"producer_configuration": DEFAULT_KAFKA_OPTIONS}
KAFKA_CLUSTERS["default"] = DEFAULT_KAFKA_OPTIONS

SENTRY_RATELIMITER = "sentry.ratelimits.redis.RedisRateLimiter"
SENTRY_BUFFER = "sentry.buffer.redis.RedisBuffer"
SENTRY_QUOTAS = "sentry.quotas.redis.RedisQuota"
SENTRY_TSDB = "sentry.tsdb.redissnuba.RedisSnubaTSDB"
SENTRY_SEARCH = "sentry.search.snuba.EventsDatasetSnubaSearchBackend"
SENTRY_SEARCH_OPTIONS = {}
SENTRY_TAGSTORE_OPTIONS = {}
SENTRY_DIGESTS = "sentry.digests.backends.redis.RedisBackend"

# Web server (Granian): listens on IPv6 and IPv4 so the gateway and Relay
# reach it over Railway's private network.
SENTRY_WEB_HOST = "::"
SENTRY_WEB_PORT = 9000
SENTRY_WEB_OPTIONS = {
    "workers": int(env("SENTRY_WEB_WORKERS", "2")),
    "threads": 4,
    "disable-logging": True,
    "reload-on-rss": 600,
    "max-worker-lifetime": 86400,
}

# Mail: off until SENTRY_MAIL_HOST is set (Sentry > Admin > Mail shows it).
if env("SENTRY_MAIL_HOST"):
    SENTRY_OPTIONS["mail.backend"] = "smtp"
    SENTRY_OPTIONS["mail.host"] = env("SENTRY_MAIL_HOST")
    SENTRY_OPTIONS["mail.port"] = int(env("SENTRY_MAIL_PORT", "587"))
    SENTRY_OPTIONS["mail.username"] = env("SENTRY_MAIL_USERNAME", "")
    SENTRY_OPTIONS["mail.password"] = env("SENTRY_MAIL_PASSWORD", "")
    SENTRY_OPTIONS["mail.use-tls"] = env("SENTRY_MAIL_USE_TLS", "true").lower() in ("1", "true")
    SENTRY_OPTIONS["mail.from"] = env("SENTRY_MAIL_FROM", "sentry@localhost")
else:
    SENTRY_OPTIONS["mail.backend"] = "dummy"

SENTRY_FEATURES["projects:sample-events"] = False
SENTRY_FEATURES.update(
    {
        feature: True
        for feature in (
            "organizations:discover",
            "organizations:global-views",
            "organizations:issue-views",
            "organizations:integrations-issue-basic",
            "organizations:integrations-issue-sync",
            "organizations:invite-members",
            "organizations:sso-basic",
            "organizations:sso-saml2",
            "organizations:advanced-search",
            "organizations:issue-platform",
            "organizations:workflow-engine-ui",
            "organizations:workflow-engine-rule-serializers",
            "projects:custom-inbound-filters",
            "projects:data-forwarding",
            "projects:discard-groups",
            "projects:plugins",
            "projects:rate-limits",
            "projects:servicehooks",
        )
    }
)

CSP_REPORT_ONLY = True
JS_SDK_LOADER_DEFAULT_SDK_URL = "https://browser.sentry-cdn.com/%s/bundle%s.min.js"
 | Sentry settings file (sentry.conf.py); addresses and secrets come from the variables above |
| `TASKBROKER_HOST` | Sentry | - | Taskbroker host (private network) |
| `SENTRY_MAIL_FROM` | Sentry | - | Sender address, e.g. sentry@example.com |
| `SENTRY_MAIL_HOST` | Sentry | - | SMTP host for invites and alerts. Empty: email is off |
| `SENTRY_MAIL_PORT` | Sentry | 587 | SMTP port |
| `SENTRY_URL_PREFIX` | Sentry | - | Public URL of Sentry, used in DSNs and links. Change it when you add a custom domain to the Gateway |
| `SENTRY_ADMIN_EMAIL` | Sentry | admin@example.com | Email of the admin account created on first start (you log in with it) |
| `SENTRY_WEB_WORKERS` | Sentry | 2 | Web server processes |
| `SENTRY_INTERNAL_IPS` | Sentry | fc00::/7 | Networks whose Relays Sentry trusts (Railway's private network) |
| `SENTRY_MAIL_PASSWORD` | Sentry | (secret) | SMTP password |
| `SENTRY_MAIL_USERNAME` | Sentry | (secret) | SMTP user |
| `SENTRY_ADMIN_PASSWORD` | Sentry | (secret) | Password of the admin account (generated; used on first start, change it in Sentry afterwards) |
| `SENTRY_SYSTEM_SECRET_KEY` | Sentry | (secret) | Signs sessions and tokens (generated). Don't change it after the first start |
| `SENTRY_EVENT_RETENTION_DAYS` | Sentry | 90 | Days events are kept; a daily cleanup deletes older ones |
| `SENTRY_TASKWORKER_CONCURRENCY` | Sentry | 2 | Parallel background task processes (more = faster alerts, more memory) |
| `PORT` | Gateway | 8080 | Port the public domain routes to |
| `NGINX_CONF` | Gateway | user nginx;
worker_processes auto;
error_log /dev/stderr warn;
pid /var/run/nginx.pid;

events {
	worker_connections 1024;
}

http {
	include /etc/nginx/mime.types;
	default_type application/octet-stream;
	access_log off;

	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	reset_timedout_connection on;
	keepalive_timeout 75s;
	gzip off;
	server_tokens off;
	client_body_buffer_size 64k;
	client_max_body_size 100m;

	proxy_http_version 1.1;
	proxy_redirect off;
	proxy_buffer_size 128k;
	proxy_buffers 4 256k;
	proxy_busy_buffers_size 256k;

	# Railway's edge proxy appends the client address last in X-Forwarded-For.
	set_real_ip_from 0.0.0.0/0;
	set_real_ip_from ::/0;
	real_ip_header X-Forwarded-For;
	real_ip_recursive off;

	resolver __RESOLVER__ valid=10s ipv6=on;
	resolver_timeout 5s;

	proxy_set_header Connection '';
	proxy_set_header Host $host;
	proxy_set_header X-Forwarded-For $remote_addr;
	proxy_set_header X-Forwarded-Proto https;
	proxy_set_header X-Request-Id $request_id;
	proxy_read_timeout 90s;
	proxy_send_timeout 30s;

	server {
		listen __PORT__;
		listen [::]:__PORT__;

		set $relay http://__RELAY__:3000;
		set $sentry http://__SENTRY__:9000;

		location = /healthz {
			access_log off;
			return 200 "ok\n";
		}
		# Relay registration stays on the private network.
		location ^~ /api/0/relays/ {
			return 404;
		}
		location /api/store/ {
			proxy_pass $relay;
		}
		location ~ ^/api/[1-9]\d*/ {
			proxy_pass $relay;
		}
		location /_assets/ {
			rewrite ^/_assets/(.*)$ /_static/dist/sentry/$1 break;
			proxy_pass $sentry;
			proxy_hide_header Content-Disposition;
		}
		location / {
			proxy_pass $sentry;
		}
	}
}
 | nginx config: SDK uploads to Relay, everything else to Sentry |
| `RELAY_HOST` | Gateway | - | Relay host (private network) |
| `SENTRY_HOST` | Gateway | - | Sentry web host (private network) |
| `NGINX_RUN_SH` | Gateway | # Gateway (nginx) on Railway: the only public service. SDK event uploads go to
# Relay, everything else to the Sentry web app. Upstream names are resolved
# through Railway's private DNS at request time, so redeploys that change a
# service's address keep working.
set -eu
NS=$(awk '/^nameserver/ {print $2; exit}' /etc/resolv.conf)
case "$NS" in *:*) NS="[$NS]" ;; esac
printenv NGINX_CONF \
  | sed -e "s|__RESOLVER__|$NS|g" -e "s|__PORT__|${PORT:-8080}|g" \
        -e "s|__SENTRY__|${SENTRY_HOST}|g" -e "s|__RELAY__|${RELAY_HOST}|g" \
  > /etc/nginx/nginx.conf
nginx -t
exec nginx -g 'daemon off;'
 | Start script: fills in the private DNS resolver and hosts, starts nginx |
| `POSTGRES_DB` | Postgres | sentry | Database name (Sentry's users, projects, issues and event payloads) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `KAFKA_RUN_SH` | Kafka | #!/bin/bash
# Apache Kafka for Sentry on Railway: one KRaft node (broker + controller),
# plaintext on the private network only (port 9092). Topics are created by
# Sentry and Snuba on their first start.
set -euo pipefail
K=/opt/kafka
DATA="${KAFKA_DATA_DIR:-/var/lib/kafka/data}"
CONF=/tmp/server.properties
mkdir -p "$DATA"
if [ ! -w "$DATA" ]; then echo "kafka: $DATA is not writable (run as root with RAILWAY_RUN_UID=0)"; exit 1; fi

cat > "$CONF" <<PROPS
process.roles=broker,controller
node.id=1
controller.quorum.voters=1@localhost:9093
controller.listener.names=CONTROLLER
inter.broker.listener.name=INTERNAL
listeners=INTERNAL://[::]:9092,CONTROLLER://localhost:9093
advertised.listeners=INTERNAL://${RAILWAY_PRIVATE_DOMAIN:-localhost}:9092
listener.security.protocol.map=INTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT
log.dirs=$DATA
num.partitions=1
default.replication.factor=1
min.insync.replicas=1
offsets.topic.replication.factor=1
offsets.topic.num.partitions=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1
share.coordinator.state.topic.replication.factor=1
share.coordinator.state.topic.min.isr=1
group.initial.rebalance.delay.ms=0
auto.create.topics.enable=true
message.max.bytes=50000000
replica.fetch.max.bytes=50000000
log.retention.hours=${KAFKA_LOG_RETENTION_HOURS:-24}
log.retention.bytes=${KAFKA_LOG_RETENTION_BYTES:--1}
log.segment.bytes=268435456
PROPS

if [ ! -f "$DATA/meta.properties" ]; then
  CID="$($K/bin/kafka-storage.sh random-uuid)"
  echo "kafka: first start, formatting $DATA (cluster id $CID)"
  $K/bin/kafka-storage.sh format --config "$CONF" --cluster-id "$CID" >/dev/null
fi

export KAFKA_HEAP_OPTS="${KAFKA_HEAP_OPTS:--Xms512m -Xmx512m}"
export KAFKA_LOG4J_OPTS="-Dlog4j2.configurationFile=/etc/kafka/docker/log4j2.yaml"
exec $K/bin/kafka-server-start.sh "$CONF"
 | Start script: writes server.properties (KRaft, private network only) and formats the volume on first start |
| `KAFKA_DATA_DIR` | Kafka | /var/lib/kafka/data | Log directory, a sub-folder of the volume |
| `KAFKA_HEAP_OPTS` | Kafka | -Xms512m -Xmx512m | JVM heap for the broker |
| `KAFKA_LOG_RETENTION_HOURS` | Kafka | 24 | How long Kafka keeps messages (hours). Sentry consumes them within seconds |
| `PORT` | ClickHouse | 8123 | HTTP port ClickHouse listens on (private network only) |
| `CLICKHOUSE_DB` | ClickHouse | default | Database Snuba uses |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user (Snuba connects as 'default'; it gets the password below) |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | User password (generated) |
| `CLICKHOUSE_SKIP_USER_SETUP` | ClickHouse | 0 | Keep 0: 1 leaves the default user without a password |

## Configuration

- **Start command:** `/bin/sh -c "printenv TASKBROKER_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Volume:** `/opt/sqlite`
- **Start command:** `python3 -c "import os; exec(os.environ['SNUBA_RUN_PY'])"`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data --maxmemory-policy volatile-lru"`
- **Volume:** `/data`
- **Start command:** `/bin/busybox sh -c "/bin/busybox printenv RELAY_RUN_SH > /tmp/run.sh && exec /bin/busybox sh /tmp/run.sh"`
- **Start command:** `/bin/sh -c "printenv SENTRY_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`
- **Start command:** `/bin/sh -c "printenv NGINX_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv KAFKA_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`
- **Volume:** `/var/lib/kafka`
- **Start command:** `/bin/sh -c 'if [ -n "$RAILWAY_CH_SYSTEM_LOGS_XML" ]; then printf "%s" "$RAILWAY_CH_SYSTEM_LOGS_XML" > /etc/clickhouse-server/config.d/railway-system-logs.xml; fi; exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/sentry-2610-self-hosted-errors)
