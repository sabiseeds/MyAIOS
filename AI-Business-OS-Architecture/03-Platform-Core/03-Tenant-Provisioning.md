# Tenant Provisioning

## Quy trình

```mermaid
flowchart TD
  A[Create tenant request] --> B[Validate subscription]
  B --> C[Generate tenant ID and domain]
  C --> D[Select runtime profile]
  D --> E[Provision namespace/VM]
  E --> F[Create DB, bucket, secrets]
  F --> G[Deploy backend, workflow, connectors]
  G --> H[Configure IAM and roles]
  H --> I[Install default modules]
  I --> J[Run smoke tests]
  J --> K{Pass?}
  K -- Yes --> L[Activate tenant]
  K -- No --> M[Rollback and alert]
```

## Provisioning profile

Ví dụ:

- `starter-shared`
- `business-isolated`
- `enterprise-dedicated`
- `onprem-managed`

## Yêu cầu kỹ thuật

- Idempotent.
- Có state machine.
- Có rollback.
- Không ghi secret vào log.
- Có audit.
- Có smoke test sau triển khai.
