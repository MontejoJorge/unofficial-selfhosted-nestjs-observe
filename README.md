<p align="center">
  <img src="docs/assets/logo.svg" alt="" width="96" height="96" />
</p>

<h1 align="center">unofficial-selfhosted-nestjs-observe</h1>

<p align="center">
  A self-hosted collector and dashboard for <a href="https://github.com/nestjs/observe"><code>@nestjs/observe</code></a>.<br />
  Keep your NestJS requests, jobs, errors, logs, traces and metrics on your own infrastructure, with no plan limits.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" /></a>
  <a href="https://github.com/nestjs/observe"><img src="https://img.shields.io/badge/%40nestjs%2Fobserve-%E2%89%A4%200.3.20-red.svg" alt="@nestjs/observe 0.3.20 or earlier" /></a>
  <a href="https://montejojorge.github.io/unofficial-selfhosted-nestjs-observe/"><img src="https://img.shields.io/badge/demo-live-brightgreen.svg" alt="Live demo" /></a>
</p>

<p align="center">
  <a href="https://montejojorge.github.io/unofficial-selfhosted-nestjs-observe/"><strong>Try the live demo</strong></a>: the dashboard running in your browser on generated data, no backend.
</p>

> [!NOTE]
> This is a community project, not affiliated with the NestJS team. It is built with AI: most of the code
> and docs were written by AI coding agents, reviewed and directed by the maintainer.

> [!IMPORTANT]
> This project only works with **`@nestjs/observe` 0.3.20 or earlier**. Later releases may not work correctly
> with this collector, and they ship under the NestJS Observe Agent License, which only allows sending
> telemetry to NestJS Observe: pointing them at this collector would breach that license. See
> [issue #1](https://github.com/MontejoJorge/unofficial-selfhosted-nestjs-observe/issues/1).

Install or downgrade the agent to that exact version, without a `^` range, in your Nest app:

```sh
pnpm add @nestjs/observe@0.3.20 --save-exact
```

[![Requests page of the live demo: request rate and status split, latency with a release marker, and the operations table](docs/assets/screenshots/requests.png)](https://montejojorge.github.io/unofficial-selfhosted-nestjs-observe/)

## Features

- **Drop-in collector** for the `@nestjs/observe` agent up to 0.3.20: you only change its `endpoint`.
- **Requests and jobs** with latency percentiles, error rates and a trace waterfall per execution.
- **Spans**: calls, duration and failures of the spans you create with `tracer.createSpan`, each call
  linked to its trace.
- **Errors** grouped, **logs** linked to their traces, and **runtime metrics** (CPU, memory, GC, event
  loop) per instance.
- **Projects, applications and API keys**: one project per environment, one application per service.
- **Live mode**, and a single PostgreSQL database with day-partitioned telemetry and retention.

## Quick start with Docker

The image is published to the GitHub Container Registry as
`ghcr.io/montejojorge/unofficial-selfhosted-nestjs-observe` (tags `latest` and each version). It runs the API and
serves the dashboard from the same port.

In an empty folder, create a `docker-compose.yml`:

```yaml
name: observe

services:
  postgres:
    image: postgres:18.6-alpine
    restart: unless-stopped
    environment:
      POSTGRES_USER: observe
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      POSTGRES_DB: observe
    volumes:
      - postgres-data:/var/lib/postgresql
    healthcheck:
      test: ['CMD-SHELL', 'pg_isready -U observe -d observe']
      interval: 5s
      timeout: 5s
      retries: 10

  observe:
    image: ghcr.io/montejojorge/unofficial-selfhosted-nestjs-observe:${OBSERVE_VERSION:-latest}
    restart: unless-stopped
    depends_on:
      postgres:
        condition: service_healthy
    environment:
      DATABASE_HOST: postgres
      DATABASE_PORT: 5432
      DATABASE_USER: observe
      DATABASE_PASSWORD: ${POSTGRES_PASSWORD:?set POSTGRES_PASSWORD in .env}
      DATABASE_NAME: observe
      RETENTION_DAYS: ${RETENTION_DAYS:-14}
      AGGREGATE_RETENTION_DAYS: ${AGGREGATE_RETENTION_DAYS:-90}
      UPDATE_CHECK: ${UPDATE_CHECK:-true}
      AUTH_PASSWORD: ${AUTH_PASSWORD:-}
    ports:
      - '${OBSERVE_PORT:-3000}:3000'

volumes:
  postgres-data:
```

Next to it, create a `.env` with a long random password (for example `openssl rand -hex 32`). The other
variables below are optional:

```sh
POSTGRES_PASSWORD=change-me
```

Then start it:

```sh
docker compose up -d
```

The same files live in [`deploy/`](deploy) ([`docker-compose.yml`](deploy/docker-compose.yml) and
[`.env.example`](deploy/.env.example)). Open the dashboard at **http://localhost:3000**. Migrations run on start. `docker compose down` stops
the stack and keeps the data (`down -v` deletes it).

| Variable                   | Default  | Description                                            |
| -------------------------- | -------- | ------------------------------------------------------ |
| `POSTGRES_PASSWORD`        | (none)   | **Required.** Database password.                       |
| `OBSERVE_VERSION`          | `latest` | Image tag, for example `v1.3.1`.                       |
| `OBSERVE_PORT`             | `3000`   | `[host_ip:]port` for the dashboard and ingest.         |
| `RETENTION_DAYS`           | `14`     | Days of telemetry to keep.                             |
| `AGGREGATE_RETENTION_DAYS` | `90`     | Days of charts and stats to keep (per-minute rollups). |
| `UPDATE_CHECK`             | `true`   | Look up the latest release on GitHub every 6 hours.    |
| `AUTH_PASSWORD`            | (none)   | Password for the dashboard. Unset: no sign-in.         |

## Connect your NestJS app

1. In the dashboard, **create a project** and **add an application** for each Nest service. Its first API
   key is created with it: copy it right away, **the secret is shown only once**.
2. Set the agent's environment:

   ```sh
   OBSERVE_ENDPOINT=http://<collector-host>:3000
   OBSERVE_APP_KEY=YOUR_APP_KEY
   OBSERVE_APP_SECRET=YOUR_APP_SECRET
   ```

3. Register `ObserveModule` (the variables must be set before the app starts, e.g. `node --env-file=.env`):

   ```ts
   export const { ObserveModule, ObserveInstrument } = createObserveModule();

   @Module({
     imports: [
       ObserveModule.forRoot({
         endpoint: process.env.OBSERVE_ENDPOINT,
         appKey: process.env.OBSERVE_APP_KEY,
         appSecret: process.env.OBSERVE_APP_SECRET,
         serviceId: 'orders-api',
         forwardLogs: true,
       }),
     ],
   })
   export class AppModule {}
   ```

[`examples/nest-inventory-api`](examples/nest-inventory-api) is a complete instrumented app whose endpoints
call public APIs, so it produces multi-span traces, logs and errors to try the dashboard with.

## Security

Set `AUTH_PASSWORD` to make the dashboard and its API (`/api/*`) ask for a password. A sign-in lasts
30 days by default; change the length or sign out every browser in **Collector settings**. Without it,
anyone who reaches the port can read telemetry and manage API keys.

> [!WARNING]
> Without `AUTH_PASSWORD`, keep the port on a private network or VPN, or put an authenticating reverse
> proxy in front of it (oauth2-proxy, Authelia, basic auth).

Agents only need `POST /applications/telemetry` and `POST /applications/profiles`, which are protected by
the application's API key and never by the password, so those two paths can bypass a proxy's login.
Secrets are stored hashed and can be revoked from the dashboard. Serve the collector over HTTPS when it
is reachable from the internet, so the password and the session cookie are encrypted.

## Development

Requires Node 22+, pnpm 10 and Docker.

```sh
cp .env.example .env
pnpm install
pnpm db:up     # PostgreSQL on localhost:5432
pnpm dev       # API on :3000 (Swagger at /api/docs), dashboard on :5173
```

Other scripts: `pnpm build`, `pnpm lint`, `pnpm typecheck`, `pnpm test`, `pnpm format` and `pnpm api:generate`
(regenerates `openapi.json` and the dashboard's client). Conventions for contributors and coding agents are
in [AGENTS.md](AGENTS.md).

Pushing a `v*` tag such as `v1.3.1` (or running the **Docker image** workflow by hand) builds the image
for amd64 and arm64 and publishes it as that tag, `v` included, and as `latest`.

`pnpm --filter web dev:demo` runs the dashboard with no backend, on generated data (see
[apps/web/AGENTS.md](apps/web/AGENTS.md#demo-mode)). Running the **Demo** workflow by hand publishes it to
GitHub Pages.

## Docs

- [docs/protocol.md](docs/protocol.md): the `@nestjs/observe` wire protocol.
- [docs/adr](docs/adr): architecture decisions.
- [TODO.md](TODO.md): telemetry that is stored but not shown yet.

## License

[MIT](LICENSE).
