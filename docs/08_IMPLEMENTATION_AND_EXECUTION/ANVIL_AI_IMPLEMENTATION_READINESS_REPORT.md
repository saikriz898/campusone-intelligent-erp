# ANVIL AI — Repository Audit & Implementation Readiness Report

**Document ID:** ANVIL-AI-READY-001  
**Version:** 1.0  
**Date:** 2026-12-05  
**Status:** Audit complete — awaiting owner approval (no application code written)

---

## 1. Repository Facts and Evidence

Inspection of `d:\Personal\New folder (2)` confirms the repository is currently at **Phase 0 (documentation, baseline config, and brand assets only)**:

- **Application source code (`apps/`, `packages/`, `src/`):** **Absent** (`0` files).
- **Package manifests & build/test tooling (`package.json`, `pnpm-workspace.yaml`, `turbo.json`, `tsconfig*.json`):** **Absent**.
- **Database schema / migrations (`drizzle/`, `prisma/`, `migrations/`):** **Absent**.
- **Automated tests / CI (`.github/`, `tests/`):** **Absent**.
- **Root configuration & assets:** `anvil-school-config.json`, `anvil-logo-light-theme.png`, `anvil-logo-reversed-for-dark.png`, `anvil-international-school-assets-to-date.zip`, `ANVIL_AI_Implementation_Handoff_Package_v1.0.zip`, `ANVIL_AI_Implementation_Handoff_Package_v1.0/`, and `favicon/` (`10` files).
- **Organized documentation (`docs/`):** `66` files (`63` baseline/Phase 12 files + `DOCUMENTATION_ORGANIZATION_REPORT.md` + `3` newly organized ANVIL AI specification/plan/prompt files — plus this readiness report = `67` files).

---

## 2. Existing AI-Related Code and Document Inventory

- **Existing AI application code:** **None** (`0` routes, services, adapters, or UI components).
- **Existing AI requirements in baseline docs:**
  - `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_PRD_v1.0.md`:
    - Section `7.22 Optional AI Intelligence` (`AI-001` through `AI-012`), `SAFE-013` (AI cannot make final medical/safeguarding decisions), `SET-010` (AI providers/models/usage/retention settings), `NFR-PRV-006` (AI inherits permissions/privacy), `OD-017` (open decision on AI scope).
  - `docs/02_ARCHITECTURE_AND_DESIGN/ANVIL_INTERNATIONAL_SCHOOL_ERP_TECHNICAL_IMPLEMENTATION_BLUEPRINT_v1.0.md`: `58` AI references (design-level).
  - `docs/02_ARCHITECTURE_AND_DESIGN/ANVIL_INTERNATIONAL_SCHOOL_ERP_SYSTEM_ARCHITECTURE_v1.0.md`: `19` AI references (design-level).
- **Newly integrated AI specification & planning documents (moved into `docs/`):**
  - `docs/02_ARCHITECTURE_AND_DESIGN/ANVIL_AI_POWERED_ERP_ARCHITECTURE_AND_IMPLEMENTATION_SPEC_v1.0.md` (`ANVIL-AI-SPEC-001`, v1.0)
  - `docs/08_IMPLEMENTATION_AND_EXECUTION/ANVIL_COMPLETE_END_TO_END_IMPLEMENTATION_PLAN_FOR_ANTIGRAVITY_v1.1.md` (v1.1, adds Phase 21 `AI-01`–`AI-10` and cross-cutting AI requirements)
  - `docs/08_IMPLEMENTATION_AND_EXECUTION/ANTIGRAVITY_MASTER_PROMPT_ANVIL_AI_INTEGRATION.md`

---

## 3. Conflicts Between New AI Specification and Existing Documents

| # | Conflict Area | Existing Baseline | New AI Spec / Plan | Impact | Proposed Resolution | Approver |
|---|---|---|---|---|---|---|
| 1 | **AI Priority & Release Timing** | PRD marks AI as `Optional/disabled` / `P2, governed` (`OD-017`) | `ANVIL-AI-SPEC-001` defines `P0` first usable AI release; v1.1 plan adds Phase 21 (`AI-01`–`AI-10`) + cross-cutting work in Phases 0, 3–5, 7, 9–20 | Scope & schedule ambiguity | Keep core ERP foundations first (Phases 0–13); deliver AI in gated Phase 21 (`AI-01`–`AI-10`) | Project Owner |
| 2 | **Phase Numbering** | `MASTER_IMPLEMENTATION_PLAN.md` & `IMPLEMENTATION_PHASE_BREAKDOWN.md` use earlier phase numbering | `v1.1` plan uses Phases `0`–`21` (with Phase 21 = `AI-01`–`AI-10`) | Roadmap tracking mismatch | Preserve existing phase docs; adopt `v1.1` Phase 21 mapping after G0 sign-off | Project Owner |
| 3 | **Admissions Status** | `anvil-school-config.json` & `IMPLEMENTATION_STATUS.md` flag admissions as `CLOSED` / conflicting | AI tool catalogue includes Admissions status/enquiry assistant | Risk of exposing unapproved admissions flows | Keep admissions AI tools disabled/public-FAQ-only until admissions policy is confirmed | School Management |
| 4 | **Hostel Availability** | `anvil-school-config.json` sets `hostelAvailable: false` | AI spec includes Hostel tool family (marked disabled until approved) | Risk of premature hostel data modeling/UI | Keep all hostel AI tools & UI disabled until formal hostel approval & safeguarding sign-off | School Management |
| 5 | **API / RBAC / DB Catalog Gaps** | `API_ENDPOINT_CATALOG_v1.0.md`, `PERMISSION_CATALOG_v1.0.md`, and `DATABASE_DESIGN_DOCUMENT_v1.0.md` have `0` AI endpoints, `0` `ai.*` permissions, and `0` AI tables | `ANVIL-AI-SPEC-001` requires AI endpoints, permissions, conversation/audit/RAG tables | Cannot implement AI without schema/contract amendments | Propose formal amendments to API, RBAC, and DB specs during `AI-01`/`AI-02` | Tech Lead & Owner |

---

## 4. Auth/Session, Backend & RBAC Readiness

- **Backend runtime readiness:** **BLOCKED** — Express 5 API (`apps/api`) does not exist yet.
- **Auth/session readiness:** **BLOCKED** — Authentication topology PoC (Next.js + Express session/cookie model, Argon2id, privileged MFA) is still open per `IMPLEMENTATION_STATUS.md`.
- **RBAC & record-level scope readiness:** **BLOCKED** — Permission middleware, school-verified guardian-child relationship checks, and class/section/subject scope enforcement exist only in specification documents, not in executable code.
- **Implication for AI:** Secure AI integration **cannot** begin until Phases 9–12 (Express API, PostgreSQL/Drizzle, Auth/RBAC, and synthetic seed data) are implemented and verified.

---

## 5. Domain APIs Suitable for Read-Only AI Live-Data Retrieval

Mapped against `docs/04_API/ANVIL_INTERNATIONAL_SCHOOL_ERP_API_ENDPOINT_CATALOG_v1.0.md` (once implemented):

| AI Tool Family | Catalog Section | Suitability & Scope Rules |
|---|---|---|
| School configuration | Sec 1 (Public website & institution) | Safe for approved public/config values only |
| Student scope | Sec 5 (Students) | Read-only summary; strict guardian-child or assigned-staff scope; minimize PII |
| Academics | Sec 7 (Academics) | Timetable, subjects, assignments within assigned class/section scope |
| Attendance | Sec 8 (Attendance) | Aggregate/class/student attendance within class/guardian scope |
| Examinations | Sec 9 (Examinations & results) | **Approved/published** results only; exclude draft/unapproved marks |
| Fees & finance | Sec 10 (Fees & finance) | Authorized finance scope or verified guardian's own child balance/receipts |
| Transport | Sec 12 (Transport) | Assigned route/vehicle status only |
| Library | Sec 13 (Library) | Catalogue availability & own/permitted circulation |
| Reports | Sec 19 (Reports & analytics) | Aggregate reports inheriting source-record permissions |
| Admissions (conditional) | Sec 4 (Admissions) | **Blocked/disabled** until admissions status conflict is resolved |
| Hostel (conditional) | Sec 16 (Hostel) | **Disabled** until `hostelAvailable` is formally approved + facility isolation tested |
| **Excluded by default** | Sec 11 (Payroll), Sec 15 (Safety & Welfare), Sec 20 (Security/Audit internals) | **Deny by default** — never expose raw payroll, medical, counselling, or safeguarding narratives to LLM |

---

## 6. Missing Permissions, Database Structures, Security Controls & Tests

- **Missing RBAC Permissions (`PERMISSION_CATALOG_v1.0.md`):** No `ai.*` keys exist. Need at minimum: `ai.chat.use`, `ai.rag.read`, `ai.tools.readonly`, `ai.draft.create`, `ai.admin.config`, `ai.admin.usage.read`, `ai.knowledge.manage`, `ai.write.execute` (gated).
- **Missing Database Structures (`DATABASE_DESIGN_DOCUMENT_v1.0.md`):** Need `ai_conversations`, `ai_messages`, `ai_knowledge_sources`, `ai_knowledge_chunks` (with `pgvector` if approved), `ai_audit_events`, `ai_usage_quotas`, and `ai_feature_flags` — strictly isolated from authoritative ERP tables, with no direct LLM DB credentials.
- **Missing Security Controls:** Server-side LLM provider adapter, PII redaction/minimization layer, strict Zod tool-argument validation, indirect prompt-injection isolation, rate/token/cost circuit breakers, and global AI kill switch.
- **Missing Tests:** Unit, integration, contract, E2E, negative authorization (cross-student, cross-guardian, cross-class, cross-hostel), prompt-injection (direct & indirect), data-leakage, resilience, cost/quota, and accessibility tests.

---

## 7. RAG Source Inventory & Document Ownership Gaps

- **Candidate sources in `docs/`:** `SCHOOL_RULES_AND_REGULATIONS_PLAN.md`, `SCHOOL_RULES_AND_REGULATIONS_CHECKLIST.md`, `ANVIL_ERP_PROJECT_BASELINE.md`, and future user-facing help articles.
- **Ownership & approval gaps:** All current `docs/` files are engineering drafts (`Draft for review`) or demo baselines (`anvil-school-config.json`). **Zero** owner-approved school handbooks, fee policies, or public FAQs are signed off for RAG ingestion yet.

---

## 8. Provider / Model Decisions Still Open & Unresolved Risks

Open decisions from `ANVIL-AI-SPEC-001` Sec 16 (none closed yet):
- LLM provider/model selection, DPA/training opt-out, data residency/region, and retention policy.
- Embedding model and `pgvector` hosting compatibility.
- Data classification rules for what may be sent to external LLM providers (especially minors' data).
- Parent/student AI inclusion in initial release vs. staff-only pilot.
- Token budgets, concurrency limits, cost ceilings, and AI incident owner.

---

## 9. Traceability Proposal (`AI-01`..`AI-12` + `ANVIL-AI-SPEC-001`)

Proposed additions to `docs/08_IMPLEMENTATION_AND_EXECUTION/REQUIREMENTS_TRACEABILITY_MATRIX.md`:

| ID | Requirement Area | Source | Target Design / Implementation | Verification |
|---|---|---|---|---|
| `ANV-AI-001` | Feature flags & kill switch | PRD `AI-001`, Spec §4/§13 | Config/flags service + admin UI | Flag toggle & ERP fallback tests |
| `ANV-AI-002` | Server-side RBAC & scope inheritance | PRD `AI-002`/`AI-003`, Spec §6/§10 | Auth middleware + per-tool scope resolver | Negative IDOR/cross-role tests |
| `ANV-AI-003` | Approved-only RAG with citations | PRD `AI-011`, Spec §8 | Ingestion pipeline + metadata filter | Retrieval & prompt-injection tests |
| `ANV-AI-004` | Read-only live ERP tools & provenance | Spec §4.1, §7 | Allowlisted tool registry + Zod schemas | Contract, freshness & failure tests |
| `ANV-AI-005` | PII minimization & vendor governance | PRD `AI-009`, Spec §10.3 | Redaction layer + server-side adapter | Log/prompt leakage & secret scans |
| `ANV-AI-006` | Draft-only & human approval guardrails | PRD `AI-004`–`AI-006`, Spec §9 | Draft preview UI + write-disabled gate | Write-block & confirmation tests |
| `ANV-AI-007` | Privacy-aware audit, quotas & resilience | PRD `AI-007`/`AI-008`/`AI-010`, Spec §13 | Telemetry, rate/token limits, circuit breaker | Load, quota & outage tests |

---

## 10. Detailed `AI-01` Through `AI-10` Execution Plan

1. **AI-01 (Requirements & Traceability — Gate `AI-G1`):** Reconcile PRD `AI-001`–`AI-012` with `ANVIL-AI-SPEC-001`; update `REQUIREMENTS_TRACEABILITY_MATRIX.md`; close scope/role decisions.
2. **AI-02 (Architecture, Threat Model & Provider Evaluation — Gate `AI-G2`):** Produce AI ADRs, data-flow diagrams, threat model, and vendor DPA/residency/cost decision; amend API/RBAC/DB specs.
3. **AI-03 (UX & Role Experiences — Gate `AI-G3`):** Design persistent ERP AI drawer, contextual "Ask ANVIL AI", source/freshness cards, denied/error states, and WCAG 2.2 AA flows in Stitch.
4. **AI-04 (Backend Foundation — Gate `AI-G4`):** Implement Express AI module, provider adapter interface, feature flags, kill switch, rate/token quotas, and privacy-aware telemetry (requires Phases 9–11).
5. **AI-05 (Approved Knowledge & RAG — Gate `AI-G5`):** Build versioned ingestion, classification/audience/status filtering, citations, and prompt-injection defenses.
6. **AI-06 (Read-Only Live ERP Tools — Gate `AI-G6`):** Implement allowlisted read-only domain tools with independent server-side RBAC/record-scope checks and provenance metadata (requires Phase 13–14 domain APIs).
7. **AI-07 (Reporting & Human-Reviewed Drafts — Gate `AI-G7`):** Add grounded summaries and communication/lesson drafts with no autonomous sending or mutation.
8. **AI-08 (Controlled Write Assistance — Separate Approval Gate):** Preview, exact diff, explicit confirmation, re-authorization, optimistic concurrency, idempotency, and second-person approval routing.
9. **AI-09 (Security, Quality & UAT — Gate `AI-G8`):** Execute full test suite (negative auth, prompt injection, data leakage, resilience, cost, accessibility, synthetic-data UAT).
10. **AI-10 (Staged Production Rollout — Gate `AI-G9`):** Internal -> staff pilot -> role expansion -> optional parent/student release after separate privacy review.

---

## 11. Files Proposed for Modification (Pending Approval)

- **Documentation amendments (next step upon approval):**
  - `docs/08_IMPLEMENTATION_AND_EXECUTION/IMPLEMENTATION_STATUS.md` (reflect AI specification baseline & open gates)
  - `docs/08_IMPLEMENTATION_AND_EXECUTION/REQUIREMENTS_TRACEABILITY_MATRIX.md` (add `ANV-AI-001`..`007`)
  - `docs/05_SECURITY_AND_RBAC/ANVIL_INTERNATIONAL_SCHOOL_ERP_PERMISSION_CATALOG_v1.0.md` (add `ai.*` permission keys)
  - `docs/04_API/ANVIL_INTERNATIONAL_SCHOOL_ERP_API_ENDPOINT_CATALOG_v1.0.md` (add `/api/v1/ai/*` contracts)
  - `docs/03_DATABASE/ANVIL_INTERNATIONAL_SCHOOL_ERP_DATABASE_DESIGN_DOCUMENT_v1.0.md` (add AI metadata/RAG/audit tables)
- **Future application files (only after Phase 1+ & AI gates are approved):** `apps/api/src/modules/ai/*`, `apps/web/features/ai/*`, `packages/database/src/schema/ai.ts`, `tests/security/ai-*`.

---

## 12. Test & Acceptance Plan

Follows `ANVIL-AI-SPEC-001` §14: Unit, Integration, Contract, E2E, Negative Authorization, Direct/Indirect Prompt Injection, Data Leakage, Resilience/Circuit-Breaker, Performance/Load, Cost/Quota, Accessibility (WCAG 2.2 AA), and Synthetic-Data UAT. No phase may be marked `PASS` without captured command/test output.

---

## 13. Readiness Criteria Status

| Criterion | Status | Evidence / Reason |
|---|---|---|
| AI Product Direction & Spec Baseline | `PASS` | `ANVIL-AI-SPEC-001` & `v1.1` plan present and organized in `docs/` |
| Existing AI Requirements Inventoried | `PASS` | PRD `AI-001`–`AI-012`, `SAFE-013`, `SET-010`, `OD-017` verified |
| Core ERP Backend / Auth / RBAC Runtime | `BLOCKED` | No `apps/`, `packages/`, Express API, or PostgreSQL schema exists yet |
| AI Permissions, DB Tables & API Contracts | `FAIL` | Not yet added to Permission Catalog, DB Design, or API Endpoint Catalog |
| Provider, DPA & Data Classification Decisions | `BLOCKED` | Open in `ANVIL-AI-SPEC-001` §16; requires owner/legal decision |
| Approved RAG Knowledge Sources | `BLOCKED` | No owner-approved school policies/handbooks signed off for ingestion |
| Automated AI Security & Functional Tests | `BLOCKED` | No test runner or application codebase exists yet |
