# Installation

PG Metadata Exporter is distributed as pre-built container images. Installation is cloning this
repository, configuring an environment file, and starting the stack with Docker Compose.

## Requirements

| Component | Requirement |
|---|---|
| Docker Engine | 20.10 or newer |
| Docker Compose | v2 (the `docker compose` plugin) |
| Host OS | **Linux**, or Docker Desktop 4.34+ with host networking enabled |
| Free host ports | **5174** (UI) and **8100** (API) — fixed in 2.x, not remappable |
| PostgreSQL (target) | Version 12–16, reachable from the host |
| Database privileges | `CONNECT` plus catalog `SELECT`. A read-only role is recommended |

No separate database server is required for the tool itself. It keeps its own small state in a local
Docker volume (`pgme_data`).

## How the containers attach to the network

Both services run with `network_mode: host`. This is required by the 2.x images, not a preference — the
frontend's nginx listens on 5174 and proxies `/api/` to `127.0.0.1:8100`, which only resolves when the
two share the host's network namespace.

What follows from it:

- **Target databases are addressed exactly as any other client on this machine would address them.**
  `localhost` for a local server, the LAN or VPN address for a remote one. VPN routes (Cloudflare WARP,
  corporate tunnels) work because the backend inherits them; under bridge networking they frequently
  did not.
- **The ports are fixed.** `PGME_FRONTEND_PORT` and `PGME_BACKEND_PORT` are reference values; they do
  not relocate anything. Use a reverse proxy if you need a different port.
- **`ports:` and `extra_hosts:` no longer apply** and are absent from the compose file. Adding a
  `ports:` mapping to either service is rejected by Compose.
- **There is no container network isolation.** Both services are reachable on every interface the host
  listens on. Firewall the machine before sharing the URL.
- **Linux, or Docker Desktop 4.34+.** Host networking is a Linux feature; Docker Desktop added opt-in
  support in 4.34.

Confirm the ports are free before you start:

```bash
ss -ltnp '( sport = :5174 or sport = :8100 )'
```

## Install

```bash
git clone https://github.com/flochyeager0912-prog/pg-metadata-exporter.git
cd pg-metadata-exporter

cp .env.example .env      # optional to edit — sane defaults apply
docker compose pull       # fetch the published images
docker compose up -d      # start in the background
```

| Service | URL |
|---|---|
| Application UI | http://localhost:5174 |
| Backend API | http://localhost:8100 |
| Health check | http://localhost:8100/health |

Both bind on the host directly — these are not published-port mappings.

The control store persists in the `pgme_data` volume (install id, admin settings, license, scrubbed
telemetry buffer). It never contains customer data.

## Selecting a version

Each release corresponds to a matching set of image tags. Set `PGME_VERSION` in `.env` to the version you
want (default `2.1.0`), then `docker compose pull && docker compose up -d`. Available versions are listed
on the [Releases page](https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases) and in the
[CHANGELOG](../CHANGELOG.md).

> **The deployment files and the image tag move together.** A 1.0.0 compose file cannot run a 2.x image —
> see [UPGRADE.md](UPGRADE.md). Pull this repository before changing `PGME_VERSION` across a major
> version. Images tagged `2.0.0` exist in the registry but have no matching release of this repository;
> use `2.1.0`.

## First run

1. Open the UI at http://localhost:5174 and **connect** to a PostgreSQL instance.
   - Use the same host string you would give any other client on this machine — `localhost` for a local
     server, the LAN or VPN address for a remote one. Host networking means there is no
     `host.docker.internal` indirection.
   - **Test connection** is optional; it reports server version and latency and retains nothing.
2. Pick a workspace from the Workspace Hub — **Data Dictionary**, **ER Diagram**, or **Index
   Intelligence**. The same session is shared across all three.
3. Open **⚙ Settings → License** to view your trial or activate a license key.
4. Review **⚙ Settings → Privacy & Telemetry** — all outbound telemetry is inert until an endpoint is
   configured, so nothing leaves the box in a default install.

## Configuration

All settings are environment variables with working defaults — see [`.env.example`](../.env.example) for
the complete list (ports, pools, timeouts, CORS, security, telemetry, licensing, updates). For operating
the deployment, see the [Administration Guide](ADMINISTRATION_GUIDE.md).

## Exposing beyond localhost

The defaults suit a trusted local install. Before sharing the URL, work through the
[hardening checklist](ADMINISTRATION_GUIDE.md#7-hardening-for-a-shared-deployment).
