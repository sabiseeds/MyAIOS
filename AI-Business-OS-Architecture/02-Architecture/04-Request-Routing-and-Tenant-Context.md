# Request Routing và Tenant Context

## 1. Tenant context

Mỗi request phải có tenant context đáng tin cậy, được suy ra từ:

- Subdomain: `tenant-a.example.com`.
- Claim trong JWT: `tenant_id`.
- Client certificate cho kết nối máy-máy.
- Mapping domain → tenant trong Tenant Registry.

Không tin `tenant_id` do client gửi trong body nếu không khớp JWT.

## 2. Luồng request

```mermaid
sequenceDiagram
  actor U as User
  participant W as Web/Mobile
  participant G as API Gateway
  participant I as IAM
  participant T as Tenant Registry
  participant B as Tenant Backend
  participant A as Business App

  U->>W: Thực hiện yêu cầu
  W->>I: Login
  I-->>W: JWT có tenant_id và roles
  W->>G: API request + JWT
  G->>I: Validate token
  G->>T: Resolve tenant runtime
  T-->>G: Endpoint, policy, version
  G->>B: Forward + signed tenant context
  B->>B: Authorization và business policy
  B->>A: Gọi qua connector
  A-->>B: Kết quả
  B-->>W: Response
```

## 3. Tenant Registry

Tối thiểu lưu:

- Tenant ID.
- Tenant status.
- Runtime type.
- Region.
- Endpoint.
- Version.
- Enabled modules.
- Policy profile.
- AI profile.
- Storage references.
- Secret references, không lưu secret rõ.

## 4. Chống lỗi định tuyến

- Signed internal headers.
- mTLS giữa Gateway và tenant runtime.
- Không cho client tự gọi trực tiếp Data Plane.
- Cache registry có TTL ngắn.
- Circuit breaker khi tenant runtime lỗi.
