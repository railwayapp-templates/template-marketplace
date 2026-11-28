# Deploy HumHub on Railway

Run a private social network with spaces, posts and modules.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/humhub-social-intranet)

## About

![HumHub logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/humhub.svg)

HumHub is an open source **social network and intranet** for companies, associations, schools and communities. People join spaces for teams or projects, share posts, files and polls in an activity stream, comment and like, follow each other, and get notified about what matters. A marketplace of modules adds a wiki, calendar, tasks, messenger, gallery and more. HumHub is dual-licensed: the community edition is AGPL-3.0-only, with a paid Professional Edition. It has about 6,800 GitHub stars, and 1.19.4 shipped in November 2026. This template runs the official HumHub image on its stable channel with MySQL 9.4 and a Mailpit inbox for testing email, installs the database and creates the admin account before the site goes live. Slack Pro costs $8.75 per user per month billed monthly. HumHub on Railway costs about $10–15/month for your whole network.

---

Email threads and chat channels are poor places to keep a company's knowledge, announcements and team spaces. Hosted social intranets charge per user and keep your internal conversations on their servers. HumHub gives you a private social network on your own domain.

**Spaces.** Create open or private spaces for teams, departments, projects or interest groups, each with its own stream, members and modules.

**Activity stream.** Posts with files, mentions, topics and polls, plus comments, likes and pinned content.

**Profiles and directory.** User profiles with custom fields, a people directory, following and friendships.

**Notifications.** Web and email notifications with per-user settings, plus a daily or weekly digest.

**Modules.** Add a wiki, calendar, tasks, messenger, gallery, news, surveys, files and more from the built-in marketplace.

**Permissions.** Groups, roles and space-level permissions decide who can see, post and manage.

**Themes and branding.** Change logos, colors and themes to match your organization.

**Mobile.** HumHub works in mobile browsers and has an official app for iOS and Android.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:9.4` | Database |
| mailpit | `axllent/mailpit:latest` | Web service |
| humhub | [gridalpha/humhub-railway](https://github.com/gridalpha/humhub-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPORT` | MySQL | 3306 | Data panel alias, not read by the server |
| `MYSQLUSER` | MySQL | root | Data panel alias, not read by the server |
| `MYSQL_URL` | MySQL | - | Private connection string |
| `MYSQLDATABASE` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPASSWORD` | MySQL | (secret) | Data panel alias, not read by the server |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first boot |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password, read by the server |
| `TZ` | mailpit | UTC | Timestamp timezone |
| `PORT` | mailpit | 8025 | Web inbox port Railway probes |
| `MP_UI_AUTH` | mailpit | - | Basic auth on the inbox |
| `MP_DATABASE` | mailpit | /data/mailpit.db | Message store on the volume |
| `MP_MAX_MESSAGES` | mailpit | 2000 | Messages retained before rotation |
| `MP_UI_BIND_ADDR` | mailpit | [::]:8025 | Dual-stack listener for the inbox |
| `MP_SMTP_BIND_ADDR` | mailpit | [::]:1025 | Dual-stack SMTP listener for peers |
| `PORT` | humhub | 8080 | Port FrankenPHP binds and Railway probes |
| `HUMHUB_SITE_NAME` | humhub | HumHub | Network name in header and mail |
| `HUMHUB_SMTP_HOST` | humhub | - | SMTP server hostname |
| `HUMHUB_SMTP_PORT` | humhub | 1025 | SMTP server port |
| `HUMHUB_ADMIN_EMAIL` | humhub | admin@example.com | First administrator email address |
| `HUMHUB_SYSTEM_EMAIL` | humhub | - | From address on system mail |
| `HUMHUB_ADMIN_PASSWORD` | humhub | (secret) | First administrator password |
| `HUMHUB_ADMIN_USERNAME` | humhub | (secret) | First administrator login |
| `HUMHUB_PHP_MEMORY_LIMIT` | humhub | 512M | PHP memory limit |
| `HUMHUB_ENABLE_REGISTRATION` | humhub | false | Open anonymous sign-up |
| `HUMHUB_DOCKER__NUMPROCS_WORKER` | humhub | 2 | Background queue worker processes |
| `HUMHUB_CONFIG__COMPONENTS__DB__DSN` | humhub | - | PDO connection string |
| `HUMHUB_CONFIG__COMPONENTS__DB__PASSWORD` | humhub | (secret) | Database password |
| `HUMHUB_CONFIG__COMPONENTS__DB__USERNAME` | humhub | (secret) | Database user |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/livez`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/user/auth/login`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/humhub-social-intranet)
