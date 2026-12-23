# Architecture

## Goal

Provide a stable, agent-neutral place for project rules and delivery workflows while allowing different coding agents to consume those artifacts through their own interfaces.

## Layers

### 1. Core

The core is the canonical source for:

- Rules: constraints and expectations that apply across agents.
- Contracts: machine-readable shapes and compatibility expectations.
- Workflows: repeatable procedures such as feature delivery and bug fixing.
- Gates: deterministic checks and their pass/fail criteria.
- Configuration: project-level choices and references to core artifacts.

The core must not require a specific agent SDK, prompt format, editor, or model provider.

### 2. Adapters

An adapter translates core concepts into the conventions supported by one agent environment. Depending on that environment, it may:

- expose instructions through native instruction files;
- map workflows to commands or skills;
- register hooks where supported;
- declare unsupported capabilities;
- generate small native files that point back to canonical core artifacts.

Adapters should remain thin. They must not silently fork the content of core rules or workflows.

### 3. CLI

A future CLI may validate configuration, inspect adapter capabilities, install or refresh adapter artifacts, and run gates. The CLI is deliberately a separate boundary: this repository does not yet implement it.

## Data flow

1. A project owns or references canonical core artifacts.
2. An adapter reads the core configuration and declares its supported capabilities.
3. The adapter exposes relevant instructions and workflow entry points in the target agent.
4. Deterministic gates run independently of the agent where possible.
5. Results are reported without making the agent the authority for whether a gate passed.

## Source-of-truth rule

If a rule applies to more than one agent, its canonical definition belongs in the core. An adapter may contain a pointer, generated representation, or minimal invocation wrapper. If generation is necessary, generated files should identify their source and should not be edited manually.

## Non-goals

- Replacing the agent's model, context management, or execution loop.
- Building a universal multi-agent orchestrator.
- Guaranteeing identical behavior across providers.
- Hiding provider differences behind a lowest-common-denominator abstraction.
- Treating model-generated assessments as equivalent to deterministic tests.

## Initial repository structure

```text
core/
  rules/
  contracts/
  workflows/
  gates/
  config/
adapters/
  claude/
  codex/
  grok-build/
  opencode/
cli/
examples/
tests/
```
