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
