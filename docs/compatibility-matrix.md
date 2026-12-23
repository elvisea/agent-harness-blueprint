# Compatibility matrix

This matrix records the current state of this blueprint. A target being listed does not mean an adapter implementation is complete.

| Target | Adapter directory | Instructions | Workflows | Hooks | Gates | Status |
| --- | --- | --- | --- | --- | --- | --- |
| Claude Code | `adapters/claude` | To assess | To assess | To assess | To assess | Documentation scaffold |
| OpenAI Codex | `adapters/codex` | To assess | To assess | To assess | To assess | Documentation scaffold |
| Grok Build | `adapters/grok-build` | To assess | To assess | To assess | To assess | Documentation scaffold |
| OpenCode | `adapters/opencode` | To assess | To assess | To assess | To assess | Documentation scaffold |

## Status vocabulary

- **Verified:** tested against a documented target version.
- **Implemented, unverified:** code exists but has not been validated against the target.
- **To assess:** no reliable implementation or compatibility claim yet.
- **Unsupported:** the target does not provide the capability, or this adapter intentionally does not expose it.

## Updating this matrix

Include target version, test date, test method, and relevant official documentation in adapter-specific notes before changing a capability from "To assess" to "Verified".
