# Deployment Architecture

## Môi trường

- Local development.
- Shared development.
- Staging.
- Production.
- Tenant-specific UAT khi cần.

## Docker Compose

Phù hợp:
- POC.
- Tenant nhỏ.
- On-premise đơn giản.
- Ít yêu cầu HA.

## Kubernetes

Phù hợp:
- Nhiều tenant.
- Auto scaling.
- Rolling update.
- Network policy.
- Resource quota.
- GitOps.

## Sơ đồ

```mermaid
flowchart TB
  CF[Cloudflare/WAF] --> ING[Ingress/API Gateway]
  ING --> CPNS[Namespace: control-plane]
  ING --> TANS[Namespace: tenant-a]
  ING --> TBNS[Namespace: tenant-b]

  CPNS --> IAM[Keycloak]
  CPNS --> CORE[Core Services]
  CPNS --> OBS[Observability]

  TANS --> TAAPP[Tenant A Apps]
  TANS --> TADB[(Tenant A DB)]
  TBNS --> TBAPP[Tenant B Apps]
  TBNS --> TBDB[(Tenant B DB)]
```

## Resource governance

- LimitRange.
- ResourceQuota.
- PodDisruptionBudget.
- Horizontal Pod Autoscaler.
- PriorityClass cho service quan trọng.
