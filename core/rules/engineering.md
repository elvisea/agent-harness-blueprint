# Engineering rules

These are example baseline rules. Projects should adapt them to their actual stack and constraints.

## General

- Prefer the smallest change that fully addresses the requirement.
- Follow established repository conventions unless the task explicitly changes them.
- Do not introduce dependencies without explaining the need and maintenance impact.
- Keep public interfaces explicit and document behavior that is not obvious.

## Correctness

- Inspect relevant code and tests before changing behavior.
- Add or update tests for changed behavior where practical.
- Do not claim a command, test, or validation passed unless it was run and its result observed.
- Call out assumptions and unresolved questions rather than silently inventing requirements.

## Security

- Never commit credentials, tokens, private keys, or production data.
- Validate untrusted input at system boundaries.
- Use least privilege for tools, scripts, hooks, and CI jobs.
- Do not bypass permission controls as a convenience.

## Delivery

- Run the repository's relevant gates.
- Summarize changed behavior, validation performed, and known limitations.
