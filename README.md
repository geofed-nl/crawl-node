# geofed crawl node

Run a node of [geofed](https://github.com/geofed-nl/geofed), the federated local search engine for Dutch gemeenten.

A **crawl node** indexes the websites of one area, usually a gemeente. It is the lowest level of the federation: no other nodes hang under it.

This repository holds only what you need to run one: Docker Compose, Caddy for HTTPS, and a settings file. The software comes from the [geofed](https://github.com/geofed-nl/geofed) image. Click **Use this template** to make your own copy.

## Start

You need a server with Docker, ports 80 and 443 open, and a DNS name pointing at the server.

```bash
git clone https://github.com/geofed-nl/crawl-node.git && cd crawl-node
cp .env.example .env      # fill in GEOFED_HOST and GEOFED_ADMIN_PASSWORD
docker compose up -d
```

Open `https://<GEOFED_HOST>`. You don't need a region file: the node starts empty and waits to be set up.

## Set it up

Click **Inloggen** with the password from `.env`, then go to **Instellingen**:

1. **Gebied:** upload the outline of the area as GeoJSON (for example from PDOK), or draw it on the map. Until this is done, the node stays out of the federation.
2. **Naam** and **Beheerder:** the name of the node and who runs it. The contact details also go into the crawler's User-Agent.
3. **Federatie:** the address of the aggregate node directly above this one. Its operator then sees the request and adds this node. Under a domain, the parent follows from the name (vught.noord-brabant.geofed.nl hangs under noord-brabant.geofed.nl) and the parent adds the node by itself.

Under **Index**, add the websites of your area and click **Alles indexeren**.

## Under a domain

If the federation runs under one domain (e.g. `geofed.nl`), its DNS owner gives this node its name, for example `vught.noord-brabant.geofed.nl`. Set `GEOFED_HOST` to that name and `GEOFED_DOMAIN` to the domain. See [docs/DEPLOY.md](https://github.com/geofed-nl/geofed/blob/main/docs/DEPLOY.md).

## Keep it running

| | |
|---|---|
| Update | `docker compose pull && docker compose up -d` |
| Logs | `docker compose logs -f geofed` |
| Back up | the `data` volume (index, settings, region, crawl list) |
| Change the password | edit `.env`, then `docker compose up -d` |

## License

[EUPL-1.2](LICENSE), like geofed itself.
