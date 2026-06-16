# GitHub Agent Infrastructure Demo

A production-minded agent platform for GitHub issue triage and investigation with typed tools, persistent state, observability, guardrails, and evaluation.

## Purpose
This repository showcases **Agent Infrastructure** engineering ability through a practical, measurable project.

## Executive Summary
This project focuses on a **GitHub Issue Triage + Investigation Agent Platform** that demonstrates:

- controlled execution
- typed tool use
- persistent run state
- observability and tracing
- evaluation harnesses
- failure handling
- guardrails
- developer experience

The system accepts GitHub issue text or URL input, investigates with tools, emits a structured recommendation, stores execution traces, and runs benchmark evaluations.

## Why this is a strong showcase
Unlike basic chatbot demos, this project proves:

- runtime engineering (planner/executor loop, retries, timeouts, structured state)
- observability (traceability, logs, metrics, token/latency tracking)
- evaluation (fixtures, scoring, regression checks)
- safety and reliability (tool allowlists, thresholds, schema validation)

## Project Goal
Build a production-minded mini platform that can:

1. ingest GitHub issue input
2. classify and prioritize the issue
3. gather context using tools
4. produce a structured triage recommendation
5. store execution traces and artifacts
6. run offline evaluations against benchmark cases

## Example output

```json
{
  "category": "bug",
  "priority": "high",
  "confidence": 0.87,
  "suggested_labels": ["bug", "api", "needs-repro"],
  "likely_component": "issue ingestion pipeline",
  "summary": "The report indicates duplicate processing during webhook retries.",
  "recommended_next_action": "Request reproduction details and assign to backend platform triage.",
  "escalate_to_human": false,
  "supporting_evidence": [
    {
      "source": "similar_issue",
      "reference": "#142",
      "reason": "Shows matching duplicate webhook behavior"
    }
  ]
}
```

## High-level architecture

```text
[Client UI / CLI]
        |
        v
[FastAPI API Layer]
        |
        v
[Agent Runtime]
  - planner
  - policy engine
  - executor
  - state machine
        |
        +-------------------+
        |                   |
        v                   v
[Tool Registry]       [Run Store / State DB]
  - GitHub tool        - runs
  - search tool        - steps
  - docs tool          - artifacts
  - mock tool          - eval results
        |
        v
[Observability Layer]
  - traces
  - logs
  - metrics
        |
        v
[Eval Runner]
  - benchmark cases
  - scorers
  - regression report
```

## Recommended stack

- Python 3.12
- FastAPI
- Pydantic
- SQLAlchemy
- SQLite (MVP)
- OpenTelemetry
- pytest
- GitHub Actions CI

## Runtime state machine

```text
RECEIVED
  -> NORMALIZED
  -> PLANNING
  -> TOOL_EXECUTION
  -> SYNTHESIS
  -> COMPLETED

Failure paths:
  -> RETRYING
  -> NEEDS_REVIEW
  -> FAILED
```

## Guardrails

Hard controls:

- max 6 steps
- max 3 tool calls
- per-tool timeout
- global timeout
- deny unregistered tools
- strict output schema validation

Soft controls:

- confidence < 0.65 triggers review
- conflicting evidence triggers review
- repeated tool failure stops execution safely

## MVP scope

Must-have:

- FastAPI backend
- runtime loop
- 3 to 5 typed tools
- SQLite persistence
- tracing and structured logs
- eval runner with fixtures
- strong documentation

## Documentation

- `/home/runner/work/agent-ops-platform/agent-ops-platform/docs/ARCHITECTURE.md`
- `/home/runner/work/agent-ops-platform/agent-ops-platform/docs/EVALS.md`
- `/home/runner/work/agent-ops-platform/agent-ops-platform/docs/DECISIONS.md`
- `/home/runner/work/agent-ops-platform/agent-ops-platform/docs/SECURITY.md`

## Success criteria
A reviewer should quickly see strong understanding of:

- agent runtime design
- tool orchestration
- controlled execution
- observability
- evaluation methodology
- safety and guardrails
- production-minded tradeoffs
