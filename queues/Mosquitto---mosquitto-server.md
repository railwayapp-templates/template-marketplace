# Deploy Mosquitto on Railway

Eclipse Mosquitto MQTT broker for IoT, with WebSockets and a dashboard

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mosquitto-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/mosquitto-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=mosquitto)

[Mosquitto](https://github.com/eclipse-mosquitto/mosquitto) is the Eclipse Foundation's open-source MQTT broker: a small, fast message server that connects sensors, microcontrollers, home automation, mobile apps and backend services over publish/subscribe. It speaks MQTT 5.0, 3.1.1 and 3.1, keeps retained messages and offline sessions, and runs in a few megabytes of memory. This template runs the official Eclipse Mosquitto 2.1.4 image on Railway as one service: password sign-in for every client, a TCP proxy for devices, MQTT over WebSockets and Mosquitto's own dashboard on the HTTPS domain, and sessions and retained messages on a persistent volume.

Deploy and wait for the green check. The service's Variables tab then holds the login (`MQTT_USERNAME`, default `mqtt`, and a generated 32-character `MQTT_PASSWORD`) and three ready-made connection URLs with it inside:

- **`MQTT_URL`**, for other services in the same Railway project: `mqtt://mqtt:PASSWORD@mosquitto.railway.internal:1883`. Reference it from another service as `${{Mosquitto.MQTT_URL}}`. This traffic stays on Railway's private network.
- **`MQTT_WSS_URL`**, for browsers and clients outside Railway: `wss://your-app.up.railway.app/mqtt`, encrypted by Railway's HTTPS edge. MQTT.js, Paho (Python, Java, Go, C), MQTTX and Node-RED all connect to `wss://` URLs.
- **`MQTT_PUBLIC_URL`**, the TCP proxy (`mqtt://mqtt:PASSWORD@xxx.proxy.rlwy.net:PORT`), for devices that only speak plain MQTT: ESP32 and ESP8266 firmware, Tasmota, Shelly, Zigbee2MQTT, Home Assistant. It isn't encrypted, so prefer the WebSocket URL across the internet where the device supports it.

Try it with the Mosquitto clients:

```
mosquitto_sub -L "$MQTT_PUBLIC_URL/sensors/#" -v
mosquitto_pub -L "$MQTT_PUBLIC_URL/sensors/kitchen" -m 21.5 -r
```

**The dashboard:** open the service's URL in a browser and sign in with the same username and password. Mosquitto 2.1's built-in dashboard shows connected clients, message and byte counters, retained messages, memory use and every listener.

**Logins for devices:** set `MQTT_EXTRA_USERS` to `user:password` pairs separated by commas (`sensor1:longpassword1,sensor2:longpassword2`) and redeploy. Every login can publish and subscribe to every topic; for per-user topic rules see "Your own settings" below.

**Your data lives on the volume at `/mosquitto/data`:** retained messages, persistent sessions (clients connecting with clean session off) and their queued QoS 1 and 2 messages. They are saved every 60 seconds and when the service stops, so redeploys, restarts and upgrades keep them.

**Rotating the password:** change `MQTT_PASSWORD` and redeploy. The old password stops working, the connection URLs follow the new one, and services referencing `${{Mosquitto.MQTT_URL}}` pick it up on their next deploy.

**Your own settings:** put `.conf` files in `/mosquitto/data/conf.d/` (for example with `railway ssh`) and redeploy; they are added to the generated config. Use this for bridges to other brokers, an ACL file (`global_plugin /usr/lib/mosquitto_acl_file.so` with `plugin_opt_acl_file /mosquitto/data/acl`; the dashboard checks the same rules, so keep `topic read #` for the login you view it with), `max_packet_size` or `persistent_client_expiration`. Files on the volume are handed to the broker's user at every boot; `chmod 600` an ACL or password file to silence the broker's permissions warning. If a file has a mistake, the service shows a "Mosquitto is not running" page and the deploy logs name the line.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Mosquitto | [two-workspaces/mosquitto](https://github.com/two-workspaces/mosquitto) | TCP service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port for the HTTPS domain (WebSockets and dashboard) and the healthcheck. Do not change. |
| `MQTT_URL` | - | Connection URL for other services in this project (reference it as ${{Mosquitto.MQTT_URL}}). |
| `MQTT_WSS_URL` | - | Encrypted MQTT over WebSockets from outside Railway, through the HTTPS domain. |
| `MQTT_PASSWORD` | (secret) | Password for MQTT_USERNAME, generated for you. Change it here and redeploy to rotate it. |
| `MQTT_USERNAME` | (secret) | Username every client signs in with (also for the dashboard). Letters, digits and . _ @ - |
| `MQTT_PUBLIC_URL` | - | Connection URL from outside Railway over the TCP proxy (plain MQTT, not encrypted; prefer MQTT_WSS_URL). |
| `MQTT_EXTRA_USERS` | - | More logins, e.g. one per device: user:password pairs separated by commas (passwords 8+ characters, no spaces or commas). |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 1883
- **Volume:** `/mosquitto/data`

**Category:** Queues · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/mosquitto-server)
