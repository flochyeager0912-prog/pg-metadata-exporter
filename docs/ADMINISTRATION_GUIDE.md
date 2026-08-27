# Administration Guide

This guide is for the person who **deploys and operates** PG Metadata Exporter — a customer's IT team or an
internal administrator. It walks through the full lifecycle: installing, first startup, activating a
license, updating, backing up, monitoring, hardening, and troubleshooting.

If you just want to *use* the tool (browse metadata, export a data dictionary, explore an ER diagram), see
the [README](../README.md). Everything below is about running the service.

> **What state the app owns.** The app is effectively stateless except for one small local **control
> store** (a SQLite file inside the `pgme_data` volume). It holds the install id, admin settings, consent
> choices, the active license, and an already-scrubbed telemetry buffer — and **never** customer database
> data or credentials. Target database passwords live only in memory for the life of a session and are
> never written to disk. That model makes almost every operational task below simpler than you'd expect.

**Contents**

1. [Installation](#1-installation)
2. [First Startup](#2-first-startup)
3. [License Activation](#3-license-activation)
4. [Updating the Application](#4-updating-the-application)
5. [Backup & Restore](#5-backup--restore)
6. [Monitoring](#6-monitoring)
7. [Hardening for a shared deployment](#7-hardening-for-a-shared-deployment)
8. [Troubleshooting](#8-troubleshooting)
9. [Appendix — key settings reference](#9-appendix--key-settings-reference)

---

## 1. Installation

### Requirements

| Component | Requirement |
|---|---|
| Runtime | **Docker Engine 20.10+** and **Docker Compose v2** |
| Host OS | **Linux**, or Docker Desktop 4.34+ with host networking enabled — see below |
| Free host ports | **5174** (UI) and **8100** (API). Fixed in 2.x and not remappable |
| Network | Reachability from the **host** to your target PostgreSQL |
| PostgreSQL | **Version 12–16.** Each is exercised against a live server before release |
| DB privileges | `CONNECT` plus catalog `SELECT`. A read-only role is recommended — see below |

The app does **not** need its own database server. It reads your PostgreSQL catalog live and keeps its own
tiny state in a local volume.

> **On read-only access.** The tool is read-only *by construction* — it only ever issues catalog queries,
> and it issues no write statement. It is **not** read-only by *enforcement*: it does not open read-only
> transactions and does not require a read-only role. Issuing your users a role with `CONNECT` and catalog
> `SELECT` and nothing more turns that structural property into an enforced one, and it is what a security
> reviewer will ask for.

### Networking model — read before you deploy

Both services run with **`network_mode: host`**. This is required by the 2.x images rather than a
preference: the frontend's nginx listens on 5174 and proxies `/api/` to `127.0.0.1:8100`, which only
resolves when the two share the host's network namespace.

**What you gain.** The backend inherits the host's entire network stack — VPN routes, LAN addresses,
`localhost`. A database your operators can reach from DBeaver on that machine is reachable from the tool
using the identical host string, which bridge networking frequently broke across a VPN. It also bypasses
Docker's published-port DNAT, which Cloudflare WARP and several corporate VPNs reset — a failure that
surfaced as a bare `ERR_CONNECTION_RESET` on :5174 with no useful log line.

**What it costs you, and what to do about it.**

| Consequence | Operator action |
|---|---|
| **No container network isolation.** Both services are reachable on every interface the host listens on | Firewall 5174 and 8100 at the host, or bind a reverse proxy and restrict the app ports to loopback. The compose file cannot do this for you |
| **Ports are fixed** at 5174 / 8100 | `PGME_FRONTEND_PORT` / `PGME_BACKEND_PORT` are reference values only. Reverse-proxy if you need different ports |
| **A port conflict is a startup failure**, not something Compose remaps | Check first: `ss -ltnp '( sport = :5174 or sport = :8100 )'` |
| **`ports:` and `extra_hosts:` no longer apply** | They are absent from the compose file; adding a `ports:` mapping to either service is rejected |
| **Linux feature** | On macOS/Windows, enable host networking in Docker Desktop 4.34+, or deploy on a Linux host or VM |
| **Prometheus can't use service DNS** | Scrape `host.docker.internal:8100`, not `backend:8100` — see [Monitoring](#6-monitoring) |

### Deploy

```bash
git clone https://github.com/flochyeager0912-prog/pg-metadata-exporter.git
cd pg-metadata-exporter
cp .env.example .env      # optional — sane defaults apply out of the box
docker compose pull
docker compose up -d
```

| Service | URL |
|---|---|
| Frontend (UI) | http://localhost:5174 |
| Backend API | http://localhost:8100 |

Both bind on the host directly — these are not published-port mappings.

The control store persists in the `pgme_data` Docker volume, so your license, settings, and install id
survive container restarts and upgrades.

### Where to install it

- **Trusted localhost / single workstation** — defaults are fine. No admin token, no allowlist needed.
- **Shared or network-exposed host** — the defaults are **not** appropriate, and host networking means
  the app is already listening on every interface the machine has. Work through
  [Hardening](#7-hardening-for-a-shared-deployment) **before** starting it on such a host, not after.

---

## 2. First Startup

Once the services are running:

1. **Open the frontend** at http://localhost:5174.
2. **Connect to a PostgreSQL instance.** Enter host, port, database, user, and password on the connect
   screen and click **Connect**. Credentials are used only to open a live connection pool — they stay in
   memory for the session and are never persisted. (The password may be blank, which supports trust/peer
   authentication.)
   - **Use the host string any other client on this machine would use** — `localhost` for a local
     server, the LAN or VPN address for a remote one. Host networking means there is no
     `host.docker.internal` indirection and no bridge-network translation to reason about.
   - **Test connection** is optional. It reports server version and latency and retains nothing.
3. **Pick a workspace** from the Workspace Hub:
   - **Data Dictionary Explorer** — browse and export catalog documentation.
   - **Interactive ER Diagram** — visually explore relationships.
   - **Index Intelligence** — inventory every index, and see which ones are earning their keep.

   The same session is shared across all three; switch anytime from the sticky header with no reconnect.
4. **Open ⚙ Settings** and do a first-run review:
   - **License** — see your trial status or activate a key (next section).
   - **Privacy & Telemetry** — see exactly what is (and isn't) collected. All outbound telemetry is
     **inert until you configure an endpoint**, so nothing leaves the box in a default install.
   - **Updates** — shows the installed version.
5. **Set a theme** if you like — the light/dark toggle defaults to your system preference and is remembered.

That's a complete first run.

---

## 3. License Activation

The product ships with a **built-in time-limited trial** (default 14 days, set by `PGME_TRIAL_DAYS`).
Licensing is **offline-first**: keys are Ed25519-signed and verified locally — no license server call is
needed to activate, so activation works on an air-gapped host.

The trial clock starts **lazily, on the first license status check** rather than at install — so an image
built months ago still offers a full trial on first run.

Your vendor provides two things: the **license public key** to set as `PGME_LICENSE_PUBLIC_KEY`, and the
**license key(s)** your users activate. Set the public key in your `.env` before rollout so keys verify.

### Activate a license key (UI)

1. Go to **⚙ Settings → License**.
2. Paste the license key you were issued (it looks like `PGME1.…`).
3. Click **Activate**.

The status card then shows the plan, seat count, entitled-updates date, and expiry. A renewal reminder
appears within `PGME_LICENSE_REMINDER_DAYS` of expiry (default 14) — it is advisory and does not change
enforcement.

### Activate via API (headless / scripted)

```bash
curl -X POST http://localhost:8100/license/activate \
  -H "Content-Type: application/json" \
  -d '{"license_key": "PGME1.<payload>.<signature>"}'
# If PGME_ADMIN_TOKEN is set, add:  -H "X-PGME-Admin-Token: <token>"
```

> The body field is **`license_key`**, not `key`. Sending the wrong field name returns `422`.

| Method | Path | Purpose |
|---|---|---|
| `GET` | `/license/status` | Current state, plan, expiry. Public — no admin token needed |
| `POST` | `/license/activate` | Activate / replace a key |
| `DELETE` | `/license/` | Remove the active license (**note the trailing slash** — `/license` 307-redirects) |

### What licensing actually enforces

Only the states `trial` and `active` permit use. Anything else returns `403 LICENSE_REQUIRED` from
`/dictionary/*`, `/er/*` and the two connection endpoints. `/license/*`, `/health`, `/ready`, `/metrics`
and `DELETE /connections/session` are never gated, so you can always activate and always clean up. State
is cached for 30 seconds, so a change takes effect within that window.

| Field | Status | Behaviour |
|---|---|---|
| `expires_at` | **Enforced** | Past expiry → `expired` → product routes blocked. **There is no grace period** |
| Signature | **Enforced** | Tampered or unsigned → `invalid` → blocked |
| `seats` | Recorded only | Displayed in Settings. **No seat counting or concurrency limit exists** — a contractual figure, not a technical one |
| `plan` | Recorded only | No plan-to-capability mapping exists; every plan unlocks the same functionality |
| `features[]` | Recorded only | No feature gate reads this list |
| `updates_until` | Recorded only | Displayed in Settings; the update check does not consult it |

If a key shows **invalid**, it does not verify against the configured `PGME_LICENSE_PUBLIC_KEY` — confirm
you set the public key your vendor provided, and that the key was issued for it.

> The active license is stored in the control store, so it survives restarts and upgrades and is included
> in a control-store backup. Trial state lives there too — deleting the `pgme_data` volume resets the
> trial. It is a convenience for honest evaluation, not a tamper-resistant control.

---

## 4. Updating the Application

Upgrades are **safe and additive** within a major version. The app is stateless apart from the control
store, and the control-store schema migrates automatically on start.

> **Coming from 1.0.0? The tag alone is not enough.** 2.x images will not run under 1.0.0 deployment
> files — the frontend listens on 5174 instead of 80 and proxies to `127.0.0.1:8100`, which requires host
> networking. Setting `PGME_VERSION=2.1.0` in a 1.0.0 checkout gives you a UI that never loads. Back up
> the `pgme_data` volume, confirm 5174 and 8100 are free, `git pull` the new deployment files, merge your
> `.env`, then pull and recreate. The full checklist is in [UPGRADE.md](UPGRADE.md).

```bash
# 1. Set PGME_VERSION in .env to the new release (see the Releases page / CHANGELOG).
docker compose pull      # fetch the new images
docker compose up -d      # recreate containers with the new images
curl -fsS http://localhost:8100/health
```

The `pgme_data` volume is preserved, so your license, settings, and install id carry over untouched.

> **Sessions do not survive a restart.** Connection pools are in memory by design, so users will need to
> reconnect. On a shared instance, check `pgme_active_sessions` before restarting.

**Check your version.** **⚙ Settings → Updates** shows the installed version and — if an update endpoint is
configured (`PGME_UPDATE_ENDPOINT`) and the `update_checks` privacy toggle is on — whether a newer release
or a **security update** is available. The outbound check sends only the channel and current version; it
does **not** send your install id.

**Rollback.** Control-store migrations are additive, so within a major version you can roll back by setting
`PGME_VERSION` to the previous version and re-running `docker compose up -d` on the same `pgme_data`
volume. **Before a major version change, back up the volume first** (next section). Full details:
[UPGRADE.md](UPGRADE.md).

---

## 5. Backup & Restore

The only thing to back up is the **control store** — a SQLite database at `/data/control.db` inside the
`pgme_data` volume. It holds the install id, admin settings, consent, the active license, and the scrubbed
telemetry buffer.

**You never need to back up customer data or credentials** — the tool doesn't store any. Target database
passwords live only in memory for the session.

If the control store is lost the consequence is bounded: a new install id is generated and the license must
be re-activated from the key you were issued.

### Back up

```bash
docker run --rm -v pgme_data:/data -v "$PWD":/backup alpine \
  tar czf /backup/pgme_data-backup.tar.gz -C /data .
```

### Restore

```bash
docker run --rm -v pgme_data:/data -v "$PWD":/backup alpine \
  sh -c "cd /data && tar xzf /backup/pgme_data-backup.tar.gz"
docker compose up -d
```

Full details: [BACKUP_RESTORE.md](BACKUP_RESTORE.md).

---

## 6. Monitoring

Monitoring is split into **local observability** (always on, never leaves the box) and optional outbound
telemetry (inert until you configure it).

### Health & readiness probes

Wire these into your orchestrator, load balancer, or uptime check:

| Endpoint | Meaning | Use for |
|---|---|---|
| `GET /health` | Process is up. Checks no dependencies | Liveness probe |
| `GET /ready` | Control store is reachable; 503 until initialised | Readiness probe |
| `GET /metrics` | Prometheus exposition (no customer identifiers) | Scraping |

### Metrics (Prometheus)

`/metrics` is enabled by default (`PGME_METRICS_ENABLED=true`; setting it false makes the endpoint return
**404**). Exposed metrics:

| Metric | Type | Meaning |
|---|---|---|
| `pgme_app` | Info | Application version |
| `pgme_active_sessions` | Gauge | Open target-database sessions — **the key capacity signal** |
| `pgme_http_request_seconds` | Histogram | Request duration by method, route template, status |
| `pgme_http_errors_total` | Counter | 5xx responses |
| `pgme_slow_requests_total` | Counter | Requests over the slow threshold |
| `pgme_db_query_seconds` | Histogram | Catalog query duration |
| `pgme_slow_queries_total` | Counter | Catalog queries over the slow threshold |
| `pgme_export_seconds` | Histogram | Export generation, by format and scope |

Routes are recorded as **templates** (`/dictionary/schemas/{schema}/tables/{table}`), never concrete
paths, so no schema, table, or column name can reach your metrics system.

A ready-made local Prometheus + Grafana stack is available as an optional compose override — see
[`compose/docker-compose.override.example.yml`](../compose/docker-compose.override.example.yml). Change the
default Grafana password and do not expose it publicly.

> **Scrape target changed in 2.x.** The backend runs with host networking, so it belongs to no Docker
> network and the Compose service name does not resolve. Point Prometheus at
> **`host.docker.internal:8100`**, not `backend:8100`, and grant the Prometheus container a
> `host.docker.internal:host-gateway` entry in `extra_hosts`. The shipped
> [`compose/prometheus.yml`](../compose/prometheus.yml) already does this. Prometheus and Grafana
> themselves stay on the ordinary bridge network — only the two app services use host networking.

Slow-request and slow-query thresholds are tunable via `PGME_SLOW_REQUEST_THRESHOLD_S` and
`PGME_SLOW_QUERY_THRESHOLD_S`.

### Logs

Structured logs go to container **stdout** (`docker compose logs -f backend`) and to a rotating file inside
the `pgme_data` volume. For machine-parsed pipelines set `PGME_LOG_FORMAT=json` and `PGME_LOG_LEVEL=INFO`.

> **What log redaction does and does not cover.** The redaction filter masks **passwords and
> connection-string credentials** — those never appear. It does **not** remove object identifiers: some
> log lines legitimately record the **hostname and database name** (on a failed connection) and **schema
> and table names** (on a failed catalog query or export). Treat the log file, and any bundle containing
> it, as internal-confidential. It contains no credentials and no data values.

### Outbound telemetry (inert unless you configure it)

Five levels: local observability (always on, never egresses) plus anonymous telemetry, crash reporting,
feature analytics, and advanced diagnostics.

**All four egress levels are inert until you set an endpoint or DSN.** With none set — the shipped default —
telemetry events are discarded, the crash reporter is a no-op, and no update check is attempted.

> **The consent defaults are opt-out, not opt-in.** Anonymous telemetry, crash reporting and feature
> analytics are **on by default**; only advanced diagnostics is off. This is inert in a default install
> because no endpoint is configured — but it becomes material the moment you set `PGME_TELEMETRY_ENDPOINT`
> or `PGME_SENTRY_DSN`. If you deploy with an endpoint in a jurisdiction requiring prior consent, set the
> defaults off before rollout.

Review and toggle everything under **⚙ Settings → Privacy & Telemetry**. See [TELEMETRY.md](TELEMETRY.md)
and [PRIVACY.md](PRIVACY.md).

---

## 7. Hardening for a shared deployment

The shipped defaults suit a trusted local install. Sharing the URL changes the threat model, and nothing in
the compose file hardens it for you.

> **Start from the network, because host networking removes the usual first line of defence.** In 1.0.0 a
> published-port mapping could be narrowed to `127.0.0.1:5174:80`. Under `network_mode: host` there is no
> mapping to narrow: both services bind directly on the host and answer on every interface it listens on.
> On a shared or internet-reachable machine, treat this as the first item on the list, not the last.

1. **Restrict who can reach 5174 and 8100 at the host.** Firewall both ports (`ufw`, `nftables`, a cloud
   security group) and expose only the reverse proxy you terminate TLS on. Verify what is actually
   listening and from where with `ss -ltnp '( sport = :5174 or sport = :8100 )'`. Do this **before** the
   first `docker compose up -d` on such a host.
2. **Set `PGME_ADMIN_TOKEN`** to a long random value. Until you do, the license, privacy and diagnostics
   routes are **unauthenticated** — anyone who can reach the app can remove your license or download a
   diagnostic bundle.
3. **Set `PGME_CONNECT_ALLOWLIST`** to the hostnames or CIDRs of your database hosts. Until you do, the
   backend will dial **any host it can reach** — an open-proxy / SSRF surface. It matches exact hostnames
   or CIDRs; **there is no wildcard or subdomain matching.**
4. **Pin `PGME_CORS_ORIGINS`** to the exact origin serving the frontend.
5. **Terminate TLS at a reverse proxy.** The app speaks plain HTTP, and the `Strict-Transport-Security`
   header it sets only means anything over HTTPS.
6. **Tell users to connect with read-only database roles** (see [Installation](#1-installation)).
7. **Don't expose the optional monitoring override publicly** — it ships Grafana with a default password.
8. **Enforce per-client rate limits at the proxy.** The built-in limiter reads the socket peer address, so
   behind a reverse proxy every client shares one bucket. It is also per-process: it does not survive a
   restart or span replicas.
9. **Decide on the Index Intelligence extension capabilities.** `PGME_INDEX_ALLOW_PGSTATTUPLE` and
   `PGME_INDEX_ALLOW_AMCHECK` are on by default and let any licensed user run a full-index page scan on
   demand, one index at a time. They are read-only and never triggered by the findings sweep, but on a
   busy production primary you may want them `false`. `PGME_INDEX_ALLOW_HYPOPG` plans with `EXPLAIN`
   only — it never executes the submitted statement — and is cheap to leave on.

---

## 8. Troubleshooting

### Start here: the diagnostic bundle

**⚙ Settings → Diagnostics → Download diagnostic bundle** produces a ZIP with system info, redacted logs,
and telemetry status. It is generated on demand and **never transmitted anywhere** — you choose the
recipient. (If `PGME_ADMIN_TOKEN` is set, downloading it requires the `X-PGME-Admin-Token` header.)

> **Review it before sending it outside your organisation.** It contains **no credentials and no data
> values**. It *can* contain **hostnames, database names, and schema/table names**, because it embeds the
> application log and redaction covers credentials rather than object identifiers. The system-info portion
> is clean.

### Common issues

| Symptom | Cause & fix |
|---|---|
| **UI won't load** | `docker compose ps` — is `frontend` up and `backend` healthy? The frontend is health-gated on the backend. Check `docker compose logs backend`. **If you just moved from 1.0.0 by editing `PGME_VERSION` alone, this is the expected symptom** — take the 2.x deployment files too ([UPGRADE.md](UPGRADE.md)). |
| **A container exits at startup: "address already in use"** | Under host networking the services bind 5174 / 8100 on the host, and those ports are fixed. `ss -ltnp '( sport = :5174 or sport = :8100 )'` to find the holder. Free it, or reverse-proxy around it — the port variables do not relocate anything. |
| **`network_mode: host` rejected, or unreachable on macOS/Windows** | Host networking is a Linux feature. Enable it in Docker Desktop 4.34+, or deploy on a Linux host or VM. |
| **Cannot connect to a database** | Use the host string any other client on that machine would use — `host.docker.internal` is no longer needed. Confirm PostgreSQL listens on that interface and `pg_hba.conf` permits the connection. If `PGME_CONNECT_ALLOWLIST` is set, the target must match it or you'll get `HOST_NOT_ALLOWED` / 403 — remember there is no wildcard matching. |
| **429 Too many requests** | The per-IP connection rate limit (`PGME_RATE_LIMIT_PER_MIN`) tripped. Raise it, or set `0` to disable. Behind a reverse proxy all clients share one bucket — limit at the proxy instead. |
| **"Session expired" after inactivity** | Idle sessions are reaped after `PGME_SESSION_IDLE_TIMEOUT` seconds (default 1800), and pools do not survive a restart. Just reconnect. |
| **License shows "invalid"** | The key doesn't verify against `PGME_LICENSE_PUBLIC_KEY`. Confirm the public key your vendor provided is set. |
| **Everything returns 403 `LICENSE_REQUIRED`** | The trial elapsed or the license expired. There is no grace period. Go to ⚙ Settings → License — the gate is always reachable. |
| **Settings changes rejected with 401** | `PGME_ADMIN_TOKEN` is set. Enter the token in the bar at the top of Settings. |
| **Updates say "not configured"** | Set `PGME_UPDATE_ENDPOINT`, and ensure the `update_checks` privacy toggle is on. |
| **Queries time out on large catalogs** | Raise `PGME_STATEMENT_TIMEOUT_MS` and/or `PGME_POOL_COMMAND_TIMEOUT`. |
| **An export times out, or returns 502/503/504** | The bundled proxy caps a request at 1800 s (raised from 300 s in 1.0.0), and the UI now renders these as a readable message instead of hanging. Narrow the scope: in the Export Workstation, switching off the Statistics / Indexes / Constraints / Partitioning / Dependencies sections skips their catalog queries entirely. |
| **An Index Intelligence capability reads "unavailable"** | `hypopg`, `pgstattuple` and `amcheck` each need that extension on the *target* database; the workspace carries on without it. If the extension is present, check the matching `PGME_INDEX_ALLOW_*` is not `false` — a configuration-disabled capability returns `403 CAPABILITY_DISABLED`. |
| **"Unused index" findings show low confidence** | The observation window from `pg_stat_database.stats_reset` is shorter than `PGME_INDEX_MIN_OBSERVATION_DAYS` (default 7). Also remember index usage is counted **per node** — a replica may depend on an index this node calls unused. |
| **`501 EXPORT_UNAVAILABLE`** | An optional export format is unavailable in this image build. Use CSV or Markdown, which always work. |
| **An Indexes or Constraints panel is empty** | Detail sub-queries degrade to empty rather than erroring. Check the log — often a statement timeout on a very large catalog. |
| **Row counts look wrong** | They are planner estimates, never a `COUNT(*)`. Run `ANALYZE` on the target. |
| **CORS errors in the browser** | Set `PGME_CORS_ORIGINS` to your frontend origin. (Not needed behind the bundled same-origin proxy.) |

### Health checklist when something's wrong

1. `curl http://localhost:8100/health` → is the process up?
2. `curl http://localhost:8100/ready` → is the control store reachable?
3. `docker compose ps` and `docker compose logs`.
4. Download the diagnostic bundle, review it, and attach it to your support request.

Full details: [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

---

## 9. Appendix — key settings reference

All configuration is via environment variables with safe defaults, read at process start. Copy
[`.env.example`](../.env.example) and override as needed. Booleans accept `1`, `true`, `yes`, `on`. The
most operationally relevant:

| Variable | Default | Purpose |
|---|---|---|
| `PGME_VERSION` | `2.1.0` | Image tag to run — the release version |
| `PGME_IMAGE_NAMESPACE` | `ghcr.io/flochyeager0912-prog` | Registry namespace for the images |
| `PGME_FRONTEND_PORT` / `PGME_BACKEND_PORT` | `5174` / `8100` | **Fixed in 2.x** under host networking. Reference values only — setting them does not move the ports |
| `PGME_POOL_MIN_SIZE` / `PGME_POOL_MAX_SIZE` | `1` / `5` | Per-connection pool sizing |
| `PGME_POOL_COMMAND_TIMEOUT` | `120` | Pool command timeout (seconds) |
| `PGME_STATEMENT_TIMEOUT_MS` | `15000` | Per-statement safety timeout (**milliseconds**) |
| `PGME_SESSION_IDLE_TIMEOUT` | `1800` | Idle seconds before an abandoned pool is evicted (`0` disables) |
| `PGME_CONNECT_ALLOWLIST` | *(empty = **unrestricted**)* | SSRF guard — hosts/CIDRs the tool may dial. No wildcards. **Set when exposed** |
| `PGME_RATE_LIMIT_PER_MIN` | `60` | Per-IP budget on connection endpoints (`0` disables) |
| `PGME_ADMIN_TOKEN` | *(empty = **routes are open**)* | When set, admin/license/privacy changes and the diagnostic bundle require `X-PGME-Admin-Token`. **Set when exposed** |
| `PGME_CORS_ORIGINS` | `*` | Allowed CORS origins (comma-separated). Any `*` entry collapses the list to `*` |
| `PGME_SECURITY_HEADERS` | `true` | `nosniff`, `X-Frame-Options`, `Referrer-Policy`, COOP, HSTS |
| `PGME_METRICS_ENABLED` | `true` | Prometheus `/metrics` endpoint (`false` → 404) |
| `PGME_LOG_FORMAT` | `text` | `text` (human) or `json` (log pipelines) |
| `PGME_TRIAL_DAYS` | `14` | Built-in trial length |
| `PGME_LICENSE_PUBLIC_KEY` | *(set from your vendor)* | Ed25519 public key used to verify license keys |
| `PGME_LICENSE_REMINDER_DAYS` | `14` | Days before expiry to start reminding |
| `PGME_UPDATE_ENDPOINT` | *(empty)* | Version/update check source (inert until set) |
| `PGME_TELEMETRY_ENDPOINT` | *(empty)* | Telemetry destination (inert until set) |
| `PGME_SENTRY_DSN` | *(empty)* | Crash reporting, Sentry/GlitchTip (inert until set) |
| `PGME_INDEX_ALLOW_HYPOPG` | `true` | Index what-if analysis. `EXPLAIN` only — the statement is never executed |
| `PGME_INDEX_ALLOW_PGSTATTUPLE` | `true` | Exact index bloat on request. **Reads every page of the one index** |
| `PGME_INDEX_ALLOW_AMCHECK` | `true` | B-tree structural verification of one index. Same per-index cost |
| `PGME_INDEX_MIN_OBSERVATION_DAYS` | `7` | Statistics window required before "unused index" is actionable rather than low-confidence |

The three `PGME_INDEX_ALLOW_*` capabilities are read-only, on by default, and inert wherever the
extension is not installed on the target — the workspace works unchanged without any of them.

See [`.env.example`](../.env.example) for the complete list and [TELEMETRY.md](TELEMETRY.md) for details.

---

### Related documentation

- [Installation](INSTALLATION.md) · [Upgrade](UPGRADE.md) · [Backup & Restore](BACKUP_RESTORE.md) ·
  [Troubleshooting](TROUBLESHOOTING.md) · [API](API.md)
- [Telemetry](TELEMETRY.md) · [Privacy](PRIVACY.md)
- [README](../README.md) · [CHANGELOG](../CHANGELOG.md)
