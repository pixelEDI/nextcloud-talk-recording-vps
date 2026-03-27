# Nextcloud Talk Recording Server auf VPS

- Doku und Repository: [https://github.com/nextcloud/nextcloud-talk-recording](https://github.com/nextcloud/nextcloud-talk-recording)
- Mein Video: https://www.youtube.com/watch?v=9jfruhRFpfc

## Voraussetzungen

* VPS zB bei Hetzner
* Domain oder Subdomain
* Docker installiert

👉 20 € Startguthaben:
[https://hetzner.cloud/?ref=4CYeG01EJFye](https://hetzner.cloud/?ref=4CYeG01EJFye)

👉 Docker installieren:
[https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

## Recording Server starten

```bash
docker run -d --name "nextcloud-recording" \
  -e HPB_DOMAIN=mynextcloud.ipv64.net \
  -e NC_DOMAIN=mynextcloud.ipv64.net \
  -e RECORDING_SECRET=ichmagnextcloudtalk \
  -e INTERNAL_SECRET=53a8ae519deb3d7d9 \
  -e TZ=Europe/Berlin \
  -p 127.0.0.1:1234:1234 \
  --restart=always \
  nextcloud/aio-talk-recording
```

## Reverse Proxy mit Caddy

```bash
docker run -d --name caddy \
  --network host \
  -v caddy_data:/data \
  -v caddy_config:/config \
  -v /usr/local/sbin/Caddyfile:/etc/caddy/Caddyfile \
  --restart always \
  caddy:latest
```

Caddyfile:

```caddy
myrecording.ipv64.de {
    reverse_proxy localhost:1234
}
```
