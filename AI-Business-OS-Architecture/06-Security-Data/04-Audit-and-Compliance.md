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
