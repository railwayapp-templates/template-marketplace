# Deploy Grafana 13.3 + ClickHouse 26.8 on Railway

Grafana with the ClickHouse plugin, datasource and dashboard ready

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/grafana-133-clickhouse-268)

## About

Grafana is the open-source platform for dashboards, alerts and data exploration. ClickHouse is a fast open-source column database for analytics, logs and time series. Together they make a self-hosted analytics and observability stack: load events, logs or metrics into ClickHouse and chart them in Grafana with plain SQL.

Grafana needs the ClickHouse data source plugin, a data source configured with the database's host and credentials, and persistent storage for its own database of users and dashboards. ClickHouse needs a volume, a password on its account, and settings that keep its internal log tables from filling a small disk. On Railway the two also have to reach each other over the IPv6 private network. A fresh Grafana logs in with `admin`/`admin`, so the password should be changed before the URL is shared.

This template does all of that at deploy. The official ClickHouse plugin is installed at a pinned version, the data source is provisioned and connected over the private network, and a starter dashboard shows what is in ClickHouse. The admin password is generated, sign-up is off, and both services keep their data on volumes.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Grafana | `grafana/grafana:13.3.2` | Web service |
| ClickHouse | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/clickhouse/clickhouse) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Grafana | 3000 | Port Grafana listens on |
| `GF_LOG_MODE` | Grafana | console | Log to the console (Railway logs) |
| `CLICKHOUSE_DB` | Grafana | - | Default database of the data source |
| `GRAFANA_RUN_SH` | Grafana | # Grafana for Railway: provisions the ClickHouse data source and the starter
# dashboard from the variables below, then starts Grafana. Runs on every start,
# so changing a CLICKHOUSE_* variable and redeploying updates the data source.
set -eu
P="${GF_PATHS_PROVISIONING:-/etc/grafana/provisioning}"
mkdir -p "$P/datasources" "$P/dashboards" /etc/grafana/dashboards
cat > "$P/datasources/clickhouse.yaml" <<'YAML'
apiVersion: 1
datasources:
  - name: ClickHouse
    uid: clickhouse
    type: grafana-clickhouse-datasource
    isDefault: true
    editable: false
    jsonData:
      host: ${CLICKHOUSE_HOST}
      port: ${CLICKHOUSE_PORT}
      protocol: http
      secure: false
      username: ${CLICKHOUSE_USER}
      defaultDatabase: ${CLICKHOUSE_DB}
    secureJsonData:
      password: ${CLICKHOUSE_PASSWORD}
YAML
cat > "$P/dashboards/clickhouse.yaml" <<'YAML'
apiVersion: 1
providers:
  - name: clickhouse
    folder: ClickHouse
    type: file
    allowUiUpdates: false
    options:
      path: /etc/grafana/dashboards
YAML
printenv GRAFANA_DASHBOARD_JSON > /etc/grafana/dashboards/clickhouse-overview.json
exec /run.sh
 | Start script: provisions the ClickHouse data source and dashboard, then starts Grafana |
| `CLICKHOUSE_HOST` | Grafana | - | ClickHouse host for the data source (private network) |
| `CLICKHOUSE_PORT` | Grafana | - | ClickHouse HTTP port |
| `CLICKHOUSE_USER` | Grafana | (secret) | ClickHouse user for the data source |
| `GF_SERVER_ROOT_URL` | Grafana | - | Public URL of Grafana. Change it when you add a custom domain |
| `CLICKHOUSE_PASSWORD` | Grafana | (secret) | ClickHouse password for the data source |
| `GF_SERVER_HTTP_PORT` | Grafana | - | Port Grafana listens on |
| `GF_SECURITY_ADMIN_USER` | Grafana | (secret) | Admin user name. Set on the first start only |
| `GF_USERS_ALLOW_SIGN_UP` | Grafana | false | Let visitors create accounts (false: only the admin adds users) |
| `GRAFANA_DASHBOARD_JSON` | Grafana | {
 "uid": "clickhouse-overview",
 "title": "ClickHouse overview",
 "tags": [
  "clickhouse"
 ],
 "timezone": "browser",
 "schemaVersion": 41,
 "refresh": "30s",
 "time": {
  "from": "now-6h",
  "to": "now"
 },
 "panels": [
  {
   "id": 1,
   "type": "text",
   "title": "Getting started",
   "gridPos": {
    "x": 0,
    "y": 0,
    "w": 24,
    "h": 5
   },
   "options": {
    "mode": "markdown",
    "content": "This dashboard reads ClickHouse's own system tables, so it works on an empty database.\n\nLoad your data into ClickHouse (connection details are in the **ClickHouse** service variables: `CLICKHOUSE_URL` inside Railway, `CLICKHOUSE_PUBLIC_URL` from outside), then build panels with the **ClickHouse** data source: *Dashboards > New > Add visualization*. This dashboard is provisioned and read-only; use *Save as* to make an editable copy."
   }
  },
  {
   "id": 2,
   "type": "stat",
   "title": "ClickHouse version",
   "gridPos": {
    "x": 0,
    "y": 5,
    "w": 6,
    "h": 4
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 1,
     "queryType": "table",
     "rawSql": "SELECT version() AS version"
    }
   ],
   "options": {
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ],
     "fields": "/^version$/"
    },
    "colorMode": "none"
   }
  },
  {
   "id": 3,
   "type": "stat",
   "title": "Uptime",
   "gridPos": {
    "x": 6,
    "y": 5,
    "w": 6,
    "h": 4
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 1,
     "queryType": "table",
     "rawSql": "SELECT uptime() AS uptime"
    }
   ],
   "fieldConfig": {
    "defaults": {
     "unit": "s"
    },
    "overrides": []
   },
   "options": {
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ]
    },
    "colorMode": "none"
   }
  },
  {
   "id": 4,
   "type": "stat",
   "title": "Data on disk",
   "gridPos": {
    "x": 12,
    "y": 5,
    "w": 6,
    "h": 4
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 1,
     "queryType": "table",
     "rawSql": "SELECT sum(bytes_on_disk) AS bytes FROM system.parts WHERE active"
    }
   ],
   "fieldConfig": {
    "defaults": {
     "unit": "bytes"
    },
    "overrides": []
   },
   "options": {
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ]
    },
    "colorMode": "none"
   }
  },
  {
   "id": 5,
   "type": "stat",
   "title": "Rows stored",
   "gridPos": {
    "x": 18,
    "y": 5,
    "w": 6,
    "h": 4
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 1,
     "queryType": "table",
     "rawSql": "SELECT sum(rows) AS rows FROM system.parts WHERE active AND database != 'system'"
    }
   ],
   "fieldConfig": {
    "defaults": {
     "unit": "short"
    },
    "overrides": []
   },
   "options": {
    "reduceOptions": {
     "calcs": [
      "lastNotNull"
     ]
    },
    "colorMode": "none"
   }
  },
  {
   "id": 6,
   "type": "timeseries",
   "title": "Queries per minute",
   "gridPos": {
    "x": 0,
    "y": 9,
    "w": 12,
    "h": 8
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 0,
     "queryType": "timeseries",
     "rawSql": "SELECT toStartOfMinute(event_time) AS time, count() AS queries\nFROM system.query_log\nWHERE $__timeFilter(event_time) AND type = 'QueryFinish'\nGROUP BY time ORDER BY time"
    }
   ]
  },
  {
   "id": 7,
   "type": "timeseries",
   "title": "Failed queries per minute",
   "gridPos": {
    "x": 12,
    "y": 9,
    "w": 12,
    "h": 8
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 0,
     "queryType": "timeseries",
     "rawSql": "SELECT toStartOfMinute(event_time) AS time, count() AS failed\nFROM system.query_log\nWHERE $__timeFilter(event_time) AND type IN ('ExceptionBeforeStart', 'ExceptionWhileProcessing')\nGROUP BY time ORDER BY time"
    }
   ]
  },
  {
   "id": 8,
   "type": "table",
   "title": "Largest tables",
   "gridPos": {
    "x": 0,
    "y": 17,
    "w": 24,
    "h": 9
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 1,
     "queryType": "table",
     "rawSql": "SELECT database, table, sum(rows) AS rows, sum(bytes_on_disk) AS bytes_on_disk,\n  round(sum(data_uncompressed_bytes) / greatest(sum(data_compressed_bytes), 1), 1) AS compression_ratio\nFROM system.parts WHERE active AND database != 'system'\nGROUP BY database, table ORDER BY bytes_on_disk DESC LIMIT 50"
    }
   ],
   "fieldConfig": {
    "defaults": {},
    "overrides": [
     {
      "matcher": {
       "id": "byName",
       "options": "bytes_on_disk"
      },
      "properties": [
       {
        "id": "unit",
        "value": "bytes"
       }
      ]
     }
    ]
   }
  },
  {
   "id": 9,
   "type": "table",
   "title": "Slowest queries (time range)",
   "gridPos": {
    "x": 0,
    "y": 26,
    "w": 24,
    "h": 9
   },
   "datasource": {
    "type": "grafana-clickhouse-datasource",
    "uid": "clickhouse"
   },
   "targets": [
    {
     "refId": "A",
     "datasource": {
      "type": "grafana-clickhouse-datasource",
      "uid": "clickhouse"
     },
     "editorType": "sql",
     "format": 1,
     "queryType": "table",
     "rawSql": "SELECT event_time, query_duration_ms, read_rows, formatReadableSize(memory_usage) AS memory, user, substring(query, 1, 300) AS query\nFROM system.query_log\nWHERE $__timeFilter(event_time) AND type = 'QueryFinish' AND query_kind = 'Select'\nORDER BY query_duration_ms DESC LIMIT 20"
    }
   ]
  }
 ]
} | Starter dashboard 'ClickHouse overview' (provisioned, read-only) |
| `GF_AUTH_ANONYMOUS_ENABLED` | Grafana | false | Show dashboards without login |
| `GF_PLUGINS_PREINSTALL_SYNC` | Grafana | grafana-clickhouse-datasource@4.23.5 | Plugins installed before Grafana starts (the ClickHouse data source, pinned) |
| `GF_SECURITY_ADMIN_PASSWORD` | Grafana | (secret) | Admin password (generated). Read it here after deploy. Set on the first start only; change it later in Grafana |
| `GF_ANALYTICS_REPORTING_ENABLED` | Grafana | false | Send anonymous usage stats to Grafana Labs |
| `PORT` | ClickHouse | 8123 | HTTP port ClickHouse listens on |
| `CLICKHOUSE_DB` | ClickHouse | default | Database to create on startup (Grafana's default database) |
| `CLICKHOUSE_URL` | ClickHouse | - | Connection URL for other services in the project (private network) |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user (replaces the 'default' user) |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_IMAGE_TAG` | ClickHouse | - | ClickHouse version. Empty = newest LTS tested with this template. Check tags at https://hub.docker.com/r/clickhouse/clickhouse-server |
| `CLICKHOUSE_PUBLIC_URL` | ClickHouse | - | Connection URL from outside Railway (public domain, HTTPS), for loading data |

## Configuration

- **Start command:** `/bin/sh -c "printenv GRAFANA_RUN_SH > /tmp/run.sh && exec sh /tmp/run.sh"`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/grafana`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/grafana-133-clickhouse-268)
