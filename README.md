# Agent Harness Blueprint

A vendor-neutral blueprint for organizing coding-agent workflows around one shared source of truth.

The project separates **harness policy and workflow definitions** from **agent-specific integration**. It is an architectural starting point, not a full agent runtime or orchestration platform.

## Why this exists

Teams often maintain the same instructions, workflows, and quality requirements in multiple agent-specific files. Over time those copies drift. This blueprint proposes a small, explicit core with adapters that expose the relevant capabilities through each tool's native conventions.

## Design principles

- **Core first:** rules, contracts, workflows, gates, and configuration do not depend on a particular coding agent.
- **Single source of truth:** adapters reference or generate from core artifacts; they do not become competing policy stores.
- **Capability-based adapters:** integrations declare what they support instead of assuming every agent has identical features.
- **Deterministic checks:** validation and quality gates should run as scripts or CI jobs wherever possible, not rely only on model judgment.
- **Explicit boundaries:** the harness describes policy and workflow; the agent remains responsible for its own execution loop.
- **Incremental adoption:** a project can use the core manually before installing any adapter.

## Architecture at a glance

```text
Project repository
└── Harness
    ├── Core
    │   ├── Rules
    │   ├── Contracts
    │   ├── Workflows
    │   ├── Gates
    │   └── Config
    ├── Adapters
    │   ├── Claude Code
    │   ├── OpenAI Codex
    │   ├── Grok Build
    │   └── OpenCode
    └── CLI (future implementation boundary)
```

See [Architecture](docs/architecture.md) and [Core concepts](docs/core-concepts.md).

## Repository status

This repository currently contains the architecture blueprint, example artifacts, and adapter contract. It does **not** yet provide a production-ready CLI, agent runtime, automatic installer, or verified compatibility guarantee for every listed agent.

## Repository layout

- `core/`: canonical, agent-neutral artifacts.
- `adapters/`: integration notes and mapping boundaries for agent environments.
- `cli/`: proposed CLI responsibilities and interface.
- `examples/`: a small example project configuration.
- `tests/`: validation strategy and future test coverage.

## Adapters in scope

| Adapter | Purpose |
| --- | --- |
| Claude Code | Map core capabilities to Claude Code conventions. |
| OpenAI Codex | Map core capabilities to Codex conventions. |
| Grok Build | Map core capabilities to the current Grok Build environment, including migration considerations for Cursor-era projects. |
| OpenCode | Map core capabilities to OpenCode conventions. |

These are initial targets, not a claim that all capabilities are already implemented. See the [compatibility matrix](docs/compatibility-matrix.md).

## Getting started

1. Read [Core concepts](docs/core-concepts.md).
2. Review the [adapter contract](docs/adapter-contract.md).
3. Copy and adapt the examples under `core/` to your project.
4. Keep project-specific rules in the core and expose them through the agent integrations you actually use.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Architectural changes should include a decision record under `docs/decisions/`.

## License

MIT. See [LICENSE](LICENSE).
