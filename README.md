# geofed crawl node

Run a node of [geofed](https://github.com/geofed-nl/geofed), the federated local search engine.

A **crawl node** indexes the websites of one area, usually a municipality. It is the lowest level of the federation: no other nodes hang under it.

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
3. **Plaatsen:** fill in the municipality code (e.g. `GM0865`) and click **Ophalen bij CBS en BAG**. The node then knows the area's places, neighbourhoods and streets. It uses them to pick the articles about your area from general news sites, and to prefer local names when it corrects a misspelled search.
4. **Federatie:** the address of the aggregate node directly above this one. Its operator then sees the request and adds this node. Under a domain, the parent follows from the name (vught.noord-brabant.geofed.nl hangs under noord-brabant.geofed.nl) and the parent adds the node by itself.

Under **Index**, add the websites of your area and click **Alles indexeren**.

## Day to day

Logged in, you see what visitors don't:

- **Index → Voorgestelde websites:** websites that the local sites link to, and websites that visitors proposed (on top, with their notes). Add them with **Toevoegen…** or turn them down with **Negeren**. Nothing is crawled until you add it.
- **Index → Crawllijst:** a site that couldn't be crawled says why. For example, Cloudflare blocks the crawler, the domain name no longer exists, or the certificate is for another name (the crawler then tries the name with or without `www.` and tells you which works).
- **Status → Gemist:** searches of the last 30 days that found nothing or little, with what people searched next. A website to add, a name for **Plaatsen**, or a typo that wasn't corrected. Only counted per day: no IP addresses, nothing about who searched. The **Contact** page tells visitors this.
- **Instellingen → Systeem:** the geofed version and the commit it was built from, the index in use, the files in the data volume, memory, and searches and answer times since the start.

## Settings

`.env.example` lists every setting; the optional ones are commented out with their defaults. A setting only reaches the node if `docker-compose.yml` lists it under `environment`, so add a line there for anything new.

For a long crawl list, set `GEOFED_INDEX=sqlite`. The index then lives on disk (`index.sqlite`) instead of in memory. The first start takes the documents over from `docs.jsonl` once. **Instellingen → Systeem** shows which index is in use.

The page's language is `GEOFED_LANG` (default `nl`). To serve it in more than one, list them in `GEOFED_LANGS`, e.g. `nl,en`: visitors then get their browser's language and can switch. Each language needs texts in geofed ([Languages](https://github.com/geofed-nl/geofed#languages)); so far there is Dutch.

## Under a domain

If the federation runs under one domain (e.g. `geofed.nl`), its DNS owner gives this node its name, for example `vught.noord-brabant.geofed.nl`. Set `GEOFED_HOST` to that name and `GEOFED_DOMAIN` to the domain. See [docs/DEPLOY.md](https://github.com/geofed-nl/geofed/blob/main/docs/DEPLOY.md).

## Keep it running

| | |
|---|---|
| Update | `docker compose pull && docker compose up -d`. **Instellingen → Systeem** shows the commit you run |
| Logs | `docker compose logs -f geofed` |
| Back up | the `data` volume: `node.sqlite` (crawl list, pages, missed searches), the index (`docs.jsonl` or `index.sqlite`), settings, region and places |
| Change a setting or the password | edit `.env`, then `docker compose up -d` |

## License

[EUPL-1.2](LICENSE), like geofed itself.
