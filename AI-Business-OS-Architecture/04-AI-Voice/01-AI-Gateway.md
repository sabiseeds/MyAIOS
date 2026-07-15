# AI Gateway Architecture

## Trách nhiệm

- Chuẩn hóa API model.
- Route theo tenant, use case, chi phí và độ nhạy dữ liệu.
- Quota và rate limit.
- Prompt template.
- Content policy.
- Redaction.
- Audit.
- Cache phù hợp.
- Fallback giữa model.
- Cost metering.

## Luồng AI

```mermaid
sequenceDiagram
  participant U as User
  participant B as Tenant Backend
  participant P as Policy Engine
  participant G as AI Gateway
  participant R as Model Router
  participant M as Model
  participant T as Tool Gateway

  U->>B: Yêu cầu AI
  B->>P: Check permission/data policy
  P-->>B: Allowed scopes
  B->>G: Prompt + tenant context + scopes
  G->>G: Redact, classify, quota
  G->>R: Select model
  R->>M: Inference
  M-->>R: Tool call hoặc answer
  alt Tool call
    R->>T: Invoke approved tool
    T-->>R: Tool result
    R->>M: Continue
  end
  M-->>G: Final response
  G->>G: Audit and meter
  G-->>B: Response
```

## Model routing

Dựa trên:
- Data classification.
- Tenant policy.
- Latency.
- Cost.
- Context size.
- Tool calling support.
- Vietnamese quality.
- Availability.

## Bảo mật

- Không gửi dữ liệu nhạy cảm ra model cloud nếu policy cấm.
- Redact PII.
- Không cho model giữ API key.
- Tool call phải qua Tool Gateway.
- Prompt và response nhạy cảm có retention riêng.
