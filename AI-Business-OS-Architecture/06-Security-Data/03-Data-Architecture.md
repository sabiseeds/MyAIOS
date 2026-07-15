# Data Architecture

## Phân loại dữ liệu

- Public.
- Internal.
- Confidential.
- Restricted.

## Loại kho dữ liệu

- PostgreSQL: metadata và transactional state.
- MinIO: file/object.
- Alfresco: tài liệu, version, record.
- OpenSearch: full-text.
- Vector store: semantic retrieval.
- Redis: cache/session.
- Event bus: truyền event, không phải kho chính.

## Multi-tenant data pattern

Khuyến nghị:
- Database riêng cho tenant nhạy cảm.
- Schema riêng cho tenant vừa.
- Row-level multi-tenancy chỉ cho workload ít rủi ro.

## Data lifecycle

- Create.
- Use.
- Share.
- Archive.
- Retain.
- Delete.
- Legal hold.

## Backup

- PostgreSQL PITR.
- Object storage versioning.
- DMS backup nhất quán.
- Restore test định kỳ.
