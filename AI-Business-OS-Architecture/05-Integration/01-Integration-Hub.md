# Integration Hub

## Vai trò

- Chuẩn hóa cách gọi hệ thống ngoài.
- Quản lý credential.
- Mapping dữ liệu.
- Retry, timeout và circuit breaker.
- Idempotency.
- Webhook.
- Event.
- Audit.
- Versioning connector.

## Kiến trúc

```mermaid
flowchart TB
  CORE[Core/Workflow/Agent] --> IH[Integration Hub]
  IH --> MAP[Mapping & Transformation]
  IH --> POL[Policy & Credential Vault]
  IH --> RETRY[Retry / DLQ / Idempotency]
  MAP --> C1[Odoo Connector]
  MAP --> C2[ERPNext Connector]
  MAP --> C3[Alfresco Connector]
  MAP --> C4[Google/Microsoft Connector]
  MAP --> C5[Custom REST/SOAP Connector]
```

## Quy tắc

- Không truy cập DB của hệ thống nghiệp vụ nếu có API.
- Connector chỉ nhận secret reference.
- Mọi write operation có idempotency key.
- Có contract test.
- Có health check.
- Có rate limit theo hệ thống đích.
