# Quality gates

Gates are deterministic checks that provide evidence about repository quality. The exact commands belong to each consuming project.

## Suggested gate categories

| Gate | Typical command | Purpose |
| --- | --- | --- |
| Format | formatter check | Detect formatting drift. |
| Lint | linter | Detect code-quality issues. |
| Typecheck | compiler/type checker | Detect type errors. |
| Test | unit/integration tests | Verify behavior. |
| Build | production build | Verify buildability. |
| Security | dependency and secret scanning | Detect known risks and exposed credentials. |

## Policy

- A gate must have an explicit command and success condition.
- A missing command is not a passing gate.
- Report skipped gates as skipped, not passed.
- Do not use model judgment as a substitute for deterministic checks.
- Project-specific required gates should be declared in project configuration.
