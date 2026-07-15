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
