# Architecture

## Request lifecycle
1. Input normalization (issue text or URL)
2. Runtime planning
3. Typed tool execution with policy checks
4. Evidence synthesis
5. Structured recommendation output
6. Persistence of steps and artifacts
7. Trace/log/metric emission

## Runtime flow
- validate input
- create run
- start trace
- iterate plan/execute cycles with budgets
- synthesize output
- persist final artifacts
- close run with status and metrics

## State machine
- RECEIVED -> NORMALIZED -> PLANNING -> TOOL_EXECUTION -> SYNTHESIS -> COMPLETED
- Failure branches: RETRYING, NEEDS_REVIEW, FAILED

## Tooling model
- tool allowlist
- typed input/output schemas
- timeouts and structured errors
- tracing + logging hooks per tool

## Storage strategy
Persist runs, run steps, artifacts, prompt versions, and eval results in SQLite for MVP.

## Observability strategy
- OpenTelemetry traces by run and step
- structured JSON logs
- metrics for latency, failure rates, and escalation
