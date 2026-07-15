# MyAIOS (AI BOS) — Spec Review & Core Architecture Implementation Plan

## Part 1: Review of the current spec

**What's genuinely strong.** The document reads like a real solution architect wrote it, not a deck. Specific things worth keeping exactly as-is:
- The **Control Plane / Data Plane split** with 4 isolation levels (logical → schema → namespace → dedicated) is the right model and namespace-as-default is the correct call for the mid-term.
- **AP-05 (Policy before action)** and the mandatory **Tool Gateway** — no agent calls ERP/DB directly — is the single most important decision in the whole doc. It's the difference between a toy and something a bank CIO will sign off on.
- **ADR-003** (n8n for orchestration, business state lives outside n8n) shows real engineering judgment — a lot of teams make n8n the source of truth and regret it at scale.
- The **event envelope schema**, **connector manifest**, and **plugin manifest** are concrete enough to code against today, not just described.
- Human-in-the-loop voice flow (never let "đồng ý" alone authorize a transaction) is well thought through.

**The core problem: this is a Year-2/3 target architecture presented as a buildable v1.** Every component is individually justified, but the *sum* is a 15+ service, multi-runtime, Kubernetes-native platform (Keycloak, Kong/Traefik, n8n, NATS/Kafka, PostgreSQL, MinIO, Alfresco, OpenSearch, vector store, Redis, Prometheus/Loki/Tempo, plus a separate Voice Gateway with STT/TTS streaming) — before a single real customer workflow runs end to end. Cross-referencing against the RAILS execution plan we built for Trạm: Phase 1 explicitly says *"v1 is a single-product substrate, not the full architecture"* with only 5 connectors and ISO-prep-only security. This spec, if built literally in order, would consume the entire Phase 0–1 budget (~$580k, 6 months) on infrastructure with zero paying customers, which is exactly the failure mode the strategy document was designed to avoid.

**Specific gaps and risks, ranked by how much they'll hurt if unaddressed:**

1. **Two workflow-engine candidates named for the same job** (n8n in the container diagram, Temporal-style "Workflow Runtime" also in the container diagram, "Case service" mentioned separately in Workflow Architecture). Pick one system of record for business state now — ambiguity here compounds into rework later. *Recommendation below.*
2. **No concrete data model.** Tenant Registry, Audit Log, Connector Manifest, and Agent Execution Log are described narratively but have no actual schema. You can't write code against prose.
3. **The AI Gateway's model-routing criteria are named (data classification, latency, cost, VN quality...) but not reduced to an actual decision table** — same gap the business strategy's Section 5 closed for the company-level story; the technical spec needs its code-level equivalent (a literal routing policy file).
4. **Kubernetes + namespace isolation as the default deploy target from day one** is premature. Docker Compose is explicitly scoped in the doc for "POC / tenant nhỏ" — that should be the *actual* target for the first 10–20 customers, with namespace isolation as the documented Phase-4 migration, not the starting point.
5. **No eval harness spec.** "Evaluation" appears as a bullet in three places (Agent Architecture, RAG, roadmap Phase 5) but the golden-set methodology that the strategy layer depends on (≥99% precision gate before auto-action) has no technical design here yet.
6. **MVP scope (10 use cases) is still too broad for a first working slice.** Login+tenant+approval+RAG+voice+2 ERP connectors+n8n+audit, all at once, is a multi-month build. Needs a "slice 0" that's narrower than the documented MVP.
7. **Missing: explicit repo bootstrap and first migration.** The Repository Blueprint is a good target layout but there's no sequencing for which folders get real code first.

None of this invalidates the architecture — it means the plan below treats the spec as the **north star / target state (Year 2)**, and defines a **walking skeleton** that proves the hard architectural bets (tenant context propagation, policy-before-action, pluggable connector, pluggable model, audit) with the smallest possible real system, then grows toward the documented target exactly along the doc's own Phase 0→4 roadmap.

---

## Part 2: Core Architecture Implementation Plan

### 2.1 Principle: build the skeleton before the muscle

A "walking skeleton" is a tiny end-to-end slice that exercises every architectural boundary in the target spec, with the simplest possible implementation behind each boundary. The boundaries matter (tenant context, policy gate, connector contract, model router contract, audit log); the implementations behind them (Postgres vs. Kafka, Keycloak vs. a JWT stub) can be upgraded later **without changing the interfaces**, because AP-06 (pluggable engines) and AP-10 (reversible decisions) already committed you to that discipline.

**Rule for this whole plan:** nothing gets built because the target architecture eventually needs it. Everything gets built because Slice N needs it to run one real workflow for one real tenant.

### 2.2 Tech-stack decisions to lock now (resolves the spec's open ambiguities)

| Decision point | Spec's options | Pick for v1 | Why |
|---|---|---|---|
| Business-state / workflow orchestrator | n8n vs. Temporal-style engine vs. "case service" | **n8n owns orchestration only; a Postgres-backed `case` service (plain FastAPI + SQLAlchemy) owns state** | Matches ADR-003 exactly; avoids building two engines |
| Event bus | NATS JetStream vs. Kafka | **NATS JetStream** | Doc's own recommendation for "giai đoạn đầu"; Kafka only if replay/throughput demands it later |
| Deploy target | Docker Compose vs. Kubernetes | **Docker Compose for v1, single VPS/VM per environment** | Doc scopes Compose for POC/small tenant explicitly; K8s namespace isolation becomes the Phase-4 migration, not day 1 |
| IAM | Keycloak vs. custom | **Keycloak from day 1** | Too risky to hand-roll auth even at MVP; Keycloak's OIDC + realm-per-nothing (single realm, tenant claim) is a 1-day docker-compose add |
| API Gateway | Kong/Traefik | **Traefik** | Lower ops overhead than Kong for a 3-person team; revisit at Phase 4 |
| Vector store | unspecified | **pgvector inside the same Postgres instance** | One database to operate for v1; split out to a dedicated vector store only when RAG volume demands it |
| DMS | Alfresco vs. MinIO-only | **MinIO + Postgres metadata table for v1; Alfresco deferred to Phase 4/Tri Thức enterprise product** | Alfresco is heavy ops for SME-scale document volume; the strategy's enterprise document product (Tri Thức) is the actual Alfresco use case |
| Workflow catalog for Slice 0 | 8 workflows listed | **One workflow only: invoice-reconciliation approval loop** | Matches the actual product wedge (Đồng Nghiệp) validated in Phase 0 of the execution plan |

### 2.3 The four architectural boundaries that must exist from commit #1

These are the things that are expensive to retrofit (the doc says this explicitly for audit and tenant isolation) — they go in before any product feature:

1. **Signed tenant context** — every internal request carries a server-verified `tenant_id` (from JWT claim, never client body), propagated as a signed internal header. Build this as actual middleware in week 1, not a TODO.
2. **Policy-before-action gate** — a single `authorize(actor, action, resource, context) -> allow|deny|require_approval` function that every write path calls, even in Slice 0 with a trivial rule table. This is what AP-05 and ADR-006 require, and it's far cheaper to build the interface now and fill in rules later than to insert it after agents already call tools directly.
3. **Append-only audit log** — separate physical table from application tables from day one (`audit.events`), written via a single `record_audit()` call that nothing bypasses.
4. **Connector contract** — even with one connector, implement the full manifest + JSON Schema input/output + idempotency key pattern from Section 05-02. Doing it "properly" for connector #1 costs a day; doing it "quickly" and retrofitting for connector #2–5 costs a month.

### 2.4 Sequenced build plan (12 weeks to a real walking skeleton, 3-person eng team)

**Weeks 1–2 — Bootstrap & the four boundaries**
- Repo scaffold per the doc's Repository Blueprint, trimmed: `apps/tenant-backend`, `services/tenant-service`, `services/policy-service`, `services/connector-runtime`, `packages/api-contracts`, `infra/docker`. Everything else in the blueprint is an empty folder with a README stub, not code.
- Docker Compose: Postgres, Redis, Keycloak, Traefik, NATS.
- Tenant Service: `tenants` table (id, name, status, runtime_profile, region, policy_profile) + CRUD API.
- Middleware: JWT validation against Keycloak → signed tenant-context header. Write the sequence diagram from Section 02-04 as an integration test, literally.
- Audit table + `record_audit()` used by every mutating endpoint from the first one written.
- **Exit test:** two tenants exist; a request with tenant A's JWT cannot read tenant B's data even by guessing IDs.

**Weeks 3–4 — Policy service + Tool Gateway skeleton**
- `policy-service`: rule table (role, permission, ABAC attributes) + `authorize()` API. Seed roles: Tenant Admin, Employee, Approver (matches doc's role list, trimmed).
- Tool Gateway: a thin service where "tools" are registered with the manifest fields from Section 04-02 (name, schema, permission scope, side_effect, approval requirement). No agent yet — just the gateway and one manual test tool.
- Action classification enforced structurally: `side_effect=true` + no `approval` field is a **rejected registration**, not a runtime check. This bakes AP-05 into the type system instead of hoping engineers remember it.
- **Exit test:** calling a `side_effect=true` tool without approval returns `require_approval`, not a silent execution.

**Weeks 5–6 — Connector Runtime + first connector**
- Connector SDK per Section 05-02, implemented (not just documented): manifest loader, JSON Schema validation on input/output, error model, idempotency-key enforcement on writes.
- First connector: **e-invoice/MISA export reader** (read-only actions only: `get_invoices`, `get_ledger_entries`) — deliberately read-only for Slice 0, no write actions yet, which sidesteps the hardest approval-flow questions until the gate itself is proven.
- **Exit test:** connector contract test suite (per doc's "có contract test" requirement) runs in CI against a fixture, not a live system.

**Weeks 7–8 — n8n orchestration + case service**
- n8n deployed in Compose; one workflow: pull invoices via connector → call `case-service` to create a reconciliation case → case-service persists state in Postgres (this is the ADR-003 pattern, built for real).
- Case service exposes case state via API; workflow versioning field present from day 1 (empty until it matters).
- Event published on `case.created`, `case.matched`, `case.flagged` via NATS, per the Section 05-04 envelope schema exactly as specified — copy the JSON shape verbatim, it's already correct.
- **Exit test:** kill n8n mid-workflow, restart — case state in Postgres is unaffected; this proves ADR-003's central claim rather than assuming it.

**Weeks 9–10 — AI Gateway + first agent (read + draft only)**
- AI Gateway: single endpoint, **hardcoded routing policy file** (not a smart router yet) implementing the decision table from the business strategy: frontier API for the matching/reasoning step, no local model yet (defer Qwen fine-tune to Phase 2 per doc's own roadmap — don't build the local-model path before the cloud path is proven).
- Redaction: a basic PII regex/pattern filter on the way out (CCCD numbers, bank account numbers) — real DLP is Phase 2, but the interface exists now so nothing downstream needs to change.
- First agent: reconciliation-drafting agent — reads matched/unmatched invoices from the case, drafts a VAT-return summary, **never writes**. This is the shadow-mode step from the strategy's RAILS methodology, built directly into the architecture rather than bolted on.
- **Exit test:** every AI Gateway call has a corresponding audit row with model, prompt-template version, and policy decision — Section 06-04's audit-of-AI spec, actually enforced.

**Weeks 11–12 — Approval loop + golden-set eval harness**
- Human-in-the-loop UI (bare — a Next.js page is fine, doesn't need the full Web Portal): case list, draft preview, approve/reject.
- Approval action flows through the Tool Gateway's approval path built in Weeks 3–4 — closing the loop the doc's sequence diagram (Section 04-02) describes.
- **Eval harness v1** (the gap identified in Part 1): a fixture set of ~50 real anonymized invoice-matching cases with known-correct answers; CI-blocking test that fails a deploy if precision drops below the target threshold. This is the technical seed of the "eval-gated releases" principle the business strategy depends on — build it now while there's only one workflow to gate, not later when there are ten.
- **Exit test — the actual go/no-go for calling this a working core:** one real tenant, one real connector, one real workflow, running end-to-end from ingestion → draft → human approval → audit trail, with tenant isolation and policy gates proven by automated tests, not manual QA.

### 2.5 What is explicitly deferred (and why that's correct, not lazy)

| Deferred | Doc section | Trigger to build |
|---|---|---|
| Kubernetes / namespace isolation | 03-Platform-Core/02 | >20 tenants or first tenant requiring dedicated infra (matches doc's own Level 3/4 guidance) |
| Voice Gateway (STT/TTS) | 04-04, 04-05 | After Đồng Nghiệp text-workflow proves retention (mirrors strategy's Phase 3, "Giai đoạn 3 - Voice") |
| Alfresco / full DMS | 06-03 | Enterprise/Tri Thức deal requiring records management, not before |
| Plugin marketplace + signing | 05-05 | ≥1,500 customers / 300 templates per the strategy's own gate |
| Kafka | 05-04 | NATS throughput/replay limits actually hit |
| Multi-model local routing (Qwen) | 04-01 | After cloud-only routing proves the workflow; local model is a cost/residency optimization, not a Slice-0 dependency |
| Full RBAC/ABAC matrix | 06-02 | Real second and third roles requested by real customers, not speculative ones |
| SOC 2 / full security program | 06-01 | Pre-enterprise-deal, matches Phase 3 of the execution plan, not Slice 0 |

### 2.6 How this maps back to the roadmap already in the doc

This plan **is** the doc's own "Giai đoạn 0 - Nền móng" and "Giai đoạn 1 - Core platform," just resequenced so that a real workflow runs at the end of Week 12 instead of after the full platform is built. Everything in the doc's Phase 2–5 (AI/RAG expansion, Voice, Marketplace, optimization) stays exactly where it is — nothing in the target architecture is wrong, it's ordered by "what the doc lists" rather than "what de-risks the architecture fastest." After Week 12, resume the doc's roadmap literally: next is expanding connectors (still Phase 1), then RAG/knowledge (Phase 2), matching the "reusable-asset factory" discipline from the business strategy — the invoice-reconciliation workflow built here becomes template #1 in the registry the strategy's RAILS methodology depends on.

### 2.7 Definition of done for "the real core architecture exists"

Not "all services deployed" — instead:
1. Two tenants, provably isolated (automated test, not inspection).
2. One connector, contract-tested, read-only, idempotent.
3. One workflow, state-durable across orchestrator restart.
4. One agent, gated by policy service, zero direct tool calls.
5. One approval loop, human-confirmed, fully audited.
6. One eval harness, CI-blocking, protecting the one workflow that exists.

Everything else in the spec is real, well-designed, and worth building — just not yet.
