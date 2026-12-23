# Core concepts

## Rule

A rule is a durable instruction or constraint that applies to a project or class of work. Rules should be small, testable where possible, and scoped explicitly.

Examples: coding conventions, security requirements, dependency policy, or repository boundaries.

## Contract

A contract describes an interface between parts of the harness. The adapter manifest is the first example: it declares an adapter identity, version, supported capabilities, and required core version.

## Workflow

A workflow is a repeatable sequence of steps with expected inputs and outputs. It should describe intent and completion criteria, not depend on one agent's command syntax.

## Gate

A gate is a condition that must be satisfied before work is considered complete or can move to the next stage. Prefer deterministic commands such as lint, typecheck, tests, and build. A human or agent review may supplement them but should be identified separately.

## Adapter

An adapter is a translator and integration package for a particular agent environment. It maps core capabilities to native mechanisms and reports what it cannot support.

## Capability

A capability is a feature an adapter can provide, such as project instructions, workflow invocation, lifecycle hooks, or gate execution. Capability declarations are more reliable than assuming feature parity.

## Project configuration

Project configuration selects the rules, workflows, and gates used by a repository. It should reference canonical artifacts rather than duplicate their contents.

## Generated artifact

A generated artifact is an agent-native file derived from core content. It should be reproducible and clearly marked as generated. Hand edits to generated output should be avoided because they create drift.
