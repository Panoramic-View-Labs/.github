# Security & Privacy Boundaries

Panoramic View instrumentation must never emit credentials, tokens, secrets, PII/PHI, or high-cardinality personal identifiers into OpenTelemetry metric labels, alert labels, or public catalogs.

- Keep `journey_id`, `run_id`, and `correlation_id` out of metric/alert labels; attach them only to spans, structured logs, and durable evidence records.
- Scrub or suppress sensitive payloads before emission at the local boundary.
- Report security issues privately to `mike@just3ws.com`.
