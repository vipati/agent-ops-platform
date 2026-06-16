# Engineering Decisions

## SQLite before Postgres
Start with SQLite to reduce setup complexity and speed iteration for a portfolio MVP.

## Read-only integrations first
Prefer read-only external integrations in MVP to minimize security and operational risk.

## Explicit runtime state machine
Use explicit states and transitions to improve debuggability, reliability, and policy enforcement.

## Typed schemas everywhere
Use typed schemas for inputs/outputs and tool calls to improve consistency and safe execution.

## Evaluation-first quality loop
Use benchmark fixtures and scorer outputs to catch regressions and communicate quality.
