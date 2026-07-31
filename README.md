# PG Metadata Exporter

**A read-only PostgreSQL metadata workspace.** Connect to any PostgreSQL 12–16 database, explore its
structure, and export documentation-grade data dictionaries — without ever reading a row of your data.

No login. No accounts. No agent on the database host. No shared catalog database. One command to run.

> **This is the deployment repository.** It contains everything needed to run PG Metadata Exporter from
> published container images — a compose file, an example environment, and documentation. It contains no
> application source code. Clone it, configure a `.env`, and run.

---

## The problem it solves

Production databases accumulate hundreds of tables and thousands of columns, and the knowledge of what
they mean lives in people rather than in artefacts. Three costs follow:

- **Documentation is stale on arrival.** Hand-maintained dictionaries in spreadsheets diverge from the
  schema within weeks, so nobody trusts them, so nobody updates them.
- **Auditors ask questions the team can't answer quickly** — *which columns hold personal data?*,
  *what is the schema of record?* — and answering means a manual trawl through the catalog.
- **Impact analysis is guesswork.** Before changing a table you need to know what references it. Without a
  map, that knowledge is reconstructed from memory every time.

PG Metadata Exporter is the narrow tool in between — point it at a database, get an accurate artefact and a
navigable map, and keep it off your data entirely.

---

## Features

### Data Dictionary Explorer

- Browse schemas → objects (tables, views, materialized views, sequences, partitions).
- Per-table column dictionary: type, size, mandatory, primary key, PII flag, date flag, comments.
- Inspect indexes, constraints, partitions, dependencies and storage statistics.
- Filter columns by PII, nullability, data type, or indexed-only.
- Export as **XLSX · CSV · Markdown · PDF · DOCX**, scoped to **this table**, **full schema**, or
  **base tables** (partition parents and standalone tables only).

### Interactive ER Diagram

- **Nothing renders until you choose.** Pick a schema, then a table — or switch to schema level for the
  whole logical overview. No diagram is preloaded, so opening the workspace against a large database is
  instant.
- Graph modes: **schema overview · neighborhood · depends-on · referenced-by · partition hierarchy**.
- Relationship depth selector (1–3 hops), partition-aware nodes, and global search across table names,
  column names and object comments.
- **Export as PNG** — the diagram exactly as drawn. Rendered in the browser; nothing is uploaded.
- **Open in Data Dictionary** jumps to the same table in the other workspace — same session, no reconnect.

### Workspace Hub

After connecting, a dual-card launcher picks a workspace. Both share one in-memory session — switching is
instant and needs no re-authentication.

---

## What it guarantees

These are properties of how the product behaves — the same in every deployment.

**It never reads your data.** Every query targets PostgreSQL's system catalogs and statistics views. It
issues no `SELECT` against a user table. Row counts are read as *estimates* from planner statistics — never
counted.

**It never stores credentials.** Credentials are used only to open a live connection pool held in process
memory. Nothing writes them to disk — there is no credential store and no saved-connection feature. The
browser keeps only the opaque session token and the connection identity (host/port/database/username);
**the password is never written to any browser store.**

**It is quiet by default.** Telemetry, crash reporting and update checks each require an explicitly
configured endpoint or DSN. With none set — the shipped default — telemetry events are discarded, the crash
reporter is a no-op, and no update check is attempted.

> **Read-only, stated precisely.** The tool is read-only **by construction** — it only ever issues catalog
> queries. It is *not* read-only by **enforcement**: it does not open read-only transactions and does not
> require a read-only role. **Connect with a role that has `CONNECT` plus catalog `SELECT` and nothing
> more** — that turns a structural property into an enforced one.

---

## Requirements

| Component | Requirement |
|---|---|
| Docker Engine | 20.10 or newer |
| Docker Compose | v2 (the `docker compose` plugin) |
| PostgreSQL (target) | **Version 12–16.** Each is exercised against a live server before release |
| Network | Reachability from the containers to your target PostgreSQL |
| Database privileges | `CONNECT` plus catalog `SELECT`. A read-only role is recommended |

No separate database server is required for the tool itself — it keeps its own small state in a local
volume.

---

## Quick start

```bash
git clone https://github.com/flochyeager0912-prog/pg-metadata-exporter.git
cd pg-metadata-exporter

cp .env.example .env      # optional to edit — sane defaults apply
docker compose pull       # fetch the published images
docker compose up -d      # start in the background
```

Then open the UI:

| Service | URL |
|---|---|
| **Application UI** | http://localhost:5174 |
| Backend API | http://localhost:8100 |
| Health check | http://localhost:8100/health |

The frontend is health-gated on the backend and proxies `/api/` to it. Compose maps both
`host.docker.internal` and `localhost` to the host gateway, so a PostgreSQL running on the Docker host is
reachable using `localhost` in the connect form.

Check status and logs, and stop the stack, with:

```bash
docker compose ps
docker compose logs -f
docker compose down          # stop (keeps the pgme_data volume)
```

### First run

1. Open the UI and **connect** to a PostgreSQL instance (host, port, database, user, password).
2. Pick a workspace — **Data Dictionary** or **ER Diagram**.
3. Open **⚙ Settings → License** to view your trial or activate a license key.
4. Review **⚙ Settings → Privacy & Telemetry** to see exactly what is (and isn't) collected.

---

## Releases and image tags

Every release of this repository corresponds to a matching set of published container images.

- The images are `pgme-backend` and `pgme-frontend`, published to the registry namespace configured by
  `PGME_IMAGE_NAMESPACE` (default `ghcr.io/flochyeager0912-prog`).
- The image tag is the value of `PGME_VERSION` in your `.env` (default `1.0.0`).
- Pin `PGME_VERSION` to an exact version for reproducible deployments; see the
  [Releases page](https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases) and the
  [CHANGELOG](CHANGELOG.md) for available versions.

To move to a new release: update `PGME_VERSION` in `.env`, then run `docker compose pull` and
`docker compose up -d`. See [docs/UPGRADE.md](docs/UPGRADE.md).

---

## Configuration

All settings are environment variables with working defaults. Copy [`.env.example`](.env.example) to `.env`
and override what you need. Booleans accept `1`, `true`, `yes`, `on`. The full list is documented in
[`.env.example`](.env.example) and the [Administration Guide](docs/ADMINISTRATION_GUIDE.md).

The most operationally relevant:

| Variable | Default | Purpose |
|---|---|---|
| `PGME_VERSION` | `1.0.0` | Image tag to run — the release version |
| `PGME_FRONTEND_PORT` / `PGME_BACKEND_PORT` | `5174` / `8100` | Published host ports |
| `PGME_POOL_MIN_SIZE` / `PGME_POOL_MAX_SIZE` | `1` / `5` | Per-connection pool sizing |
| `PGME_STATEMENT_TIMEOUT_MS` | `15000` | Per-statement guard (**milliseconds**). Raise for very large catalogs |
| `PGME_SESSION_IDLE_TIMEOUT` | `1800` | Idle seconds before an abandoned pool is reaped (`0` disables) |
| `PGME_METRICS_ENABLED` | `true` | Exposes `/metrics`; `false` makes it return 404 |

### Security — review before sharing the URL

The shipped defaults suit a **trusted local install**, not a shared host.

| Variable | Default | Purpose |
|---|---|---|
| `PGME_ADMIN_TOKEN` | *empty = **open*** | When set, settings/license/privacy changes and the diagnostic bundle require `X-PGME-Admin-Token` |
| `PGME_CONNECT_ALLOWLIST` | *empty = **unrestricted*** | SSRF guard — comma-separated hostnames and/or CIDRs the tool may dial (no wildcards) |
| `PGME_RATE_LIMIT_PER_MIN` | `60` | Per-IP budget on the connection endpoints (`0` disables) |
| `PGME_CORS_ORIGINS` | `*` | Allowed origins — pin to the real origin when exposed |

> **Before exposing the tool beyond localhost:** set `PGME_ADMIN_TOKEN`, set `PGME_CONNECT_ALLOWLIST`, pin
> `PGME_CORS_ORIGINS`, terminate TLS at a reverse proxy, and have users connect with read-only database
> roles. The full checklist is in the [Administration Guide](docs/ADMINISTRATION_GUIDE.md#hardening-checklist-for-a-shared-deployment).

Telemetry, crash reporting, updates and licensing have their own `PGME_*` variables — all inert until set.

---

## Troubleshooting (quick reference)

| Symptom | First thing to check |
|---|---|
| UI won't load | `docker compose ps` — is `frontend` up and `backend` healthy? `docker compose logs backend` |
| Can't connect to a database | Reachability from the container; for a DB on the host use `localhost` or `host.docker.internal`; check `PGME_CONNECT_ALLOWLIST` |
| Everything returns 403 `LICENSE_REQUIRED` | Trial elapsed or license expired — go to ⚙ Settings → License |
| "Session expired" after inactivity | Idle sessions are reaped and pools don't survive a restart — just reconnect |
| Queries time out on large catalogs | Raise `PGME_STATEMENT_TIMEOUT_MS` / `PGME_POOL_COMMAND_TIMEOUT` |

Health checklist: `curl http://localhost:8100/health` → `curl http://localhost:8100/ready` →
`docker compose logs`. The full guide is in [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md).

---

## Documentation

| Document | Covers |
|---|---|
| [Installation](docs/INSTALLATION.md) | Requirements, deployment, and first run |
| [Administration Guide](docs/ADMINISTRATION_GUIDE.md) | Install, first startup, licensing, updates, backup, monitoring, hardening, troubleshooting |
| [Upgrade](docs/UPGRADE.md) | Moving between releases |
| [Backup & Restore](docs/BACKUP_RESTORE.md) | The one volume that constitutes the backup surface |
| [Troubleshooting](docs/TROUBLESHOOTING.md) | Symptom table and the diagnostic bundle |
| [API](docs/API.md) | HTTP endpoints for scripted/headless use |
| [Telemetry](docs/TELEMETRY.md) · [Privacy](docs/PRIVACY.md) | What is collected, and what cannot be |

---

## License

Proprietary — see [`LICENSE`](LICENSE). A time-limited trial is built in; activate a commercial license
from **⚙ Settings → License**. This repository distributes deployment files and documentation only; the
application source code is not included.
