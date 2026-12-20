# Deploy chatwoot on Railway

Self-hosted Omnichannel Chat — LINE, TikTok, Facebook, Instagram inbox.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chatwoot-7)

## About

Chatwoot คือแพลตฟอร์มบริหารจัดการการสื่อสารกับลูกค้าแบบครบวงจร (Open-Source Customer Engagement Platform) ที่รวมทุกช่องทางการติดต่อไว้ในหน้าจอเดียว (Unified Inbox) ทั้ง LINE Official Account (LINE OA), Facebook Messenger, Instagram, WhatsApp, Live Chat บนเว็บไซต์ และอีเมล ช่วยให้ทีมงานบริการลูกค้าและฝ่ายขายสามารถทำงานร่วมกันได้อย่างเป็นระบบ ลดค่าใช้จ่ายรายเดือนจากซอฟต์แวร์สำเร็จรูป และเป็นเจ้าของฐานข้อมูลลูกค้าได้อย่างสมบูรณ์

การโฮสต์ Chatwoot บนแพลตฟอร์ม Railway ช่วยให้องค์กรเข้าถึงระบบจัดการบทสนทนาแบบเรียลไทม์ ระบบตอบกลับอัตโนมัติ (Automation) และแดชบอร์ดวิเคราะห์ข้อมูลเชิงลึก โดยไม่ต้องลงทุนวางโครงสร้างพื้นฐานเซิร์ฟเวอร์ด้วยตนเอง Chatwoot รองรับการติดตั้งวิดเจ็ตแชทบนเว็บไซต์ (Live Chat Widgets), การเชื่อมต่อแชทบอท (Chatbot Integration), ข้อความตอบกลับสำเร็จรูป (Canned Responses), การแบ่งปันไฟล์, การกระจายงานให้เจ้าหน้าที่ และการรายงานผลอย่างละเอียด

นอกจากนี้ การติดตั้งบน Railway ยังได้รับประโยชน์จากใบรับรองความปลอดภัย SSL (SSL Certificates) อัตโนมัติ โครงสร้างพื้นฐานที่ขยายทรัพยากรได้ตามปริมาณแชท (Scalable Hosting) ระบบสำรองข้อมูลฐานข้อมูล (Database Backups) และเครื่องมือตรวจสอบสถานะการทำงานตลอด 24 ชั่วโมง (24/7 Uptime Monitoring) เพื่อให้มั่นใจว่าข้อมูลลูกค้าและประวัติการสนทนาจะปลอดภัยและพร้อมใช้งานอยู่เสมอ

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chatwoot | `ghcr.io/railwayapp-templates/chatwoot:Community` | Web service |
| Postgres | `pgvector/pgvector:pg16` | Database |
| Valkey | `valkey/valkey:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | Chatwoot | production | Runs the frontend in production mode. Leave as production. |
| `RAILS_ENV` | Chatwoot | production | Runs Chatwoot (Rails) in production mode. Leave as production. |
| `REDIS_URL` | Chatwoot | - | Connection URL of the Valkey (Redis-compatible) service Chatwoot uses for background jobs, cache and real-time updates. |
| `DATABASE_URL` | Chatwoot | - | Connection URL of the Postgres database where Chatwoot stores conversations, contacts and settings. |
| `FRONTEND_URL` | Chatwoot | - | Public URL where Chatwoot is served. Used in links sent by email, webhooks and channel callbacks. Update it if you add a custom domain. |
| `DEFAULT_LOCALE` | Chatwoot | en | Default language for new accounts and system messages, for example en. |
| `SECRET_KEY_BASE` | Chatwoot | (secret) | Secret key Rails uses to sign and encrypt sessions and tokens. Keep it private, and don't change it after the first deploy or users are logged out. |
| `INSTALLATION_ENV` | Chatwoot | docker | Tells Chatwoot it is running in Docker. Leave as docker. |
| `ACTIVE_STORAGE_SERVICE` | Chatwoot | local | Where uploaded files (attachments, avatars) are stored. local uses the service's volume. |
| `POSTGRES_DB` | Postgres | railway | Default database created the first time Postgres starts. |
| `DATABASE_URL` | Postgres | - | Private URL other services in the project use to connect to Postgres. |
| `POSTGRES_USER` | Postgres | (secret) | User created the first time Postgres starts. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for POSTGRES_USER, set the first time Postgres starts. Keep it private. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres from outside Railway. Used by the Data panel. |
| `VALKEY_URL` | Valkey | - | Private connection URL for Valkey. Used by services in the same project, such as Chatwoot. |
| `VALKEY_HOST` | Valkey | - | Private hostname of the Valkey service. |
| `VALKEY_PORT` | Valkey | 6379 | Private port of the Valkey service. |
| `VALKEY_USER` | Valkey | (secret) | Default username for Valkey. |
| `VALKEY_PASSWORD` | Valkey | (secret) | Authentication password for Valkey. Keep it private. |
| `VALKEY_PUBLIC_URL` | Valkey | - | Public URL to connect to Valkey from outside Railway. |
| `VALKEY_PUBLIC_HOST` | Valkey | - | Public hostname of the Valkey service. |
| `VALKEY_PUBLIC_PORT` | Valkey | - | Public port of the Valkey service. |

## Configuration

- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "exec docker-entrypoint.sh valkey-server --port ${VALKEY_PORT} --requirepass ${VALKEY_PASSWORD}"`
- **TCP Proxies:** 6379
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/chatwoot-7)
