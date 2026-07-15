# Workflow Architecture

## Vai trò của n8n

n8n phù hợp:
- Tích hợp nhanh.
- Workflow nghiệp vụ mức vừa.
- Human task thông qua API/UI ngoài.
- Webhook và scheduled jobs.
- Low-code customization.

Không nên dùng n8n làm:
- Nguồn sự thật duy nhất cho trạng thái nghiệp vụ quan trọng nếu chưa có thiết kế persistence.
- Quy trình cần hàng triệu state transition dài hạn mà không đánh giá tải.
- Nơi chứa secret thủ công không kiểm soát.

## Mẫu kiến trúc

- Business state lưu trong PostgreSQL hoặc case service.
- n8n điều phối.
- Mỗi workflow có version.
- Input/output theo schema.
- Workflow gọi connector qua Integration Hub.
- Event quan trọng được publish.
- Có retry và dead-letter.

## Workflow catalog

- Onboarding nhân viên.
- Tạm ứng.
- Mua hàng.
- Nghỉ phép.
- Phê duyệt hợp đồng.
- Xử lý hóa đơn.
- IT service request.
- Document approval.
