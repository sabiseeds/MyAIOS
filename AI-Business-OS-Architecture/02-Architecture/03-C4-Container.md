# C4 Level 2 - Container Architecture

```mermaid
C4Container
  title AI BOS - Container Diagram

  Person(user, "Enterprise User")

  Container(web, "Web Portal", "Next.js", "Giao diện dùng chung")
  Container(mobile, "Mobile App", "Flutter/React Native", "Mobile và voice")
  Container(gateway, "API Gateway", "Kong/Traefik", "Routing, throttling, policy")
  Container(auth, "IAM", "Keycloak", "OIDC, MFA, RBAC")
  Container(tenant, "Tenant Service", "FastAPI/Java", "Tenant registry và config")
  Container(core, "Core API", "FastAPI/Java", "Business façade")
  Container(ai, "AI Gateway", "Python", "Model routing, quota, audit")
  Container(voice, "Voice Gateway", "Python/Go", "Streaming STT/TTS")
  Container(flow, "Workflow Runtime", "n8n/Temporal", "Workflow và integration")
  Container(connector, "Connector Runtime", "Python/Node", "Adapter tới hệ thống ngoài")
  ContainerDb(pg, "Platform DB", "PostgreSQL", "Metadata nền tảng")
  ContainerDb(redis, "Cache", "Redis", "Session, rate limit")
  Container(bus, "Event Bus", "NATS/Kafka", "Event-driven integration")
  Container(obs, "Observability", "Prometheus/Loki/Tempo", "Metrics, logs, traces")

  System_Ext(tenantapps, "Tenant Applications", "ERP, CRM, DMS, SaaS")
  System_Ext(models, "AI Models", "Local hoặc cloud")

  Rel(user, web, "HTTPS")
  Rel(user, mobile, "HTTPS/WebSocket")
  Rel(web, gateway, "REST")
  Rel(mobile, gateway, "REST/WebSocket")
  Rel(gateway, auth, "OIDC")
  Rel(gateway, core, "REST")
  Rel(core, tenant, "Lookup tenant")
  Rel(core, ai, "AI request")
  Rel(core, flow, "Start workflow")
  Rel(voice, ai, "Transcript/response")
  Rel(ai, models, "Model API")
  Rel(flow, connector, "Invoke")
  Rel(connector, tenantapps, "API/Webhook")
  Rel(core, bus, "Publish events")
  Rel(tenant, pg, "SQL")
  Rel(core, redis, "Cache")
  Rel(core, obs, "Telemetry")
```
