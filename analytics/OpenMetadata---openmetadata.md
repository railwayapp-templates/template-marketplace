# Deploy OpenMetadata on Railway

OpenMetadata with search, PostgreSQL, and managed ingestion workflows.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmetadata)

## About

OpenMetadata is a data catalog and governance platform for discovering data assets, capturing lineage, managing ownership and glossary terms, and running metadata ingestion. This community template deploys the OpenMetadata 2.1.1 server and UI with its PostgreSQL, Elasticsearch, and Airflow ingestion dependencies. The server is Apache-2.0, while the ingestion component uses the source-available Collate Community License 1.0 and cannot be used to offer a service that competes with Collate.

This template translates OpenMetadata's supported PostgreSQL Docker topology into four Railway services connected over private networking. PostgreSQL and Elasticsearch receive persistent volumes, Airflow receives persistent DAG and generated-configuration volumes, and only the OpenMetadata UI/API is public. The stack is sized and documented for evaluation or small internal teams. OpenMetadata recommends externally managed database and search services for production, so users with availability or compliance requirements should migrate those dependencies before relying on the catalog.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| PostgreSQL | `openmetadata/postgresql@sha256:24ff63678ce8beedf75bea3e4c38c8cb11293a4b71eff353f99a470453458bc7` | Database |
| Elasticsearch | `elasticsearch@sha256:d6dbcf006047aafb87719e6e0b673c2067a760c902bd207059e84b27b22e2bb2` | Database |
| OpenMetadata | `openmetadata/server@sha256:ea4869d6f36129ede1d33f2090c011bd436181718d70e8bbc061c075dd61d0bc` | Web service |
| OpenMetadata Ingestion | `openmetadata/ingestion@sha256:2aaf4e034268d3ba35fdc6996ee96b85c1ffc02c1ce9a1e6c94077148571212e` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | PostgreSQL | (secret) |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) |
| `PORT` | Elasticsearch | 9200 |
| `ES_JAVA_OPTS` | Elasticsearch | -Xms512m -Xmx512m |
| `discovery.type` | Elasticsearch | single-node |
| `xpack.security.enabled` | Elasticsearch | false |
| `PORT` | OpenMetadata | 8586 |
| `DB_PORT` | OpenMetadata | 5432 |
| `DB_USER` | OpenMetadata | (secret) |
| `DB_PARAMS` | OpenMetadata | allowPublicKeyRetrieval=true&useSSL=false&serverTimezone=UTC |
| `DB_SCHEME` | OpenMetadata | postgresql |
| `OM_DATABASE` | OpenMetadata | openmetadata_db |
| `SEARCH_TYPE` | OpenMetadata | elasticsearch |
| `SERVER_PORT` | OpenMetadata | 8585 |
| `SECRET_MANAGER` | OpenMetadata | (secret) |
| `DB_DRIVER_CLASS` | OpenMetadata | org.postgresql.Driver |
| `AIRFLOW_PASSWORD` | OpenMetadata | (secret) |
| `AIRFLOW_USERNAME` | OpenMetadata | (secret) |
| `DB_USER_PASSWORD` | OpenMetadata | (secret) |
| `SERVER_ADMIN_PORT` | OpenMetadata | 8586 |
| `ELASTICSEARCH_PORT` | OpenMetadata | 9200 |
| `ELASTICSEARCH_SCHEME` | OpenMetadata | http |
| `OPENMETADATA_HEAP_OPTS` | OpenMetadata | -Xmx512m -Xms512m |
| `AUTHENTICATION_PROVIDER` | OpenMetadata | basic |
| `RSA_PUBLIC_KEY_FILE_PATH` | OpenMetadata | /data/public_key.der |
| `OPENMETADATA_CLUSTER_NAME` | OpenMetadata | openmetadata |
| `RSA_PRIVATE_KEY_FILE_PATH` | OpenMetadata | /data/private_key.der |
| `AUTHORIZER_ADMIN_PRINCIPALS` | OpenMetadata | [admin] |
| `AUTHORIZER_PRINCIPAL_DOMAIN` | OpenMetadata | open-metadata.org |
| `FORCE_SECURE_SESSION_COOKIE` | OpenMetadata | true |
| `OPENMETADATA_ADMIN_PASSWORD` | OpenMetadata | (secret) |
| `AUTHORIZER_INGESTION_PRINCIPALS` | OpenMetadata | [ingestion-bot] |
| `PIPELINE_SERVICE_CLIENT_ENABLED` | OpenMetadata | true |
| `AUTHENTICATION_ENABLE_SELF_SIGNUP` | OpenMetadata | false |
| `AUTHORIZER_ALLOWED_REGISTRATION_DOMAIN` | OpenMetadata | ["all"] |
| `PORT` | OpenMetadata Ingestion | 8080 |
| `TMPDIR` | OpenMetadata Ingestion | /data/tmp |
| `DB_PORT` | OpenMetadata Ingestion | 5432 |
| `DB_USER` | OpenMetadata Ingestion | (secret) |
| `DB_SCHEME` | OpenMetadata Ingestion | postgresql+psycopg2 |
| `AIRFLOW_DB` | OpenMetadata Ingestion | airflow_db |
| `DB_PASSWORD` | OpenMetadata Ingestion | (secret) |
| `AIRFLOW_ADMIN_USER` | OpenMetadata Ingestion | (secret) |
| `AIRFLOW_ADMIN_PASSWORD` | OpenMetadata Ingestion | (secret) |
| `AIRFLOW__CORE__EXECUTOR` | OpenMetadata Ingestion | LocalExecutor |
| `AIRFLOW__CORE__DAGS_FOLDER` | OpenMetadata Ingestion | /data/dags |
| `AIRFLOW__CORE__PARALLELISM` | OpenMetadata Ingestion | 4 |
| `AIRFLOW__API__AUTH_BACKENDS` | OpenMetadata Ingestion | airflow.api.auth.backend.basic_auth,airflow.api.auth.backend.session |
| `AIRFLOW__CORE__MAX_ACTIVE_TASKS_PER_DAG` | OpenMetadata Ingestion | 4 |
| `AIRFLOW__OPENMETADATA_AIRFLOW_APIS__DAG_GENERATED_CONFIGS` | OpenMetadata Ingestion | /data/dag_generated_configs |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres --work_mem=20MB`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -ec 'chown 1000:0 /usr/share/elasticsearch/data && exec /usr/sbin/chroot --userspec=1000:0 / /usr/local/bin/docker-entrypoint.sh eswrapper'`
- **Healthcheck:** `/_cluster/health`
- **Volume:** `/usr/share/elasticsearch/data`
- **Start command:** `/bin/sh -ec "mkdir -p /tmp/openmetadata-template; printf %s 'H4sIAAAAAAACA4WTUU/bMBSF3/0rDi0SIJGkbMADEw/Zmo1AC1XWDqFtikxy23gkdmQ7LRXw3yeHFnWrpr1Ysu4537Hvtbs7wb2QgSlYF4lSFrWmsskJagpbEG5qkkOyPOeWw5Cei4x8JFyUC76EbqSBsOAGWinLuthPwnhwG96lyeQ6ncT9894B7injjSEIazBXZVORAdfUWjy1kJT7iC0yTdyScbGsi5zqUi0rknbP4PJ2DCNmUsgZHmhpoGR7uqA91isTSmZ0iILLvGVUsGrFEhWf0Z6BVNJlojGksX96cvL+3cEhFoXICvDSKPBc1da8RtiC2zbkyH+EpaouuXWwhVaWMFUak7iPo16vdwgucyeVyLWqzWswX+U4Jc1JL6FsQRrGUu0zQxYeNYytyWku9Hln9+lmFF0Po3HYD8dhOo6Go0E4jtJ+nJx5ga3qQNUkq9VAvLX5pcNqLeYO80BLh0m+hukoib8581V0l36OB1E6CscXZ17btGBD7+ekHaG5L0X2B2DycRB/+of/Tb2yMzHFd+zAM+jsPm3gXzr4iefnzeKb19U+tK1jwC8+56682ZKX4AtJ0tzSFS2N7ySdbf5fTDYVLCvUQqKd8Vm7/t+VFZXKcdrrbUnXpePjLROjR8pAco6Lm2F0HhSqomD90AxZx4HnSVm7XSPymcjfHuIPBqz+3/bFjeXaepvz9k3RYb8BshZW1LIDAAA=' | base64 -d | gzip -dc >/tmp/openmetadata-template/openmetadata-entrypoint.sh; printf %s 'H4sIAAAAAAACA61VXW/jNhB856+Yk4NL0sZWnOCKQwxf4WtcIEC+6rh9aQuDktYWG5rUkas4buL/XlCWv3JJ76F9Mk0ud2dnZsXGuzhRJva5aGBQGg/pwTnBk3sgBzWVE9r3MNY4axmlJ9fChVGspFZ/k4c0oGnBc2SSZSI9wTrRwFRNnOT6/FF5VmYCa+gIyniWWi/LzKy7H2s7A8tEkz+Cs1xdC4dl4dmRnIoGMhrLUjNkNlVGeXaSrUMhvZ9Zl8EaSBROPUgmaOWZDLkjSBOO9DxkM/AsHXvRqHIXZaJVuo5tYZgTTlqPO41DeWShmtXk/RkqqhLp85DChWPRQFL6eWIf4fMjeAvOlYdPnSo4VJx7zBTnymzFtYQnRpNKIZimhZZMo0y5brT3dHPbv77qD3vnvWFvNOxf3V72hv3R+cXgrBnztIhtQWZKLAPZzdXlRSS0Snw3im3BOyFx2I+/i4RIM3x1KhpV14WzCQWR2OMYs0BVYCi1juDTnKZyqaCv+GwfLyldx610Fw1I42fkKAPnkqEYmaXgHW6hZ+awgbVACpceB7fW88TR3S+XKI0jmebBAkdwNC49ZaIBbSfKHGEslaYMX0py80P4QKmxgdIJZGJLXvq1AlopoDjo5oidoqzCHOQXjSpR7e5ghUqY6r4t0yrddjtnyJwtmqmj4Klp6RmGgjNcGXLJiQxGhtz4vmo6taXOAj4kFKxeUMqUtYTkoBZ322IqH0f1P989PRazXGnCWQeZFajZ6R4L4C/5INFsplp63ywk54j2noKgiyistq2ziD9by2Esip+1nQUiW+F6VKnYXJLTrFV8fl5V2ftRAGnAHu09LfcWEZQRAHB8WP0AlOYW0U1B5qo2zsoWY1uarBMYMYG+euZbUX2xFScrVLvGtYVv+XwVX0cnjuR9ve50qkX7BYZri3+BoVZfpZWUu9+lNazCKcNj7J/3L/vD/h9mH8/fhLrlhbfgkpepANQYvwc6a4kXEZqTit9t3RcR/uwsbbnp7qe1ddKc0vuqhdfaPagnaC3ZIeSYyWFTFKtCHXi2RREYWbl9hybrahVe2r8V4dP7kyW6R8VoC2CsxH/H2qkmcx7qKYNTj4MN7PgFS4drFKvx2Ts4qJf4Hu3DYA+viQqciswaEv/HzAhx1x/81h+Mbm8Gw27744ePH1Dv9M6vLq43+z9g1yzVZyXY5b1Y22lUqKy7906IIMRos718Zw4O8SSAe6V1wLdzaxHh5FOc0UNsSq3D2LIrSSxECMCr6XBxPcSwP7gSQo3xDjvPyeBm2Bte3FyPPvfu+qNfB5fdnLk4i2NtU6lz6/ls2WxF4ldsDaqXuRce4CVPawO/CkUAM6n4ta5WnaytNVZv0CO+laKiornVNj1S+oYq4h/Xe6Uj7AgAAA==' | base64 -d | gzip -dc >/tmp/openmetadata-template/start-openmetadata.sh; printf %s 'H4sIAAAAAAACA4WQQUsDQQyF7/MrQk+zIEMVD8LSg4cq0stij6WHOJtuo9OZZSbdukr/u8yyVKsFbwnfy0vyeNeGKPCKHRrPwWzYkXlgR6lUfIlVKNtzlMjuI0tvFtRXyPGRPEWUEEul2v2LYwsb9ujAOkwJRkwL6hN8KoBRkwSFLXSBa9ghe72UyL5ZrQFjkwqQbQyHBPN3S61w8MMswO+l0Jyq2R9oGpInnwS9JT15Xt5PinJwOQ0Z9iyMjj9I30xv70beYYS3fPDsh7T5/iRv0aN2SM8cIgvpnJYJG51fWE3XxdXgks+oIncopIvczL0NNdW6+M/i+sxiCO6Sw1Ed1RfzZGbO2gEAAA==' | base64 -d | gzip -dc >/tmp/openmetadata-template/GenerateKeys.java; printf %s 'H4sIAAAAAAACA91YbXPbNgz+7l+B6kMjLYnsdksvS+JsTuKuuTWxz1aud6u6HEPBNjua1EjKrtvmv++oN0uqnb7stt3NH2KLAAESeB4ACpvHUhl4SxbEF2j8m9HlcYs1FmfGxP4LY+JzzlCYBxRG+GeC+mENHUuhsaHCpE9nRGk0/tgQEREVnWfPuq5p2Bz9i0QRw6SoixLDuH9GND77YYNA4RTf+VfE0BmqrfIhMQaVOG61KCdaw0gaYrAXzZmADy2AWLEFMQjaEMMoTJggHMZGMTGFs964f3szegndFqSf8UobnPtTNCgWrmd/DNQFTkjCjZvr2I8zGPavr/pB76IX9G5Hg6AXXA6ubwt7zh44Nn5H7TaXlPCZ1Obo8ODwwPGOP3Ok3sXV5fVt/6p3+RK64BB7j59ljGJ/joZExBBfqqmz1UweDuidn/fH49tg8Gv/urxeLvSpnMeMo+uEDqEUtQ7kHyhCJwz1d0f2T+i4r38PnTe7Xug8cOY1wuBFEAxLP+t1X+DyLGE8QuV6PpVCIDUBm6NMjFuAwpeTMVIpIu0eeJ5/Z/Vd77hl3SZ3nNHC60KyCOaECTeL1us3QNRUe2BmSi419N9RjK3FNPNQxNQQNUUzJFovpYqg20hzPZlZAoa98fjVYHSRXR6ATcBtmumCSDgvUfHxY8ORz1FMzcz14AQOv0TtFA6ePaCX0s31fCJWKSlcyzdCDaqjI6ZfzZhBHROK3hfYEFJgZoTC/ilQOO3CTm8HHj8GCidd2Plt55vNkIqZ999uplMx8+MXmSGcbwjMS7SgH6gLNmXG83JoQIYZELiES85xSvjYFo4SQtvpXkcIzBNt4A7hEIyEg2dAC+calszMZGJgWeYGiIicimX72QUHqBSGMAFEQBLHqPYp0Qg8PfoeEOBy+eliZG9kLQIBHSNlhG+0XRwI3EGM4iqvIzsa4gLLseSMrrwC7fet9GtJmHkuVS9mORtLRkVZSUzLBnSByykTblasqoypqT3K+LJOAJ0RMcUiizXlvUaK6+eypjOXDa2Ck9+W5GCGMEWBihiMIL3MOkJLokFIA7Zexql8YiOqbLdhUjQilxcYmRg/VkwYLlynGvsigJkXpo0iRqq1N6Yzyxj5meXUbqMGp9WwmqNtZbDS50Hl393y5hVptVrfjC59qpAYdMs2uQtOm8SsvXjS1ukN2wtUOr2+VwNe2vS3l/i67i/9wG0sVVsAwEQqcJkwYNvXPDbQhc5x+XAC33fWj7u7leSrVfk7Q43tUr5GEbl5HPagOuL4ZzJavSAi4qi0HzFNiYqYmLqe59ugJ/pcRuimOHva6XgV6wAKTWLnkOL5Pv91D9QWJXDXaWFTIRVG1f3tNlj8aVQLVDb/2jDObaqVYWLqt+pGg5lCEvmaI8bu09tOp1MH4OdwX0djb3gJEYtSgN8hlXMEa36VRj4jQh3om+CYl4aMmPlDXDLz4Q6NgsoIo3VvLeOSTYe2VfdTHTtGZNqBzDa7hROrdLYyqN3mQOrfBM9vD708RLnPOxmtKo6cD6GDc8J46ByFTr2O7lbHsobECZ290CnOsHFz43afGrh3jv8xoiYalW6nWfkalj7pNJVnSKw751wKg8LsB6sY7aBL4pgzmu5vv9UWIfV9w8E4cKtntyQb2rlOzyzN5CTPo02It60QrAOQUfUk23QKKl+ALnwVu0u3XlFmbIEorNXp/qhB94zqaaupsS5/VwGT98XqEO7PM+Hahb2vW4AyN5nu9CdMRK4HP+WPUyWT2H3iwVHpcms/aDTVYgLOmurGefiz3NSUxFVugs1yP111N7bp7QSzYBRkjilN0sKSskfy0nxDInA5fJBa9cNt5CaVYsLU/G/byUFlcZ/auBn3R/8Gd+sp/W9IXOzrJWYmFXuf9YI9cM6QKFTgwG4Gsib5b/5v3P+q14Zqk1X4FqmdHM0Mt819RZdN3xyyd+pPJ/qN5yzb/4PNucLcfGVBeILF7fIilK6Vbn2FMSfU/rcgtBkPwzCswKMidnKxs1ksMrHYLFWZVG2WmkxqivHjvvUXXJkaqggTAAA=' | base64 -d | gzip -dc >/tmp/openmetadata-template/RotateAdmin.java; printf %s 'H4sIAAAAAAACA7VWS2/bOBC++1fM6tBIqCPblz0kNRZ+BVmgqbO2gx6KwqClscyGJmVy5Afa/PcFKVmWHSfNFlueJHI488188yBfpkoTfGNrFkquwjkXGN5wgea6xs+d3TNaHB+ZlQh7SkqMiCv5/Kyv+Rr1HZMsQf38eIQmEzRGen40Jka4REnXtVqazQSPYM4lExAJZgx0lSJDmqU3Qm3YTCB8rwGkmq8ZIRhiVF6wqOHm4/Bzp/txMB33bgd3HWjXwC17GKq5X/za5TVUSg2VolwisZgRa8z21hpmJRpLnmhm/TUNyYivsdEK/wybjVQZSjSahokWuGS9BZMJGuuNF1y/DV23M+nd/i6MrVbY+jWQY9JcJpUgTjqjCbTBu7yEkoARCkYYw8T+Ge/Nygaf+qWrVmFPIJMQM5kIK7dR+nEu1MaAVAQal2qNMbA5oQZCQxCV+fd2m3mcTy0/pLG9ubcIBom4TAxsOC1A4gYW3JDSO4gsxiy1tuc8yfJQw5yjiK3nFkaeswWKteIxLBmXfo7ky1dgOjEB0EJb1wbbCFOn47vDU+D9Fs+iBy1KkACe3brak7gSV42GV8kLgPegcZVxjbHv9bvT2+F44gUnEt7Vq3fuh6Mzd16xM7yb9juTTrczHtgkcnKkd+AfWkOFpYo3R+0hTJAOF/wja0Ug6sdAH8aDkRec2Zzed8bjz8NR3wuCoAgpVCCEBqmTkeqp5ZKTP2fC4B44AJ+Db9kJBcqEFtBuQwvevXOMfWl+DXGVMWF8L1IaL/MyusQtN2S8ijWA8c4QLkPccvLJFsXACfkHHHXwqjU83SecF8Bf0IQraDVdUdr1VIX3x4v6WETTBKepVilq2p0gytOqbA7QBtfvQ40szg/9k05Z2gfgkmw+a4L2QUXIZYzb4dw/bg4n11DGr18afOrXc+XVm3Pwc4MfoAk/fjg1H6BZdQnyEnLV+bcQmDDhRkdZUb7XU5mIXfcQKrIFTguELDWkkS0P/StnEmZCRY9eBcVT+YVbjDLCo4AffDLZzOQhdJjrFm3wX+mbi81UZ9MZo2hxljt3cvcmAqvD5Cwfx7qek1J2yRNOfisNDtQvknHi0IGR5ktsVHpClDeDUqYoX5VRmGouSUjfK1EeZkQOlBuwFOzCPVgL1Fk5mUczpdx8q2bA2TZZ3zPuJF+cFK7Plo8lZyX/ah/5ppERlmJ+JaLlGwy0+6q0Z7tKhWER8H8y1Lvj7uwGk0GBEQGpqcbEPdL8i3wIhh68z70INaaCReh7F14dvIsLL7Cj5SKw8bOZITMhqmmvkTItC2ShxC35gW3FxUaC1M3j6bd+Enc3gfc583rAzUr83+E+ePQsnr419zr2Alc55op/yZYYHD8Y1kxkCO197iZIKNe+E8xN2PIthNou2ratuo2Qm65g8rEK9qc1fceNqUIDlGuulXQhWTPNXbFY/isY8houqHW2r53jT7V/Ac9MWrKSDAAA' | base64 -d | gzip -dc >/tmp/openmetadata-template/BootstrapFlowable.java; exec /bin/sh /tmp/openmetadata-template/openmetadata-entrypoint.sh"`
- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/bash -ec 'mkdir -p /data/dag_generated_configs /data/dags /data/tmp && chown -R 50000:0 /data && chmod 0775 /data/dag_generated_configs /data/dags && chmod 1777 /data/tmp && rm -rf /opt/airflow/dag_generated_configs /opt/airflow/dags && ln -s /data/dag_generated_configs /opt/airflow/dag_generated_configs && ln -s /data/dags /opt/airflow/dags && exec runuser -u airflow -- /bin/bash /opt/airflow/ingestion_dependency.sh'`
- **Healthcheck:** `/api/v2/monitor/health`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/openmetadata)
