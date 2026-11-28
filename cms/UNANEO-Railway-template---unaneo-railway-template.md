# Deploy UNA/NEO Railway template on Railway

UNA as old frontent and API backend, NEO as React frontend.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/unaneo-railway-template)

## About

UNA is an open-source community platform with modular apps for profiles, groups, events, forums, videos, marketplace and courses. NEO is its modern Next.js web client. This template deploys UNA (backend and API), NEO (frontend) and MariaDB, pre-wired together, so you get a working social network in minutes.

The template runs three services. The `una` service is a PHP 8.3 + Apache container with FFmpeg. On first start it waits for MariaDB, installs UNA with its bundled modules and creates the admin account. On every start it enables the JSON API, registers the API key and allowed origins for NEO, and runs UNA's scheduler every minute. The `neo` service builds the Next.js client against your public URLs and calls UNA through a key-authenticated API. MariaDB stores all data. After deployment, open the NEO domain and sign in as admin.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| db | `mariadb:13.0.2` | Database |
| mail | `namshi/smtp` | Worker |
| una | [unacms/una-hosting-railway-template](https://github.com/unacms/una-hosting-railway-template) (root: /services/una) | Web service |
| jot | [unacms/una-hosting-railway-template](https://github.com/unacms/una-hosting-railway-template) (root: /services/jot) | Web service |
| soketi | `quay.io/soketi/soketi:e446df8e3e06b8430d75cf58555bc409bf240a4e-16-alpine` | Web service |
| phpmyadmin | [unacms/una-hosting-railway-template](https://github.com/unacms/una-hosting-railway-template) (root: /services/phpmyadmin) | Web service |
| neo | [unacms/una-hosting-railway-template](https://github.com/unacms/una-hosting-railway-template) (root: /services/neo) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | db | (secret) | Database user that the UNA app uses to connect to MariaDB. |
| `MARIADB_DATABASE` | db | una | Name of the MariaDB database created for UNA. |
| `MARIADB_PASSWORD` | db | (secret) | Generated password for the app database user. |
| `MARIADB_ROOT_PASSWORD` | db | (secret) | Generated root password for MariaDB. |
| `PORT` | mail | 25 | SMTP port the mail relay listens on (25). |
| `MAILNAME` | mail | - | Mail hostname the relay identifies as, taken from the una service public domain. |
| `RELAY_NETWORKS` | mail | :fd12::::/16 | Networks allowed to relay mail through this SMTP server (private network only). |
| `PORT` | una | 80 | Port the UNA web server (Apache) listens on (80). |
| `HTTPS` | una | on | Set to on to make UNA generate https links. |
| `UNA_KEY` | una | - | Secret key for the UNA installation, taken from the una service. |
| `UNA_DB_PWD` | una | - | Database password, taken from the db service. |
| `UNA_SECRET` | una | (secret) | Secret used by UNA for signing, taken from the una service. |
| `UNA_DB_HOST` | una | - | Database host, the private domain of the db service. |
| `UNA_DB_NAME` | una | - | Database name, taken from the db service. |
| `UNA_DB_PORT` | una | 3306 | Database port (3306 for MariaDB). |
| `UNA_DB_USER` | una | (secret) | Database user, taken from the db service. |
| `SOKETI_SECRET` | una | (secret) | Soketi app secret, taken from the soketi service. |
| `UNA_ADMIN_PWD` | una | - | Password for the UNA admin account, taken from the una service. |
| `UNA_HTTP_HOST` | una | - | Public domain of the UNA site, taken from the una service. |
| `UNA_SMTP_HOST` | una | - | Mail relay host, the private domain of the mail service. |
| `UNA_SMTP_PORT` | una | 25 | Mail relay SMTP port (25). |
| `UNA_SITE_EMAIL` | una | - | Site email address used by UNA, taken from the una service. |
| `UNA_SITE_TITLE` | una | - | Title of the UNA site, taken from the una service. |
| `UNA_ZIP_FOLDER` | una | UNA-Spacenook-v.15.0.0-RC4 | Folder name of the UNA release package to install. |
| `NEO_UNA_API_KEY` | una | (secret) | Generated API key that NEO uses to access UNA. |
| `UNA_ADMIN_EMAIL` | una | - | Email address of the UNA admin account, taken from the una service. |
| `UNA_SOCKETS_URL` | una | - | Public URL of the soketi websocket server. |
| `UNA_SKIP_REDIRECT` | una | on | Set to on to skip the redirect to the install page. |
| `UNA_JOT_JWT_SECRET` | una | (secret) | JWT secret for jot client tokens, taken from the jot service. |
| `UNA_JOT_SERVER_URL` | una | - | Public URL of the jot real-time server. |
| `UNA_ZIP_DOWNLOAD_URL` | una | https://github.com/unacms/UNA/releases/download/15.0.0-RC4/UNA-Spacenook-v.15.0.0-RC4.zip | Download URL of the UNA release package zip. |
| `PORT` | jot | 5000 | Port the jot server listens on (5000). |
| `JOT_JWT_SECRET` | jot | (secret) | Generated secret used to sign client JWT tokens. |
| `PORT` | soketi | 6001 | Port the soketi websocket server listens on (6001). |
| `SOKETI_HOST` | soketi | 0.0.0.0 | Network interface soketi binds to (0.0.0.0 = all interfaces). |
| `SOKETI_DEFAULT_APP_ID` | soketi | main | ID of the default Pusher-compatible app used by UNA and NEO. |
| `SOKETI_DEFAULT_APP_KEY` | soketi | main | Public key of the default Pusher-compatible app. |
| `SOKETI_DEFAULT_APP_SECRET` | soketi | (secret) | Generated secret of the default Pusher-compatible app. |
| `SOKETI_DEFAULT_APP_ENABLE_CLIENT_MESSAGES` | soketi | true | Allows clients to send messages directly over websocket channels. |
| `PORT` | phpmyadmin | 80 | Port the phpMyAdmin web server listens on (80). |
| `PMA_HOST` | phpmyadmin | - | Database host, the private domain of the db service. |
| `PMA_PORT` | phpmyadmin | 3306 | Database port phpMyAdmin connects to (3306 for MariaDB). |
| `UPLOAD_LIMIT` | phpmyadmin | 200M | Maximum file size allowed for uploads in phpMyAdmin. |
| `PORT` | neo | 3000 | Port the NEO Next.js server listens on (3000). |
| `logo` | neo | - | Logo reference for the NEO client, defined in the neo service. |
| `UNA_URL` | neo | - | Public URL of the UNA service, taken from the una service. |
| `UNA_API_KEY` | neo | (secret) | UNA API key, taken from the una service (NEO_UNA_API_KEY). |
| `NEO_IMAGE_HOST` | neo | - | Host serving UNA images, the public domain of the una service. |
| `NEXT_PUBLIC_UNA_URL` | neo | - | Public URL of the UNA service for the browser, from the una service. |
| `join_text_component` | neo | - | Join text component for NEO, defined in the neo service. |
| `global_css_component` | neo | - | Global CSS component for NEO, defined in the neo service. |
| `splash_text_component` | neo | - | Splash text component for NEO, defined in the neo service. |
| `NEXT_PUBLIC_SOCKETS_KEY` | neo | - | Soketi app key for websockets, taken from the soketi service. |
| `NEXT_PUBLIC_SOCKETS_HOST` | neo | - | Public domain of the soketi service, used for websockets. |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthcheck.php`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www`
- **Healthcheck:** `/primus/info`
- **Healthcheck:** `/`

**Category:** CMS · **Languages:** JavaScript, Dockerfile, Shell, PHP

[View on Railway →](https://railway.com/deploy/unaneo-railway-template)
