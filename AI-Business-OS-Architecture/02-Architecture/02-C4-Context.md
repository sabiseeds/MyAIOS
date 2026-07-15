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
