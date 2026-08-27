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
- Per-column **constraint reporting** — PK · FK · UNIQUE · CHECK · EXCLUDE for the column, plus the
  **parent table and parent column** of a foreign key (composite keys are position-matched, so each
  column names its own parent).
- Export as **XLSX · CSV · Markdown · PDF · DOCX · HTML · JSON**, scoped to **this table**, **full
  schema**, or **base tables** (partition parents and standalone tables only). HTML is a
  self-contained printable page that works from `file://`; JSON is stable-keyed for pipelines and
  snapshot diffing.

### Export Workstation

The Export button opens a full-screen, print-preview-style dialog rather than dumping a fixed document.

- Choose exactly which tables go in, from a windowed list that stays smooth at thousands of objects.
- Choose and reorder columns from a **24-field registry**, and rename any header.
- Add **Statistics · Indexes · Constraints · Partitioning · Dependencies** sections.
- Filter rows — PII-only, PK-only, NOT NULL-only, date-only, name contains, exclude list.
- Retitle the document, set table and column ordering, and watch a **live preview** update as you work.
- Save layouts as named presets. Presets live in your browser, never in the app's control store.

### Index Intelligence

A third workspace that reads `pg_catalog` and the `pg_stat_*` views to answer *which of these indexes
are earning their keep* — with no privilege beyond what the other workspaces already use.

- **Inventory** of every index with its real structure: access method, uniqueness, partial predicate,
  expression, `INCLUDE` columns, per-column operator class, collation, sort direction and
  `reloptions`, plus badges for invalid, clustered, replica-identity, constraint-backed and
  partition-related indexes.
- **Twelve findings rules** — invalid indexes, exact duplicates, redundant prefixes, unindexed foreign
  keys, bloat, unused indexes, never-analysed expression indexes, write amplification, sequential-scan
  hotspots, BRIN candidates, collation version drift and planner misconfiguration. Each finding carries
  its evidence, a confidence level, **the risk of acting on it**, and exact remediation SQL.
- **Statistics honesty.** Every "unused" verdict is qualified by the observation window derived from
  `pg_stat_database.stats_reset`, drops to low confidence below seven days, and always warns that index
  usage is counted *per node* — so a replica may depend on an index this node calls unused.
- **Usage and write cost** per table: scan ratios, HOT-update ratio, index maintenance load.
- **Remediation as a script, not an action.** Findings export to a downloadable `.sql`,
  identifier-quoted and annotated with risk. **The product never executes DDL.**
- **Three optional capabilities, all read-only, all on by default** — what-if analysis via `hypopg`,
  exact bloat via `pgstattuple`, structural verification via `amcheck`. Each reports itself unavailable
  when its extension is absent, so the workspace works unchanged without any of them.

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

After connecting, a launcher picks a workspace. All three share one in-memory session — switching is
instant and needs no re-authentication.

---

## What it guarantees

These are properties of how the product behaves — the same in every deployment.

**It never reads your data.** Every query targets PostgreSQL's system catalogs and statistics views. It
issues no `SELECT` against a user table. Row counts are read as *estimates* from planner statistics — never
counted.

**It never executes SQL you didn't get back as a file.** The single endpoint that accepts a statement —
Index Intelligence's what-if analysis — plans it with `EXPLAIN` and never runs it. Only one read-only
`SELECT` / `WITH` / `VALUES` / `TABLE` statement is accepted; multi-statement input, anything that
modifies data or schema, and anything containing the `ANALYZE` keyword are refused before reaching the
server, because `EXPLAIN ANALYZE` would execute the query. Index remediation is delivered as a `.sql`
file for you to review and run — the product issues no DDL.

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
| Host OS | **Linux**, or Docker Desktop 4.34+ with host networking enabled — see the note below |
| Free host ports | **5174** and **8100**, which are fixed in 2.x |
| PostgreSQL (target) | **Version 12–16.** Each is exercised against a live server before release |
| Network | Reachability from the host to your target PostgreSQL |
| Database privileges | `CONNECT` plus catalog `SELECT`. A read-only role is recommended |

No separate database server is required for the tool itself — it keeps its own small state in a local
volume.

> **Why host networking.** Both services run with `network_mode: host`, so the backend inherits the
> host's full network stack — VPN routes, LAN addresses, `localhost`. A database you can reach from
> DBeaver on this machine is reachable from the tool using the identical host string, which bridge
> networking frequently broke over a VPN. It also bypasses Docker's published-port DNAT, which
> Cloudflare WARP and some corporate VPNs reset. The costs are real and worth knowing: the ports are
> fixed, `ports:`/`extra_hosts:` no longer apply, there is no container network isolation, and
> `network_mode: host` is a Linux feature (Docker Desktop 4.34+ has opt-in support on macOS/Windows).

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

The frontend is health-gated on the backend and proxies `/api/` to `127.0.0.1:8100`. Because both
services share the host's network namespace, **the connect form takes exactly the host string you would
use from any other client on this machine** — `localhost` for a local PostgreSQL, the LAN or VPN address
for a remote one. There is no `host.docker.internal` indirection to reason about.

If the stack fails to start, check the two ports first — they are fixed and cannot be remapped:

```bash
ss -ltnp '( sport = :5174 or sport = :8100 )'
```

Check status and logs, and stop the stack, with:

```bash
docker compose ps
docker compose logs -f
docker compose down          # stop (keeps the pgme_data volume)
```

### First run

1. Open the UI and **connect** to a PostgreSQL instance (host, port, database, user, password).
2. Pick a workspace — **Data Dictionary**, **ER Diagram**, or **Index Intelligence**.
3. Open **⚙ Settings → License** to view your trial or activate a license key.
4. Review **⚙ Settings → Privacy & Telemetry** to see exactly what is (and isn't) collected.

---

## Releases and image tags

Every release of this repository corresponds to a matching set of published container images.

- The images are `pgme-backend` and `pgme-frontend`, published to the registry namespace configured by
  `PGME_IMAGE_NAMESPACE` (default `ghcr.io/flochyeager0912-prog`).
- The image tag is the value of `PGME_VERSION` in your `.env` (default `2.1.0`).
- Pin `PGME_VERSION` to an exact version for reproducible deployments; see the
  [Releases page](https://github.com/flochyeager0912-prog/pg-metadata-exporter/releases) and the
  [CHANGELOG](CHANGELOG.md) for available versions.

To move to a new release: update `PGME_VERSION` in `.env`, then run `docker compose pull` and
`docker compose up -d`. See [docs/UPGRADE.md](docs/UPGRADE.md).

> **Upgrading from 1.0.0 needs the new deployment files, not just a new tag.** The 2.x frontend listens
> on 5174 and proxies to `127.0.0.1:8100`, which only works under host networking — a 1.0.0 compose file
> with `PGME_VERSION=2.1.0` yields a UI that never loads. `git pull` this repository, then pull and
> recreate. Full notes in the [CHANGELOG](CHANGELOG.md#210--2026-08-27).

---

## Configuration

All settings are environment variables with working defaults. Copy [`.env.example`](.env.example) to `.env`
and override what you need. Booleans accept `1`, `true`, `yes`, `on`. The full list is documented in
[`.env.example`](.env.example) and the [Administration Guide](docs/ADMINISTRATION_GUIDE.md).

The most operationally relevant:

| Variable | Default | Purpose |
|---|---|---|
| `PGME_VERSION` | `2.1.0` | Image tag to run — the release version |
| `PGME_FRONTEND_PORT` / `PGME_BACKEND_PORT` | `5174` / `8100` | **Fixed in 2.x.** Reference values only — setting them does not move the ports |
| `PGME_POOL_MIN_SIZE` / `PGME_POOL_MAX_SIZE` | `1` / `5` | Per-connection pool sizing |
| `PGME_STATEMENT_TIMEOUT_MS` | `15000` | Per-statement guard (**milliseconds**). Raise for very large catalogs |
| `PGME_SESSION_IDLE_TIMEOUT` | `1800` | Idle seconds before an abandoned pool is reaped (`0` disables) |
| `PGME_METRICS_ENABLED` | `true` | Exposes `/metrics`; `false` makes it return 404 |

### Index Intelligence capabilities

All three are read-only, on by default, and inert where the extension is not installed on the target.

| Variable | Default | Purpose |
|---|---|---|
| `PGME_INDEX_ALLOW_HYPOPG` | `true` | What-if analysis with hypothetical indexes. `EXPLAIN` only — never `EXPLAIN ANALYZE` |
| `PGME_INDEX_ALLOW_PGSTATTUPLE` | `true` | Exact bloat for one index on request. **Reads every page of that index** |
| `PGME_INDEX_ALLOW_AMCHECK` | `true` | B-tree structural verification of one index. Same per-index cost |
| `PGME_INDEX_MIN_OBSERVATION_DAYS` | `7` | Statistics window required before "unused" is reported as actionable rather than low-confidence |

> On a busy production replica you may prefer `PGME_INDEX_ALLOW_PGSTATTUPLE=false` and
> `PGME_INDEX_ALLOW_AMCHECK=false`. Both are per-index, on-demand operations — the findings sweep never
> triggers them — but each reads the whole index it is pointed at.

### Security — review before sharing the URL

The shipped defaults suit a **trusted local install**, not a shared host.

| Variable | Default | Purpose |
|---|---|---|
| `PGME_ADMIN_TOKEN` | *empty = **open*** | When set, settings/license/privacy changes and the diagnostic bundle require `X-PGME-Admin-Token` |
| `PGME_CONNECT_ALLOWLIST` | *empty = **unrestricted*** | SSRF guard — comma-separated hostnames and/or CIDRs the tool may dial (no wildcards) |
| `PGME_RATE_LIMIT_PER_MIN` | `60` | Per-IP budget on the connection endpoints (`0` disables) |
| `PGME_CORS_ORIGINS` | `*` | Allowed origins — pin to the real origin when exposed |

> **Host networking means there is no container isolation.** Both services bind on the host itself and
> are reachable on every interface it listens on — the compose file cannot restrict that for you.
> Firewall ports 5174 and 8100, or front them with a reverse proxy, as part of the same review.

> **Before exposing the tool beyond localhost:** set `PGME_ADMIN_TOKEN`, set `PGME_CONNECT_ALLOWLIST`, pin
> `PGME_CORS_ORIGINS`, terminate TLS at a reverse proxy, and have users connect with read-only database
> roles. The full checklist is in the [Administration Guide](docs/ADMINISTRATION_GUIDE.md#7-hardening-for-a-shared-deployment).

Telemetry, crash reporting, updates and licensing have their own `PGME_*` variables — all inert until set.

---

## Troubleshooting (quick reference)

| Symptom | First thing to check |
|---|---|
| UI won't load | `docker compose ps` — is `frontend` up and `backend` healthy? `docker compose logs backend` |
| A container exits immediately with an address-in-use error | Port 5174 or 8100 is taken. They are fixed in 2.x — free the port or reverse-proxy around it. `ss -ltnp '( sport = :5174 or sport = :8100 )'` |
| Can't connect to a database | Use the same host string any other client on this machine would use. Check `PGME_CONNECT_ALLOWLIST`, and that `pg_hba.conf` admits the connection |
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
