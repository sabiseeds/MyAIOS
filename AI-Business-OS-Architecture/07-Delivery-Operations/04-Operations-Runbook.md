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
