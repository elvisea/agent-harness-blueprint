# Adapter contract

An adapter is responsible for translating the neutral harness model into one agent environment. It is not responsible for redefining project policy.

## Manifest

Each adapter should provide a manifest equivalent to the following example:

```json
{
  "schemaVersion": "1",
  "id": "example-agent",
  "displayName": "Example Agent",
  "adapterVersion": "0.1.0",
  "coreVersion": "^0.1.0",
  "capabilities": {
    "projectInstructions": true,
    "workflowInvocation": false,
    "lifecycleHooks": false,
    "gateExecution": true,
    "generatedArtifacts": true
  },
  "notes": []
}
```

The exact schema is defined in [adapter.schema.json](../core/contracts/adapter.schema.json).

## Required behavior

An adapter should:

1. Identify the target agent and adapter version.
2. Declare supported and unsupported capabilities.
3. Read canonical core configuration and artifacts.
4. Avoid maintaining independent copies of shared policy.
5. Make generated output traceable to its source.
6. Fail clearly when required core features or configuration are unavailable.
7. Document target-agent limitations and version assumptions.

## Capability semantics

- `true`: implemented and validated by the adapter.
- `false`: not supported or not implemented.
- Omitted: unknown or not assessed; do not interpret as supported.

Do not mark a capability as supported based only on a theoretical possibility.

## Versioning

Adapter versions and core compatibility are separate. An adapter must declare the range of core versions it understands. Breaking changes to the manifest or adapter behavior require an appropriate version change.

## Security

Adapters must not silently enable dangerous execution modes, bypass permission prompts, expose secrets, or run untrusted repository content with elevated privileges. Hooks and commands should be explicit, reviewable, and minimally privileged.
