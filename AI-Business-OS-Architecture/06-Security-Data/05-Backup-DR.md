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
