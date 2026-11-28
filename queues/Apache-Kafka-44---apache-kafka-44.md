# Deploy Apache Kafka 4.4 on Railway

Kafka 4.4 KRaft (no ZooKeeper), Kafka UI with login, SASL TCP proxy, volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-kafka-44)

## About

Apache Kafka is the open-source event streaming platform used for message queues, event-driven microservices, change data capture and real-time data pipelines. Kafka 4 runs in KRaft mode, without ZooKeeper. This template adds Kafka UI, a web console to browse topics, messages and consumer groups.

Kafka needs a persistent log directory, listeners that clients can actually reach, and a sensible heap size. On Railway that means binding to the IPv6 private network, advertising the right host names for private and public clients, and keeping the broker away from the open internet unless it asks for credentials. Many Kafka images and templates still use ZooKeeper, the `latest` tag, or a listener with no authentication.

This template runs one Kafka 4.4 node in KRaft mode (broker and controller in one process) from the official `apache/kafka` image, with a volume for the log directory. Services in your Railway project connect over the private network. Clients outside Railway connect through a TCP proxy that requires a SASL/SCRAM-SHA-512 user name and password. Kafka UI is the only public web service, and it has a login form.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kafka | `apache/kafka:4.4.0` | Database |
| Kafka UI | `ghcr.io/kafbat/kafka-ui:v1.5.1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `KAFKA_RUN_SH` | Kafka | #!/bin/bash
# Apache Kafka on Railway: one KRaft node (broker + controller).
#   9092 INTERNAL  plaintext, private network only (other Railway services, Kafka UI)
#   9093 CONTROLLER localhost only (KRaft quorum)
#   9094 EXTERNAL  SASL/SCRAM-SHA-512, reached through the Railway TCP proxy
set -euo pipefail
K=/opt/kafka
DATA="${KAFKA_DATA_DIR:-/var/lib/kafka/data}"
CONF=/tmp/server.properties
: "${KAFKA_SASL_USERNAME:?KAFKA_SASL_USERNAME is empty}"
: "${KAFKA_SASL_PASSWORD:?KAFKA_SASL_PASSWORD is empty, refusing to start without a password}"
mkdir -p "$DATA"
if [ ! -w "$DATA" ]; then echo "kafka: $DATA is not writable (run as root with RAILWAY_RUN_UID=0)"; exit 1; fi

LISTENERS="INTERNAL://[::]:9092,CONTROLLER://localhost:9093"
ADVERTISED="INTERNAL://${RAILWAY_PRIVATE_DOMAIN:-localhost}:9092"
PROTOCOLS="INTERNAL:PLAINTEXT,CONTROLLER:PLAINTEXT"
if [ -n "${RAILWAY_TCP_PROXY_DOMAIN:-}" ] && [ -n "${RAILWAY_TCP_PROXY_PORT:-}" ]; then
  LISTENERS="$LISTENERS,EXTERNAL://[::]:9094"
  ADVERTISED="$ADVERTISED,EXTERNAL://${RAILWAY_TCP_PROXY_DOMAIN}:${RAILWAY_TCP_PROXY_PORT}"
  PROTOCOLS="$PROTOCOLS,EXTERNAL:SASL_PLAINTEXT"
  echo "kafka: external SASL listener advertised as ${RAILWAY_TCP_PROXY_DOMAIN}:${RAILWAY_TCP_PROXY_PORT}"
else
  echo "kafka: no TCP proxy on this service, private network access only"
fi

cat > "$CONF" <<PROPS
process.roles=broker,controller
node.id=1
controller.quorum.voters=1@localhost:9093
controller.listener.names=CONTROLLER
inter.broker.listener.name=INTERNAL
listeners=$LISTENERS
advertised.listeners=$ADVERTISED
listener.security.protocol.map=$PROTOCOLS
listener.name.external.sasl.enabled.mechanisms=SCRAM-SHA-512
listener.name.external.scram-sha-512.sasl.jaas.config=org.apache.kafka.common.security.scram.ScramLoginModule required;
log.dirs=$DATA
num.partitions=${KAFKA_NUM_PARTITIONS:-1}
default.replication.factor=1
min.insync.replicas=1
offsets.topic.replication.factor=1
transaction.state.log.replication.factor=1
transaction.state.log.min.isr=1
share.coordinator.state.topic.replication.factor=1
share.coordinator.state.topic.min.isr=1
group.initial.rebalance.delay.ms=0
auto.create.topics.enable=${KAFKA_AUTO_CREATE_TOPICS:-true}
log.retention.hours=${KAFKA_LOG_RETENTION_HOURS:-168}
log.retention.bytes=${KAFKA_LOG_RETENTION_BYTES:--1}
log.segment.bytes=268435456
PROPS
if [ -n "${KAFKA_EXTRA_PROPERTIES:-}" ]; then printf '%s\n' "$KAFKA_EXTRA_PROPERTIES" >> "$CONF"; fi

if [ ! -f "$DATA/meta.properties" ]; then
  CID="$($K/bin/kafka-storage.sh random-uuid)"
  echo "kafka: first start, formatting $DATA (cluster id $CID)"
  $K/bin/kafka-storage.sh format --config "$CONF" --cluster-id "$CID" \
    --add-scram "SCRAM-SHA-512=[name=${KAFKA_SASL_USERNAME},password=${KAFKA_SASL_PASSWORD}]" >/dev/null
fi

# Re-apply the SASL user on every start so a changed username or password takes effect.
(
  for i in $(seq 1 60); do
    sleep 5
    if $K/bin/kafka-configs.sh --bootstrap-server localhost:9092 --alter --entity-type users \
         --entity-name "$KAFKA_SASL_USERNAME" \
         --add-config "SCRAM-SHA-512=[password=${KAFKA_SASL_PASSWORD}]" >/dev/null 2>&1; then
      echo "kafka: SASL user ${KAFKA_SASL_USERNAME} is set"
      exit 0
    fi
  done
  echo "kafka: could not set the SASL user"
) &

export KAFKA_HEAP_OPTS="${KAFKA_HEAP_OPTS:--Xms512m -Xmx512m}"
export KAFKA_LOG4J_OPTS="-Dlog4j2.configurationFile=/etc/kafka/docker/log4j2.yaml"
exec $K/bin/kafka-server-start.sh "$CONF"
 | Start script: writes server.properties (KRaft, private + SASL listeners), formats the volume on first start, sets the SASL user |
| `KAFKA_DATA_DIR` | Kafka | /var/lib/kafka/data | Log directory, a sub-folder of the volume |
| `KAFKA_HEAP_OPTS` | Kafka | -Xms512m -Xmx512m | JVM heap for the broker. 512 MB fits Hobby; raise it with more traffic |
| `KAFKA_SASL_PASSWORD` | Kafka | (secret) | Password for that user (generated, letters and digits only). Changing it takes effect on the next restart |
| `KAFKA_SASL_USERNAME` | Kafka | (secret) | User name for clients outside Railway (SASL/SCRAM-SHA-512 on the TCP proxy) |
| `KAFKA_NUM_PARTITIONS` | Kafka | 1 | Partitions for topics that are created automatically |
| `KAFKA_EXTRA_PROPERTIES` | Kafka | - | Extra server.properties lines (one per line), appended last |
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka | - | Bootstrap address for services in this Railway project (private network, plaintext, no auth). Reference it as ${{Kafka.KAFKA_BOOTSTRAP_SERVERS}} |
| `KAFKA_AUTO_CREATE_TOPICS` | Kafka | true | Create a topic automatically on first produce (true/false) |
| `KAFKA_LOG_RETENTION_BYTES` | Kafka | -1 | Size limit per partition in bytes before old segments are deleted. -1 = no limit (watch the volume size) |
| `KAFKA_LOG_RETENTION_HOURS` | Kafka | 168 | How long messages are kept (hours). Default 7 days |
| `KAFKA_PUBLIC_BOOTSTRAP_SERVERS` | Kafka | - | Bootstrap address for clients outside Railway (TCP proxy, SASL_PLAINTEXT + SCRAM-SHA-512) |
| `PORT` | Kafka UI | 8080 | Port Railway routes the public domain to |
| `AUTH_TYPE` | Kafka UI | LOGIN_FORM | Login form for the web UI (do not turn off on a public domain) |
| `JAVA_OPTS` | Kafka UI | -Xms128m -Xmx384m | JVM options for the UI |
| `KAFKA_CLUSTERS_0_NAME` | Kafka UI | railway | Cluster name shown in the UI |
| `DYNAMIC_CONFIG_ENABLED` | Kafka UI | false | Editing clusters from the UI (off: settings come from these variables) |
| `SPRING_SECURITY_USER_NAME` | Kafka UI | admin | Web UI login user |
| `SERVER_FORWARDHEADERSSTRATEGY` | Kafka UI | framework | Trust Railway's proxy headers so redirects use https |
| `SPRING_SECURITY_USER_PASSWORD` | Kafka UI | (secret) | Web UI login password (generated). Read it here after deploy |
| `KAFKA_CLUSTERS_0_BOOTSTRAPSERVERS` | Kafka UI | - | Kafka broker on the private network |

## Configuration

- **Start command:** `/bin/sh -c "printenv KAFKA_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`
- **TCP Proxies:** 9094
- **Volume:** `/var/lib/kafka`
- **Healthcheck:** `/actuator/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Queues

[View on Railway →](https://railway.com/deploy/apache-kafka-44)
