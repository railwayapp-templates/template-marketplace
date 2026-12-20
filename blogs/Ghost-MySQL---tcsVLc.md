# Deploy Ghost + MySQL on Railway

Ghost 6 blog and newsletter platform with MySQL 8 and a persistent volume.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tcsVLc)

## About

[Ghost](https://ghost.org/) is an open-source publishing platform for blogs, newsletters and paid memberships, and an alternative to Medium, Substack and WordPress. It includes a modern editor, email newsletters, member subscriptions and engagement analytics.

This template deploys the official Ghost Docker image (Ghost 6, Alpine) with a persistent volume for themes, images and settings, and a separate MySQL 8 database, which is what Ghost recommends for production. Ghost connects to MySQL over Railway's private network. Once deployed, open `https://<your-domain>/ghost` to create the owner account and set up your site.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:8` | Database |
| ghost | `ghost:6-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Railway TCP Proxy Domain. |
| `MYSQLPORT` | MySQL | - | MySQL TCP Proxy port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used for the Data panel. |
| `MYSQL_URL` | MySQL | - | URL to connect to MySQL DB, used for Data panel. |
| `MYSQLDATABASE` | MySQL | - | Default database, used for Data panel. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used for Data panel. |
| `MYSQL_DATABASE` | MySQL | railway | Database to be created on image startup. |
| `MYSQL_PRIVATE_URL` | MySQL | - | URL to connect to MySQL DB, used for Data panel. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL DB. |
| `url` | ghost | - | Public URL of the blog. Change it if you add a custom domain. |
| `PORT` | ghost | 2368 | Port Ghost listens on. |
| `mail__from` | ghost | - | Sender address for transactional emails, e.g. noreply@yourdomain.com. Optional. |
| `mail__transport` | ghost | SMTP | Mail transport; leave as SMTP. |
| `database__client` | ghost | mysql | Database driver. |
| `mail__options__host` | ghost | - | SMTP server host. Optional. |
| `mail__options__port` | ghost | - | SMTP server port, e.g. 587. Optional. |
| `mail__options__auth__pass` | ghost | - | SMTP password. Optional. |
| `mail__options__auth__user` | ghost | (secret) | SMTP username. Optional. |
| `database__connection__host` | ghost | - | MySQL host on Railway's private network. |
| `database__connection__port` | ghost | 3306 | MySQL port on the private network. |
| `database__connection__user` | ghost | (secret) | MySQL user. |
| `database__connection__database` | ghost | - | MySQL database name. |
| `database__connection__password` | ghost | (secret) | MySQL password, referenced from the MySQL service. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0`
- **TCP Proxies:** 3306
- **Volume:** `/var/lib/mysql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/ghost/content`

**Category:** Blogs

[View on Railway →](https://railway.com/deploy/tcsVLc)
