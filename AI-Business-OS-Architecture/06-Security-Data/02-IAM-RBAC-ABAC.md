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
