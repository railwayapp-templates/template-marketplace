# Deploy gregarious-laughter on Railway

Kali Linux desktop in your browser, via KasmVNC.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gregarious-laughter)

## About

The kali service runs the Kali desktop through KasmVNC. The proxy service is the only public entry point and routes web traffic to the desktop. The home folder at /home/kasm-user is persistent and backed up daily.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| proxy | `caddy:2-alpine` | Web service |
| kali | `kasmweb/kali-rolling-desktop:1.19.0-rolling-weekly` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | proxy | - | Port the proxy listens on for web traffic, usually 8080. |
| `CADDYFILE` | proxy | - | Caddy config that routes incoming web traffic to the Kali desktop. |
| `KASM_HOST` | proxy | - | Address of the Kali desktop as host:port. The default points to the kali service on port 6901. |
| `PORT` | kali | 8080 | Port the Kali desktop web service listens on. Default 8080. |
| `VNC_PW` | kali | - | Desktop login password (KasmVNC). Must be at least 6 characters. Generated automatically; change it in the service variables if you want your own. |

## Configuration

- **Start command:** `sh -c 'printf "%s" "$CADDYFILE" > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/proxy-healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `bash -c 'set -eif [ ${#VNC_PW} -lt 6 ]; then echo "FATAL: VNC_PW must be at least 6 characters (KasmVNC requirement). Set a longer password and redeploy." >&2; exit 1; fiecho "kasm-user ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/kasm-userchmod 0440 /etc/sudoers.d/kasm-userchown -R 1000:1000 /home/kasm-usersetcap -r /usr/lib/nmap/nmap 2>/dev/null || truecat > /usr/bin/nmap <<"NMAPEOF"#!/usr/bin/env shexec /usr/lib/nmap/nmap --unprivileged "$@"NMAPEOFchmod 755 /usr/bin/nmapXFCEDIR=/home/kasm-user/.config/xfce4/xfconf/xfce-perchannel-xmlif [ ! -f $XFCEDIR/xfce4-desktop.xml ]; then  mkdir -p $XFCEDIR  cat > $XFCEDIR/xfce4-desktop.xml <<"XFCEEOF"<?xml version="1.0" encoding="UTF-8"?><channel name="xfce4-desktop" version="1.0">  <property name="backdrop" type="empty">    <property name="screen0" type="empty">      <property name="monitorVNC-0" type="empty">        <property name="workspace0" type="empty">          <property name="last-image" type="string" value="/usr/share/backgrounds/kali/kali-cubes-16x9.jpg"/>          <property name="image-style" type="int" value="5"/>        </property>      </property>    </property>  </property></channel>XFCEEOF  chown -R 1000:1000 /home/kasm-user/.configfised -i "s|function wait_for_network_devices() {|function wait_for_network_devices() { return 0;|" /dockerstartup/vnc_startup.shgrep -q "wait_for_network_devices() { return 0;" /dockerstartup/vnc_startup.sh || { echo FATAL: Kasm startup changed, wait_for_network_devices patch no longer applies >&2; exit 1; }exec setpriv --reuid=1000 --regid=1000 --init-groups /dockerstartup/kasm_default_profile.sh /dockerstartup/vnc_startup.sh /dockerstartup/kasm_startup.sh --tail-log'`
- **Volume:** `/home/kasm-user`

**Category:** Other

[View on Railway →](https://railway.com/deploy/gregarious-laughter)
