# Kiến trúc doanh nghiệp tổng thể

## 1. Mô hình phân lớp

```mermaid
flowchart TB
  EX[Experience Layer<br/>Web - Mobile - Voice - Chat]
  API[API & Access Layer<br/>WAF - API Gateway - BFF]
  ORC[Orchestration Layer<br/>Workflow - Case - Rules - Agent]
  INT[Integration Layer<br/>Connectors - Events - Mapping]
  APP[Business Applications<br/>ERP - CRM - HRM - DMS - SaaS]
  DATA[Data Layer<br/>PostgreSQL - MinIO - Search - Vector]
  OPS[Platform Operations<br/>IAM - Tenant - Audit - Observability]

  EX --> API --> ORC --> INT --> APP
  ORC --> DATA
  INT --> DATA
  OPS -. governs .-> API
  OPS -. governs .-> ORC
  OPS -. governs .-> INT
```

## 2. Control Plane

Control Plane là phần dùng chung và được nâng cấp tập trung:

- Web shell và shared UI.
- API Gateway.
- IAM.
- Tenant Management.
- Tenant Registry.
- AI Gateway.
- Voice Gateway.
- Plugin Registry.
- Feature Flag.
- Deployment Controller.
- Monitoring, logging và billing.

Control Plane không lưu dữ liệu nghiệp vụ chi tiết của khách hàng, ngoại trừ metadata cần thiết để định tuyến và quản trị.

## 3. Data Plane

Data Plane chứa dữ liệu và dịch vụ nghiệp vụ của từng tenant:

- Tenant backend/BFF.
- n8n hoặc workflow engine.
- PostgreSQL.
- MinIO.
- Alfresco.
- Search/vector index.
- Connector runtime.
- ERP, CRM hoặc SaaS adapter.
- Tenant-specific agent tools.

## 4. Mô hình triển khai

### Shared cluster

Phù hợp tenant nhỏ:
- Namespace riêng.
- Database/schema riêng.
- Bucket riêng.
- Secret riêng.
- Network policy riêng.

### Dedicated runtime

Phù hợp tenant lớn hoặc nhạy cảm:
- Cluster hoặc VM riêng.
- Kết nối về Control Plane qua mTLS.
- Có thể chạy on-premise.
- Dữ liệu không đi qua hạ tầng dùng chung nếu chính sách cấm.

## 5. Quyết định kiến trúc chính

- Shared UI và shared APIs được version hóa.
- Custom tenant nằm trong plugin, workflow, config và connector.
- Không fork mã nguồn core cho từng khách.
- Mọi route dựa trên tenant context đã xác thực.
