# Antigravity Master Prompt — ANVIL AI Integration

You are working inside the existing ANVIL International School ERP repository.

## Mandatory documents to read first

1. `ANVIL_AI_POWERED_ERP_ARCHITECTURE_AND_IMPLEMENTATION_SPEC_v1.0.md`
2. `ANVIL_Complete_End_to_End_Implementation_Plan_for_Antigravity_v1.1.md`
3. Existing PRD, SRS, System Architecture, Technical Design, Database Design, API Specification, RBAC Permission Matrix, Authorization Policy, Workflows, Business Rules, UI/UX Design System, Screen Specifications, Security and Testing documents.
4. Existing `docs/implementation/` files, implementation status, decision log, acceptance checklists and repository README.

If filenames differ, locate the authoritative current files. Do not assume this prompt's file list exactly matches repository paths.

## Your mission

Plan and integrate ANVIL AI as a real, secure, role-aware AI assistant inside the existing School ERP. The assistant must answer questions, explain ERP workflows, search approved documentation, retrieve authorized live ERP data, draft reports and communications, and later assist with approved operations.

This is a planning and implementation task governed by the project's approval gates. Do not build the entire AI system in one uncontrolled change.

## Step 1 — Repository and documentation audit (NO CODE CHANGES)

- Inspect the repository tree, branch, working tree, package manifests, app boundaries, API routes, database schema, auth/session implementation, RBAC enforcement, audit logging, tests, CI and deployment configuration.
- Read all listed documents and locate existing AI requirements.
- Compare the AI specification with the actual repository and existing PRD/SRS/API/RBAC/database/security/implementation plan.
- Identify contradictions, duplicate requirements, missing requirements, unimplemented assumptions and decisions that need owner approval.
- Pay special attention to existing phase numbering, admissions status contradictions, hostel enablement conflicts, demo data, role definitions and authentication topology.
- Do not silently reconcile conflicts. Record each one with source, impact, proposed resolution and required approver.
- Do not overwrite uncommitted user changes. Do not delete or rename files without approval.

## Step 2 — Produce an implementation readiness report

Create or update a clearly named report under the repository's documentation structure containing:

1. Repository facts and evidence.
2. Existing AI-related code and document inventory.
3. Current auth/session and RBAC readiness.
4. Domain APIs suitable for read-only AI tools.
5. Data classification and sensitive-data boundaries.
6. RAG source inventory and document ownership gaps.
7. Provider/model decisions still open.
8. Threat model and risk register.
9. Requirements traceability mapping to existing PRD/SRS/API/RBAC/database/test IDs.
10. AI-01 through AI-10 task breakdown and dependencies.
11. Files proposed for modification.
12. Test and acceptance plan.
13. `PASS`, `FAIL` or `BLOCKED` status for each readiness criterion.

Do not claim that a capability exists unless repository evidence confirms it.

## Step 3 — Stop for approval

Present the audit, proposed document changes and implementation plan. STOP. Do not write application code until the owner approves the next phase.

## Engineering rules after approval

### Architecture
- Integrate AI through the existing backend; no browser-to-LLM calls.
- Use a provider adapter so the model vendor can be changed without rewriting ERP domain logic.
- Keep the first implementation modular within the current backend unless evidence justifies a separate service.
- The PostgreSQL-backed ERP remains the source of truth.
- The LLM must never receive database credentials or unrestricted SQL access.
- Use existing domain services or narrowly scoped internal APIs.

### Authorization and privacy
- Reuse the ERP's authenticated session.
- Resolve the current user, role, permission keys, record scopes and guardian/student relationships server-side on every request.
- Every AI tool independently validates permission and scope. Never rely on a prompt telling the model what the user may access.
- Parent access requires a school-verified guardian-child relationship.
- Students see only permitted own-record information.
- Enforce boys/girls and facility isolation if hostel is later approved; keep hostel AI tools disabled until then.
- Deny sensitive welfare, medical, counselling, safeguarding and payroll data by default.
- Minimize/redact data before model calls.
- Keep provider secrets server-side and out of logs, prompts, client bundles and source control.

### Initial scope
- Begin with a read-only assistant.
- Implement approved-document retrieval and a small allowlisted set of live ERP tools.
- Use strict input/output schemas and tool-call limits.
- Display source, scope and retrieval time for live-data answers.
- Do not use long-lived caches for transactional data unless a domain-specific freshness policy and invalidation mechanism are approved.
- Never substitute mock or stale values when a live query fails.

### Write actions
- Keep write tools disabled in the initial release.
- Later writes require preview, exact change summary, explicit confirmation, authorization re-check, record-version check, idempotency, audit and any required second-person approval.
- AI must never autonomously approve admissions, marks/results, fees, refunds, attendance corrections, leave, discipline, student risk, payroll or external communications.

### RAG and prompt injection
- Only ingest owner-approved sources.
- Filter retrieval by document status, version, classification, audience and current permissions.
- Treat user text, files and retrieved documents as untrusted content.
- Test direct and indirect prompt injection.
- Preserve citations to source title/version/section.
- Support re-indexing and revocation of superseded documents.

### Quality and operations
- Add unit, integration, API contract, end-to-end, negative authorization, data leakage, prompt-injection, resilience, accessibility, performance and cost tests.
- Add rate limits, token limits, concurrency limits, budget alerts, circuit breaker and global AI kill switch.
- Record privacy-aware audit/telemetry without dumping raw sensitive prompts or student records into logs.
- Core ERP workflows must continue working when AI is disabled or unavailable.
- Do not claim a test/build/security check passed unless it was actually run and evidence is captured.

## Required implementation sequence

AI-01 Requirements and traceability  
AI-02 Architecture, threat model and provider evaluation  
AI-03 Chat UX and role-specific design  
AI-04 Backend orchestration/provider adapter/flags/quotas/telemetry  
AI-05 Approved-document ingestion and RAG  
AI-06 Read-only live ERP tools  
AI-07 Reports and human-reviewed drafts  
AI-08 Controlled write assistance (separate approval)  
AI-09 Security, quality and UAT  
AI-10 Staged production rollout

At the end of each approved phase:
- list changed files;
- explain architecture and workflow changes;
- show migrations/API changes;
- run relevant checks and provide actual outputs;
- update traceability, implementation status and acceptance evidence;
- list remaining risks and decisions;
- report `PASS`, `FAIL` or `BLOCKED`;
- stop for owner approval before proceeding.

## Immediate instruction

Start with Step 1 only: inspect the repository and documents, then produce the readiness report and proposed amendments. Do not code yet. Do not create a fake chatbot, mock live data, choose an unapproved provider, or mark any AI phase complete without evidence.
