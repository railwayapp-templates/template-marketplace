# Deploy HAPI FHIR server on Railway

Protected HAPI FHIR R4 server with durable PostgreSQL storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hapi-fhir-server)

## About

HAPI FHIR is an open-source FHIR server for storing, searching, and exchanging healthcare resources through the standard FHIR R4 API.

This template runs HAPI FHIR JPA Starter 8.10.0 with durable PostgreSQL storage. A Basic Auth Caddy gateway is the only public service, so the upstream server and database remain on Railway's private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| HAPI FHIR | `hapiproject/hapi:v8.10.0-3@sha256:55213612779ab3eeec919226b7bad378f0061ade823393a61d7dd46dd5087a3d` | Worker |
| FHIR Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| HAPI PostgreSQL | `postgres:16.16-alpine@sha256:f2f98726820d0342055351c6e9d36e705f5bfffb3dd53ff556325114b08afb6d` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | HAPI FHIR | 8080 | Private HAPI FHIR HTTP listener. |
| `HIBERNATE_DIALECT` | HAPI FHIR | ca.uhn.fhir.jpa.model.dialect.HapiFhirPostgresDialect | HAPI FHIR PostgreSQL schema dialect. |
| `JAVA_TOOL_OPTIONS` | HAPI FHIR | -XX:InitialRAMPercentage=15.0 -XX:MaxRAMPercentage=55.0 | Bounds the JVM heap relative to Railway's service memory. |
| `SPRING_DATASOURCE_URL` | HAPI FHIR | - | Private PostgreSQL JDBC URL. |
| `HAPI_FHIR_FHIR_VERSION` | HAPI FHIR | R4 | Pins the server API and model to FHIR R4. |
| `HAPI_FHIR_SERVER_ADDRESS` | HAPI FHIR | - | Public FHIR base URL used for generated absolute resource links. |
| `SPRING_DATASOURCE_PASSWORD` | HAPI FHIR | (secret) | Generated PostgreSQL password shared by the database service. |
| `SPRING_DATASOURCE_USERNAME` | HAPI FHIR | (secret) | PostgreSQL application user. |
| `SERVER_FORWARD_HEADERS_STRATEGY` | HAPI FHIR | framework | Honors Railway and Caddy forwarding headers when constructing links. |
| `SPRING_DATASOURCE_DRIVER_CLASS_NAME` | HAPI FHIR | org.postgresql.Driver | Official PostgreSQL JDBC driver. |
| `HAPI_FHIR_TESTER_HOME_SERVER_ADDRESS` | HAPI FHIR | - | Authenticated public FHIR base URL shown in the test UI. |
| `HAPI_FHIR_TESTER_HOME_REFUSE_TO_FETCH_THIRD_PARTY_URLS` | HAPI FHIR | true | Prevents the web tester from fetching arbitrary remote FHIR servers. |
| `PORT` | FHIR Gateway | 8080 | Caddy listener exposed through the Railway domain. |
| `CADDY_CONFIG` | FHIR Gateway | {
  admin off
  auto_https off
  persist_config off
}
:8080 {
  @health {
    path /healthz
    method GET HEAD
  }
  handle @health {
    rewrite * /actuator/health/readiness?
    reverse_proxy http://{$FHIR_UPSTREAM} {
      header_up -Authorization
      header_up -Content-Type
      header_up -Cookie
    }
  }
  @protected not {
    path /healthz
    method GET HEAD
  }
  basic_auth @protected bcrypt "hapi-fhir-gateway" {
    {$FHIR_USERNAME} {$FHIR_PASSWORD_HASH}
  }
  handle {
    reverse_proxy http://{$FHIR_UPSTREAM} {
      header_up -Authorization
    }
  }
} | Audited gateway policy that leaves only GET /healthz anonymous and strips the shared credential upstream; pairs with the start command. |
| `FHIR_PASSWORD` | FHIR Gateway | (secret) | Generated Basic Auth password; store it securely and rotate deliberately. |
| `FHIR_UPSTREAM` | FHIR Gateway | - | Private HAPI FHIR server endpoint. |
| `FHIR_USERNAME` | FHIR Gateway | (secret) | Basic Auth username protecting every FHIR and UI route; letters, digits, dot, dash or underscore. |
| `POSTGRES_DB` | HAPI PostgreSQL | hapi | Database created for HAPI FHIR. |
| `POSTGRES_USER` | HAPI PostgreSQL | (secret) | Database role created for HAPI FHIR. |
| `POSTGRES_PASSWORD` | HAPI PostgreSQL | (secret) | Generated database password referenced by HAPI FHIR. |

## Configuration

- **Healthcheck:** `/fhir/metadata`
- **Start command:** `/bin/sh -ec 'case "${FHIR_USERNAME:-}" in ""|*[!A-Za-z0-9_.-]*) echo "FHIR_USERNAME must be letters, digits, dot, dash or underscore; refusing to start" >&2; exit 64;; esac; [ -n "${FHIR_PASSWORD:-}" ] || { echo "FHIR_PASSWORD must be set; refusing to start" >&2; exit 64; }; case "${FHIR_UPSTREAM:-}" in ""|*[[:space:]]*) echo "FHIR_UPSTREAM must be the private HAPI FHIR host:port; refusing to start" >&2; exit 64;; esac; case "${CADDY_CONFIG:-}" in *__PASSWORD_HASH__*|"") echo "CADDY_CONFIG is empty or still the 1.0.0 template; set it to the 2.0.0 value from template-defaults.json together with this start command" >&2; exit 64;; esac; hash="$(printf "%s\n" "$FHIR_PASSWORD" | caddy hash-password)"; [ -n "$hash" ] || { echo "could not hash the gateway password" >&2; exit 70; }; export FHIR_PASSWORD_HASH="$hash"; unset FHIR_PASSWORD hash; umask 077; mkdir -p /tmp/caddy/config /tmp/caddy/data; printf "%s\n" "$CADDY_CONFIG" >/tmp/caddy/Caddyfile; chown -R nobody:nobody /tmp/caddy; export XDG_CONFIG_HOME=/tmp/caddy/config XDG_DATA_HOME=/tmp/caddy/data; exec setpriv --nnp su -p -s /usr/bin/caddy -- nobody run --config /tmp/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/hapi-fhir-server)
