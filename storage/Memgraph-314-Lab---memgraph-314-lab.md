# Deploy Memgraph 3.14 + Lab on Railway

Memgraph graph database: Cypher, MAGE graph algorithms, Lab UI, Bolt TLS

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/memgraph-314-lab)

## About

Memgraph is an in-memory graph database that speaks Cypher and the Bolt protocol, so Neo4j drivers and tools work with it. This template runs Memgraph 3.14 with MAGE, a library of graph algorithms such as PageRank, community detection and shortest paths, plus Memgraph Lab, the web IDE for writing queries and seeing the graph.

Memgraph keeps the whole graph in RAM and writes snapshots and a write-ahead log to disk, so it needs a persistent volume, a memory limit and a password. The Docker image runs as a non-root user, which can't write to a fresh Railway volume without help, and Railway's TCP proxy forwards raw TCP with no encryption. Most Memgraph templates skip some of this.

This template runs `memgraph/memgraph-mage:3.14.0` with a volume, a generated user and password, and a memory limit you can change. On the first start it creates a self-signed certificate and turns on Bolt TLS, so drivers connect with `bolt+ssc://` over Railway's private network or from outside through the TCP proxy. Memgraph Lab is on a public HTTPS domain. It asks for the Memgraph user and password before it shows anything, and it connects to Memgraph over the private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Memgraph Lab | `memgraph/lab:3.14.3` | Web service |
| Memgraph | `memgraph/memgraph-mage:3.14.0` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Memgraph Lab | 3000 | Port Memgraph Lab listens on; the public domain and healthcheck use it |
| `QUICK_CONNECT_MG_HOST` | Memgraph Lab | - | Memgraph host filled into the connection form (private network). Lab's server connects to Memgraph, not your browser |
| `QUICK_CONNECT_MG_PORT` | Memgraph Lab | 7687 | Memgraph Bolt port filled into the connection form |
| `QUICK_CONNECT_IS_DISABLED` | Memgraph Lab | true | Hide the one-click Quick connect panel, which can't pass a password and only shows 'Memgraph not detected'. The connection form stays filled in |
| `QUICK_CONNECT_MG_IS_ENCRYPTED` | Memgraph Lab | true | Tick Encrypted (bolt+ssc) in the connection form. Memgraph refuses plaintext Bolt, so keep this true |
| `DB_USER` | Memgraph | (secret) | Database user for other services. Reference it as ${{Memgraph.DB_USER}} |
| `BOLT_URL` | Memgraph | - | Bolt address for services in this Railway project (private network, TLS with the self-signed certificate, so the scheme is bolt+ssc). Reference it as ${{Memgraph.BOLT_URL}} |
| `DB_PASSWORD` | Memgraph | (secret) | Database password for other services. Reference it as ${{Memgraph.DB_PASSWORD}} |
| `MEMGRAPH_USER` | Memgraph | (secret) | Database user created on the first start (Memgraph grants the first user all privileges). Reference it as ${{Memgraph.DB_USER}} |
| `BOLT_PUBLIC_URL` | Memgraph | - | Bolt address for drivers outside Railway (TCP proxy, TLS with a self-signed certificate, password-protected). Use bolt+ssc://; neo4j:// routing schemes don't work on a single Memgraph |
| `MEMGRAPH_PASSWORD` | Memgraph | (secret) | Password of MEMGRAPH_USER (generated, letters and digits). Set on the first start only; change it later with SET PASSWORD in Cypher, then update this value |
| `MEMGRAPH_LOG_LEVEL` | Memgraph | WARNING | Log level: TRACE, DEBUG, INFO, WARNING, ERROR or CRITICAL |
| `MEMGRAPH_TELEMETRY` | Memgraph | true | Send anonymous usage data to Memgraph (upstream default true). Set false to turn it off |
| `MEMGRAPH_EXTRA_FLAGS` | Memgraph | - | Extra Memgraph flags appended to the command line, e.g. --storage-mode=IN_MEMORY_ANALYTICAL |
| `MEMGRAPH_MEMORY_LIMIT` | Memgraph | 2048 | Memory limit in MiB (--memory-limit). Memgraph keeps the whole graph in RAM; queries that would exceed the limit fail instead of the container being killed. Raise it with your data |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c 'D=/var/lib/memgraph; C=$D/certificates; if [ ! -s $C/bolt.key ] || [ ! -s $C/bolt.crt ]; then H=${RAILWAY_TCP_PROXY_DOMAIN:-memgraph}; mkdir -p $C && openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj "/CN=$H" -addext "subjectAltName=DNS:$H,DNS:${RAILWAY_PRIVATE_DOMAIN:-localhost}" -keyout $C/bolt.key -out $C/bolt.crt 2>/dev/null && echo "Bolt TLS: generated a self-signed certificate for $H"; fi; chown -R memgraph:memgraph $D; chmod 600 $C/bolt.key; echo "Bolt TLS: certificate $(openssl x509 -noout -fingerprint -sha256 -in $C/bolt.crt)"; export HOME=/home/memgraph; exec setpriv --reuid=memgraph --regid=memgraph --init-groups /usr/lib/memgraph/memgraph --bolt-address=:: --monitoring-address=:: --bolt-cert-file=$C/bolt.crt --bolt-key-file=$C/bolt.key --memory-limit=${MEMGRAPH_MEMORY_LIMIT:-2048} --log-level=${MEMGRAPH_LOG_LEVEL:-WARNING} --also-log-to-stderr --telemetry-enabled=${MEMGRAPH_TELEMETRY:-true} ${MEMGRAPH_EXTRA_FLAGS:-}'`
- **TCP Proxies:** 7687
- **Volume:** `/var/lib/memgraph`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/memgraph-314-lab)
