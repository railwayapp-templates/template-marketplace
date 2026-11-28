# Deploy Ubuntu Data Science Desktop (XFCE + Jupyter, Spyder) in your browser on Railway

Ubuntu XFCE desktop with Jupyter, Spyder, pandas and NumPy, in a browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ubuntu-data-science-desktop-xfce-jupyter)

## About

A lightweight Ubuntu XFCE desktop in the cloud set up for data work: Jupyter Notebook, the Spyder IDE and Python with pandas, NumPy, SciPy, scikit-learn and Matplotlib. Open it in any browser and analyze data from any device.

The template runs the open source LinuxServer.io image `webtop:ubuntu-xfce` as one Railway service. The Ubuntu XFCE desktop is streamed to your browser over Railway's HTTPS domain on port 3000, and HTTP basic auth protects it with `CUSTOM_USER` and a generated `PASSWORD` that you copy from the service Variables. A volume is mounted at `/config`, the desktop user's home folder, so your files, settings and browser profiles survive restarts and redeploys. The first boot takes a minute or two.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Ubuntu Data Science Desktop | `linuxserver/webtop:ubuntu-xfce` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone inside the desktop, for example Europe/Berlin or America/New_York. |
| `PGID` | 1000 | Group id the desktop runs as. Leave at 1000. |
| `PORT` | 3000 | Web port of the desktop. Railway routes your domain here. Do not change. |
| `PUID` | 1000 | User id the desktop runs as. Leave at 1000. |
| `PASSWORD` | (secret) | Login password for the desktop. Generated for you; copy it from Variables after deploy. |
| `CUSTOM_USER` | (secret) | Login username for the desktop. |
| `DOCKER_MODS` | linuxserver/mods:universal-package-install | LinuxServer mod that installs the extra apps on boot. Do not change. |
| `INSTALL_PACKAGES` | python3-pip|python3-venv|jupyter-notebook|spyder|python3-pandas|python3-numpy|python3-matplotlib|python3-scipy|python3-sklearn | Apps installed on every boot, separated by |. Add your own apt packages here. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ubuntu-data-science-desktop-xfce-jupyter)
