# Panoramic View Labs

**Panoramic View Labs (`PVL`)** centralizes the portable specifications, OpenTelemetry-inspired open semantics, thin language adapters, SQL schema contracts, and verification/visualization tooling behind **Panoramic View**—a system-cartography and permanent process-instrumentation methodology.

## Architecture

- **[`spec`](https://github.com/Panoramic-View-Labs/spec)** — OpenTelemetry-inspired `panoramic.*` semantic conventions, JSON Schemas (`panoramic.event.v1`, `panoramic.catalog.v1`, `panoramic.proof.v1`, `panoramic.gate.v1`), `Gates and Waits` model, and agent skill definitions.
- **[`panoramic-go`](https://github.com/Panoramic-View-Labs/panoramic-go)** — Thin Go SDK (`context.Context`, `slog`, OTel/JSONL, HTTP/WebSocket propagation) and the `panoramic` CLI binary (shell emitters, Z3/D2 proof & diagram verification, catalog anchor audit, `Gates and Waits`).
- **[`panoramic-ts`](https://github.com/Panoramic-View-Labs/panoramic-ts)** — Thin TypeScript / Node.js adapters (`@panoramic-view/core`, `@panoramic-view/otel`, `@panoramic-view/jsonl`) and the portable 4D/waterfall viewer.
- **[`panoramic-rb`](https://github.com/Panoramic-View-Labs/panoramic-rb)** — Thin Ruby gem (`panoramic_view`) and Rails adapter (`panoramic_view-rails`) for flow registries, append-only boundary events, cohort-isolated calibration, and SLO evaluation.
- **[`panoramic-py`](https://github.com/Panoramic-View-Labs/panoramic-py)** — Thin Python 3.11+ `contextvars`, OTel/JSONL sink, and `subprocess_env()` propagation package.
- **[`panoramic-pg`](https://github.com/Panoramic-View-Labs/panoramic-pg)** — PostgreSQL schema contract: append-only evidence tables, `BEFORE UPDATE OR DELETE` immutability triggers, `Gates and Waits` waterfall and percentile SQL views, and schema-cartography audit queries.
- **[`panoramic-view-labs.github.io`](https://github.com/Panoramic-View-Labs/panoramic-view-labs.github.io)** — Public documentation portal and field guide.

## Design Principles

1. **Thinnest possible abstraction** over industry standards (OpenTelemetry, JSONL, PostgreSQL, Z3, D2).
2. **Ephemeral vs. durable separation**: OTel carries live distributed traces; `panoramic.*` attributes preserve durable workflow/business identity (`journey_id`, `run_id`, `correlation_id`) across async queues and cold storage.
3. **Strict cardinality & cohort hygiene**: High-cardinality IDs never enter metric/alert labels; `control` runs never mix into `operational` calibration baselines.
4. **System cartography & formal verification**: Code, schema, diagrams, and Z3 proofs stay bound to audited revisions.
