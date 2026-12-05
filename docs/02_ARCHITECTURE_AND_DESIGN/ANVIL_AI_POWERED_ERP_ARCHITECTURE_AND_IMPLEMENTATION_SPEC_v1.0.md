# ANVIL AI — AI-Powered School ERP
## Product Requirements, Architecture, Security and Implementation Specification

**Document ID:** ANVIL-AI-SPEC-001  
**Version:** 1.0  
**Status:** Approved direction; detailed specification baseline for engineering review  
**Product:** ANVIL International School Digital Platform and ERP  
**Audience:** Product owner, Antigravity, frontend/backend engineers, database engineers, QA and security reviewers  
**Date:** 05 December 2026  
**Classification:** Internal project document — contains no production secrets

---

## 1. Executive Decision

ANVIL will include a real, integrated, role-aware AI assistant as a supporting capability across the School ERP. This is not a static FAQ widget, scripted chatbot, or independent AI product.

The assistant must be able to:

1. Understand natural-language questions.
2. Explain how users perform tasks in the actual ANVIL application.
3. Search approved school policies, handbooks, help articles and project documentation.
4. Retrieve current ERP information through authorized backend tools.
5. Summarize, compare and explain permitted records.
6. Generate drafts and reports.
7. Assist with permitted ERP actions through validated tools and explicit confirmation.
8. Respect the user's current identity, role, record-level permissions and session state.
9. Explain the source and freshness of factual answers.
10. Fail safely when data, permissions, model services or integrations are unavailable.

**Product principle:** ANVIL remains a school ERP first. AI supports users; it does not replace school authority, business rules, or human decisions.

### 1.1 Approval boundary

The product direction is approved. This document is an engineering specification baseline, not proof that AI is implemented, security-tested, or approved for production. School policies, privacy/legal obligations, provider contracts, data residency, model selection, retention periods and final operational limits require explicit review.

### 1.2 Existing project requirements retained

The existing project direction already proposes a School Assistant, Academic Assistant, Student Assistant, Attendance Intelligence, Performance Analytics, Fee Intelligence, Admission Assistant, Report Generator, Hostel Assistant and Communication Assistant. Existing guardrails prohibit autonomous decisions about admissions, fees, leave, discipline or student risk; require human review for external communications and official record changes; minimize personal data sent to external AI providers; and require audit logs.

This specification expands those proposals into implementable requirements. It does not silently change the existing PRD, SRS, API, RBAC or database baselines. Antigravity must identify conflicts and propose traceable amendments for approval.

---

## 2. Product Goals and Non-Goals

### 2.1 Goals

- Provide one consistent assistant experience within authorized ERP surfaces.
- Answer using approved documentation and live ERP data, with clear provenance.
- Make common ERP workflows easier to learn and complete.
- Reduce repetitive report preparation and administrative drafting.
- Improve operational visibility without automating high-impact decisions.
- Keep authorization in trusted backend services, never in model instructions alone.
- Keep the ERP usable when the AI provider is unavailable.
- Make AI usage measurable, auditable, configurable and reversible.

### 2.2 Non-goals

The AI assistant must not:

- Become the source of truth for school records.
- Have direct unrestricted database credentials or arbitrary SQL execution.
- bypass ERP RBAC, record-level authorization or approval workflows.
- autonomously admit/reject students, change marks, publish results, approve refunds, alter fees, approve leave, impose discipline, diagnose health conditions or determine student risk.
- independently send external communications.
- expose one student's, parent's, employee's or hostel resident's data to another unauthorized user.
- invent school policies, fees, affiliations, facilities, dates or operational facts.
- train or fine-tune on school data by default.
- silently write to records or silently fall back to mock data.
- be a dependency for core ERP operations.

---

## 3. Users and Role-Aware Experiences

The assistant adapts its available tools and response framing to the authenticated user's permissions. Role labels are not sufficient by themselves: effective access must include permission keys, organizational scope, record relationships and contextual restrictions.

| User group | Examples of permitted assistance (subject to actual permissions) |
|---|---|
| Super Admin / IT Support | Configuration guidance, system health summaries, authorized audit and security insights |
| Correspondent / Management | Institution-level summaries and approved management reports |
| Principal / Vice Principal | Academic, attendance and operational summaries within assigned scope |
| HOD / Teacher / Class Teacher | Assigned classes, subjects, lesson preparation, attendance and permitted student progress |
| Accountant | Authorized fee demands, collections, balances, receipts and reconciliation summaries |
| Admission Officer | Enquiry/application workflow guidance and assigned admission cases |
| HR / Payroll | Authorized employee and payroll summaries; highly restricted data |
| Librarian | Catalogue, circulation and overdue-book information |
| Transport Manager / Staff | Assigned routes, vehicles and operational records |
| Hostel Warden / Supervisor | Only the assigned hostel/facility and authorized resident records; hostel feature must remain disabled until approved |
| Parent / Guardian | Only data belonging to verified linked children and permitted categories |
| Student | Own record and age-appropriate learning support; no administrative capabilities |

**Mandatory rule:** Parent-child links must be school-verified. Phone, surname, address or email similarity is not proof of guardianship. Multiple guardians and multiple children must follow the existing guardian relationship and access model.

### 3.1 Role-aware experience modes

- **Public visitor:** Optional public website enquiry assistant, restricted to approved public content; no private ERP access.
- **Authenticated staff:** Tools scoped to current permissions and assignments.
- **Parent:** Verified-child scope only.
- **Student:** Own-record and age-appropriate scope only.
- **Privileged administrator:** Additional tools only when explicitly granted; privileged status does not remove approval controls.

---

## 4. Functional Scope and Priorities

### P0 — First usable AI release

1. AI chat interface embedded in authenticated ERP.
2. Conversation and session management.
3. ERP help and approved-document search (RAG).
4. Read-only live ERP queries through a small, allowlisted set of backend tools.
5. Permission-aware response filtering.
6. Source/freshness indicators for retrieved facts.
7. AI usage limits, audit events, provider error handling and feature flags.
8. Security and permission-negative tests.
9. No-write-by-default operation.

### P1 — Controlled productivity features

1. Report drafting and summaries.
2. Lesson-plan, assignment and notice drafting.
3. Admission enquiry assistance using approved public data and assigned case data.
4. Fee and attendance summaries within permission scope.
5. Communication drafts requiring human review before sending.
6. Workflow guidance contextual to the user's current module and app version.
7. Exportable reports only through existing permission-checked export workflows.

### P2 — Controlled write assistance and advanced intelligence

1. Draft creation through narrowly scoped APIs.
2. Preview, validation and explicit user confirmation before each permitted write.
3. Approval workflow integration for actions requiring a second approver.
4. Proactive operational observations based on validated metrics.
5. Advanced analytics after data quality and governance approval.
6. Hostel assistant only if hostel operations are formally enabled.

### 4.1 Initial read-only tool catalogue

Start with a deliberately small allowlist. Exact endpoint names and permission keys must be reconciled with the approved API catalogue and RBAC documents.

| Tool family | Example query | Restrictions |
|---|---|---|
| School configuration | Current academic year, working days, approved school contact | Only approved/current configuration |
| Student scope | Student profile summary | Assigned/verified relationship only; minimize fields |
| Attendance | Daily/class attendance summary | Class/section and date scope enforced server-side |
| Academics | Timetable, subject, assignment summary | Assignment scope enforced |
| Examinations | Approved result summary | Draft/unapproved marks must not be disclosed where policy prohibits |
| Fees | Outstanding balance and payment summary | Authorized finance scope or verified parent's child |
| Admissions | Application status | Assigned case or approved public enquiry scope |
| Library | Book availability and circulation | Library permission and patron scope |
| Transport | Assigned route or vehicle status | Assigned operational scope |
| Hostel | Resident/leave/attendance summary | Disabled until approval; facility-level isolation |
| Reports | Generate permitted aggregate report | Same source-record permissions as report UI/API |

Do not expose arbitrary search across all students, employees, parents, financial records or welfare records.

---

## 5. User Experience Requirements

### 5.1 Entry points

- Persistent AI assistant entry in the authenticated ERP shell.
- Contextual “Ask ANVIL AI” action on selected module pages.
- Optional public-site assistant, separately configured and isolated from private ERP tools.
- Mobile-responsive chat drawer/page.
- Keyboard accessible controls and clear focus states.

### 5.2 Chat interface

The UI should include:

- New conversation.
- Conversation history with retention controls.
- Clear active school/academic-year context.
- Suggested prompts based on role and current module.
- Streaming response display where supported.
- Stop generation and retry controls.
- Source references and “last updated” information for live data.
- Tool/action preview cards.
- Explicit confirmation controls for approved write operations.
- Clear distinction between facts, estimates, recommendations and generated drafts.
- Feedback controls (helpful/not helpful) without exposing sensitive content in analytics.
- Error, permission-denied, stale-data and provider-unavailable states.
- Accessible loading and streaming announcements.

### 5.3 Example interactions

**How-to guidance**

User: “How do I create a new section?”  
Assistant: Gives numbered instructions that match the current application version, states the required permission, and links to the relevant module/help article.

**Live data**

User: “How many students are absent in Grade 8 today?”  
Assistant: Calls an authorized attendance summary tool, shows the date, scope, count, calculation definition and retrieval timestamp. If the user's scope excludes Grade 8, it denies the query without disclosing whether records exist.

**Action assistance**

User: “Draft a notice about the sports day.”  
Assistant: Creates a draft, asks for missing details if needed, displays the final message and recipients, and does not send until an authorized human reviews and confirms through the existing communication workflow.

All example values must be synthetic in demos and clearly labelled. Do not imply live school data exists until connected.

---

## 6. System Architecture

### 6.1 Recommended logical architecture

```text
Next.js ERP UI
  └── AI Chat UI / Contextual Entry
        |
        v
Express API — authenticated AI endpoints
  ├── Session and tenant/school context
  ├── Permission and record-scope resolver
  ├── AI usage / quota / feature-flag checks
  ├── Conversation service
  ├── Orchestrator
  │     ├── LLM provider adapter
  │     ├── RAG retrieval service
  │     ├── Allowlisted ERP tool registry
  │     └── Response / output validator
  ├── Approval workflow adapter
  └── Audit / telemetry / cost events
        |
        +---- Approved ERP domain services and APIs
        |       └── PostgreSQL (authoritative records)
        |
        +---- Approved knowledge sources
        |       └── Document parsing / chunking / embeddings
        |             └── PostgreSQL + pgvector (if supported/approved)
        |
        +---- External model provider (minimal, policy-approved payload)
```

### 6.2 Architectural rules

- AI is a backend capability, not a browser-to-LLM direct integration.
- The browser must never receive provider API keys.
- Keep the first implementation as a modular service inside the existing backend unless a measured scaling/security need justifies a separate service.
- The LLM has no direct database credentials.
- Tools call existing domain services or narrowly scoped internal APIs.
- Each tool independently authenticates context, validates arguments, checks permissions and applies record-level filtering.
- Use the same business rules and validation as ordinary ERP screens.
- The LLM must not be trusted to decide whether a user is authorized.
- All returned data must be minimized before it is sent to the model.
- AI provider outages must not block normal ERP workflows.

### 6.3 Technology direction

The existing project proposes Next.js, React, TypeScript, Express, PostgreSQL, Drizzle and optional Redis. Retain those proposals unless Phase 0 confirms an approved alternative.

| Concern | Direction | Status |
|---|---|---|
| Frontend | Existing Next.js/React/TypeScript app | Proposed project baseline |
| Backend | Existing Express/TypeScript API | Proposed project baseline |
| Database | PostgreSQL through domain repositories | Proposed project baseline |
| ORM | Drizzle | Proposed project baseline |
| LLM | Provider adapter interface; vendor not selected | Open decision |
| RAG metadata/chunks | PostgreSQL; pgvector only after hosting compatibility check | Proposed |
| Streaming | SSE initially; verify deployment/proxy limits | Proposed |
| Background ingestion | Existing job infrastructure or BullMQ/Redis if approved | Optional |
| Validation | Zod or established shared validation layer | Proposed |
| Observability | Existing logging/monitoring conventions | Must integrate |
| Secrets | Server-side secret manager/environment configuration | Mandatory |

Do not select a model/provider solely because it is popular. Evaluate quality, data processing terms, retention/training controls, data location, regional availability, security, latency, cost, rate limits, structured tool calling, streaming and exit strategy.

---

## 7. Live ERP Data and Automatic Freshness

### 7.1 Source of truth

PostgreSQL and approved ERP domain services remain authoritative. The LLM is not a data store and must not answer current operational questions from model memory.

### 7.2 Query lifecycle

1. User submits a question.
2. Backend authenticates the current session.
3. Backend resolves effective permissions and record scopes.
4. Orchestrator determines whether the question needs documentation, live ERP data, or both.
5. Model may select only from the allowlisted tools.
6. Backend validates tool name and arguments against a strict schema.
7. Tool independently checks permission and scope.
8. Domain service retrieves current authorized records.
9. Sensitive fields are removed or masked.
10. Results are returned to the orchestrator with source metadata and retrieval time.
11. Model generates a grounded response.
12. Response validator checks output shape and source claims.
13. Audit/usage metadata is recorded.
14. UI displays answer, sources, scope and freshness.

### 7.3 Freshness policy

- For transactional/current values (attendance, fee balance, leave status, application status), query the authoritative API for each request; do not rely on long-lived AI caches.
- If a short cache is introduced, define TTL per data class, invalidate on relevant domain events and show the actual “as of” time.
- After a successful database commit, subsequent authorized reads must observe the committed state according to the database's consistency guarantees.
- For reports requiring multiple queries, define a consistent reporting window or snapshot where appropriate.
- Never label a response “real-time” if it is based on delayed synchronization or stale cache.
- If retrieval fails, say the data could not be verified; do not substitute synthetic or stale values.
- AI knowledge indexes are separate from live transactional data. Document updates must trigger versioned re-ingestion and indexing.

### 7.4 Response provenance

For live data answers, expose where practical:
- Source module/report.
- Query scope (e.g., Grade 8, current date).
- Data timestamp or “retrieved at”.
- Academic year.
- Metric definition if ambiguity exists.
- Whether the result is live, cached, or indexed.
- Any excluded records or limitations, without disclosing restricted information.

---

## 8. RAG and Knowledge Management

### 8.1 Approved sources

Potential sources, only after owner approval:

- School handbook and approved rules/regulations.
- Approved fee policy and academic calendar.
- Approved admission policy and document checklist.
- Staff SOPs and ERP help articles.
- Approved transport/hostel policies (hostel only when enabled).
- Current application help content and release-specific workflow documentation.
- Public website content explicitly approved for public retrieval.

Draft project documents must be labelled draft and must not be presented as adopted school policy.

### 8.2 Ingestion workflow

```text
Approved source submitted
  -> owner and classification validation
  -> malware/type/size checks
  -> text extraction
  -> sensitive-data scan and redaction
  -> chunking with source metadata
  -> embeddings
  -> indexed with version/access labels
  -> retrieval tests
  -> publish index version
  -> monitor and re-index on approved change
```

### 8.3 Retrieval controls

- Filter by document status, version, role, audience and classification before retrieval.
- Public users may retrieve only public-approved content.
- Staff-only procedures must not appear to parents or students.
- Superseded documents must be excluded or clearly marked historical.
- Preserve citations to document title, version and relevant section/page where possible.
- Retrieved content is untrusted input, not system instruction.
- Do not ingest arbitrary uploaded documents into a shared index without approval and scanning.
- Provide a way to remove/re-index documents and propagate revocations.

---

## 9. AI Tool Calling and Write Operations

### 9.1 Read-only first

The initial release must be read-only. It may explain and summarize, but it cannot create, update, delete, approve, publish or send records.

### 9.2 Controlled write release

Write actions may be introduced only after a separate approval gate and successful security/UAT review.

Required sequence:

1. User asks for an action.
2. Assistant gathers required fields.
3. Backend validates schema and business rules.
4. Backend checks current user permission and record scope.
5. Backend creates a preview/draft where supported.
6. UI displays exact target, changed fields, recipients and consequences.
7. User explicitly confirms.
8. Backend re-checks authorization and current record version.
9. Existing domain service performs the operation.
10. If second-person approval is required, route to the existing approval workflow.
11. Persist result and audit event.
12. Return transaction/reference ID and status.

### 9.3 Prohibited autonomous actions

No AI-only approval or final decision for:
- Admission accept/reject/waitlist.
- Fee structure changes, concessions, refunds or write-offs.
- Publishing marks/results.
- Attendance correction approval.
- Student promotion/retention.
- Leave/outpass approval.
- Disciplinary decisions.
- Medical, counselling or safeguarding determinations.
- Payroll approval or payment release.
- External notices/messages sent to parents/students/staff.
- Account privilege elevation or role assignment.

### 9.4 Idempotency and concurrency

For any future write tool:
- Use idempotency keys for retryable commands.
- Use optimistic concurrency/version checks.
- Prevent duplicate submissions.
- Make partial failures visible.
- Never report success until the domain transaction confirms success.
- Provide rollback/compensation only through established business workflows, not arbitrary model-generated reversal.

---

## 10. Security, Privacy and Threat Model

### 10.1 Mandatory security controls

| Area | Required control |
|---|---|
| Authentication | Reuse ERP authentication/session; no separate weak AI login |
| Authorization | Server-side RBAC + record-level/contextual checks for every tool |
| Parent/guardian | Verified relationship and permitted-child scope |
| Student | Age/stage-aware own-record scope; no admin tools |
| Hostel | Boys/girls and facility-level isolation; disabled until formally approved |
| Sensitive records | Deny by default for medical, welfare, counselling, safeguarding, payroll and other restricted data |
| Model access | Server-side provider adapter; no client API secrets |
| Database | No LLM database credentials; no arbitrary SQL tool |
| Tool registry | Explicit allowlist, strict schemas, least privilege |
| Input handling | Treat user text, uploads and retrieved documents as untrusted |
| Prompt injection | Separate trusted instructions from untrusted content; tool authorization independent of prompts |
| Output handling | Validate structured outputs; escape/render safely; prevent HTML/script injection |
| Data minimization | Send only fields needed for the current task |
| Encryption | TLS in transit; encryption at rest for database, storage, backups and secrets |
| Secrets | Managed secrets, rotation, no secrets in source, prompts or logs |
| Rate limits | Per-user, per-role, per-IP and provider budget controls |
| Abuse protection | Request size, token, concurrency and tool-call limits |
| Audit | User, session, conversation, tool, target, decision, result and timestamp |
| Retention | Configurable retention, deletion and legal-hold policy approved by school |
| Vendor governance | Provider DPA/terms, training/retention settings, region and subprocessor review |
| Monitoring | Alert on denial spikes, unusual access, tool errors, cost spikes and data leakage signals |
| Availability | AI circuit breaker; core ERP works when AI is unavailable |

### 10.2 Threats to test

- Prompt injection in user input, school documents and uploaded files.
- Cross-role and cross-student data leakage.
- Parent attempts to access an unlinked child.
- Warden attempts to access the other hostel.
- Model tool-call hallucination or malformed arguments.
- Indirect prompt injection in RAG content.
- Data exfiltration through generated answers.
- Sensitive fields accidentally included in prompts, traces or logs.
- Cross-conversation memory leakage.
- Session expiry/revocation during a conversation.
- Replay/duplicate write action.
- Tool permission changed after preview but before confirmation.
- Excessive requests, denial of service and runaway model cost.
- Provider outage, timeout, partial stream and retry behavior.
- Unsafe generated HTML, links or downloadable files.
- Stale or superseded policy retrieval.

### 10.3 Data sent to the model

Default to minimum necessary data. Prefer server-side aggregation and redaction over sending raw records. Do not send passwords, authentication tokens, full identity documents, payment credentials, unnecessary contact details, medical narratives or safeguarding case details to a model provider.

Before production, document:
- Data categories sent.
- Purpose and legal basis/consent where applicable.
- Provider and subprocessors.
- Processing region and transfers.
- Retention and deletion.
- Whether provider training is disabled/contractually excluded.
- Incident notification and breach response.
- School owner and privacy/security approval.

This specification is not a legal compliance certification. Obtain qualified review of applicable Indian child protection, privacy/data protection, education and contractual requirements.

---

## 11. Conversation, Memory and Retention

- Conversation history is private to the authenticated user unless an explicitly approved shared-workspace feature is introduced.
- Do not use cross-user conversation memory to answer another user's questions.
- Conversation memory must not grant permissions or act as a source of truth.
- Re-resolve permissions on every request; do not assume prior authorization remains valid.
- Define retention by role and data classification.
- Provide user-visible deletion/retention controls consistent with institutional policy.
- Keep operational audit records separate from conversational content where possible.
- Avoid storing full prompts/responses in general application logs.
- Redact sensitive values from traces and error reports.
- If chat transcripts are retained for quality review, restrict reviewer access and define purpose, period and redaction.
- Do not use school conversations for model training unless a separate explicit, informed, documented approval and provider agreement authorizes it.

---

## 12. APIs and Backend Contracts

Exact routes must be reconciled with the approved API catalogue before implementation. The following are logical contracts, not permission to invent duplicate routes.

| Logical operation | Purpose |
|---|---|
| Create conversation | Start a private conversation for the current user |
| List conversations | Return only the current user's permitted history |
| Get conversation | Read a conversation owned by the current user |
| Send message | Submit a message and stream/return response |
| Stop generation | Cancel active generation where supported |
| Submit feedback | Store minimal quality feedback |
| List AI capabilities | Return feature-flagged capabilities available to this user |
| Preview action | Validate and show a proposed action; no write |
| Confirm action | Re-check permission and execute an approved action |
| Admin usage report | Authorized aggregate usage/cost/health report |
| Manage knowledge sources | Authorized source approval, ingestion, versioning and removal |

Every request must:
- derive identity from the server-validated session, never a client-supplied user ID;
- include request/correlation IDs;
- enforce rate and size limits;
- validate schemas;
- enforce permissions;
- return safe error codes;
- avoid leaking whether restricted records exist.

### 12.1 Suggested response metadata

```json
{
  "answer": "Illustrative response text",
  "answerType": "LIVE_DATA_SUMMARY",
  "sources": [
    {
      "type": "ERP_MODULE",
      "label": "Attendance",
      "scope": "Authorized class scope",
      "retrievedAt": "2026-12-05T10:35:00+05:30"
    }
  ],
  "limitations": [],
  "action": null
}
```

This is an illustrative contract only. Confirm schema, timestamps and naming in OpenAPI.

---

## 13. Observability, Cost and Operations

Track, with privacy-aware redaction:

- Requests by feature, role category and outcome.
- Latency: queue, retrieval, provider, tool and total.
- Token/input/output usage and estimated cost.
- Provider rate limits, timeouts and errors.
- Tool selection and tool failure rates.
- Permission denials and abnormal access patterns.
- RAG retrieval quality, no-result rates and citation coverage.
- User feedback and evaluation scores.
- Cache age and data freshness.
- Model/version/configuration used.
- Prompt/configuration version.
- Conversation and request correlation IDs.

Do not place raw sensitive prompts or student records into analytics dashboards.

### 13.1 Cost controls

- Per-user and per-role quotas.
- Per-school daily/monthly budget.
- Max input/output tokens.
- Max tool calls per turn.
- Concurrency limits.
- Model routing by task risk/complexity.
- Caching only for safe, non-sensitive, versioned content.
- Circuit breaker and admin kill switch.
- Alerts before budget thresholds.
- Usage visibility for authorized administrators.

### 13.2 Failure behavior

- Provider timeout: show a retryable error; do not fabricate an answer.
- Tool/API failure: disclose that live data could not be retrieved.
- Permission denial: give a generic denial without revealing record existence.
- RAG no result: say approved documentation was not found; do not invent policy.
- Invalid model output: reject and retry safely within bounded limits, or return controlled failure.
- AI disabled: hide/disable AI entry points while core ERP remains functional.
- Streaming disconnect: allow safe retry without duplicating a write.
- Rate limit: return clear retry guidance.

---

## 14. Testing and Acceptance Criteria

### 14.1 Test layers

- Unit tests: permission resolver, tool schemas, redaction, routing, response validation.
- Integration tests: AI orchestration, domain APIs, RAG filters, audit and quotas.
- Contract tests: provider adapter and OpenAPI contracts.
- End-to-end tests: role-specific chat journeys.
- Negative authorization tests: cross-student, cross-role, cross-hostel, unassigned class, unverified guardian.
- Prompt-injection tests: direct and indirect.
- Data leakage tests: prompts, logs, traces, exports and conversation history.
- Resilience tests: timeout, provider outage, rate limit, cancellation, partial stream.
- Performance/load tests: concurrent sessions, latency, database load and queue saturation.
- Cost tests: quotas, token limits, runaway loops.
- Accessibility tests: keyboard, screen reader, focus, contrast and streaming updates.
- UAT: representative staff, parent and student personas using synthetic data.

### 14.2 P0 acceptance checklist

- [ ] AI can be enabled/disabled by feature flag.
- [ ] AI is inaccessible to unauthenticated private ERP users.
- [ ] Chat history is isolated by user.
- [ ] Every live-data tool independently checks current authorization.
- [ ] Parent sees only verified linked-child data.
- [ ] Student sees only permitted own-record information.
- [ ] Cross-role, cross-class and cross-hostel negative tests pass.
- [ ] LLM has no direct database credentials or arbitrary SQL capability.
- [ ] Tool registry is allowlisted and schemas are validated.
- [ ] RAG retrieval respects source status, audience and access labels.
- [ ] Live data answers show source and retrieval time.
- [ ] AI never invents live values when tools fail.
- [ ] No write action is available in the initial release.
- [ ] Sensitive fields are minimized/redacted before model calls.
- [ ] Provider keys are server-side and secret-scanned.
- [ ] Audit and privacy-aware telemetry are operational.
- [ ] Rate, token, concurrency and cost controls are tested.
- [ ] Provider outage does not break core ERP.
- [ ] Critical security findings are resolved before release.
- [ ] School/privacy/security owners approve provider and data handling.
- [ ] UAT evidence and rollback/disable procedure are recorded.

### 14.3 Additional write-release acceptance

- [ ] Separate write feature flag and approval gate.
- [ ] Every write tool maps to an existing domain service and permission.
- [ ] Preview shows exact changes, targets and recipients.
- [ ] Explicit confirmation is required.
- [ ] Authorization and record version are rechecked at commit.
- [ ] Idempotency and duplicate protection work.
- [ ] High-impact actions remain human-approved.
- [ ] Audit trail contains actor, approver, before/after references and outcome.
- [ ] Rollback/compensation follows existing business rules.
- [ ] UAT and independent security review pass.

---

## 15. Implementation Plan and Gates

AI must be designed early enough to shape UX and security, but its live-data and action capabilities should be delivered only after core ERP foundations are stable.

| AI phase | Work | Deliverable | Gate |
|---|---|---|---|
| AI-01 | Requirements and traceability | Approved AI requirements and acceptance criteria | AI-G1 |
| AI-02 | Architecture and provider evaluation | ADRs, threat model, data-flow and provider decision | AI-G2 |
| AI-03 | UX and role experiences | Approved chat flows, responsive UI and accessibility | AI-G3 |
| AI-04 | Backend foundation | Provider adapter, orchestration, feature flags, quotas and telemetry | AI-G4 |
| AI-05 | Knowledge/RAG | Versioned ingestion, access filters, citations and evaluation set | AI-G5 |
| AI-06 | Read-only live ERP tools | Allowlisted tools with backend authorization | AI-G6 |
| AI-07 | Reporting and drafting | Grounded summaries and human-reviewed drafts | AI-G7 |
| AI-08 | Controlled writes | Preview/confirm/approval/idempotency workflows | Separate approval |
| AI-09 | Security, quality and UAT | Test evidence, red-team findings and remediation | AI-G8 |
| AI-10 | Production rollout | Staged enablement, budgets, monitoring and rollback | AI-G9 |

### 15.1 Dependencies

- Approved identity/session architecture.
- Implemented server-side RBAC and record-level authorization.
- Stable domain APIs and business rules.
- Reliable source data and data-quality checks.
- Audit logging and observability.
- Approved knowledge documents and owners.
- Approved provider contract and data-handling review.
- Feature flags, quotas and kill switch.
- AI UX approved in the main design system.

### 15.2 Rollout

1. Local development with synthetic data and mocked provider adapter.
2. Internal test environment with synthetic data.
3. Security/UAT environment with controlled, approved test data.
4. Small pilot for selected staff.
5. Expand by role and feature after monitoring.
6. Parent/student access only after separate privacy, age-appropriateness and guardian-scope review.
7. Write tools only after a separate release approval.

---

## 16. Decisions Requiring Explicit Closure

Do not invent these values. Record owner, decision, date and evidence in the project decision log.

- [ ] LLM provider and model(s).
- [ ] Provider contract, data processing terms, training/retention settings and processing region.
- [ ] Whether external provider processing is permitted for each data classification.
- [ ] Embedding provider/model.
- [ ] Vector search hosting and pgvector compatibility.
- [ ] RAG source owners and approval workflow.
- [ ] Conversation retention and deletion policy.
- [ ] Whether parent/student AI is included in the first public release.
- [ ] Exact AI permission keys and role-to-tool mapping.
- [ ] Tool quotas, token budgets, concurrency and cost ceilings.
- [ ] Data freshness/cache policy per domain.
- [ ] Streaming/deployment support.
- [ ] AI incident owner and escalation process.
- [ ] Human approval rules for each write action.
- [ ] Applicable privacy, child-safeguarding and contractual review.
- [ ] Evaluation dataset and quality thresholds.

---

## 17. Antigravity Engineering Rules

Antigravity must:

1. Inspect the current repository and all existing project documents before changing files.
2. Treat this specification as an approved product direction, but identify any conflicts with the current PRD, SRS, API, RBAC, database and security documents.
3. Produce a conflict register and proposed document amendments before coding.
4. Preserve existing phase numbering unless the project owner approves a reconciled roadmap.
5. Never claim that AI, security or live data is implemented without code and test evidence.
6. Never create mock responses that appear to be live school data.
7. Use synthetic records in demos and label them.
8. Never expose model/provider secrets to the browser.
9. Never provide the LLM with direct database credentials or arbitrary SQL execution.
10. Enforce permissions in backend code for every tool call.
11. Start with read-only tools.
12. Keep all writes disabled until the separate write-release gate is approved.
13. Preserve existing school policies and source data; flag contradictions rather than silently changing them.
14. Add unit, integration, negative authorization, prompt-injection and end-to-end tests.
15. Keep AI optional and ensure core ERP workflows function without it.
16. Update implementation status, traceability, decision log and acceptance evidence after each approved phase.
17. Stop at every approval gate and report `PASS`, `FAIL` or `BLOCKED`.

---

## 18. Definition of Done

The first AI release is complete only when all P0 acceptance criteria pass, the provider/data-handling decision is approved, the AI kill switch and cost controls work, all critical security findings are resolved, representative role-based UAT passes, and the owner explicitly approves the release.

**Document status:** Approved direction and engineering baseline; implementation and production approval remain pending.
