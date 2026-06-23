# infra-proxy

The box's shared reverse proxy. It owns ports 80/443, terminates TLS, and routes every site by
hostname using [`caddy-docker-proxy`](https://github.com/lucaslorentz/caddy-docker-proxy). Each app
declares its own `caddy: <host>` label and joins the `proxy` network, so this repo is set up **once**
and never edited when you add a site.

```
A records (many hostnames) -> box IP
        │
        ▼
   caddy-docker-proxy :443   (this repo; owns 80/443 + auto Let's Encrypt)
        ├── bankstract.logickoder.dev -> bankstract's internal caddy:80 -> worker / web / docs
        ├── otherapp.com              -> otherapp:3000
        └── ...                       (each app self-declares via a docker label)
```

## One-time setup

On the box:

```bash
docker network create proxy
git clone <this repo> infra-proxy && cd infra-proxy
cp .env.example .env        # optional: set ACME_EMAIL
docker compose up -d
```

That's the proxy live. It watches the `proxy` network for containers carrying `caddy:` labels and
configures itself. Certs persist in the `caddy_data` volume.

## Adding a site

Nothing changes here. In the app's own compose, add the label + join the network (see
[`examples/app.docker-compose.yml`](examples/app.docker-compose.yml)):

```yaml
services:
  app:
    labels:
      caddy: example.com
      caddy.reverse_proxy: "{{upstreams 3000}}"
    networks: [default, proxy]
networks:
  proxy: { external: true, name: proxy }
```

Point an `A` record for that hostname at the box IP, `docker compose up -d` the app, and the proxy
routes it + issues a cert automatically.

## bankstract

bankstract's `infra-prod` stack already carries the label on its internal `caddy` service
(`PROXY_HOST` in its `.env`). Its inner Caddy keeps doing the path split (`/v1` -> worker, `/docs` ->
Pages, else -> web); this proxy only forwards the hostname to it. Set `PROXY_NETWORK=proxy` there.

## Security

The proxy mounts the docker socket read-only to read labels. That is still powerful access - only run
trusted images on the `proxy` network, and keep the box hardened (ufw, fail2ban, SSH keys only).

## Public

Safe to make public: no secrets live here (certs are in a docker volume, routing is in app labels).
`.env` is gitignored. Do not commit a real `.env`.
