# Deploy Debezium on Railway

Postgres change data capture (CDC) to Redis Streams, no Kafka needed

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/debezium)

## About

Debezium is an open-source change data capture platform: it reads a database's transaction log and turns every insert, update and delete into an event. This template runs Debezium Server 3.8 on Railway, streaming every change in a Postgres database into Redis Streams, one stream per table, ready right after deploy.

Debezium Server is the standalone form of Debezium: one Java process that connects to a database, takes a snapshot of the existing rows, then follows the log and sends each change to a sink. It needs no Kafka cluster.

On Railway this becomes three services:

- **Debezium**: the official `quay.io/debezium/server` image, configured entirely through `DEBEZIUM_*` variables. It keeps its position in Redis, so it needs no volume and resumes after a restart.
- **Postgres**: Railway's Postgres started with `wal_level=logical`, which logical replication needs.
- **Redis**: Redis 8 with a password. Changes to `public.orders` land in the stream `railway.public.orders`.

The README and icon are at [github.com/ThallesP/debezium-on-railway](https://github.com/ThallesP/debezium-on-railway).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Debezium | `quay.io/debezium/server:3.8.0.Final` | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `JAVA_OPTS` | Debezium | -Xmx512m | Java options. -Xmx caps the memory Debezium uses; raise it for large tables or many changes per second. |
| `DEBEZIUM_SINK_TYPE` | Debezium | redis | Where changes are sent. Redis writes each change as an entry in a Redis stream per table. |
| `DEBEZIUM_SINK_REDIS_ADDRESS` | Debezium | - | Redis address the change streams are written to. |
| `DEBEZIUM_SOURCE_PLUGIN_NAME` | Debezium | pgoutput | Postgres logical decoding plugin. pgoutput is built into Postgres, so nothing needs installing. |
| `DEBEZIUM_SINK_REDIS_PASSWORD` | Debezium | (secret) | Redis password for the change streams. |
| `DEBEZIUM_SOURCE_TOPIC_PREFIX` | Debezium | railway | First part of every stream name: changes to public.orders go to the Redis stream railway.public.orders. |
| `DEBEZIUM_SOURCE_DATABASE_PORT` | Debezium | - | Port of the database to capture. |
| `DEBEZIUM_SOURCE_DATABASE_USER` | Debezium | (secret) | Database user. Needs the REPLICATION attribute, or superuser, to read the change stream. |
| `DEBEZIUM_SOURCE_OFFSET_STORAGE` | Debezium | io.debezium.storage.redis.offset.RedisOffsetBackingStore | Keeps Debezium's position in the change stream in Redis, so a restart picks up where it left off. |
| `DEBEZIUM_SOURCE_CONNECTOR_CLASS` | Debezium | io.debezium.connector.postgresql.PostgresConnector | Debezium connector to read from. This template is set up for Postgres. |
| `DEBEZIUM_SOURCE_DATABASE_DBNAME` | Debezium | - | Database whose changes are captured. |
| `DEBEZIUM_SOURCE_DATABASE_HOSTNAME` | Debezium | - | Host of the database to capture. Point it at your own Postgres to capture that one instead. |
| `DEBEZIUM_SOURCE_DATABASE_PASSWORD` | Debezium | (secret) | Password of that user. |
| `DEBEZIUM_FORMAT_KEY_SCHEMAS_ENABLE` | Debezium | false | Leaves the schema out of each change's key, so it is plain JSON like {"id":1}. |
| `DEBEZIUM_FORMAT_VALUE_SCHEMAS_ENABLE` | Debezium | false | Leaves the schema out of each change's value, so it holds just before, after, op and source. |
| `DEBEZIUM_SOURCE_TOMBSTONES_ON_DELETE` | Debezium | false | Skips the extra empty entry Debezium would add after each delete, so every stream entry is a real change. |
| `DEBEZIUM_SOURCE_DECIMAL_HANDLING_MODE` | Debezium | string | How numeric and decimal columns are written. string gives readable values like "19.90"; Debezium's own default (precise) writes them as base64 bytes. |
| `DEBEZIUM_SOURCE_OFFSET_STORAGE_REDIS_ADDRESS` | Debezium | - | Redis address for those offsets. |
| `DEBEZIUM_SOURCE_OFFSET_STORAGE_REDIS_PASSWORD` | Debezium | (secret) | Redis password for those offsets. |
| `REDISHOST` | Redis | - | Private hostname of Redis inside this project. |
| `REDISPORT` | Redis | 6379 | Port Redis listens on. |
| `REDISUSER` | Redis | default | Redis user to connect as. |
| `REDIS_URL` | Redis | - | Private connection URL for the apps that read the change streams. |
| `REDISPASSWORD` | Redis | (secret) | Same password, under the name most Redis clients read. |
| `REDIS_PASSWORD` | Redis | (secret) | Password Redis requires from every client. Generated for you. |

## Configuration

- **Start command:** `/usr/bin/tini -g -- /usr/local/bin/wrapper.sh postgres -p 5432 -c listen_addresses=* -c wal_level=logical`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Queues

[View on Railway →](https://railway.com/deploy/debezium)
