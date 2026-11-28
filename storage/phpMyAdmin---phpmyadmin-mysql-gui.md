# Deploy phpMyAdmin on Railway

phpMyAdmin web GUI for MySQL and MariaDB: browse tables and run SQL.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/phpmyadmin-mysql-gui)

## About

![phpMyAdmin logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/phpmyadmin.png)

phpMyAdmin is the classic web interface for MySQL and MariaDB, used by millions of developers and bundled with almost every PHP hosting panel for over 25 years. This template runs phpMyAdmin on Railway with a public HTTPS URL and a login screen that can connect to any MySQL or MariaDB server, including databases on Railway's private network. Desktop clients like TablePlus cost $99 per device and need setup on every machine. phpMyAdmin on Railway costs about $1–3/month and works from any browser, for your whole team.

---

Railway's built-in Data panel is great for quick looks, but day-to-day database work (bulk edits, imports, exports, user management, running long SQL scripts) is easier in a full client. Installing a desktop tool on every teammate's machine means licences, config and sharing database credentials around. A shared web tool is often simpler.

phpMyAdmin has been the default MySQL admin tool on shared hosting for decades, so most developers already know it. It covers it all in the browser: browse and edit rows, design tables and indexes, run SQL with syntax highlighting, import SQL or CSV files, export backups, and manage users and privileges. On Railway you get HTTPS automatically. Because it runs in the same project as your database, it can connect through the private network (`mysql.railway.internal:3306`) instead of a public TCP proxy.

**Keep it locked down.** The login page is public, and your database credentials are what protect it. Use strong database passwords. To restrict phpMyAdmin to one server, add `PMA_HOST` with your database's private hostname and remove `PMA_ARBITRARY`. You can also delete the public domain when you're not using it and add it back when you need it.

Typical cost: **~$1–3/month** on Railway, since phpMyAdmin only uses resources while someone is working in it. A TablePlus licence is $99 per device.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| phpMyAdmin | `linuxserver/phpmyadmin` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 80 | Port phpMyAdmin listens on; the Railway domain points here. Leave it at 80. |
| `PMA_ARBITRARY` | 1 | Lets you type any MySQL server address on the login page. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/phpmyadmin-mysql-gui)
