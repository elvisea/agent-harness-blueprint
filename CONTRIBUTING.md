# Contributing

Thanks for helping improve the Agent Harness Blueprint.

## Scope

Prefer changes that make the architecture easier to understand, more portable, and less duplicative. Avoid adding abstractions without a concrete use case.

## Before proposing a change

- Check whether the concept belongs in the agent-neutral core or an adapter.
- Search for an existing canonical rule, contract, or workflow before adding another.
- Keep provider-specific behavior inside the relevant adapter.
- State whether a capability is implemented, proposed, or unverified.

## Documentation changes

- Use concise, practical English.
- Include examples where they clarify a contract.
- Update the compatibility matrix when adapter support changes.
- Add an Architecture Decision Record (ADR) for decisions that affect boundaries or long-term direction.

## Pull requests

Describe the problem, the proposed change, alternatives considered, and any compatibility impact. Include validation steps and results. Do not claim tests passed unless they were actually run.
