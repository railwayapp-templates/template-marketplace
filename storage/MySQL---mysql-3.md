# Deploy MySQL on Railway

MySQL LTS [Dec '26] | Deploy a MySQL Database service | Stable

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mysql-3)

## About

Deploy **MySQL LTS** on Railway in one click: Oracle's current long-term support release (9.7 LTS, supported to April 2034), tracking the official `mysql:lts` tag so a redeploy picks up LTS patch releases. One service, a persistent volume, private networking, and connection variables already wired for your app.

| | |
|---|---|
| Version | MySQL LTS (official image `mysql:lts`, currently 9.7.4.1) |
| Support window | LTS to April 2034 (MySQL 8.0 reached end of life in April 2026) |
| Live tested | 2026-12-09: fresh deploy, authenticated round trip, wrong password rejected, data intact after restart |
| Default database | `railway` |
| Backups | Not included (see FAQ) |

The database runs as a single Railway service with a persistent volume at `/var/lib/mysql`, reachable from your other services over private networking at `mysql.railway.internal:3306`, and from outside Railway through the TCP proxy on port 3306. The start command matches Railway's official MySQL template (native AIO off, binary log off, performance schema off, 1G buffer pool), so the behaviour is the familiar one. The difference is the version: the current 9.7 LTS line via `mysql:lts`, instead of the floating `mysql:8` tag.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:lts` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MYSQLHOST` | - | Private hostname of this MySQL service. |
| `MYSQLPORT` | 3306 | Port MySQL listens on. |
| `MYSQLUSER` | - | App user name for other services. |
| `MYSQL_URL` | - | Connection string for other services in the same project. |
| `MYSQL_USER` | (secret) | Optional app user, created on first start when MYSQL_PASSWORD is also set. |
| `MYSQLDATABASE` | - | Default database name for other services. |
| `MYSQLPASSWORD` | (secret) | App user password for other services. |
| `MYSQL_DATABASE` | railway | Default database created on first start. |
| `MYSQL_PASSWORD` | (secret) | Optional app user password. |
| `MYSQL_ROOT_PASSWORD` | (secret) | Generated at deploy time. The root account password. Back it up outside Railway. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/mysql-3)
