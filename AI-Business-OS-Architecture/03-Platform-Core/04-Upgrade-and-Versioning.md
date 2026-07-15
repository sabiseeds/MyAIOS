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
