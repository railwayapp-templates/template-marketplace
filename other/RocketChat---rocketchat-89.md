# Deploy Rocket.Chat on Railway

Open-source Slack alternative: Rocket.Chat with a MongoDB replica set.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rocketchat-89)

## About

[Rocket.Chat](https://www.rocket.chat) is an open-source team chat and customer-engagement platform — a self-hosted alternative to Slack and Microsoft Teams, with channels, direct messages, voice/video, and a livechat widget for your website. This template runs Rocket.Chat with a correctly configured MongoDB.

Rocket.Chat is a Meteor application backed by MongoDB. The part almost every self-hosted setup gets wrong is the database: Rocket.Chat's realtime features (new messages appearing instantly, presence, livechat) depend on MongoDB running as a **replica set** so it can use change streams. A plain, standalone MongoDB boots fine but leaves realtime broken, which is why so many Rocket.Chat templates work at first and then feel dead. This template ships MongoDB pre-initialized as a single-node replica set, on the private network, with its data on a persistent volume, and connects Rocket.Chat to it with an admin account created for you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Rocket.Chat | `rocketchat/rocket.chat:8.9.1` | Web service |
| MongoDB | `mongo:7.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Rocket.Chat | 3000 | Port Rocket.Chat listens on. Leave as is. |
| `BIND_IP` | Rocket.Chat | :: | Bind to IPv6 for Railway networking. Leave as is. |
| `ROOT_URL` | Rocket.Chat | - | Public URL of your instance. Resolves to your Railway domain. |
| `MONGO_URL` | Rocket.Chat | - | Connection to the bundled MongoDB replica set over the private network. |
| `ADMIN_NAME` | Rocket.Chat | Administrator | Display name of the first admin. |
| `ADMIN_PASS` | Rocket.Chat | - | Password of the first admin. Copy it from this tab to log in. |
| `ADMIN_EMAIL` | Rocket.Chat | admin@example.com | Email of the first admin. Change it, then log in. |
| `DEPLOY_METHOD` | Rocket.Chat | docker | Leave as is. |
| `ADMIN_USERNAME` | Rocket.Chat | (secret) | Username of the first admin, created on first boot. |
| `DEPLOY_PLATFORM` | Rocket.Chat | railway | Leave as is. |
| `OVERWRITE_SETTING_Show_Setup_Wizard` | Rocket.Chat | completed | Skip the setup wizard since the admin is created for you. |
| `MONGO_REPLICA_SET` | MongoDB | rs0 | Replica set name. Required by Rocket.Chat for realtime (change streams). Leave as is. |

## Configuration

- **Healthcheck:** `/api/info`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'docker-entrypoint.sh mongod --replSet rs0 --bind_ip_all & until mongosh --quiet --eval "db.adminCommand({ping:1})" >/dev/null 2>&1; do sleep 1; done; mongosh --quiet --eval "try{if(!rs.status().ok){throw 1}}catch(e){rs.initiate({_id:\"rs0\",members:[{_id:0,host:\""$RAILWAY_PRIVATE_DOMAIN"\:27017\"}]})}"; wait'`
- **Volume:** `/data/db`

**Category:** Other

[View on Railway →](https://railway.com/deploy/rocketchat-89)
