# CLI boundary

A future CLI may provide a consistent interface for:

- `init`: create or connect a project to a harness layout;
- `adapter list`: inspect available adapters and capabilities;
- `adapter install`: install or generate agent-native integration files;
- `validate`: validate configuration, manifests, and referenced paths;
- `gate run`: execute configured deterministic gates;
- `adapter doctor`: inspect compatibility and generated-file drift.

These commands are proposals, not implemented commands. The CLI should remain a thin consumer of core contracts and should not contain duplicated project policy.
