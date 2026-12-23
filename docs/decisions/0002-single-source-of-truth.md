# ADR 0002: Maintain one source of truth

- Status: Accepted
- Date: 2026-12-22

## Context

Maintaining parallel copies of instructions across adapters creates inconsistencies and makes updates error-prone.

## Decision

Shared rules and workflows live in the core. Adapter output may contain references or generated copies, but generated copies must be reproducible and traceable to their source.

## Consequences

- Manual edits to generated output are discouraged.
- The project needs validation to detect missing references and stale generated files.
- A future CLI may provide generation and drift checks, but the blueprint does not assume that implementation exists today.
