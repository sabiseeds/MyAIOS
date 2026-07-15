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
