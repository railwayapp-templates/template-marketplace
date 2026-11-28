# Deploy Apache Guacamole 1.6 Remote Desktop Gateway on Railway

Browser access to RDP, VNC and SSH hosts, with Postgres and TOTP 2FA

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-guacamole-16-remote-desktop-gatew)

## About

Apache Guacamole is a clientless remote desktop gateway: it gives you RDP, VNC, SSH and Telnet sessions in a web browser, with no plugin or client software. This community template runs Guacamole 1.6.0 with its guacd proxy daemon and PostgreSQL 18, creates the database schema for you, and replaces the well-known guacadmin/guacadmin login before Guacamole goes online.

Guacamole has two parts: a Java web application that users sign in to, and guacd, a native daemon that speaks RDP, VNC, SSH and Telnet to your machines and streams the screen to the browser. A database stores users, connections, permissions and session history. Setting it up by hand means running the schema script and changing the default administrator password before anyone else finds the login page. This template does both automatically on the first boot, before Tomcat starts: the schema is loaded in one transaction, the seeded guacadmin account is renamed and given your generated password. guacd and Postgres stay on Railway's private network; only the web application is public. Failed logins are rate-limited by Guacamole's ban extension, and TOTP two-factor authentication is one variable away.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| guacd | `guacamole/guacd:1.6.0@sha256:8974eaa9ba32f713daf311e7cc8cd7e4cdfba1edea39eed75524e78ef4b08f4f` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Guacamole | [baranberkay96/guacamole-railway](https://github.com/baranberkay96/guacamole-railway) (branch: main) (root: /services/guacamole) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | guacamole | Database created on the first boot (Guacamole's database). |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password, generated at deploy. |
| `PORT` | Guacamole | 8080 | Port Tomcat listens on (Railway's healthcheck and domain use it). |
| `GUACD_PORT` | Guacamole | 4822 | guacd port. |
| `BAN_ENABLED` | Guacamole | true | Temporarily ban client addresses after repeated failed logins (Guacamole's ban extension). |
| `TOTP_ENABLED` | Guacamole | false | true = every user must enroll a TOTP authenticator app (two-factor) at the next login. |
| `GUACD_HOSTNAME` | Guacamole | - | guacd proxy daemon on the private network. |
| `WEBAPP_CONTEXT` | Guacamole | ROOT | Serve Guacamole at / instead of /guacamole. |
| `POSTGRESQL_PORT` | Guacamole | - | Postgres port. |
| `POSTGRESQL_DATABASE` | Guacamole | - | Database with Guacamole's users, connections and history. |
| `POSTGRESQL_HOSTNAME` | Guacamole | - | Postgres host on the private network. |
| `POSTGRESQL_PASSWORD` | Guacamole | (secret) | Database password. |
| `POSTGRESQL_USERNAME` | Guacamole | (secret) | Database user. |
| `BAN_ADDRESS_DURATION` | Guacamole | 300 | Ban length in seconds. |
| `REMOTE_IP_VALVE_ENABLED` | Guacamole | true | Take the client address from Railway's proxy header, so bans and login history use real addresses. |
| `BAN_MAX_INVALID_ATTEMPTS` | Guacamole | 5 | Failed logins before an address is banned. |
| `GUACAMOLE_ADMIN_PASSWORD` | Guacamole | (secret) | Administrator password (at least 8 characters). Replaces the published default guacadmin password before Guacamole starts. |
| `GUACAMOLE_ADMIN_USERNAME` | Guacamole | (secret) | Administrator created on the first boot (the seeded guacadmin account is renamed). An invalid name keeps guacadmin. |
| `GUACAMOLE_ADMIN_PASSWORD_RESET` | Guacamole | (secret) | true = set the administrator's password to GUACAMOLE_ADMIN_PASSWORD on the next boot (recovery). Set back to false afterwards. |
| `REMOTE_IP_VALVE_PROTOCOL_HEADER` | Guacamole | x-forwarded-proto | Header that tells Tomcat the request came over HTTPS. |
| `REMOTE_IP_VALVE_INTERNAL_PROXIES` | Guacamole | .* | Trust that header from Railway's edge proxy (the only way in). |
| `REMOTE_IP_VALVE_REMOTE_IP_HEADER` | Guacamole | x-real-ip | Header that carries the client address. |

## Configuration

- **Start command:** `/opt/guacamole/sbin/guacd -f -b :: -l 4822 -L info`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Tags:** guacamole, remote-desktop, rdp, vnc, ssh · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/apache-guacamole-16-remote-desktop-gatew)
