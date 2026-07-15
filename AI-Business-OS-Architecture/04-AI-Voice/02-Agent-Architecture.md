# Agent Architecture

## Nguyên tắc

Agent không phải là tài khoản đặc quyền. Agent chỉ được hành động trong phạm vi user, tenant và policy.

## Thành phần

- Agent definition.
- Planner.
- Memory.
- Tool registry.
- Policy engine.
- Human approval.
- Execution log.
- Evaluation.

## Các agent mẫu

- HR Agent.
- Procurement Agent.
- Finance Agent.
- Sales Agent.
- Document Agent.
- IT Support Agent.
- CEO Assistant.

## Tool Gateway

Mọi tool phải khai báo:

- Tên và mô tả.
- Input/output schema.
- Permission scope.
- Tenant scope.
- Idempotency.
- Side effect.
- Approval requirement.
- Timeout và retry.

## Phân loại hành động

- Read-only: có thể tự động nếu user có quyền.
- Low-risk write: yêu cầu xác nhận.
- High-risk write: phê duyệt hoặc MFA.
- Irreversible: không cho agent tự thực hiện.

## Human-in-the-loop

Ví dụ tạo đề nghị tạm ứng:
1. Agent thu thập thông tin.
2. Validate business rules.
3. Hiển thị bản xem trước.
4. Người dùng xác nhận.
5. Tool Gateway tạo request.
6. Trả mã giao dịch và audit.
