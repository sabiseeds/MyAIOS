# Connector SDK

## Cấu trúc connector

```text
connector-name/
  manifest.yaml
  schemas/
    input.json
    output.json
  src/
  tests/
  migrations/
  docs/
```

## Manifest mẫu

```yaml
name: odoo
version: 1.2.0
runtime: python
permissions:
  - sales.read
  - purchase.write
actions:
  - name: get_customer
    side_effect: false
  - name: create_purchase_request
    side_effect: true
    approval: conditional
compatibility:
  platform: ">=1.4 <2.0"
```

## Contract

Mỗi action phải định nghĩa:
- JSON Schema input.
- JSON Schema output.
- Error code.
- Retry behavior.
- Idempotency.
- Permission.
- Audit fields.

## Error model

```json
{
  "code": "TARGET_TIMEOUT",
  "message": "Hệ thống đích không phản hồi",
  "retryable": true,
  "correlation_id": "..."
}
```
