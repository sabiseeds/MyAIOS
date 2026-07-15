# Nguyên tắc kiến trúc

## AP-01: Open-source first

Ưu tiên phần mềm mã nguồn mở đã trưởng thành, có cộng đồng, tài liệu, API và mô hình vận hành rõ ràng. Sản phẩm SaaS hoặc commercial được dùng khi giá trị vượt trội hoặc giảm rủi ro triển khai.

## AP-02: Integration-first

Không viết lại nghiệp vụ đã tồn tại. Mọi tương tác với ERP, CRM, DMS, email hoặc kế toán đi qua connector hoặc API contract.

## AP-03: Hybrid multi-tenant

- Control Plane dùng chung.
- Data Plane có thể dùng riêng theo khách hàng.
- Tenant nhỏ có thể chia sẻ cluster nhưng cô lập namespace, secret, database và storage.
- Tenant nhạy cảm có thể chạy hạ tầng riêng.

## AP-04: API-first và event-driven

Mọi chức năng phải có API ổn định. Các thay đổi trạng thái quan trọng phát event để giảm phụ thuộc đồng bộ.

## AP-05: Policy before action

AI, voice và workflow không được gọi trực tiếp hệ thống nghiệp vụ nếu chưa qua:
- Authentication
- Authorization
- Tenant context
- Business policy
- Audit

## AP-06: Pluggable engines

AI model, vector database, STT, TTS, search engine và DMS phải có interface trừu tượng.

## AP-07: Configuration over customization

Ưu tiên:
1. Cấu hình.
2. Workflow.
3. Plugin.
4. Custom code chỉ khi ba mức trên không đáp ứng.

## AP-08: Observable by default

Mọi request phải có correlation ID, tenant ID, user ID, latency, outcome và audit context.

## AP-09: Secure by design

- Zero trust giữa các zone.
- Secret không nằm trong code.
- Encryption in transit và at rest.
- Least privilege.
- Tách dữ liệu AI và dữ liệu nghiệp vụ.

## AP-10: Reversible decisions

Những quyết định khó đảo ngược phải được ghi ADR. Tránh khóa vào một model, một cloud hoặc một ERP.
