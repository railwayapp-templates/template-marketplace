# Deploy JupyterLab (w/ persistent packages) on Railway

JupyterLab with a password you choose; notebooks and pip installs persist.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jupyterlab-w-persistent-packages)

## About

JupyterLab is the notebook editor for Python and data work. This template keeps your whole home folder on a volume, so notebooks, settings and the packages you pip install survive every redeploy, and you sign in with a password you choose on the deploy form.

![JupyterLab with notebooks and packages kept on a volume](https://cdn.jsdelivr.net/gh/mikedepo/railway-template-assets@56db5a52196bf5c32e9b4cca84b5d81015729315/jupyterlab/banner.png)

You get JupyterLab 4.6 on Python 3.13 with pandas, NumPy, Matplotlib and scikit-learn, pinned so a redeploy never upgrades it. Type a password on the deploy form, then open the URL and sign in. Add packages with `%pip install`; conda installs reset on redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| JupyterLab | `quay.io/jupyter/scipy-notebook:2026-11-30` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8888 | Port JupyterLab listens on; the public domain points here. |
| `PIP_USER` | (secret) | pip installs into ~/.local on the volume, so packages survive redeploys. |
| `CHOWN_HOME` | yes | Gives the home folder (the volume) to the jovyan user at every start. |
| `RESTARTABLE` | yes | Restarts JupyterLab when you use File > Shut Down, instead of stopping the service. |
| `JUPYTER_PASSWORD` | (secret) | Choose the password you will sign in to JupyterLab with. Use 12 or more characters: anyone with your URL and this password can run code on your server. |
| `PIP_NO_CACHE_DIR` | 1 | Keeps pip from caching downloads on the volume. |
| `JUPYTER_ENV_VARS_TO_UNSET` | JUPYTER_PASSWORD | Removes the plain password from the environment before JupyterLab starts, so notebook code cannot read it. |

## Configuration

- **Start command:** `/bin/sh -c 'rm -rf /home/jovyan/lost+found; for f in .bashrc .profile; do [ -e /home/jovyan/$f ] || install -o 1000 -g 100 -m 644 /etc/skel/$f /home/jovyan/$f; done; d=$(HOME=/home/jovyan python -m site --user-site); mkdir -p $d && chown 1000:100 /home/jovyan/.local /home/jovyan/.local/lib ${d%/*} $d; python -c "import json,os,sys;from jupyter_server.auth import passwd;json.dump(dict(PasswordIdentityProvider=dict(hashed_password=passwd(os.environ.get(sys.argv[1]) or sys.exit(sys.argv[2])))),sys.stdout)" JUPYTER_PASSWORD "JUPYTER_PASSWORD is empty: set it in the JupyterLab service variables." > /etc/jupyter/jupyter_server_config.json || exit 1; export PATH=/home/jovyan/.local/bin:$PATH; exec tini -g -- start.sh start-notebook.py --ServerApp.trust_xheaders=True'`
- **Healthcheck:** `/api`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/jovyan`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/jupyterlab-w-persistent-packages)
