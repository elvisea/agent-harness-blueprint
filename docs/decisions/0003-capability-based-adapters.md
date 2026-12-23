# ADR 0003: Describe adapters through capabilities

- Status: Accepted
- Date: 2026-12-22

## Context

Coding agents expose different mechanisms and change at different rates. Assuming feature parity would conceal limitations.

## Decision

Each adapter declares capabilities explicitly. Only implemented and validated capabilities may be marked true. Unknown capabilities remain unassessed.

## Consequences

- Compatibility is documented per target and version.
- Adapters can provide partial support without pretending to be equivalent.
- The compatibility matrix must be maintained as evidence changes.
