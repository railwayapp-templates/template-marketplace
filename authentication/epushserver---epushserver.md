# Deploy epushserver on Railway

ESSL/ZKTeco ePush Server with PostgreSQL for biometric attendance devices

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/epushserver)

## About

epushserver is eSSL's ePush Server, a Java/Tomcat web app that receives attendance logs pushed by eSSL/ZKTeco biometric devices over ADMS. It stores punches in PostgreSQL and gives you a web UI to manage devices, employees and logs. This template runs the app and a PostgreSQL database as two services.

Hosting epushserver means running two services side by side: a Tomcat 9 (JDK 8) container serving the eSSL app at `/iclock/`, and a PostgreSQL container that imports the vendor schema on first boot. Railway builds both from Dockerfiles, generates the database and admin passwords, and wires the app to the database over the private network. Each service gets its own persistent volume: the database files, and the device files and attendance photos. A public HTTPS domain serves the web UI, and a TCP proxy on port 8080 serves devices, which push over plain HTTP.

The setup is locked down by default: the app logs in with a random admin name and password instead of the vendor's `root` / `root`, Tomcat runs as an unprivileged user, and the database accepts only TLS connections from a non-superuser role (the internal `postgres` superuser is refused from the network).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| epush-db | [KeshariPiyush24/epushserver-containerized](https://github.com/KeshariPiyush24/epushserver-containerized) (root: /db) | Database |
| epushserver | [KeshariPiyush24/epushserver-containerized](https://github.com/KeshariPiyush24/epushserver-containerized) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | epush-db | epushserver | Name of the PostgreSQL database created on first start and used by the ePush app. Leave the default unless you need another name. |
| `DATABASE_URL` | epush-db | - | Connection URL over Railway's private network, for services in this project. Filled in automatically; do not change. |
| `POSTGRES_USER` | epush-db | (secret) | Internal PostgreSQL superuser. It is refused from the network; the app and database tools use PGUSER instead. Leave the default. |
| `POSTGRES_PASSWORD` | epush-db | (secret) | Password of the internal PostgreSQL superuser. Generated automatically. The superuser is refused from the network, so it is only usable inside the container; leave it as is. |
| `DATABASE_PUBLIC_URL` | epush-db | - | Connection URL for outside tools (DataGrip, DBeaver, psql) through the public TCP proxy. Paste it into your client as is. Filled in automatically; do not change. |
| `TZ` | epushserver | Asia/Kolkata | Time zone of the app and its logs, as an IANA name (e.g. Asia/Kolkata, UTC). Set it to where your devices are, because attendance timestamps depend on it. |
| `PORT` | epushserver | 8080 | Port the web UI listens on. Railway routes the public HTTPS domain to it, and it is the same port devices reach through the TCP proxy. Leave as 8080. |
| `DB_HOST` | epushserver | - | Private-network hostname of the PostgreSQL service. Filled in automatically; do not change. |
| `DB_NAME` | epushserver | - | PostgreSQL database the app connects to. Linked to POSTGRES_DB on the epush-db service; do not change. |
| `DB_USER` | epushserver | (secret) | PostgreSQL user the app connects as. Linked to PGUSER on the epush-db service; do not change. |
| `JAVA_OPTS` | epushserver | -Xms256m -Xmx1g -XX:+ExitOnOutOfMemoryError | JVM options for Tomcat. -Xmx1g caps the Java heap at 1 GB; raise it (e.g. -Xmx2g) for many devices or large logs, and keep -XX:+ExitOnOutOfMemoryError so the service restarts instead of hanging. |
| `DB_PASSWORD` | epushserver | (secret) | PostgreSQL password the app connects with. Linked to the generated PGPASSWORD on the epush-db service; do not change. |
| `ADMIN_PASSWORD` | epushserver | (secret) | Password of the ePush web UI admin, applied on first start only. Generated randomly on deploy; read it here, then change it in the web UI (Admin -> User Info). |
| `ADMIN_USERNAME` | epushserver | (secret) | Login name of the ePush web UI admin, applied on first start only. Generated randomly on deploy; read it here, or change it later in the web UI (Admin -> User Info). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/iclock/`
- **TCP Proxies:** 8080
- **Volume:** `/data`

**Category:** Authentication · **Languages:** JavaScript, Java, CSS, Shell, TypeScript, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/epushserver)
