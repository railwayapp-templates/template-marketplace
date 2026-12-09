# Deploy MySQL on Railway

MySQL 9.7.4.1 LTS [Dec '26] | (MySQL9/9.7/LTS) Self Host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mysql-2)

## About

Deploy **MySQL 9.7.4.1 LTS** on Railway in one click: Oracle's current long-term support release, supported to April 2034, pinned exactly by digest so every deploy runs the same tested build. One service, a persistent volume, private networking, and connection variables already wired for your app.

| | |
|---|---|
| Version | MySQL 9.7.4.1 LTS (official image `mysql:9.7.4.1`, digest pinned) |
| Support window | LTS to April 2034 (MySQL 8.0 reached end of life in April 2026) |
| Live tested | 2026-12-09: fresh deploy, authenticated round trip, wrong password rejected, data intact after restart |
| Default database | `railway` |
| Backups | Not included (see FAQ) |

The database runs as a single Railway service with a persistent volume at `/var/lib/mysql`, reachable from your other services over private networking at `mysql.railway.internal:3306`, and from outside Railway through the TCP proxy on port 3306. The start command matches Railway's official MySQL template (native AIO off, binary log off, performance schema off, 1G buffer pool), so the behaviour is the familiar one. The difference is the version: 9.7 LTS pinned exactly, instead of the floating `mysql:8` tag.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:9.7.4.1@sha256:b0007ee20ed1ad58819dda860ec0c5959bb649f2bcfaf5f772ba568a7b950afb` | Database |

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

[View on Railway →](https://railway.com/deploy/mysql-2)
