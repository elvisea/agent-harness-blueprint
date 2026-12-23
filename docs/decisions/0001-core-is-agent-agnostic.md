# ADR 0001: Keep the core agent-agnostic

- Status: Accepted
- Date: 2026-12-22

## Context

The same project may use multiple coding agents. Duplicating project rules and workflows in each agent's native format creates drift and makes switching tools expensive.

## Decision

Keep canonical rules, contracts, workflows, gates, and configuration independent of any coding agent. Agent-specific integration belongs in adapters.

## Consequences

- Shared policy has one canonical location.
- Adapters must translate rather than redefine core concepts.
- Provider-specific capabilities remain visible instead of being flattened.
- Some native files may need to be generated or referenced.
