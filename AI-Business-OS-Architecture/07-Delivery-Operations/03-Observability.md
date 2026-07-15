# Observability

## Ba trụ cột

- Metrics: Prometheus.
- Logs: Loki/OpenSearch.
- Traces: Tempo/Jaeger.

## Context bắt buộc

- tenant_id
- user_id hoặc service identity
- correlation_id
- request_id
- workflow_id
- connector
- model
- latency
- status

## SLI/SLO mẫu

- API availability.
- P95 latency.
- Workflow success rate.
- Connector error rate.
- AI completion success.
- Voice time-to-first-transcript.
- Voice time-to-first-audio.
- Tenant provisioning duration.

## Alert

Alert phải gắn runbook và owner.
