# Event-Driven Architecture

## Event bus

Khuyến nghị:
- NATS JetStream cho giai đoạn đầu.
- Kafka khi cần throughput, replay và ecosystem lớn.
- Không dùng event bus như database.

## Event envelope

```json
{
  "event_id": "uuid",
  "event_type": "purchase.request.created",
  "event_version": "1.0",
  "tenant_id": "tenant-a",
  "occurred_at": "2026-07-15T03:00:00Z",
  "producer": "procurement-service",
  "correlation_id": "uuid",
  "data": {}
}
```

## Quy tắc

- Event bất biến.
- Consumer idempotent.
- Version event.
- Có DLQ.
- PII tối thiểu.
- Tenant ID bắt buộc.
- Audit event khác domain event.

## Event mẫu

- tenant.created
- user.invited
- document.ingested
- workflow.started
- approval.completed
- connector.failed
- ai.request.completed
- voice.session.completed
