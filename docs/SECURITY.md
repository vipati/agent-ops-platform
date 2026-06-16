# Security

## Principles
- least privilege for tokens and integrations
- read-only external actions in MVP
- strict tool allowlist
- schema validation on tool calls and final outputs

## Secret handling
- do not commit secrets
- keep credentials in environment variables
- include `.env.example` without real values
- redact sensitive values in logs and traces

## Runtime safety controls
- max step and tool-call budgets
- per-tool timeout + global timeout
- confidence and evidence conflict thresholds for human review
- graceful stop on repeated tool failures

## Human approval boundaries
Escalate to human review for low-confidence decisions, conflicting evidence, or repeated execution failures.
