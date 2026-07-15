# CI/CD và GitOps

## Pipeline

```mermaid
flowchart LR
  DEV[Commit/PR] --> TEST[Unit & Contract Test]
  TEST --> SAST[SAST/Dependency Scan]
  SAST --> BUILD[Container Build]
  BUILD --> SBOM[SBOM & Image Sign]
  SBOM --> REG[Registry]
  REG --> GITOPS[Update GitOps Repo]
  GITOPS --> ARGO[Argo CD/Flux]
  ARGO --> ENV[Deploy]
  ENV --> SMOKE[Smoke Test]
  SMOKE --> MON[Monitor/Rollback]
```

## Branching

- Trunk-based hoặc short-lived branches.
- PR bắt buộc.
- Migration review.
- Security check.
- Version artifact bất biến.

## Secrets

Không để secret trong Git. Dùng Vault, External Secrets hoặc secret manager của cloud.
