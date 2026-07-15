# Architecture Decision Records

## ADR-001: Hybrid multi-tenant

**Quyết định:** Control Plane dùng chung, Data Plane cô lập.

**Lý do:** Giảm chi phí bảo trì nhưng vẫn đáp ứng bảo mật doanh nghiệp.

## ADR-002: Integration-first

**Quyết định:** Không xây lại ERP/CRM; dùng connector.

**Lý do:** Rút ngắn thời gian và tận dụng hệ sinh thái.

## ADR-003: n8n cho workflow giai đoạn đầu

**Quyết định:** Dùng n8n cho automation và tích hợp, nhưng business state quan trọng lưu ngoài n8n.

## ADR-004: Pluggable AI/STT/TTS

**Quyết định:** Không khóa vào một model hoặc speech engine.

## ADR-005: Namespace isolation mặc định

**Quyết định:** Tenant production mặc định có namespace, database/schema, bucket và secret riêng.

## ADR-006: Tool Gateway bắt buộc

**Quyết định:** AI agent không gọi trực tiếp ERP/DB.
