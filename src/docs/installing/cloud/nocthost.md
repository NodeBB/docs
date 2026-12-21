NoctHost
========

[NoctHost](https://nocthost.com/) provides hourly-billed Ubuntu Linux VPS instances on [NoctHost Cloud](https://nocthost.com/nocthost-cloud) (Amsterdam and Frankfurt, AMD EPYC NVMe) and six partner clouds from a single dashboard and API.

## Provision a VPS

1. Create an account at [NoctHost](https://nocthost.com/) and deploy an **Ubuntu 24.04** server with at least **2 GB RAM** (for example, NoctHost Cloud `Small` or `Medium`).
2. Point your forum domain's `A` record to the server's public IPv4 address.
3. Connect to the server over SSH as `root`.

## Install Docker and run NodeBB

1. Install Docker Engine and the Compose plugin:

```bash
curl -fsSL https://get.docker.com | sh
```

2. Create a working directory and start NodeBB with MongoDB using Docker Compose:

```bash
mkdir -p /opt/nodebb && cd /opt/nodebb
```

Create `docker-compose.yml`:

```yaml
services:
  mongo:
    image: mongo:7
    restart: unless-stopped
    volumes:
      - mongo_data:/data/db

  nodebb:
    image: ghcr.io/nodebb/nodebb:latest
    restart: unless-stopped
    depends_on:
      - mongo
    ports:
      - "127.0.0.1:4567:4567"
    volumes:
      - nodebb_config:/usr/src/app/config
      - nodebb_uploads:/usr/src/app/public/uploads

volumes:
  mongo_data:
  nodebb_config:
  nodebb_uploads:
```

3. Start the containers:

```bash
docker compose up -d
```

## Reverse proxy and HTTPS

Install Nginx and Certbot on the host, proxy your domain to `http://127.0.0.1:4567` with WebSocket headers (`Upgrade` and `Connection`), and run `certbot --nginx -d forum.example.com`. Then open `https://forum.example.com` in your browser to finish the NodeBB web installer.
