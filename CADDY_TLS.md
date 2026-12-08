# HTTPS deployment with Caddy

The repository includes an optional Caddy reverse-proxy overlay. It keeps the existing app and SQL Server Compose stack, adds automatic HTTPS, and does not require mounting certificates or configuring Certbot.

## Local HTTPS (`localhost`)

1. Copy the normal environment file and add the Caddy settings:

   ```bash
   cp .env.example .env
   cat .env.caddy.example >> .env
   ```

   If `.env` already defines `ROOT_URL`, edit that existing line instead of keeping duplicate entries. Set it to `https://localhost/`.

2. Start the stack with the Caddy overlay:

   ```bash
   docker compose -f docker-compose.yml -f docker-compose.caddy.yml up -d --build
   ```

3. Browse to `https://localhost`.

Caddy creates a certificate for localhost using its own local CA. Browsers and devices do not automatically trust that CA. For a trusted local certificate, install Caddy's root certificate on each client/device (or use your own trusted development certificate). Caddy's data volume preserves its CA and certificates across container restarts.

## Public domain

1. Point the domain's DNS A/AAAA records to the Docker host. Ensure inbound ports 80 and 443 (TCP and UDP) are available to Caddy; public ACME certificates cannot be issued for `localhost` or private-only hostnames.
2. In `.env`, configure a strong database password and set:

   ```dotenv
   CADDY_HOSTS=monic.example.com
   ROOT_URL=https://monic.example.com/
   ```

   To serve both the local name and a public domain from the same Caddy instance, use `CADDY_HOSTS=localhost, monic.example.com` and choose the canonical public URL for `ROOT_URL`.
3. Launch with the same Compose command shown above. Caddy obtains and renews the public certificate automatically.

Caddy proxies to the application over the private Compose network. SQL Server remains on its own service. The base Compose file still publishes the application's `APP_PORT` (8080 by default) for direct access; on an internet-facing host, restrict that port with the host firewall or use it only on a trusted network.

## Stop / inspect

```bash
docker compose -f docker-compose.yml -f docker-compose.caddy.yml logs -f caddy
docker compose -f docker-compose.yml -f docker-compose.caddy.yml down
```

Keep the `caddy-data` volume when taking backups; it stores Caddy's ACME state and local CA data. Do not remove it during ordinary redeploys.
