

---

# File: README.md

# AI Business Operating System (AI BOS)

Bộ tài liệu kiến trúc tham chiếu cho nền tảng doanh nghiệp đa khách hàng, ưu tiên mã nguồn mở, tích hợp trước, AI-native và hỗ trợ giọng nói tiếng Việt.

## Mục tiêu

AI BOS không xây lại ERP, CRM, HRM hay DMS. Nền tảng đóng vai trò:

- Cổng trải nghiệm hợp nhất cho web, mobile và voice.
- Lớp điều phối nghiệp vụ và tự động hóa.
- Lớp tích hợp chuẩn hóa giữa các hệ thống.
- Lớp AI, agent, tri thức và tìm kiếm doanh nghiệp.
- Control Plane dùng chung để quản trị nhiều khách hàng.
- Data Plane cô lập theo từng doanh nghiệp.

## Cấu trúc tài liệu

- `01-Strategy`: tầm nhìn, nguyên tắc, capability map.
- `02-Architecture`: kiến trúc tổng thể và C4.
- `03-Platform-Core`: các dịch vụ lõi của nền tảng.
- `04-AI-Voice`: AI Gateway, Agent, RAG và Voice.
- `05-Integration`: connector, workflow, event và plugin.
- `06-Security-Data`: bảo mật, dữ liệu, audit và DR.
- `07-Delivery-Operations`: triển khai, CI/CD, quan sát và vận hành.
- `08-Roadmap`: lộ trình xây dựng sản phẩm.

## Kiến trúc tổng thể

```mermaid
flowchart TB
    U[Người dùng doanh nghiệp] --> CH[Web / Mobile / Voice]
    CH --> EDGE[CDN / WAF / Load Balancer]
    EDGE --> APIGW[API Gateway]

    subgraph CP[Control Plane dùng chung]
      IAM[Identity & Access]
      TEN[Tenant Management]
      REG[Tenant & Service Registry]
      AIGW[AI Gateway]
      VGW[Voice Gateway]
      PLUG[Plugin Marketplace]
      OBS[Observability]
      BILL[License / Billing]
      DEP[Deployment Controller]
    end

    APIGW --> IAM
    APIGW --> TEN
    APIGW --> AIGW
    APIGW --> VGW
    APIGW --> REG

    subgraph DP1[Data Plane - Tenant A]
      BFF1[Tenant Backend]
      N8N1[n8n]
      PG1[(PostgreSQL)]
      DMS1[Alfresco / DMS]
      OBJ1[(MinIO)]
      ERP1[Odoo / ERPNext]
      CRM1[CRM]
    end

    subgraph DP2[Data Plane - Tenant B]
      BFF2[Tenant Backend]
      N8N2[n8n]
      PG2[(PostgreSQL)]
      DMS2[Alfresco / DMS]
      OBJ2[(MinIO)]
      ERP2[ERP / SaaS]
    end

    REG --> BFF1
    REG --> BFF2
    AIGW --> BFF1
    AIGW --> BFF2
    VGW --> AIGW
```

## Nguyên tắc cốt lõi

1. Open-source first, nhưng không open-source only.
2. Integration-first, không truy cập trực tiếp cơ sở dữ liệu của hệ thống nghiệp vụ.
3. Hybrid multi-tenant: Control Plane dùng chung, Data Plane cô lập.
4. API-first và event-driven.
5. AI không được bỏ qua phân quyền nghiệp vụ.
6. Voice là một kênh giao diện, không phải một hệ thống nghiệp vụ riêng.
7. Mọi hành động quan trọng phải audit được.
8. Có khả năng thay thế từng engine mà không ảnh hưởng toàn nền tảng.

## Đối tượng sử dụng tài liệu

- Product Owner
- Solution Architect
- Enterprise Architect
- Backend, Frontend và AI Engineer
- DevOps, SRE và Security
- Đội triển khai khách hàng


---

# File: 01-Strategy/01-Vision-and-Product-Strategy.md

# Tầm nhìn và chiến lược sản phẩm

## 1. Tuyên bố tầm nhìn

AI Business Operating System là lớp điều phối số dùng chung cho doanh nghiệp nhỏ và vừa. Nền tảng kết nối các ứng dụng đã trưởng thành như Odoo, ERPNext, SuiteCRM, Alfresco, n8n, PostgreSQL, MinIO và các dịch vụ SaaS; đồng thời bổ sung AI, giọng nói, tri thức và tự động hóa.

## 2. Phạm vi sản phẩm

### Nền tảng chịu trách nhiệm

- Trải nghiệm người dùng hợp nhất.
- Identity, tenant, policy và audit.
- Tích hợp hệ thống qua connector.
- Điều phối workflow.
- AI Gateway và agent runtime.
- Voice Gateway cho tiếng Việt.
- Knowledge/RAG.
- Quản lý module và plugin.
- Provisioning, upgrade và monitoring.

### Nền tảng không chịu trách nhiệm

- Viết lại toàn bộ ERP/CRM/HRM.
- Thay thế hệ thống kế toán chuyên ngành.
- Cho AI truy cập dữ liệu không qua policy.
- Ép mọi khách hàng dùng cùng một bộ ứng dụng.

## 3. Giá trị khác biệt

- Thời gian triển khai ngắn nhờ tái sử dụng hệ thống có sẵn.
- Giảm chi phí bảo trì bằng Control Plane dùng chung.
- Cô lập dữ liệu khách hàng qua Data Plane riêng.
- Có thể triển khai cloud, on-premise hoặc hybrid.
- Thay đổi model AI, STT, TTS và ERP mà không viết lại toàn bộ.
- Hỗ trợ doanh nghiệp tương tác bằng tiếng Việt qua web, mobile và voice.

## 4. Mô hình thương mại

- Subscription theo tenant.
- Phí triển khai và connector.
- Phí module hoặc agent.
- Phí hạ tầng dùng riêng.
- Phí AI theo quota hoặc usage.
- Managed service và hỗ trợ vận hành.

## 5. Chỉ số thành công

- Thời gian tạo tenant mới.
- Tỷ lệ workflow tái sử dụng.
- Số connector chuẩn.
- Tỷ lệ yêu cầu được tự động hóa.
- Chi phí vận hành trên mỗi tenant.
- Độ trễ voice và AI.
- Tỷ lệ lỗi do upgrade.
- Mức độ cô lập và số sự cố bảo mật.


---

# File: 01-Strategy/02-Architecture-Principles.md

# Nguyên tắc kiến trúc

## AP-01: Open-source first

Ưu tiên phần mềm mã nguồn mở đã trưởng thành, có cộng đồng, tài liệu, API và mô hình vận hành rõ ràng. Sản phẩm SaaS hoặc commercial được dùng khi giá trị vượt trội hoặc giảm rủi ro triển khai.

## AP-02: Integration-first

Không viết lại nghiệp vụ đã tồn tại. Mọi tương tác với ERP, CRM, DMS, email hoặc kế toán đi qua connector hoặc API contract.

## AP-03: Hybrid multi-tenant

- Control Plane dùng chung.
- Data Plane có thể dùng riêng theo khách hàng.
- Tenant nhỏ có thể chia sẻ cluster nhưng cô lập namespace, secret, database và storage.
- Tenant nhạy cảm có thể chạy hạ tầng riêng.

## AP-04: API-first và event-driven

Mọi chức năng phải có API ổn định. Các thay đổi trạng thái quan trọng phát event để giảm phụ thuộc đồng bộ.

## AP-05: Policy before action

AI, voice và workflow không được gọi trực tiếp hệ thống nghiệp vụ nếu chưa qua:
- Authentication
- Authorization
- Tenant context
- Business policy
- Audit

## AP-06: Pluggable engines

AI model, vector database, STT, TTS, search engine và DMS phải có interface trừu tượng.

## AP-07: Configuration over customization

Ưu tiên:
1. Cấu hình.
2. Workflow.
3. Plugin.
4. Custom code chỉ khi ba mức trên không đáp ứng.

## AP-08: Observable by default

Mọi request phải có correlation ID, tenant ID, user ID, latency, outcome và audit context.

## AP-09: Secure by design

- Zero trust giữa các zone.
- Secret không nằm trong code.
- Encryption in transit và at rest.
- Least privilege.
- Tách dữ liệu AI và dữ liệu nghiệp vụ.

## AP-10: Reversible decisions

Những quyết định khó đảo ngược phải được ghi ADR. Tránh khóa vào một model, một cloud hoặc một ERP.


---

# File: 01-Strategy/03-Business-Capability-Map.md

# Business Capability Map

## 1. Experience

- Web portal
- Mobile app
- Voice assistant
- Chat
- Notification
- Dashboard
- Approval inbox

## 2. Enterprise orchestration

- Workflow
- Case management
- Task assignment
- SLA
- Approval
- Rule execution
- Human-in-the-loop

## 3. AI capabilities

- AI Gateway
- Prompt management
- Model routing
- Agent runtime
- Tool calling
- RAG
- Document understanding
- Summarization
- Classification
- Recommendation

## 4. Voice capabilities

- Streaming STT
- Vietnamese TTS
- Conversation session
- Voice authentication
- Confirmation for sensitive action
- Voice workflow
- Voice search
- Voice notification

## 5. Integration

- Connector SDK
- API adapter
- Webhook
- Event bus
- Data mapping
- Retry
- Idempotency
- Credential vault

## 6. Platform management

- Tenant lifecycle
- User and role
- License
- Billing
- Feature flag
- Plugin marketplace
- Configuration
- Deployment
- Upgrade

## 7. Data and content

- Operational database
- Object storage
- DMS/ECM
- Search
- Vector index
- Metadata
- Retention
- Backup
- Archiving

## 8. Operations and governance

- Monitoring
- Logging
- Tracing
- Audit
- Incident management
- Security
- Compliance
- Cost management


---

# File: 02-Architecture/01-Enterprise-Architecture.md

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


---

# File: 02-Architecture/02-C4-Context.md

# C4 Level 1 - System Context

```mermaid
C4Context
  title AI Business Operating System - System Context

  Person(employee, "Nhân viên doanh nghiệp", "Sử dụng web, mobile hoặc voice")
  Person(admin, "Quản trị doanh nghiệp", "Quản lý người dùng, module và cấu hình")
  Person(operator, "Đội vận hành nền tảng", "Provisioning, monitoring và support")

  System(aibos, "AI Business Operating System", "Điều phối trải nghiệm, AI, voice, workflow và tích hợp")
  System_Ext(erp, "ERP/Accounting", "Odoo, ERPNext, SAP hoặc hệ thống khác")
  System_Ext(crm, "CRM", "SuiteCRM, Salesforce hoặc SaaS")
  System_Ext(dms, "DMS/ECM", "Alfresco hoặc hệ thống tài liệu")
  System_Ext(mail, "Email/Calendar", "Google Workspace, Microsoft 365")
  System_Ext(models, "AI Model Providers", "Local LLM hoặc cloud model")
  System_Ext(identity, "Enterprise Identity", "OIDC, SAML, LDAP, AD")

  Rel(employee, aibos, "Tra cứu, tạo yêu cầu, phê duyệt, voice")
  Rel(admin, aibos, "Cấu hình tenant")
  Rel(operator, aibos, "Vận hành nền tảng")
  Rel(aibos, erp, "API/Connector")
  Rel(aibos, crm, "API/Connector")
  Rel(aibos, dms, "API/Connector")
  Rel(aibos, mail, "API/Webhook")
  Rel(aibos, models, "Model API")
  Rel(aibos, identity, "OIDC/SAML/LDAP")
```

## Actors

- Nhân viên.
- Quản lý/phê duyệt.
- Quản trị tenant.
- Đội triển khai.
- Đội vận hành nền tảng.
- Hệ thống ngoài.

## Ranh giới

AI BOS chịu trách nhiệm điều phối, không sở hữu logic chuyên sâu của mọi ERP/CRM.


---

# File: 02-Architecture/03-C4-Container.md

# C4 Level 2 - Container Architecture

```mermaid
C4Container
  title AI BOS - Container Diagram

  Person(user, "Enterprise User")

  Container(web, "Web Portal", "Next.js", "Giao diện dùng chung")
  Container(mobile, "Mobile App", "Flutter/React Native", "Mobile và voice")
  Container(gateway, "API Gateway", "Kong/Traefik", "Routing, throttling, policy")
  Container(auth, "IAM", "Keycloak", "OIDC, MFA, RBAC")
  Container(tenant, "Tenant Service", "FastAPI/Java", "Tenant registry và config")
  Container(core, "Core API", "FastAPI/Java", "Business façade")
  Container(ai, "AI Gateway", "Python", "Model routing, quota, audit")
  Container(voice, "Voice Gateway", "Python/Go", "Streaming STT/TTS")
  Container(flow, "Workflow Runtime", "n8n/Temporal", "Workflow và integration")
  Container(connector, "Connector Runtime", "Python/Node", "Adapter tới hệ thống ngoài")
  ContainerDb(pg, "Platform DB", "PostgreSQL", "Metadata nền tảng")
  ContainerDb(redis, "Cache", "Redis", "Session, rate limit")
  Container(bus, "Event Bus", "NATS/Kafka", "Event-driven integration")
  Container(obs, "Observability", "Prometheus/Loki/Tempo", "Metrics, logs, traces")

  System_Ext(tenantapps, "Tenant Applications", "ERP, CRM, DMS, SaaS")
  System_Ext(models, "AI Models", "Local hoặc cloud")

  Rel(user, web, "HTTPS")
  Rel(user, mobile, "HTTPS/WebSocket")
  Rel(web, gateway, "REST")
  Rel(mobile, gateway, "REST/WebSocket")
  Rel(gateway, auth, "OIDC")
  Rel(gateway, core, "REST")
  Rel(core, tenant, "Lookup tenant")
  Rel(core, ai, "AI request")
  Rel(core, flow, "Start workflow")
  Rel(voice, ai, "Transcript/response")
  Rel(ai, models, "Model API")
  Rel(flow, connector, "Invoke")
  Rel(connector, tenantapps, "API/Webhook")
  Rel(core, bus, "Publish events")
  Rel(tenant, pg, "SQL")
  Rel(core, redis, "Cache")
  Rel(core, obs, "Telemetry")
```


---

# File: 02-Architecture/04-Request-Routing-and-Tenant-Context.md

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


---

# File: 03-Platform-Core/01-Control-Plane.md

# Control Plane

## Thành phần

### Tenant Service

- Tạo, khóa, xóa tenant.
- Quản lý edition, module và policy.
- Cấp endpoint và runtime profile.
- Quản lý trạng thái provisioning.

### Deployment Controller

- Sinh cấu hình deployment.
- Gọi Helm, Docker Compose hoặc GitOps.
- Theo dõi version từng tenant.
- Rolling upgrade và rollback.

### Plugin Registry

- Metadata plugin.
- Version compatibility.
- Permission scope.
- Signature.
- Dependency.
- Tenant entitlement.

### Feature Flag

- Bật/tắt tính năng theo tenant.
- Canary release.
- A/B test.
- Kill switch.

### License/Billing

- Quota người dùng.
- Quota AI/voice.
- Module subscription.
- Metering.

## Nguyên tắc dữ liệu

Control Plane chỉ lưu metadata vận hành. Dữ liệu nghiệp vụ và tài liệu của tenant nằm ở Data Plane.

## High availability

- Stateless services.
- PostgreSQL HA.
- Redis HA nếu dùng session.
- Multi-zone cho service quan trọng.
- Backup registry và configuration.


---

# File: 03-Platform-Core/02-Data-Plane.md

# Tenant Data Plane

## Thành phần chuẩn

- Tenant Backend/BFF.
- Workflow runtime.
- Connector runtime.
- PostgreSQL.
- Object storage.
- DMS/ECM.
- Search/vector.
- Cache.
- Agent tool runtime.
- Tenant-specific plugins.

## Các mức cô lập

### Mức 1 - Logical isolation

- Dùng chung service.
- `tenant_id` trong mọi bảng.
- Chỉ phù hợp dữ liệu ít nhạy cảm.
- Rủi ro cao hơn.

### Mức 2 - Database/schema isolation

- Service có thể dùng chung.
- Database hoặc schema riêng.
- Bucket riêng.
- Phù hợp tenant nhỏ.

### Mức 3 - Namespace isolation

- Namespace Kubernetes riêng.
- Service account, secret và network policy riêng.
- Khuyến nghị mặc định.

### Mức 4 - Dedicated infrastructure

- Cluster/VM riêng.
- Có thể on-premise.
- Phù hợp ngân hàng, y tế hoặc khách hàng lớn.

## Khuyến nghị

Dùng mức 3 làm mặc định. Chỉ dùng mức 1 khi nghiệp vụ đơn giản và đã kiểm soát kỹ.


---

# File: 03-Platform-Core/03-Tenant-Provisioning.md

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


---

# File: 03-Platform-Core/04-Upgrade-and-Versioning.md

# Upgrade và Versioning

## Quy tắc

- Core service dùng semantic version.
- API không phá vỡ tương thích trong cùng major version.
- Plugin khai báo dải version tương thích.
- Workflow template có version.
- Database migration phải backward-compatible trong giai đoạn rollout.

## Chiến lược

### Control Plane

- Canary.
- Blue/green.
- Feature flag.
- Rollback tự động nếu SLO giảm.

### Tenant Data Plane

- Upgrade theo wave.
- Nhóm tenant thử nghiệm.
- Tenant ít rủi ro trước.
- Tenant dedicated theo maintenance window.

## Không fork core

Custom khách hàng phải nằm ở:
- Config.
- Plugin.
- Connector.
- Workflow.
- UI extension.

Nếu sửa core, phải đưa thành capability dùng chung hoặc extension point.


---

# File: 04-AI-Voice/01-AI-Gateway.md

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


---

# File: 04-AI-Voice/02-Agent-Architecture.md

# Agent Architecture

## Nguyên tắc

Agent không phải là tài khoản đặc quyền. Agent chỉ được hành động trong phạm vi user, tenant và policy.

## Thành phần

- Agent definition.
- Planner.
- Memory.
- Tool registry.
- Policy engine.
- Human approval.
- Execution log.
- Evaluation.

## Các agent mẫu

- HR Agent.
- Procurement Agent.
- Finance Agent.
- Sales Agent.
- Document Agent.
- IT Support Agent.
- CEO Assistant.

## Tool Gateway

Mọi tool phải khai báo:

- Tên và mô tả.
- Input/output schema.
- Permission scope.
- Tenant scope.
- Idempotency.
- Side effect.
- Approval requirement.
- Timeout và retry.

## Phân loại hành động

- Read-only: có thể tự động nếu user có quyền.
- Low-risk write: yêu cầu xác nhận.
- High-risk write: phê duyệt hoặc MFA.
- Irreversible: không cho agent tự thực hiện.

## Human-in-the-loop

Ví dụ tạo đề nghị tạm ứng:
1. Agent thu thập thông tin.
2. Validate business rules.
3. Hiển thị bản xem trước.
4. Người dùng xác nhận.
5. Tool Gateway tạo request.
6. Trả mã giao dịch và audit.


---

# File: 04-AI-Voice/03-Knowledge-and-RAG.md

# Knowledge và RAG Architecture

## Pipeline

```mermaid
flowchart LR
  SRC[Alfresco / SharePoint / File / Email] --> ING[Ingestion]
  ING --> PARSE[Docling / Parser]
  PARSE --> META[Metadata & ACL]
  META --> CHUNK[Chunking]
  CHUNK --> EMB[Embedding]
  EMB --> VEC[(Vector Store)]
  META --> IDX[(OpenSearch)]
  Q[User Query] --> POL[ACL Filter]
  POL --> RET[Hybrid Retrieval]
  VEC --> RET
  IDX --> RET
  RET --> RERANK[Reranker]
  RERANK --> LLM[LLM]
  LLM --> ANS[Answer with citations]
```

## Bắt buộc

- ACL theo tài liệu và chunk.
- Đồng bộ xóa/sửa.
- Citation.
- Version document.
- Data lineage.
- Không đưa tài liệu hết hạn vào câu trả lời nếu policy cấm.
- Evaluation định kỳ.

## Multi-tenant

- Index riêng hoặc namespace riêng.
- Encryption key riêng khi cần.
- Không dùng chung embedding cache giữa tenant nếu chứa dữ liệu nhạy cảm.


---

# File: 04-AI-Voice/04-Voice-Platform.md

# Voice Platform cho tiếng Việt

## Mục tiêu

Cho phép người dùng:
- Hỏi đáp.
- Tạo yêu cầu.
- Phê duyệt.
- Tra cứu ERP/CRM.
- Tìm kiếm tài liệu.
- Điều khiển workflow.
- Nhận thông báo bằng giọng nói.

## Kiến trúc

```mermaid
flowchart LR
  MIC[Microphone] --> VAD[VAD / Noise Suppression]
  VAD --> STREAM[Streaming Gateway]
  STREAM --> STT[STT Adapter]
  STT --> CM[Conversation Manager]
  CM --> AIGW[AI Gateway]
  AIGW --> TOOLS[Tool Gateway / Workflow]
  AIGW --> TTS[TTS Adapter]
  TTS --> STREAM
  STREAM --> SPK[Speaker]
```

## Interface pluggable

### STT Adapter

```text
transcribe(audio_stream, language, tenant_policy) -> partial/final transcript
```

### TTS Adapter

```text
synthesize(text, voice_profile, format) -> audio stream
```

## Các engine có thể tích hợp

- Whisper/faster-whisper.
- FunASR hoặc engine hỗ trợ streaming.
- Engine tiếng Việt triển khai nội bộ.
- Piper/Kokoro hoặc TTS tiếng Việt chuyên dụng.
- Cloud provider nếu tenant cho phép.

## Yêu cầu trải nghiệm

- Streaming partial transcript.
- Có nút sửa transcript.
- Xác nhận trước hành động ghi dữ liệu.
- Đọc lại số tiền, ngày tháng và tên người.
- Hỗ trợ barge-in.
- Timeout và fallback sang text.
- Chỉ giữ audio theo retention policy.

## Bảo mật

- Không dùng giọng nói làm yếu tố xác thực duy nhất cho giao dịch nhạy cảm.
- Sensitive action yêu cầu PIN, MFA hoặc click confirmation.
- Mã hóa audio.
- Có consent khi ghi âm.


---

# File: 04-AI-Voice/05-Voice-Sequence-Flows.md

# Voice Sequence Flows

## Tạo yêu cầu bằng giọng nói

```mermaid
sequenceDiagram
  actor U as User
  participant V as Voice Client
  participant G as Voice Gateway
  participant S as STT
  participant C as Conversation Manager
  participant A as AI Gateway
  participant W as Workflow
  participant P as Policy

  U->>V: "Tạo yêu cầu tạm ứng 5 triệu..."
  V->>G: Audio stream
  G->>S: Streaming audio
  S-->>G: Transcript
  G->>C: Transcript + session
  C->>A: Intent extraction
  A-->>C: Structured request
  C->>P: Validate permission and fields
  P-->>C: Missing/confirmation required
  C-->>V: Đọc lại nội dung xác nhận
  U->>V: Xác nhận
  V->>G: Confirmation
  G->>C: Confirmed action
  C->>W: Start workflow
  W-->>C: Request ID
  C-->>V: TTS confirmation
```

## Phê duyệt bằng giọng nói

Không cho phép câu “đồng ý” đơn lẻ thực hiện phê duyệt nếu thiếu:
- Request ID.
- Nội dung tóm tắt.
- Số tiền.
- Người đề nghị.
- MFA hoặc xác nhận trên màn hình với giao dịch nhạy cảm.


---

# File: 05-Integration/01-Integration-Hub.md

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


---

# File: 05-Integration/02-Connector-SDK.md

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


---

# File: 05-Integration/03-Workflow-Architecture.md

# Workflow Architecture

## Vai trò của n8n

n8n phù hợp:
- Tích hợp nhanh.
- Workflow nghiệp vụ mức vừa.
- Human task thông qua API/UI ngoài.
- Webhook và scheduled jobs.
- Low-code customization.

Không nên dùng n8n làm:
- Nguồn sự thật duy nhất cho trạng thái nghiệp vụ quan trọng nếu chưa có thiết kế persistence.
- Quy trình cần hàng triệu state transition dài hạn mà không đánh giá tải.
- Nơi chứa secret thủ công không kiểm soát.

## Mẫu kiến trúc

- Business state lưu trong PostgreSQL hoặc case service.
- n8n điều phối.
- Mỗi workflow có version.
- Input/output theo schema.
- Workflow gọi connector qua Integration Hub.
- Event quan trọng được publish.
- Có retry và dead-letter.

## Workflow catalog

- Onboarding nhân viên.
- Tạm ứng.
- Mua hàng.
- Nghỉ phép.
- Phê duyệt hợp đồng.
- Xử lý hóa đơn.
- IT service request.
- Document approval.


---

# File: 05-Integration/04-Event-Driven-Architecture.md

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


---

# File: 05-Integration/05-Plugin-Architecture.md

# Plugin Architecture

## Mục tiêu

Cho phép mở rộng mà không fork core.

## Loại plugin

- UI plugin.
- Connector plugin.
- Workflow pack.
- Agent tool.
- Knowledge source.
- Voice skill.
- Report/dashboard.
- Policy pack.

## Manifest

```yaml
id: com.example.procurement
name: Procurement Pack
version: 1.0.0
platform_version: ">=1.5 <2.0"
permissions:
  - procurement.read
  - procurement.write
modules:
  ui: true
  workflows: true
  connectors: true
signature_required: true
```

## Bảo mật

- Plugin được ký.
- Chạy sandbox hoặc permission-restricted runtime.
- Không đọc secret ngoài scope.
- Không truy cập tenant khác.
- Có vulnerability scan.
- Có kill switch.


---

# File: 06-Security-Data/01-Security-Architecture.md

# Security Architecture

## Mô hình zero trust

Không tin request chỉ vì đến từ mạng nội bộ. Mỗi service call cần identity, tenant context và authorization.

## Kiểm soát chính

- WAF và DDoS protection.
- OIDC/OAuth2.
- MFA.
- RBAC/ABAC.
- mTLS nội bộ.
- Network policy.
- Secret vault.
- Encryption at rest.
- Audit bất biến.
- Vulnerability scanning.
- SBOM.
- Image signing.
- Runtime security.

## Trust zones

```mermaid
flowchart LR
  INTERNET[Internet] --> WAF[WAF/Edge]
  WAF --> DMZ[API Gateway Zone]
  DMZ --> CP[Control Plane Zone]
  CP --> DP[Tenant Data Plane]
  DP --> EXT[External Business Systems]
  DP --> AI[AI Model Zone]
```

## AI-specific security

- Prompt injection defense.
- Tool allowlist.
- Output validation.
- Data loss prevention.
- Model provider policy.
- Redaction.
- Evaluation.
- No direct database credentials in model context.


---

# File: 06-Security-Data/02-IAM-RBAC-ABAC.md

# IAM, RBAC và ABAC

## Identity provider

Khuyến nghị Keycloak hoặc tích hợp IdP doanh nghiệp qua OIDC/SAML.

## Role mẫu

- Tenant Admin.
- Department Admin.
- Employee.
- Manager.
- Approver.
- Auditor.
- Platform Operator.
- Support Operator.

## Permission

Dùng permission dạng:
- `document.read`
- `workflow.start`
- `purchase.approve`
- `ai.use_sensitive_model`
- `voice.execute_action`

## ABAC

Ngoài role, kiểm tra:
- Tenant.
- Department.
- Ownership.
- Amount.
- Data classification.
- Time.
- Device trust.
- Workflow state.

## Impersonation

Support không được giả mạo user tùy ý. Nếu cần:
- Có approval.
- Có banner rõ.
- Có audit.
- Không cho thực hiện giao dịch tài chính.


---

# File: 06-Security-Data/03-Data-Architecture.md

# Data Architecture

## Phân loại dữ liệu

- Public.
- Internal.
- Confidential.
- Restricted.

## Loại kho dữ liệu

- PostgreSQL: metadata và transactional state.
- MinIO: file/object.
- Alfresco: tài liệu, version, record.
- OpenSearch: full-text.
- Vector store: semantic retrieval.
- Redis: cache/session.
- Event bus: truyền event, không phải kho chính.

## Multi-tenant data pattern

Khuyến nghị:
- Database riêng cho tenant nhạy cảm.
- Schema riêng cho tenant vừa.
- Row-level multi-tenancy chỉ cho workload ít rủi ro.

## Data lifecycle

- Create.
- Use.
- Share.
- Archive.
- Retain.
- Delete.
- Legal hold.

## Backup

- PostgreSQL PITR.
- Object storage versioning.
- DMS backup nhất quán.
- Restore test định kỳ.


---

# File: 06-Security-Data/04-Audit-and-Compliance.md

# Audit và Compliance

## Audit event

Mọi hành động quan trọng phải ghi:
- Actor.
- Tenant.
- Action.
- Resource.
- Timestamp.
- Source IP/device.
- Before/after khi phù hợp.
- Correlation ID.
- Approval.
- AI/voice involvement.

## Audit của AI

- Model.
- Prompt template version.
- Tool calls.
- Policy decision.
- Output.
- User confirmation.
- Không nhất thiết lưu toàn bộ prompt nếu chứa dữ liệu nhạy cảm; có thể lưu hash và metadata theo policy.

## Bất biến

Audit log nên được:
- Append-only.
- Tách khỏi application DB.
- Có retention.
- Chống sửa đổi.
- Có quyền truy cập hạn chế.


---

# File: 06-Security-Data/05-Backup-DR.md

# Backup và Disaster Recovery

## Mục tiêu tham chiếu

- Control Plane: RPO 15 phút, RTO 2 giờ.
- Tenant standard: RPO 1 giờ, RTO 4 giờ.
- Tenant enterprise: theo hợp đồng.

## Thành phần cần backup

- Platform metadata.
- Tenant database.
- Object storage.
- Alfresco repository.
- Workflow definitions.
- Connector configs.
- Secrets metadata.
- Search index có thể rebuild, nhưng cần kế hoạch.

## DR

- Hạ tầng bằng code.
- Backup ngoài vùng lỗi.
- Restore runbook.
- DR drill.
- Danh sách dependency ngoài.
- Kế hoạch thay model AI khi provider gián đoạn.


---

# File: 07-Delivery-Operations/01-Deployment-Architecture.md

# Deployment Architecture

## Môi trường

- Local development.
- Shared development.
- Staging.
- Production.
- Tenant-specific UAT khi cần.

## Docker Compose

Phù hợp:
- POC.
- Tenant nhỏ.
- On-premise đơn giản.
- Ít yêu cầu HA.

## Kubernetes

Phù hợp:
- Nhiều tenant.
- Auto scaling.
- Rolling update.
- Network policy.
- Resource quota.
- GitOps.

## Sơ đồ

```mermaid
flowchart TB
  CF[Cloudflare/WAF] --> ING[Ingress/API Gateway]
  ING --> CPNS[Namespace: control-plane]
  ING --> TANS[Namespace: tenant-a]
  ING --> TBNS[Namespace: tenant-b]

  CPNS --> IAM[Keycloak]
  CPNS --> CORE[Core Services]
  CPNS --> OBS[Observability]

  TANS --> TAAPP[Tenant A Apps]
  TANS --> TADB[(Tenant A DB)]
  TBNS --> TBAPP[Tenant B Apps]
  TBNS --> TBDB[(Tenant B DB)]
```

## Resource governance

- LimitRange.
- ResourceQuota.
- PodDisruptionBudget.
- Horizontal Pod Autoscaler.
- PriorityClass cho service quan trọng.


---

# File: 07-Delivery-Operations/02-CICD-and-GitOps.md

# CI/CD và GitOps

## Pipeline

```mermaid
flowchart LR
  DEV[Commit/PR] --> TEST[Unit & Contract Test]
  TEST --> SAST[SAST/Dependency Scan]
  SAST --> BUILD[Container Build]
  BUILD --> SBOM[SBOM & Image Sign]
  SBOM --> REG[Registry]
  REG --> GITOPS[Update GitOps Repo]
  GITOPS --> ARGO[Argo CD/Flux]
  ARGO --> ENV[Deploy]
  ENV --> SMOKE[Smoke Test]
  SMOKE --> MON[Monitor/Rollback]
```

## Branching

- Trunk-based hoặc short-lived branches.
- PR bắt buộc.
- Migration review.
- Security check.
- Version artifact bất biến.

## Secrets

Không để secret trong Git. Dùng Vault, External Secrets hoặc secret manager của cloud.


---

# File: 07-Delivery-Operations/03-Observability.md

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


---

# File: 07-Delivery-Operations/04-Operations-Runbook.md

# Operations Runbook

## Sự cố tenant không truy cập được

1. Kiểm tra edge và gateway.
2. Resolve tenant registry.
3. Kiểm tra namespace/runtime.
4. Kiểm tra database và storage.
5. Kiểm tra certificate/secret.
6. Kiểm tra version mismatch.
7. Khôi phục hoặc rollback.
8. Ghi incident.

## Connector lỗi

1. Xác định hệ thống đích.
2. Kiểm tra credential expiration.
3. Kiểm tra rate limit.
4. Kiểm tra schema thay đổi.
5. Replay từ DLQ nếu an toàn.
6. Không retry vô hạn với write operation.

## AI provider lỗi

- Route sang model dự phòng.
- Giảm tính năng nếu cần.
- Không tự động gửi dữ liệu sang provider khác nếu policy chưa cho phép.


---

# File: 07-Delivery-Operations/05-Repository-Blueprint.md

# Repository Blueprint

```text
ai-bos/
  apps/
    web-portal/
    mobile/
    tenant-backend/
  services/
    api-gateway-config/
    tenant-service/
    ai-gateway/
    voice-gateway/
    policy-service/
    plugin-registry/
    connector-runtime/
  packages/
    ui-kit/
    api-contracts/
    connector-sdk/
    plugin-sdk/
    observability/
  workflows/
    templates/
  connectors/
    odoo/
    erpnext/
    alfresco/
    microsoft365/
  agents/
    procurement/
    hr/
    finance/
  infra/
    docker/
    helm/
    terraform/
    gitops/
  docs/
    adr/
    api/
    diagrams/
```

## Quy tắc

- API contract tách riêng.
- Không để tenant custom trong core.
- Shared package có owner.
- Mỗi service có health, metrics và README.
- Migration nằm cùng service sở hữu dữ liệu.


---

# File: 08-Roadmap/01-Implementation-Roadmap.md

# Implementation Roadmap

## Giai đoạn 0 - Nền móng

- Chốt kiến trúc và ADR.
- Xây IAM, tenant context và API Gateway.
- Chuẩn hóa CI/CD.
- Thiết lập observability.
- Chọn deployment profile.

## Giai đoạn 1 - Core platform

- Web portal dùng chung.
- Tenant Service.
- Data Plane template.
- n8n integration.
- PostgreSQL, MinIO, Alfresco.
- Connector SDK.
- Odoo/ERPNext/Alfresco connector đầu tiên.

## Giai đoạn 2 - AI và knowledge

- AI Gateway.
- Model routing.
- Prompt management.
- RAG.
- Document ingestion.
- Tool Gateway.
- Một agent nghiệp vụ có human approval.

## Giai đoạn 3 - Voice

- Streaming STT.
- Vietnamese TTS.
- Conversation Manager.
- Voice workflow.
- Confirmation và MFA.
- Mobile voice SDK.

## Giai đoạn 4 - Marketplace và scale

- Plugin marketplace.
- Workflow packs.
- Agent packs.
- Metering/billing.
- Tenant upgrade waves.
- Dedicated/on-premise deployment.

## Giai đoạn 5 - Tối ưu sản phẩm

- Cost optimization.
- Auto-scaling.
- Evaluation framework.
- Partner connector ecosystem.
- Self-service tenant onboarding.


---

# File: 08-Roadmap/02-MVP-Scope.md

# MVP Scope

## Use case đề xuất

1. Đăng nhập và quản lý tenant.
2. Tạo yêu cầu nội bộ.
3. Phê duyệt.
4. Tìm kiếm tài liệu.
5. Chat hỏi đáp RAG.
6. Tạo yêu cầu bằng giọng nói.
7. Đồng bộ với Odoo hoặc ERPNext.
8. Lưu tài liệu trong Alfresco/MinIO.
9. Workflow bằng n8n.
10. Audit end-to-end.

## Không đưa vào MVP

- Multi-agent tự trị.
- Marketplace mở cho bên thứ ba.
- Billing phức tạp.
- Hàng chục ERP connector.
- Voice biometrics.
- Tự động thực hiện giao dịch tài chính không xác nhận.

## Tiêu chí hoàn thành MVP

- Tạo tenant dưới 30 phút.
- Không cần fork code.
- Nâng cấp web app dùng chung.
- Một tenant lỗi không ảnh hưởng tenant khác.
- Mọi action có audit.
- Voice action có xác nhận.


---

# File: 08-Roadmap/03-Architecture-Decision-Records.md

# Architecture Decision Records

## ADR-001: Hybrid multi-tenant

**Quyết định:** Control Plane dùng chung, Data Plane cô lập.

**Lý do:** Giảm chi phí bảo trì nhưng vẫn đáp ứng bảo mật doanh nghiệp.

## ADR-002: Integration-first

**Quyết định:** Không xây lại ERP/CRM; dùng connector.

**Lý do:** Rút ngắn thời gian và tận dụng hệ sinh thái.

## ADR-003: n8n cho workflow giai đoạn đầu

**Quyết định:** Dùng n8n cho automation và tích hợp, nhưng business state quan trọng lưu ngoài n8n.

## ADR-004: Pluggable AI/STT/TTS

**Quyết định:** Không khóa vào một model hoặc speech engine.

## ADR-005: Namespace isolation mặc định

**Quyết định:** Tenant production mặc định có namespace, database/schema, bucket và secret riêng.

## ADR-006: Tool Gateway bắt buộc

**Quyết định:** AI agent không gọi trực tiếp ERP/DB.
