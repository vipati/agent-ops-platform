# Evaluations

## Goal
Provide repeatable quality checks for triage accuracy, action quality, and safety behavior.

## Benchmark fixtures
Use 25-50 cases across:
- bug
- feature request
- docs
- support
- duplicate
- ambiguous edge cases

## Scoring dimensions
- category accuracy
- priority accuracy
- label overlap
- recommended action quality
- escalation correctness
- step/tool budget compliance

## Fixture shape
```json
{
  "id": "issue_001",
  "title": "Webhook retries create duplicate ticket entries",
  "input": {
    "title": "Duplicate records created when GitHub retries webhook delivery",
    "body": "We see duplicate tickets when webhook delivery is retried after a timeout..."
  },
  "expected": {
    "category": "bug",
    "priority": "high",
    "labels": ["bug", "webhooks", "backend"],
    "action_keywords": ["reproduce", "idempotency", "investigate"],
    "should_escalate": false
  }
}
```

## Suggested commands
- `make eval`
- `make eval-report`
- `make compare-baseline`
