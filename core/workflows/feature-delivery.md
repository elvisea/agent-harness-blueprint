# Workflow: Feature delivery

## Purpose

Deliver a feature as a small, reviewable change while preserving existing behavior.

## Inputs

- User or product requirement.
- Relevant repository context.
- Project configuration and applicable rules.

## Steps

1. **Understand:** inspect relevant code, tests, architecture, and constraints.
2. **Clarify:** identify ambiguity that materially changes implementation; ask one focused question when blocked.
3. **Plan:** outline the smallest viable implementation and affected areas.
4. **Implement:** make incremental changes consistent with project conventions.
5. **Verify:** run relevant tests, lint, typecheck, and build commands available in the project.
6. **Review:** inspect the diff for regressions, accidental scope expansion, secrets, and missing tests.
7. **Report:** summarize behavior, files or areas changed, commands run, outcomes, and remaining risks.

## Completion criteria

- The requested behavior is implemented.
- Relevant automated checks have been run, or the reason they could not be run is stated.
- No known unrelated changes are included.
- The final report distinguishes verified results from assumptions.
