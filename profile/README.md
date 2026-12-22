# Panoramic View Labs

**Panoramic View Labs (`PVL`, pronounced *"Pavel"*, which also names our specialist system-cartography agent persona **Pavel** on `zdots`)** centralizes the concepts-first specifications, native OpenTelemetry semantic conventions, Draft 2020-12 JSON Schemas, thin language adapters, and verification tooling behind **Panoramic View** (built by [Mike Hall / `@just3ws`](https://github.com/just3ws)).

**[Documentation Portal](https://panoramicviewlabs.github.io/)** · **[Live Portable Viewer](https://panoramicviewlabs.github.io/viewer/)** · **[4-Stage Proof & Teaching Lab](https://github.com/panoramicviewlabs/spec/tree/main/examples/proof-lab)**

## Architecture & Repositories

- **[`spec`](https://github.com/panoramicviewlabs/spec)**: OpenTelemetry-inspired `panoramic.*` semantic conventions (`semconv/panoramic.yaml`), Draft 2020-12 JSON Schemas (`event.v1`, `gate.v1`, `catalog.v1`, `proof.v1`, `slo.v1`), container-free polyglot showcase (`make showcase`), and the [4-Stage Proof & Teaching Lab](https://github.com/panoramicviewlabs/spec/tree/main/examples/proof-lab) (`make proof-lab`).
- **[`panoramic-go`](https://github.com/panoramicviewlabs/panoramic-go)**: Thin Go SDK (`context.Context`, `slog`, OTel/JSONL) and `panoramic` CLI (`emit`, `gates stamp`, `otel-project`, `ingest-pg -otlp`, `verify z3|diagrams|catalog`).
- **[`panoramic-ts`](https://github.com/panoramicviewlabs/panoramic-ts)**: Thin TypeScript / Node.js adapters (`@panoramicviewlabs/core`, `@panoramicviewlabs/otel`, `@panoramicviewlabs/jsonl`) and `@panoramicviewlabs/core/ui` portable viewer.
- **[`panoramic-rb`](https://github.com/panoramicviewlabs/panoramic-rb)**: Thin Ruby gem (`panoramic_view`) and Rails adapter (`panoramic_view-rails`) for flow registries, append-only boundary events, cohort calibration, and SLO checks.
- **[`panoramic-py`](https://github.com/panoramicviewlabs/panoramic-py)**: Thin Python 3.11+ `contextvars`, OTel/JSONL sink, and `subprocess_env()` handoff package (`panoramic-view`).
- **[`panoramic-pg`](https://github.com/panoramicviewlabs/panoramic-pg)**: PostgreSQL schema contract (`runs`, `observations`, `boundary_events`, `correlations`, `gate_stamps`), immutability triggers, and analytical views (`v_run_waterfall`, `v_cohort_calibration`, `v_boundary_pairs`, `v_gates_and_waits`, `v_cartography_fk_audit`).
- **[`panoramicviewlabs.github.io`](https://github.com/panoramicviewlabs/panoramicviewlabs.github.io)**: Public portal, semantic conventions reference, field synthesis, and interactive browser viewer.

## Principles & Lineage

1. **Concepts first, native OTel & stdlib second**: Standard `panoramic.*` span attributes project directly via `panoramic otel-project` even when teams import zero custom PVL libraries.
2. **Ephemeral vs. durable separation**: OpenTelemetry carries live traces (`127.0.0.1:4318`); `panoramic.*` binds durable journey identity (`journey_id`, `run_id`, `correlation_id`) across queues and cold storage.
3. **Cohort & cardinality discipline**: Synthetic and fault-injection runs stay isolated under `cohort=control`; high-cardinality IDs never pollute metric labels.
4. **Deterministic systems from non-deterministic tools**: Grounded in the September 2026 SCMC Phalanx Duel talk (*Make the Rules Legible*) and [dehum](https://github.com/just3ws/dehum), where bounded AI agents (**Pavel**) explore while Z3 proofs, schemas, and replay hashes enforce determinism.
5. **Rooted in real systems**: Forged across [just3ws.com / SCMC / Geekfest@OMF & OTel WG](https://www.just3ws.com/2026/12/22/from-runtime-logs-and-aop-to-panoramic-view-labs.html), [`just3ws/zdots`](https://github.com/just3ws/zdots), [`media-pipeline`](https://github.com/just3ws/media-pipeline), and [Phalanx Duel](https://phalanxduel.com/panoramic-orbit/).
