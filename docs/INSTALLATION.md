# Installation

PG Metadata Exporter is distributed as pre-built container images. Installation is cloning this
repository, configuring an environment file, and starting the stack with Docker Compose.

## Requirements

| Component | Requirement |
|---|---|
| Docker Engine | 20.10 or newer |
| Docker Compose | v2 (the `docker compose` plugin) |
| PostgreSQL (target) | Version 12–16, reachable from the containers |
| Database privileges | `CONNECT` plus catalog `SELECT`. A read-only role is recommended |

No separate database server is required for the tool itself. It keeps its own small state in a local
Docker volume (`pgme_data`).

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

The control store persists in the `pgme_data` volume (install id, admin settings, license, scrubbed
telemetry buffer). It never contains customer data.

## Selecting a version

Each release corresponds to a matching set of image tags. Set `PGME_VERSION` in `.env` to the version you
want (default `1.0.0`), then `docker compose pull && docker compose up -d`. Available versions are listed
on the [Releases page](https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases) and in the
[CHANGELOG](../CHANGELOG.md).

## First run

1. Open the UI at http://localhost:5174 and **connect** to a PostgreSQL instance.
   - Connecting to a database on the host machine? Use `localhost` or `host.docker.internal` — the compose
     file maps both to the host gateway.
   - **Test connection** is optional; it reports server version and latency and retains nothing.
2. Pick a workspace from the Workspace Hub — **Data Dictionary** or **ER Diagram**. The same session is
   shared across both.
3. Open **⚙ Settings → License** to view your trial or activate a license key.
4. Review **⚙ Settings → Privacy & Telemetry** — all outbound telemetry is inert until an endpoint is
   configured, so nothing leaves the box in a default install.

## Configuration

All settings are environment variables with working defaults — see [`.env.example`](../.env.example) for
the complete list (ports, pools, timeouts, CORS, security, telemetry, licensing, updates). For operating
the deployment, see the [Administration Guide](ADMINISTRATION_GUIDE.md).

## Exposing beyond localhost

The defaults suit a trusted local install. Before sharing the URL, work through the
[hardening checklist](ADMINISTRATION_GUIDE.md#hardening-checklist-for-a-shared-deployment).
