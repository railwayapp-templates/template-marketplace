# Deploy Lago v1.57 on Railway

Lago usage-based billing with ClickHouse event store, Kafka and PDFs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lago-v157)

## About

Lago is open-source billing and metering for usage-based, subscription and hybrid pricing, an alternative to Stripe Billing, Chargebee and Orb. It ingests usage events from your product, prices them with plans and charges (per unit, graduated, package, percentage, pay in advance), and issues invoices, credit notes, coupons and prepaid credits, with webhooks and integrations for Stripe, Adyen, GoCardless, HubSpot, Salesforce and accounting tools.

Self-hosted Lago is a web app, an API, background workers and a scheduler on PostgreSQL and Redis, plus a PDF renderer for invoices and file storage. Lago's standard self-hosted setup keeps usage events in Postgres, which slows down as volume grows; its high-volume pipeline (Kafka, an events processor and ClickHouse) isn't part of the standard setup. Every Lago service must share the same RSA signing key, and a fresh install lets anyone open the sign-up page and create an organization.

This template runs Lago's official images with the full high-volume pipeline: events go from the API through Kafka and Lago's events processor into ClickHouse, which computes usage and stores API and activity logs. It creates your organization and admin account at deploy, closes sign-up, generates a signing key per deploy, and keeps every database private on volumes. Invoice PDFs go to a Railway bucket, and every version is pinned and tested.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Lago Clock | `getlago/api:v1.57.0` | Worker |
| Lago Worker | `getlago/api:v1.57.0` | Worker |
| Lago | `getlago/front:v1.57.0` | Web service |
| PDF | `ghcr.io/getlago/lago-gotenberg:8.39` | Worker |
| Redis | `redis:8.12` | Database |
| Lago API | `getlago/api:v1.57.0` | Web service |
| Kafka | `apache/kafka:4.4.0` | Database |
| Postgres | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/lago/postgres) | Database |
| Events Processor | `getlago/lago-events-processor:v1.57.0` | Worker |
| ClickHouse | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/clickhouse/clickhouse) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `LAGO_ROLE` | Lago Clock | clock | Process this service runs (api, worker or clock) |
| `RAILS_ENV` | Lago Clock | - | Rails environment (from Lago API) |
| `REDIS_URL` | Lago Clock | - | Redis for Sidekiq and caching (private network) (from Lago API) |
| `LAGO_RUN_SH` | Lago Clock | - | Start script for Lago API, Worker and Clock (LAGO_ROLE picks the process) (from Lago API) |
| `DATABASE_URL` | Lago Clock | - | Postgres connection (private network) (from Lago API) |
| `LAGO_API_URL` | Lago Clock | - | Public URL of this API (from Lago API) |
| `LAGO_PDF_URL` | Lago Clock | - | PDF service for invoices (private network) (from Lago API) |
| `LAGO_ORG_NAME` | Lago Clock | - | Organization name (from Lago API) |
| `LAGO_FRONT_URL` | Lago Clock | - | Public URL of the Lago web app (from Lago API) |
| `LAGO_SMTP_PORT` | Lago Clock | - | SMTP port (from Lago API) |
| `REDIS_PASSWORD` | Lago Clock | (secret) | Redis password (from Lago API) |
| `LAGO_FROM_EMAIL` | Lago Clock | - | Sender address for invoice emails (optional, with SMTP below) (from Lago API) |
| `LAGO_USE_AWS_S3` | Lago Clock | - | Store files (invoice PDFs) in the Railway bucket (from Lago API) |
| `SECRET_KEY_BASE` | Lago Clock | (secret) | Rails secret (from Lago API) |
| `LAGO_ORG_API_KEY` | Lago Clock | (secret) | API key of the organization (from Lago API) |
| `LAGO_SIDEKIQ_WEB` | Lago Clock | - | Sidekiq dashboard at /sidekiq. It has no login, keep false on a public domain (from Lago API) |
| `LAGO_SMTP_ADDRESS` | Lago Clock | - | SMTP server (optional) (from Lago API) |
| `LAGO_AWS_S3_BUCKET` | Lago Clock | - | Bucket name (from Lago API) |
| `LAGO_AWS_S3_REGION` | Lago Clock | - | Bucket region (from Lago API) |
| `LAGO_SMTP_PASSWORD` | Lago Clock | (secret) | SMTP password (optional) (from Lago API) |
| `LAGO_SMTP_USERNAME` | Lago Clock | (secret) | SMTP user (optional) (from Lago API) |
| `LAGO_DISABLE_SIGNUP` | Lago Clock | - | Close public sign-up (only the admin above can log in) (from Lago API) |
| `LAGO_ORG_USER_EMAIL` | Lago Clock | - | Admin login email (from Lago API) |
| `RAILS_LOG_TO_STDOUT` | Lago Clock | - | Log to stdout (from Lago API) |
| `LAGO_AWS_S3_ENDPOINT` | Lago Clock | - | Bucket endpoint (from Lago API) |
| `LAGO_CLICKHOUSE_HOST` | Lago Clock | - | ClickHouse host (private network) (from Lago API) |
| `LAGO_CLICKHOUSE_PORT` | Lago Clock | - | ClickHouse HTTP port (from Lago API) |
| `LAGO_DISABLE_SEGMENT` | Lago Clock | - | Turn off usage analytics sent to Lago (from Lago API) |
| `LAGO_OAUTH_PROXY_URL` | Lago Clock | - | Lago's OAuth proxy for integrations (from Lago API) |
| `LAGO_REDIS_CACHE_URL` | Lago Clock | - | Redis for the usage cache (from Lago API) |
| `LAGO_RSA_PRIVATE_KEY` | Lago Clock | - | Base64 RSA private key for logins and webhook signatures. Empty = generated on first start and kept in Postgres (from Lago API) |
| `LAGO_ORG_USER_PASSWORD` | Lago Clock | (secret) | Admin login password (from Lago API) |
| `LAGO_CLICKHOUSE_ENABLED` | Lago Clock | - | Use ClickHouse for events and logs (from Lago API) |
| `LAGO_CLICKHOUSE_DATABASE` | Lago Clock | - | ClickHouse database (from Lago API) |
| `LAGO_CLICKHOUSE_PASSWORD` | Lago Clock | (secret) | ClickHouse password (from Lago API) |
| `LAGO_CLICKHOUSE_USERNAME` | Lago Clock | (secret) | ClickHouse user (from Lago API) |
| `LAGO_DEFAULT_EVENT_STORE` | Lago Clock | - | Event store for new organizations (clickhouse or postgres) (from Lago API) |
| `LAGO_AWS_S3_ACCESS_KEY_ID` | Lago Clock | - | Bucket access key (from Lago API) |
| `LAGO_KAFKA_API_LOGS_TOPIC` | Lago Clock | - | Kafka topic for API logs (stored in ClickHouse) (from Lago API) |
| `LAGO_REDIS_CACHE_PASSWORD` | Lago Clock | (secret) | Redis password for the cache (from Lago API) |
| `LAGO_DISABLE_PDF_GENERATION` | Lago Clock | - | Skip invoice PDFs (from Lago API) |
| `LAGO_ENCRYPTION_PRIMARY_KEY` | Lago Clock | - | Database encryption key (from Lago API) |
| `LAGO_KAFKA_RAW_EVENTS_TOPIC` | Lago Clock | - | Kafka topic for incoming usage events (from Lago API) |
| `LAGO_KAFKA_BOOTSTRAP_SERVERS` | Lago Clock | - | Kafka broker (private network) (from Lago API) |
| `LAGO_AWS_S3_SECRET_ACCESS_KEY` | Lago Clock | (secret) | Bucket secret key (from Lago API) |
| `LAGO_KAFKA_ACTIVITY_LOGS_TOPIC` | Lago Clock | - | Kafka topic for activity logs (stored in ClickHouse) (from Lago API) |
| `LAGO_KAFKA_SECURITY_LOGS_TOPIC` | Lago Clock | - | Kafka topic for security logs (stored in ClickHouse) (from Lago API) |
| `LAGO_KAFKA_ENRICHED_EVENTS_TOPIC` | Lago Clock | - | Kafka topic for events after the events processor (from Lago API) |
| `LAGO_ENCRYPTION_DETERMINISTIC_KEY` | Lago Clock | - | Database encryption key (from Lago API) |
| `LAGO_ENCRYPTION_KEY_DERIVATION_SALT` | Lago Clock | - | Database encryption salt (from Lago API) |
| `LAGO_KAFKA_CATALOG_RAW_EVENTS_TOPIC` | Lago Clock | - | Topic name used by older ClickHouse migrations (from Lago API) |
| `LAGO_KAFKA_EVENTS_DEAD_LETTER_TOPIC` | Lago Clock | - | Kafka topic for events the processor couldn't handle (from Lago API) |
| `LAGO_KAFKA_PRODUCT_RAW_EVENTS_TOPIC` | Lago Clock | - | Kafka topic for product catalog events (ClickHouse tables need a name) (from Lago API) |
| `LAGO_KAFKA_CLICKHOUSE_CONSUMER_GROUP` | Lago Clock | - | Consumer group ClickHouse reads Kafka with (from Lago API) |
| `LAGO_KAFKA_CATALOG_ENRICHED_EVENTS_TOPIC` | Lago Clock | - | Topic name used by older ClickHouse migrations (from Lago API) |
| `LAGO_KAFKA_PRODUCT_ENRICHED_EVENTS_TOPIC` | Lago Clock | - | Kafka topic for enriched product catalog events (from Lago API) |
| `LAGO_KAFKA_ENRICHED_EVENTS_EXPANDED_TOPIC` | Lago Clock | - | Topic name used by older ClickHouse migrations (from Lago API) |
| `LAGO_KAFKA_EVENTS_CHARGED_IN_ADVANCE_TOPIC` | Lago Clock | - | Kafka topic for events of pay-in-advance charges (from Lago API) |
| `LAGO_KAFKA_PRODUCT_EVENTS_DEAD_LETTER_TOPIC` | Lago Clock | - | Kafka topic for product catalog events that failed (from Lago API) |
| `LAGO_ROLE` | Lago Worker | worker | Process this service runs (api, worker or clock) |
| `RAILS_ENV` | Lago Worker | - | Rails environment (from Lago API) |
| `REDIS_URL` | Lago Worker | - | Redis for Sidekiq and caching (private network) (from Lago API) |
| `LAGO_RUN_SH` | Lago Worker | - | Start script for Lago API, Worker and Clock (LAGO_ROLE picks the process) (from Lago API) |
| `DATABASE_URL` | Lago Worker | - | Postgres connection (private network) (from Lago API) |
| `LAGO_API_URL` | Lago Worker | - | Public URL of this API (from Lago API) |
| `LAGO_PDF_URL` | Lago Worker | - | PDF service for invoices (private network) (from Lago API) |
| `LAGO_ORG_NAME` | Lago Worker | - | Organization name (from Lago API) |
| `LAGO_FRONT_URL` | Lago Worker | - | Public URL of the Lago web app (from Lago API) |
| `LAGO_SMTP_PORT` | Lago Worker | - | SMTP port (from Lago API) |
| `REDIS_PASSWORD` | Lago Worker | (secret) | Redis password (from Lago API) |
| `LAGO_FROM_EMAIL` | Lago Worker | - | Sender address for invoice emails (optional, with SMTP below) (from Lago API) |
| `LAGO_USE_AWS_S3` | Lago Worker | - | Store files (invoice PDFs) in the Railway bucket (from Lago API) |
| `SECRET_KEY_BASE` | Lago Worker | (secret) | Rails secret (from Lago API) |
| `LAGO_ORG_API_KEY` | Lago Worker | (secret) | API key of the organization (from Lago API) |
| `LAGO_SIDEKIQ_WEB` | Lago Worker | - | Sidekiq dashboard at /sidekiq. It has no login, keep false on a public domain (from Lago API) |
| `LAGO_SMTP_ADDRESS` | Lago Worker | - | SMTP server (optional) (from Lago API) |
| `LAGO_AWS_S3_BUCKET` | Lago Worker | - | Bucket name (from Lago API) |
| `LAGO_AWS_S3_REGION` | Lago Worker | - | Bucket region (from Lago API) |
| `LAGO_SMTP_PASSWORD` | Lago Worker | (secret) | SMTP password (optional) (from Lago API) |
| `LAGO_SMTP_USERNAME` | Lago Worker | (secret) | SMTP user (optional) (from Lago API) |
| `LAGO_DISABLE_SIGNUP` | Lago Worker | - | Close public sign-up (only the admin above can log in) (from Lago API) |
| `LAGO_ORG_USER_EMAIL` | Lago Worker | - | Admin login email (from Lago API) |
| `RAILS_LOG_TO_STDOUT` | Lago Worker | - | Log to stdout (from Lago API) |
| `SIDEKIQ_CONCURRENCY` | Lago Worker | 10 | Sidekiq threads |
| `LAGO_AWS_S3_ENDPOINT` | Lago Worker | - | Bucket endpoint (from Lago API) |
| `LAGO_CLICKHOUSE_HOST` | Lago Worker | - | ClickHouse host (private network) (from Lago API) |
| `LAGO_CLICKHOUSE_PORT` | Lago Worker | - | ClickHouse HTTP port (from Lago API) |
| `LAGO_DISABLE_SEGMENT` | Lago Worker | - | Turn off usage analytics sent to Lago (from Lago API) |
| `LAGO_OAUTH_PROXY_URL` | Lago Worker | - | Lago's OAuth proxy for integrations (from Lago API) |
| `LAGO_REDIS_CACHE_URL` | Lago Worker | - | Redis for the usage cache (from Lago API) |
| `LAGO_RSA_PRIVATE_KEY` | Lago Worker | - | Base64 RSA private key for logins and webhook signatures. Empty = generated on first start and kept in Postgres (from Lago API) |
| `LAGO_ORG_USER_PASSWORD` | Lago Worker | (secret) | Admin login password (from Lago API) |
| `LAGO_CLICKHOUSE_ENABLED` | Lago Worker | - | Use ClickHouse for events and logs (from Lago API) |
| `LAGO_CLICKHOUSE_DATABASE` | Lago Worker | - | ClickHouse database (from Lago API) |
| `LAGO_CLICKHOUSE_PASSWORD` | Lago Worker | (secret) | ClickHouse password (from Lago API) |
| `LAGO_CLICKHOUSE_USERNAME` | Lago Worker | (secret) | ClickHouse user (from Lago API) |
| `LAGO_DEFAULT_EVENT_STORE` | Lago Worker | - | Event store for new organizations (clickhouse or postgres) (from Lago API) |
| `LAGO_AWS_S3_ACCESS_KEY_ID` | Lago Worker | - | Bucket access key (from Lago API) |
| `LAGO_KAFKA_API_LOGS_TOPIC` | Lago Worker | - | Kafka topic for API logs (stored in ClickHouse) (from Lago API) |
| `LAGO_REDIS_CACHE_PASSWORD` | Lago Worker | (secret) | Redis password for the cache (from Lago API) |
| `LAGO_DISABLE_PDF_GENERATION` | Lago Worker | - | Skip invoice PDFs (from Lago API) |
| `LAGO_ENCRYPTION_PRIMARY_KEY` | Lago Worker | - | Database encryption key (from Lago API) |
| `LAGO_KAFKA_RAW_EVENTS_TOPIC` | Lago Worker | - | Kafka topic for incoming usage events (from Lago API) |
| `LAGO_KAFKA_BOOTSTRAP_SERVERS` | Lago Worker | - | Kafka broker (private network) (from Lago API) |
| `LAGO_AWS_S3_SECRET_ACCESS_KEY` | Lago Worker | (secret) | Bucket secret key (from Lago API) |
| `LAGO_KAFKA_ACTIVITY_LOGS_TOPIC` | Lago Worker | - | Kafka topic for activity logs (stored in ClickHouse) (from Lago API) |
| `LAGO_KAFKA_SECURITY_LOGS_TOPIC` | Lago Worker | - | Kafka topic for security logs (stored in ClickHouse) (from Lago API) |
| `LAGO_KAFKA_ENRICHED_EVENTS_TOPIC` | Lago Worker | - | Kafka topic for events after the events processor (from Lago API) |
| `LAGO_ENCRYPTION_DETERMINISTIC_KEY` | Lago Worker | - | Database encryption key (from Lago API) |
| `LAGO_ENCRYPTION_KEY_DERIVATION_SALT` | Lago Worker | - | Database encryption salt (from Lago API) |
| `LAGO_KAFKA_CATALOG_RAW_EVENTS_TOPIC` | Lago Worker | - | Topic name used by older ClickHouse migrations (from Lago API) |
| `LAGO_KAFKA_EVENTS_DEAD_LETTER_TOPIC` | Lago Worker | - | Kafka topic for events the processor couldn't handle (from Lago API) |
| `LAGO_KAFKA_PRODUCT_RAW_EVENTS_TOPIC` | Lago Worker | - | Kafka topic for product catalog events (ClickHouse tables need a name) (from Lago API) |
| `LAGO_KAFKA_CLICKHOUSE_CONSUMER_GROUP` | Lago Worker | - | Consumer group ClickHouse reads Kafka with (from Lago API) |
| `LAGO_KAFKA_CATALOG_ENRICHED_EVENTS_TOPIC` | Lago Worker | - | Topic name used by older ClickHouse migrations (from Lago API) |
| `LAGO_KAFKA_PRODUCT_ENRICHED_EVENTS_TOPIC` | Lago Worker | - | Kafka topic for enriched product catalog events (from Lago API) |
| `LAGO_KAFKA_ENRICHED_EVENTS_EXPANDED_TOPIC` | Lago Worker | - | Topic name used by older ClickHouse migrations (from Lago API) |
| `LAGO_KAFKA_EVENTS_CHARGED_IN_ADVANCE_TOPIC` | Lago Worker | - | Kafka topic for events of pay-in-advance charges (from Lago API) |
| `LAGO_KAFKA_PRODUCT_EVENTS_DEAD_LETTER_TOPIC` | Lago Worker | - | Kafka topic for product catalog events that failed (from Lago API) |
| `PORT` | Lago | 8080 | Port nginx listens on |
| `API_URL` | Lago | - | Public URL of Lago API |
| `APP_ENV` | Lago | production | Front-end environment |
| `LAGO_DISABLE_SIGNUP` | Lago | - | Hide the sign-up form (match Lago API) |
| `LAGO_OAUTH_PROXY_URL` | Lago | https://proxy.getlago.com | Lago's OAuth proxy for integrations |
| `LAGO_DISABLE_PDF_GENERATION` | Lago | - | Hide PDF downloads (match Lago API) |
| `PORT` | PDF | 3000 | Gotenberg port (private network only) |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `PORT` | Lago API | 3000 | Port Puma listens on (IPv4 and IPv6) |
| `LAGO_ROLE` | Lago API | api | Process this service runs (api, worker or clock) |
| `RAILS_ENV` | Lago API | production | Rails environment |
| `REDIS_URL` | Lago API | - | Redis for Sidekiq and caching (private network) |
| `LAGO_RUN_SH` | Lago API | #!/bin/bash
# Lago on Railway. One start script for Lago API, Lago Worker and Lago Clock;
# LAGO_ROLE (api, worker or clock) picks the process.
#   1. RSA key: Lago signs logins and webhooks with it, and every Lago service
#      must use the same key. Unless LAGO_RSA_PRIVATE_KEY is set, the first
#      service to start generates one and stores it in Postgres
#      (railway.template_secrets); the others read it from there.
#   2. API only: create the Kafka topics, migrate Postgres and ClickHouse, seed
#      the organization and admin user, and keep the seeded organization on the
#      ClickHouse event store (LAGO_DEFAULT_EVENT_STORE=clickhouse).
#   3. Start Puma (api), Sidekiq plus the Kafka consumer (worker) or Clockwork (clock).
set -uo pipefail
cd /app
ROLE="${LAGO_ROLE:-api}"
log() { echo "lago-$ROLE: $*"; }

cat > /tmp/railway_helper.rb <<'RUBY'
require "base64"
require "fileutils"
require "openssl"
case ARGV[0]
when "key"
  # Writes config/keys/private.pem, which Lago reads before LAGO_RSA_PRIVATE_KEY.
  pem = if ENV["LAGO_RSA_PRIVATE_KEY"].to_s.strip != ""
    Base64.decode64(ENV["LAGO_RSA_PRIVATE_KEY"])
  else
    require "pg"
    c = PG.connect(ENV.fetch("DATABASE_URL"))
    c.exec("SET client_min_messages TO warning")
    c.exec("CREATE SCHEMA IF NOT EXISTS railway")
    c.exec("CREATE TABLE IF NOT EXISTS railway.template_secrets (name text PRIMARY KEY, value text NOT NULL)")
    c.exec_params("INSERT INTO railway.template_secrets (name, value) VALUES ($1, $2) ON CONFLICT (name) DO NOTHING",
                  ["lago_rsa_private_key", OpenSSL::PKey::RSA.new(2048).to_pem])
    c.exec_params("SELECT value FROM railway.template_secrets WHERE name = $1", ["lago_rsa_private_key"]).getvalue(0, 0)
  end
  OpenSSL::PKey::RSA.new(pem) # fails on a malformed key
  FileUtils.mkdir_p("config/keys")
  File.write("config/keys/private.pem.tmp", pem)
  File.rename("config/keys/private.pem.tmp", "config/keys/private.pem")
when "topics"
  require "rdkafka"
  names = ENV.select { |k, v| k.start_with?("LAGO_KAFKA_") && k.end_with?("_TOPIC") && !v.to_s.strip.empty? }.values.uniq
  names << "unprocessed_events"
  admin = Rdkafka::Config.new("bootstrap.servers" => ENV.fetch("LAGO_KAFKA_BOOTSTRAP_SERVERS")).admin
  begin
    names.each do |t|
      begin
        admin.create_topic(t, 1, 1).wait(max_wait_timeout: 30)
        puts "created topic #{t}"
      rescue Rdkafka::RdkafkaError => e
        raise unless e.code == :topic_already_exists
      end
    end
  ensure
    admin.close
  end
when "clickhouse"
  require "net/http"
  res = Net::HTTP.start(ENV.fetch("LAGO_CLICKHOUSE_HOST"), Integer(ENV.fetch("LAGO_CLICKHOUSE_PORT", "8123")),
                        open_timeout: 5, read_timeout: 10) { |h| h.get("/ping") }
  exit(res.code == "200" ? 0 : 1)
end
RUBY

retry_until() { # retry_until <what> <tries> <command...>
  local what="$1" tries="$2"; shift 2
  local i msg
  for ((i = 1; i <= tries; i++)); do
    if "$@" 2>/tmp/retry.err; then return 0; fi
    msg="$(< /tmp/retry.err)"; msg="${msg##*$'\n'}"
    log "waiting for $what (${msg:0:160})"
    sleep 5
  done
  log "gave up waiting for $what"; return 1
}

retry_until "Postgres (RSA key)" 60 bundle exec ruby /tmp/railway_helper.rb key || exit 1

case "$ROLE" in
  api)
    if [ "${LAGO_CLICKHOUSE_ENABLED:-}" = "true" ]; then
      retry_until "Kafka" 60 bundle exec ruby /tmp/railway_helper.rb topics || exit 1
      retry_until "ClickHouse" 60 bundle exec ruby /tmp/railway_helper.rb clickhouse || exit 1
      bundle exec rails db:migrate:primary db:migrate:clickhouse || exit 1
    else
      bundle exec rails db:migrate || exit 1
    fi
    bundle exec rails roles:seed_predefined signup:seed_organization || exit 1
    if [ "${LAGO_CLICKHOUSE_ENABLED:-}" = "true" ] && [ "${LAGO_DEFAULT_EVENT_STORE:-}" = "clickhouse" ] && [ -n "${LAGO_ORG_NAME:-}" ]; then
      # signup:seed_organization doesn't apply LAGO_DEFAULT_EVENT_STORE. Switch the
      # seeded organization to ClickHouse while it has no events in Postgres yet.
      bundle exec rails runner '
        org = Organization.find_by(name: ENV["LAGO_ORG_NAME"])
        if org && !org.clickhouse_events_store? && !Event.where(organization_id: org.id).exists?
          org.update!(clickhouse_events_store: true)
          puts "lago-api: organization #{org.name} uses the ClickHouse event store"
        end' || exit 1
    fi
    rm -f tmp/pids/server.pid
    exec bundle exec rails s -b :: -p "${PORT:-3000}"
    ;;
  worker)
    # Sidekiq runs the background jobs; Karafka consumes the Kafka topics
    # (pay-in-advance charges). If either stops, the container restarts.
    bundle exec karafka server &
    bundle exec sidekiq -C config/sidekiq/sidekiq.yml &
    wait -n
    log "a worker process stopped, restarting the service"
    exit 1
    ;;
  clock)
    exec bundle exec clockwork ./clock.rb
    ;;
  *)
    log "unknown LAGO_ROLE $ROLE (use api, worker or clock)"; exit 1
    ;;
esac
 | Start script for Lago API, Worker and Clock (LAGO_ROLE picks the process) |
| `DATABASE_URL` | Lago API | - | Postgres connection (private network) |
| `LAGO_API_URL` | Lago API | - | Public URL of this API |
| `LAGO_PDF_URL` | Lago API | - | PDF service for invoices (private network) |
| `LAGO_ORG_NAME` | Lago API | Lago | Organization name |
| `LAGO_FRONT_URL` | Lago API | - | Public URL of the Lago web app |
| `LAGO_SMTP_PORT` | Lago API | 587 | SMTP port |
| `REDIS_PASSWORD` | Lago API | (secret) | Redis password |
| `LAGO_CREATE_ORG` | Lago API | true | Create the organization and admin user below on start |
| `LAGO_FROM_EMAIL` | Lago API | - | Sender address for invoice emails (optional, with SMTP below) |
| `LAGO_USE_AWS_S3` | Lago API | true | Store files (invoice PDFs) in the Railway bucket |
| `SECRET_KEY_BASE` | Lago API | (secret) | Rails secret (generated) |
| `LAGO_ORG_API_KEY` | Lago API | (secret) | API key of the organization (generated), for the REST API and SDKs |
| `LAGO_SIDEKIQ_WEB` | Lago API | false | Sidekiq dashboard at /sidekiq. It has no login, keep false on a public domain |
| `LAGO_SMTP_ADDRESS` | Lago API | - | SMTP server (optional) |
| `LAGO_AWS_S3_BUCKET` | Lago API | - | Bucket name |
| `LAGO_AWS_S3_REGION` | Lago API | - | Bucket region |
| `LAGO_SMTP_PASSWORD` | Lago API | (secret) | SMTP password (optional) |
| `LAGO_SMTP_USERNAME` | Lago API | (secret) | SMTP user (optional) |
| `LAGO_DISABLE_SIGNUP` | Lago API | true | Close public sign-up (only the admin above can log in) |
| `LAGO_ORG_USER_EMAIL` | Lago API | admin@example.com | Admin login email |
| `RAILS_LOG_TO_STDOUT` | Lago API | true | Log to stdout |
| `LAGO_AWS_S3_ENDPOINT` | Lago API | - | Bucket endpoint |
| `LAGO_CLICKHOUSE_HOST` | Lago API | - | ClickHouse host (private network) |
| `LAGO_CLICKHOUSE_PORT` | Lago API | 8123 | ClickHouse HTTP port |
| `LAGO_DISABLE_SEGMENT` | Lago API | true | Turn off usage analytics sent to Lago |
| `LAGO_OAUTH_PROXY_URL` | Lago API | https://proxy.getlago.com | Lago's OAuth proxy for integrations |
| `LAGO_REDIS_CACHE_URL` | Lago API | - | Redis for the usage cache |
| `LAGO_RSA_PRIVATE_KEY` | Lago API | - | Base64 RSA private key for logins and webhook signatures. Empty = generated on first start and kept in Postgres |
| `LAGO_ORG_USER_PASSWORD` | Lago API | (secret) | Admin login password (generated). Read it here after deploy |
| `LAGO_CLICKHOUSE_ENABLED` | Lago API | true | Use ClickHouse for events and logs |
| `LAGO_CLICKHOUSE_DATABASE` | Lago API | - | ClickHouse database |
| `LAGO_CLICKHOUSE_PASSWORD` | Lago API | (secret) | ClickHouse password |
| `LAGO_CLICKHOUSE_USERNAME` | Lago API | (secret) | ClickHouse user |
| `LAGO_DEFAULT_EVENT_STORE` | Lago API | clickhouse | Event store for new organizations (clickhouse or postgres) |
| `LAGO_AWS_S3_ACCESS_KEY_ID` | Lago API | - | Bucket access key |
| `LAGO_KAFKA_API_LOGS_TOPIC` | Lago API | api_logs | Kafka topic for API logs (stored in ClickHouse) |
| `LAGO_REDIS_CACHE_PASSWORD` | Lago API | (secret) | Redis password for the cache |
| `LAGO_DISABLE_PDF_GENERATION` | Lago API | false | Skip invoice PDFs |
| `LAGO_ENCRYPTION_PRIMARY_KEY` | Lago API | - | Database encryption key (generated). Don't change it after the first deploy |
| `LAGO_KAFKA_RAW_EVENTS_TOPIC` | Lago API | events_raw | Kafka topic for incoming usage events |
| `LAGO_KAFKA_BOOTSTRAP_SERVERS` | Lago API | - | Kafka broker (private network) |
| `LAGO_AWS_S3_SECRET_ACCESS_KEY` | Lago API | (secret) | Bucket secret key |
| `LAGO_KAFKA_ACTIVITY_LOGS_TOPIC` | Lago API | activity_logs | Kafka topic for activity logs (stored in ClickHouse) |
| `LAGO_KAFKA_SECURITY_LOGS_TOPIC` | Lago API | security_logs | Kafka topic for security logs (stored in ClickHouse) |
| `LAGO_KAFKA_ENRICHED_EVENTS_TOPIC` | Lago API | events_enriched | Kafka topic for events after the events processor |
| `LAGO_ENCRYPTION_DETERMINISTIC_KEY` | Lago API | - | Database encryption key (generated). Don't change it after the first deploy |
| `LAGO_CLICKHOUSE_MIGRATIONS_ENABLED` | Lago API | true | Run ClickHouse migrations on start |
| `LAGO_ENCRYPTION_KEY_DERIVATION_SALT` | Lago API | - | Database encryption salt (generated). Don't change it after the first deploy |
| `LAGO_KAFKA_CATALOG_RAW_EVENTS_TOPIC` | Lago API | catalog_events_raw | Topic name used by older ClickHouse migrations |
| `LAGO_KAFKA_EVENTS_DEAD_LETTER_TOPIC` | Lago API | events_dead_letter | Kafka topic for events the processor couldn't handle |
| `LAGO_KAFKA_PRODUCT_RAW_EVENTS_TOPIC` | Lago API | product_events_raw | Kafka topic for product catalog events (ClickHouse tables need a name) |
| `LAGO_KAFKA_CLICKHOUSE_CONSUMER_GROUP` | Lago API | clickhouse | Consumer group ClickHouse reads Kafka with |
| `LAGO_KAFKA_CATALOG_ENRICHED_EVENTS_TOPIC` | Lago API | catalog_events_enriched | Topic name used by older ClickHouse migrations |
| `LAGO_KAFKA_PRODUCT_ENRICHED_EVENTS_TOPIC` | Lago API | product_events_enriched | Kafka topic for enriched product catalog events |
| `LAGO_KAFKA_ENRICHED_EVENTS_EXPANDED_TOPIC` | Lago API | events_enriched_expanded | Topic name used by older ClickHouse migrations |
| `LAGO_KAFKA_EVENTS_CHARGED_IN_ADVANCE_TOPIC` | Lago API | events_charged_in_advance | Kafka topic for events of pay-in-advance charges |
| `LAGO_KAFKA_PRODUCT_EVENTS_DEAD_LETTER_TOPIC` | Lago API | product_events_dead_letter | Kafka topic for product catalog events that failed |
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
| `KAFKA_SASL_PASSWORD` | Kafka | (secret) | Password for that user (generated) |
| `KAFKA_SASL_USERNAME` | Kafka | (secret) | User for the SASL listener (only used if you add a TCP proxy) |
| `KAFKA_NUM_PARTITIONS` | Kafka | 1 | Partitions for topics that are created automatically |
| `KAFKA_EXTRA_PROPERTIES` | Kafka | - | Extra server.properties lines (one per line), appended last |
| `KAFKA_BOOTSTRAP_SERVERS` | Kafka | - | Bootstrap address for services in this Railway project (private network, plaintext, no auth). Reference it as ${{Kafka.KAFKA_BOOTSTRAP_SERVERS}} |
| `KAFKA_AUTO_CREATE_TOPICS` | Kafka | true | Create a topic automatically on first produce (true/false) |
| `KAFKA_LOG_RETENTION_BYTES` | Kafka | -1 | Size limit per partition in bytes before old segments are deleted. -1 = no limit (watch the volume size) |
| `KAFKA_LOG_RETENTION_HOURS` | Kafka | 168 | How long messages are kept (hours). Default 7 days |
| `POSTGRES_DB` | Postgres | lago | Database name (customers, plans, invoices) |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `ENV` | Events Processor | production | production: read settings from these variables only |
| `DATABASE_URL` | Events Processor | - | Postgres connection (from Lago API) |
| `LAGO_REDIS_CACHE_TLS` | Events Processor | false | Redis TLS (off on the private network) |
| `LAGO_REDIS_CACHE_URL` | Events Processor | - | Redis host:port for the usage cache |
| `LAGO_REDIS_STORE_TLS` | Events Processor | false | Redis TLS (off on the private network) |
| `LAGO_REDIS_STORE_URL` | Events Processor | - | Redis host:port (private network) |
| `LAGO_KAFKA_CONSUMER_GROUP` | Events Processor | lago_events_processor | Kafka consumer group |
| `LAGO_REDIS_CACHE_PASSWORD` | Events Processor | (secret) | Redis password |
| `LAGO_REDIS_STORE_PASSWORD` | Events Processor | (secret) | Redis password |
| `LAGO_KAFKA_RAW_EVENTS_TOPIC` | Events Processor | - | Topic it reads (from Lago API) |
| `LAGO_KAFKA_BOOTSTRAP_SERVERS` | Events Processor | - | Kafka broker (from Lago API) |
| `LAGO_KAFKA_ENRICHED_EVENTS_TOPIC` | Events Processor | - | Topic it writes for ClickHouse (from Lago API) |
| `LAGO_KAFKA_EVENTS_DEAD_LETTER_TOPIC` | Events Processor | - | Topic for failed events (from Lago API) |
| `LAGO_KAFKA_EVENTS_CHARGED_IN_ADVANCE_TOPIC` | Events Processor | - | Topic for pay-in-advance charges (from Lago API) |
| `PORT` | ClickHouse | 8123 | HTTP port |
| `CLICKHOUSE_DB` | ClickHouse | lago | Database for Lago events and logs |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_IMAGE_TAG` | ClickHouse | 26.3 | ClickHouse version. 26.3 LTS: Lago's migrations are refused by 26.8, which rejects some of Lago's table definitions |

## Configuration

- **Start command:** `/bin/bash -c "ruby -e 'File.write(%q(/tmp/run.sh), ENV.fetch(%q(LAGO_RUN_SH)))' && exec bash /tmp/run.sh"`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found; exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --dir /data --maxmemory 512mb --maxmemory-policy noeviction"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv KAFKA_RUN_SH > /tmp/run.sh && exec bash /tmp/run.sh"`
- **Volume:** `/var/lib/kafka`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Other · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/lago-v157)
