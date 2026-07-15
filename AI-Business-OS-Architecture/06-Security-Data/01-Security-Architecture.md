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
