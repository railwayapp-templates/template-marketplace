# Deploy SMSGate Production Template on Railway

[Updated Nov 2026] SMSGate - Turn your phone into a private SMS gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/smsgate-production-template)

## About

SMSGate (SMS Gateway for Android™) "turns your smartphone into an SMS gateway for sending and receiving messages via API." Your apps call a REST API, the phone sends the SMS from its own SIM card, and delivery reports and incoming messages come back as webhooks. This template is your own private SMSGate server with a web dashboard.

Hosting SMSGate means running the server that sits between your apps and your phones. The API server takes requests from your apps and from the Android app, a background worker cleans up old messages, devices and tokens, and MySQL stores everything. The web dashboard lets you send messages, follow delivery and manage phones, webhooks and API tokens from the browser. The phone needs an HTTPS address to reach the server; Railway gives you one. Only phones that know the private token generated at deploy time can register, and message content stays on your server. To wake the phone, the server sends a push through the public SMSGate relay; with SSE Only in the app no push is used at all.

### Features

From the [SMSGate app README](https://github.com/capcom6/android-sms-gateway):

📱 Core Functionality:

- 📝 **No personal information required:** Creating an account needs no email or personal details. In cloud mode the device is registered only after you sign up or sign in; in local mode you don't need an account at all!
- 📨 **Send and Receive SMS via API:** Use [our API](https://docs.sms-gate.app/integration/api/) to send messages directly from your applications or services.
- 🤖 **Support for Android 5.0 and above:** Compatible with Android 5.0 and later versions. [See Android 15 Note](https://docs.sms-gate.app/faq/general/#does-the-app-support-android-15)
- 👤 **Explicit device registration:** The device never registers itself in the background — in cloud mode you always sign up or sign in first.
- 🗑️ **Unregister device:** Remove the cloud registration from the device at any time, and sign up or sign in again whenever you need the cloud server.

💬 Message Handling:

- 📜 **Multipart messages:** Send long messages with auto-partitioning.
- 📊 **Message status tracking:** Monitor the status of sent messages in real-time.
- 📥 **Incoming messages viewer:** View all received SMS, Data SMS, and MMS messages directly in the app with organized tabs and statistics.
- 🔔 **Real-time incoming message notifications:** Receive instant SMS and MMS notifications via webhooks.
- 📖 **Read received messages:** Access [previously received messages](https://docs.sms-gate.app/features/reading-messages/) via the same webhooks used for real-time notifications.
- 📎 **MMS download notifications:** Receive webhook notifications when MMS messages are fully downloaded, including message body and attachments.
- 📤 **Send MMS messages via API:** Send multimedia messages (images, audio, video, files) as Base64-encoded attachments, with an optional subject and text body.
- 🖼️ **Received MMS attachments:** Attachments of received MMS messages are stored on the device and can be fetched through the inbox API. Attachments larger than the configurable inline size limit (*Settings → Inbox*, 1 MiB by default) are kept on the device and omitted from webhook payloads and cloud uploads.
- 📦 **Batch webhook events:** Receive batched webhook deliveries when multiple messages arrive at once, reducing the number of requests.
- 🛑 **Cancel pending messages:** Cancel queued messages before they are sent.
- 🔍 **Message filtering:** Filter the messages list by state (pending, sent, delivered, failed) and type (SMS, MMS, Data SMS) to find messages quickly.
- ⏳ **Send rate limiting:** Restrict the number of messages sent per period (e.g., per 30 minutes) to avoid operator throttling.
- ⏰ **Message scheduling:** Schedule messages for future delivery using the optional `scheduleAt` field (it must be a future timestamp).

🔒 Security and Privacy:

- 🔐 **End-to-end encryption:** Encrypts message content and recipients' phone numbers before sending them to the API and decrypts them on the device.
- 🏢 **Private server support:** Use a backend server in your own infrastructure for enhanced security.

🔧 Advanced Features:

- 💳 **Multiple SIM card support:** Supports devices with [multiple SIM cards](https://docs.sms-gate.app/features/multi-sim/).
- 📱📱 **Multiple device support:** Connect [multiple devices](https://docs.sms-gate.app/features/multi-device/) to the same account with Cloud or Private server. Messages sent via the server are distributed across all connected devices.
- 💾 **Data SMS support:** Send and receive binary [data payloads](https://docs.sms-gate.app/features/data-sms/) via SMS for IoT commands, encrypted messages, and other specialized use cases.
- 🕐 **Working hours scheduling:** Restrict message delivery to configurable time windows, automatically pausing the queue outside of them.
- 🔄 **Reliable background capture:** SMS, data SMS, and MMS receivers are declared in the manifest and enabled while the gateway runs, so incoming messages are still delivered if the system kills the app process.

🔌 Integration:

- 🪝 **Webhooks:** Set up [webhooks](https://docs.sms-gate.app/features/webhooks/) to be triggered on specified events.
- 📊 **Webhook queue diagnostics:** Inspect the webhook delivery queue in-app to see pending deliveries, retries, and their status.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SMSGate | `ghcr.io/android-sms-gateway/server:v1.52.7` | Web service |
| MySQL | `mysql:8` | Database |
| SMSGate Dashboard | `ghcr.io/android-sms-gateway/web-dashboard:v0.6.3` | Web service |
| SMSGate Worker | `ghcr.io/android-sms-gateway/server:v1.52.7` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | SMSGate | 3000 | Port the SMSGate API listens on inside the container; the public domain routes to it and the healthcheck uses it. |
| `JWT__SECRET` | SMSGate | (secret) | Signs JWT access tokens for the 3rd-party API (POST /api/3rdparty/v1/auth/token). Generated on deploy. Empty disables JWT; Basic auth keeps working. |
| `HTTP__LISTEN` | SMSGate | - | Listen address of the API, built from PORT. Leave as is. |
| `GATEWAY__MODE` | SMSGate | private | Server mode. "private" only lets a phone register with GATEWAY__PRIVATE_TOKEN. Keep "private" for a self-hosted server. |
| `DATABASE__HOST` | SMSGate | - | MySQL host on the Railway private network. |
| `DATABASE__PORT` | SMSGate | - | MySQL port. |
| `DATABASE__USER` | SMSGate | (secret) | MySQL user. |
| `HTTP__API__HOST` | SMSGate | - | Public host of the API, used in the OpenAPI docs. Defaults to the Railway domain; set your custom domain if you add one. |
| `HTTP__API__PATH` | SMSGate | /api | Path prefix of the API. The app and API clients use https://YOUR-DOMAIN/api. |
| `DATABASE__DATABASE` | SMSGate | - | MySQL database name. Migrations run on every server start. |
| `DATABASE__PASSWORD` | SMSGate | (secret) | MySQL password, referenced from the MySQL service. |
| `DATABASE__TIMEZONE` | SMSGate | UTC | Database session timezone. Keep UTC; message TTLs are computed with it. |
| `GATEWAY__PRIVATE_TOKEN` | SMSGate | (secret) | Token you enter in the Android app (Settings > Cloud Server > Private Token) to register a phone with this server. Generated on deploy; keep it secret. |
| `HTTP__OPENAPI__ENABLED` | SMSGate | false | Set to true to serve the Swagger UI at /api/docs. |
| `MYSQLHOST` | MySQL | - | Private network host name of this MySQL service. |
| `MYSQLPORT` | MySQL | 3306 | MySQL port. |
| `MYSQLUSER` | MySQL | root | MySQL user, used by the Data panel and referenced by SMSGate. |
| `MYSQL_URL` | MySQL | - | Connection URL on the Railway private network. |
| `MYSQLDATABASE` | MySQL | - | Default database, used by the Data panel and referenced by SMSGate. |
| `MYSQLPASSWORD` | MySQL | (secret) | Root password, used by the Data panel and referenced by SMSGate. |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first start; SMSGate stores its data here. |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Root password for MySQL. Generated on deploy. |
| `PORT` | SMSGate Dashboard | 3000 | Port the dashboard listens on inside the container; the public domain routes to it. |
| `CACHE__URL` | SMSGate Dashboard | memory:// | Cache for dashboard trend charts: memory:// or a redis:// URL. |
| `GATEWAY__URL` | SMSGate Dashboard | - | SMSGate 3rd-party API the dashboard talks to, over the Railway private network. |
| `HTTP__ADDRESS` | SMSGate Dashboard | - | Listen address of the dashboard, built from PORT. Leave as is. |
| `WEBHOOKS__URL` | SMSGate Dashboard | - | Public callback base URL. The dashboard registers it on the gateway for live updates; the phone posts events here, so it must be public HTTPS. |
| `HTTP__OPENAPI__ENABLED` | SMSGate Dashboard | false | Set to true to serve the dashboard API docs at /api/v1/docs. |
| `PORT` | SMSGate Worker | 3000 | Port of the worker health endpoint (/health/ready) used by the Railway healthcheck. Not exposed publicly. |
| `HTTP__LISTEN` | SMSGate Worker | - | Listen address of the worker health endpoint, built from PORT. Leave as is. |
| `DATABASE__HOST` | SMSGate Worker | - | MySQL host on the Railway private network. |
| `DATABASE__PORT` | SMSGate Worker | - | MySQL port. |
| `DATABASE__USER` | SMSGate Worker | (secret) | MySQL user. |
| `DATABASE__DATABASE` | SMSGate Worker | - | MySQL database name (same database as the SMSGate service). |
| `DATABASE__PASSWORD` | SMSGate Worker | (secret) | MySQL password, referenced from the MySQL service. |
| `DATABASE__TIMEZONE` | SMSGate Worker | UTC | Database session timezone. Keep UTC. |
| `TASKS__DEVICES_CLEANUP__MAX_AGE` | SMSGate Worker | 8760h | Phones not seen for this long are removed. Go duration: 8760h = 1 year. |
| `TASKS__MESSAGES_CLEANUP__MAX_AGE` | SMSGate Worker | 720h | How long messages are kept before the worker deletes them. Go duration: 720h = 30 days, 8760h = 1 year. |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/app/app worker`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/smsgate-production-template)
