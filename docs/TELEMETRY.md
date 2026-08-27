# Telemetry & observability

Four independent levels, split into a **local plane** (stays on your machine) and an **egress plane**
(anonymous, consented, and inert until you configure an endpoint).

| Level | What | Default | Leaves machine? |
|---|---|---|---|
| **1 Local Observability** | Prometheus metrics, structured logs, request/query timings, health | Always on | No |
| **2 Anonymous Telemetry** | app version, OS, PostgreSQL major version, feature usage, export type, session/connection duration, success/failure, timings, license status | On (one click to disable) | Only if `PGME_TELEMETRY_ENDPOINT` set |
| **3 Crash Reporting** | exception type, module, line, versions, OS, mem/CPU (message/locals scrubbed) | On (scrubbed) | Only if `PGME_SENTRY_DSN` set |
| **4 Feature Analytics** | most-used exports/workspace, ER graph size (counts), search counts, filters, graph mode, session duration, and the 2.x additions below | On | Only if `PGME_TELEMETRY_ENDPOINT` set |
| Advanced Diagnostics | detailed logs, fuller stack traces, environment | **Opt-in** | On request |

### New in 2.x

Three workspaces and a configurable export mean three new *shapes* to measure. All of them are counts,
enums or booleans — the scrubber's deny-by-default allowlist is unchanged, and **no schema, table, index
or column name is ever emitted.**

| Field | Level | What it is |
|---|---|---|
| `finding_count` · `index_count` | 2 · 4 | How many findings a rules sweep produced, and how many indexes it looked at |
| `field_count` · `section_count` | 2 · 4 | How many columns and how many extra sections an export document was built from |
| `custom_spec` | 2 · 4 | Boolean — whether the export used a custom Export Workstation layout at all, or the default document |

Export Workstation **presets are stored in your browser's `localStorage`**, never in the control store
and never transmitted. A preset contains the column and table names you chose, which is exactly the kind
of data the scrubber exists to keep out of an event.

## The firewall

Every outbound event passes through one governor: **consent-gate → stamp anonymous envelope → scrub
(deny-by-default allowlist) → deliver to sinks**. With no sink/endpoint configured, events are scrubbed and
dropped.

## Configuring egress (self-hosted, your infrastructure)

- **Telemetry/analytics:** set `PGME_TELEMETRY_ENDPOINT` to an HTTPS ingest URL. Events are buffered
  durably and flushed in batches, surviving restarts and offline periods.
- **Crash reporting:** set `PGME_SENTRY_DSN` to a **GlitchTip** (recommended) or Sentry DSN. Stack traces
  never include local variables.
- **Updates:** set `PGME_UPDATE_ENDPOINT` (and optionally `PGME_UPDATE_CHANNEL`).

> The egress defaults are **opt-out**. If you configure an endpoint in a jurisdiction requiring prior
> consent, turn the levels off (⚙ Settings → Privacy & Telemetry) before rollout.

## Local monitoring stack

The optional compose override
([`compose/docker-compose.override.example.yml`](../compose/docker-compose.override.example.yml)) starts
Prometheus + Grafana scraping `/metrics`. All metric labels are route templates and enums — no customer
object names.

## Local metrics

`GET /metrics` exposes request duration, API latency, error/slow counters, export and catalog-query
histograms, active sessions, and process CPU/memory.
