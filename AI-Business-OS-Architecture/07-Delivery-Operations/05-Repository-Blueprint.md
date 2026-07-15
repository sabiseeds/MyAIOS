# Repository Blueprint

```text
ai-bos/
  apps/
    web-portal/
    mobile/
    tenant-backend/
  services/
    api-gateway-config/
    tenant-service/
    ai-gateway/
    voice-gateway/
    policy-service/
    plugin-registry/
    connector-runtime/
  packages/
    ui-kit/
    api-contracts/
    connector-sdk/
    plugin-sdk/
    observability/
  workflows/
    templates/
  connectors/
    odoo/
    erpnext/
    alfresco/
    microsoft365/
  agents/
    procurement/
    hr/
    finance/
  infra/
    docker/
    helm/
    terraform/
    gitops/
  docs/
    adr/
    api/
    diagrams/
```

## Quy tắc

- API contract tách riêng.
- Không để tenant custom trong core.
- Shared package có owner.
- Mỗi service có health, metrics và README.
- Migration nằm cùng service sở hữu dữ liệu.
