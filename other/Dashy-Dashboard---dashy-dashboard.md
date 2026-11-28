# Deploy Dashy Dashboard on Railway

Dashy homelab dashboard behind a password gateway, config on a volume

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dashy-dashboard)

## About

[Dashy](https://dashy.to) is an open-source, self-hosted start page for your apps and links: sections, icons, themes, live status checks and dozens of widgets, all edited in the browser. This template runs [Dashy 4.10.0](https://github.com/lissy93/dashy/releases/tag/4.10.0) ([source](https://github.com/lissy93/dashy), MIT) from the author's official image, pinned by digest, behind a password gateway.

Dashy's own login page runs in the browser only, so on its own its server answers anyone who finds the URL: the config (with any API keys in widget options), the config-save endpoint, and its status-check and proxy endpoints. This template keeps Dashy private and puts a small Caddy gateway in front of it as the only public service. Every request needs a username and generated password before it reaches Dashy; only the health check answers without one, with a fixed "ok".

Changes you make in Dashy's editor are saved to `conf.yml` on a 1 GB volume, with automatic backups of the previous version, so they survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dashy Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| Dashy | `lissy93/dashy:4.10.0@sha256:c181b9d1fdfce269546755c4456f63152d3690dac80fb32d159053089bcc8199` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Dashy Gateway | 8080 | The gateway's public port. Must stay 8080. |
| `GATEWAY_PASSWORD` | Dashy Gateway | (secret) | Generated password for the sign-in prompt in front of Dashy. 16 to 72 characters from letters, digits and . _ ~ + = @ % ^ , : / ! ? # -. |
| `GATEWAY_UPSTREAM` | Dashy Gateway | - | Dashy's private address. Leave it as generated. |
| `GATEWAY_USERNAME` | Dashy Gateway | (secret) | Username for the sign-in prompt in front of Dashy. A-Z a-z 0-9 . _ @ - only, at most 64 characters. |
| `PORT` | Dashy | 8080 | Dashy's listen port, also used by Railway's health check and the gateway. Must stay 8080. |

## Configuration

- **Start command:** `/bin/sh -ec "printf %s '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' | base64 -d | gunzip >/tmp/gateway-start.sh; exec /bin/sh /tmp/gateway-start.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/sbin/tini -- /bin/sh -ec "printf %s 'H4sIAAAAAAACA31WbW/bNhD+rl9xdYLGXi3b7bqtqJEBzhIgwbq2yAuKoisMWqItzhKpiZQdN81/33Ok/JYm8wdZIsW755577k4Hz/oTpfs2iw7oyonKUWK0q0TiaGoqcpmkslIL4SSdCputyMpqoRLZo0uh8qVYUVVrS8qRsFQZ42CnfTm6ePdp9Hl8efN+fHNxejzoUK1TGcypQszkkSWntOrSRCaitpIETStps43VhcnrAi9b2GOzsVlqmZLQaYPjde/lIPiG41272qSSYLKiNnzTy8Fg0OlFB7DzEqDllL05Q9YHu1QuM7XzLrreTONYOOqnwokugYWPHy6v6c3gzaBL1pCAKfxSWeZmVUjtSMsF3DEzEnCYwamaMSeJ0No4smIh2Y6g0sApu5mBUcTZmDKScQOGFEkGsPSqR39KWYZYEZSPh/GQ0gEYLtjqsrtM5SmZ6S78Nt8XptYueOD4GA1lBu/mxroXU+ymna6nNOOLyxC0q6SnZ00dg/m5R1cS5HNcvVWRI1Wm2OPciqLMEaL2q1NVWUcTdml0vhpuKAlYmI10a+PmAlluKDS4LCvlnNTs+DUSVuuQUc9u1fvH53uNzucP+2Mtl2PWqe3RSW1XJ+YWBxyvMGEu8zrCzwNGuEw3xXEla5X6pNo6ZIERpZUph3T+4a8zRsYrG00hVgixF8E4xbKOosoLqt2hO5JJZqjl0xJ7db2lw5+G5N9QerYRXYt+f/5qSPIWAvn19ZDuo+gLtQ7bKqW47rTomAb0lb5/DycltRg+LStRlqCoqMFtEG9TcdRmNI/UHByWlSxFJXek0fLO7ljSb+N79sbC3nfo9e4dTWSje98IHogXZJyOrs4/U11a6EYUTJFtRV53pVGojPjfoNZd62FBBcWLoFIIIsDzyWgKKAgF+QsVvzQ1tAtELF/WWiVDDbYiblVacL/QdPZ+dPLubHx+ff1xPLq5PqeT0dXFH/52fHN1dvl+hLzurH0cXV19+nB5OoQAIiK5EDm1cKnl8d+Hd4d3bPeeqcLmwaYgoQJiFyRqKBDBp0EpIzyaSn0TTgFhhnVZdWmZqSTbq3u2hTAtQra+BMGgKq0P39WVZsEoH2UIOzfJnLhG0BqVVQ4Bo2/1YOcLxd84ox4yErqXyQY+sw2RDHchkMgZNv7t3Ppmj/YkrF2aKvTZShZmIZ8O6wkuAl6NhtGKUqNlFHG+j3eaFkpxRLnSc2r7LiDgyiIiJBsouBfFMlVbTXQamwzHo2n0Yaa+58HcWjuhjaFe5W0YZEJpAA3Hp6rZ9a5ToWe4mfW8eEoB5BAPCGOcoHF91193vQdLahZPRDKH9FuNcr7QM4rf8Vts7cdM+FXOhCC7KiYmV4mHMtwQ6QtjXXdNMw3Vsq5dT6h3JHewekfQQfpwbevcr3LPsS7obVN/qapkAvZRRsUcDxSXWzMRK97tJygxpQp1uWlALB5Yy8A1ek9n06RQtOjmYoLZAJajpnx6FN+mckFzTLggr6XI5+uAQ6hDijNMNiQJCmSWUBqMF41vJp1F1jib23CDRfDiJ6WfDbG8lQlssDxhzK/d3dOLJ4/OKlOX+2dnVbl/NskKk9Lgt18GOyRFakoPkrIjm6++7LQveYwZ/80SVFyudodZqH2v3iXEmsv19EHjX88dYguxpeajLQymOKGjpKQ+3utz+LEvtc203qm8zWLP8kB//pyKxf/sP7ZzxD3yx0m3nfkIA2efOP3kp0MoqVYkcysf98Bq8WMUh72O+eExHxgHKorkrR9X3PHHp6Pr0fj04vJ4m3Se7sf9zBSyzxxGSer5i3ze158Ocax16RkvHyXdv7z/dXIU/QcjZG9TUgsAAA==' | base64 -d | gunzip >/tmp/dashy-start.sh; exec /bin/sh /tmp/dashy-start.sh"`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/dashy-dashboard)
