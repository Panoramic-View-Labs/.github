# Contributing to Panoramic View Labs

## Standards

- **Signed commits**: Sign commits (`git commit -S`) with an authorized SSH/GPG key.
- **No AI attribution trailers**: The `.githooks/commit-msg` hook rejects AI co-author trailers and generated-by footers. Enable once per clone with `git config core.hooksPath .githooks`.
- **Thin abstractions**: Prefer standard library primitives, OpenTelemetry semantic conventions, and plain data contracts over wrapper frameworks.
- **Proof & diagram parity**: Changes touching state machines, schemas, or boundaries should keep Z3 proofs and D2 diagrams in sync.
