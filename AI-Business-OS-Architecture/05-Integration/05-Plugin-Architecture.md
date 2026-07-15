# Plugin Architecture

## Mục tiêu

Cho phép mở rộng mà không fork core.

## Loại plugin

- UI plugin.
- Connector plugin.
- Workflow pack.
- Agent tool.
- Knowledge source.
- Voice skill.
- Report/dashboard.
- Policy pack.

## Manifest

```yaml
id: com.example.procurement
name: Procurement Pack
version: 1.0.0
platform_version: ">=1.5 <2.0"
permissions:
  - procurement.read
  - procurement.write
modules:
  ui: true
  workflows: true
  connectors: true
signature_required: true
```

## Bảo mật

- Plugin được ký.
- Chạy sandbox hoặc permission-restricted runtime.
- Không đọc secret ngoài scope.
- Không truy cập tenant khác.
- Có vulnerability scan.
- Có kill switch.
