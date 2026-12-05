# ANVIL International School ERP
# Technical Implementation Blueprint
**Version:** 1.0  
**Status:** Draft for Review — Not Approved for Production  
**Document Type:** Backend, Database, Integration & AI Technical Specification  
**Prepared:** 05 December 2026

---

## 1. Document Purpose

This document defines the proposed implementation blueprint for the ANVIL International School ERP across four connected technical areas:

1. Backend architecture and implementation
2. Database implementation and data access
3. Application connectivity and external integrations
4. Optional AI capabilities and their security boundaries

It translates the previously discussed product, architecture, database, API, RBAC, workflow and UI/UX documentation into an implementation-oriented technical plan.

This document is a **technical baseline for review**, not authorization to deploy or activate every listed capability. Existing documents remain the source of detailed requirements:

- Product Requirements Document (PRD)
- Software Requirements Specification (SRS)
- System Architecture Document (SAD)
- Technical Design Document (TDD)
- Database Design Document, ER diagrams and Data Dictionary
- API Specification, Endpoint Catalogue, Error Codes and OpenAPI Guide
- RBAC Permission Matrix, Role Definitions, Permission Catalogue and Authorization Policy
- User Workflows, Business Rules, State Transitions and Workflow Role/Notification Matrix
- UI/UX Design System and Phase 12 Screen-by-screen UI/UX Specification

Where an implementation choice is not yet approved, it is marked **PENDING DECISION**.

---

## 2. Approved-by-User Technical Baseline

The user has confirmed the following proposed stack as the baseline for the next technical documents. Confirmation of this baseline does not mean every library, hosting provider or operational setting is production-approved.

| Layer | Proposed technology | Purpose |
|---|---|---|
| Frontend | Next.js 16, React 19, TypeScript | Public website and ERP interface |
| Styling | Tailwind CSS v4, shadcn/ui | Design system and UI components |
| Backend | Node.js LTS, Express 5, TypeScript | REST API and business logic |
| Database | PostgreSQL | Primary relational data store |
| Database hosting | Neon | Managed PostgreSQL hosting |
| ORM / migrations | Drizzle ORM and Drizzle Kit | Typed data access and schema migrations |
| Monorepo | pnpm workspaces + Turborepo | Shared packages and coordinated builds |
| API contract | REST, JSON, OpenAPI | Frontend/backend contract |
| Unit/integration tests | Vitest, Supertest | Backend and shared-package tests |
| Browser tests | Playwright | End-to-end workflows |
| Load tests | k6 | Performance and capacity tests |
| Security testing | Semgrep, OWASP ZAP | Static and dynamic security checks |
| Logging | Pino | Structured application logs |
| Error monitoring | Sentry | Error tracking |
| Observability | OpenTelemetry | Traces and metrics |
| Containers | Docker | Reproducible local services and builds |
| CI/CD | GitHub Actions | Automated validation and deployment workflow |
| Frontend hosting | Vercel (proposed) | Next.js hosting |
| Backend hosting | Render (proposed) | Express API hosting |

### 2.1 Decisions still pending

| Decision | Current position | Required action |
|---|---|---|
| Authentication library | Not selected | Evaluate session/auth options and approve one |
| Session topology | Not finalized | Decide cookie/session storage and cross-origin strategy |
| Redis | Optional | Add only if rate limits, jobs or caching require it |
| Background jobs | Not finalized | Decide queue and worker deployment when workflows require it |
| Private file storage | Not selected | Choose secure object storage for student/staff documents |
| Email provider | Not selected | Select provider and verify domain |
| SMS provider | Not selected | Select provider and consent/compliance approach |
| Payment gateway | Not selected | Select provider, webhook and reconciliation rules |
| AI model/provider | Not selected | Evaluate privacy, cost, quality and regional availability |
| Vector/RAG storage | Not selected | Decide only after knowledge-search requirements are approved |
| Search engine | PostgreSQL search initially considered | Add Meilisearch or another service only if justified |
| Multi-tenancy | Single-school initial scope proposed | Confirm whether this must support multiple schools |
| Accounting policy | Requires school review | Approve ledger, refunds, deposits, receipts and reconciliation |
| Data retention | Requires policy review | Define retention, archival and deletion rules |

---

## 3. High-Level System Architecture

```mermaid
flowchart TB
    U[Students, Parents, Staff, Administrators]
    WEB[Next.js 16 Web Application]
    API[Express 5 REST API]
    AUTH[Authentication and Session Layer]
    AUTHZ[Authorization: RBAC + Record Scope]
    DOMAIN[Modular Business Services]
    DB[(PostgreSQL / Neon)]
    FILES[Private Object Storage]
    JOBS[Background Job Worker]
    REDIS[(Optional Redis)]
    MSG[Email / SMS Providers]
    PAY[Payment Gateway]
    AI[Optional AI Orchestrator]
    LLM[Approved AI Model Provider]
    KNOW[Approved School Knowledge Sources]

    U --> WEB
    WEB --> API
    API --> AUTH
    AUTH --> AUTHZ
    AUTHZ --> DOMAIN
    DOMAIN --> DB
    DOMAIN --> FILES
    DOMAIN --> JOBS
    JOBS --> MSG
    DOMAIN --> PAY
    JOBS --> REDIS
    DOMAIN --> AI
    AI --> LLM
    AI --> KNOW
```

### 3.1 Architectural style

Use a **modular monolith** for the initial release:

- One backend application and deployment.
- Clear domain modules with explicit ownership.
- Shared database with controlled module boundaries.
- Internal service interfaces rather than direct cross-module table access.
- Separate worker process only when asynchronous workloads justify it.
- No microservices at the beginning.

This reduces deployment and debugging complexity while preserving a path to extract services later if scale or organizational needs require it.

### 3.2 Core architectural rules

1. The browser never connects directly to PostgreSQL.
2. All business operations go through the backend API.
3. The backend is the authority for authentication, authorization and business rules.
4. Frontend route hiding is not a security control.
5. Every record read or mutation must enforce the caller's permitted scope.
6. Sensitive actions must be audited.
7. External provider failures must not silently corrupt internal business state.
8. AI output is untrusted input and must not bypass authorization or approval workflows.

---

## 4. Monorepo Structure

Proposed repository structure:

```text
anvil-school-erp/
├── apps/
│   ├── web/                    # Next.js public website and ERP
│   ├── api/                    # Express REST API
│   └── worker/                 # Optional background worker
│
├── packages/
│   ├── config/                 # Shared lint, TypeScript and tooling config
│   ├── contracts/              # API schemas and shared DTO contracts
│   ├── validation/             # Shared Zod schemas where appropriate
│   ├── permissions/            # Permission identifiers and policy types
│   ├── ui/                     # Shared UI components
│   └── utils/                  # Safe, domain-neutral utilities
│
├── database/
│   ├── schema/                 # Drizzle schema definitions
│   ├── migrations/             # Versioned SQL migrations
│   ├── seeds/                  # Development/demo seed data
│   └── scripts/                # Database utility scripts
│
├── docs/
│   ├── architecture/
│   ├── api/
│   ├── database/
│   ├── security/
│   └── operations/
│
├── tests/
│   ├── e2e/
│   ├── performance/
│   └── security/
│
├── .github/workflows/
├── docker-compose.yml
├── pnpm-workspace.yaml
├── turbo.json
├── package.json
└── README.md
```

### 4.1 Package boundaries

- `apps/web` owns presentation, navigation, client-side form state and API consumption.
- `apps/api` owns authentication integration, authorization, business rules and persistence orchestration.
- `apps/worker` owns retryable asynchronous tasks; it must call domain services or approved job handlers rather than duplicating business rules.
- `packages/contracts` contains stable request/response contracts, not database models.
- `packages/permissions` contains permission identifiers and shared policy types; server-side policy evaluation remains authoritative.
- `database` owns schema, migrations and controlled seed scripts.

Do not import backend database code into the frontend.

---

## 5. Backend Implementation Specification

### 5.1 Backend responsibilities

The Express API is responsible for:

- Authentication integration and session validation.
- Authorization and record-level access checks.
- Input validation and normalization.
- Business rules and state transitions.
- Database transactions.
- File-upload authorization and metadata.
- Payment, email and SMS provider integration.
- Audit events.
- Notification and background-job scheduling.
- API error formatting and request tracing.
- AI request authorization and response validation, if AI is enabled.

### 5.2 Proposed backend module boundaries

| Module | Main responsibilities | Important controls |
|---|---|---|
| Identity & Access | Users, accounts, sessions, roles, permissions | Deny by default, MFA decision pending |
| Institution | School profile, academic year, configuration | Restricted configuration permissions |
| Admissions | Enquiries, applications, review, offers | Admissions disabled until enabled |
| Students | Student profiles, enrollment, status, history | Record and academic-year scope |
| Guardians | Parent/guardian relationships and verification | School-verified relationship |
| Academics | Grades, sections, subjects, academic structure | Assignment and academic-year scope |
| Attendance | Daily/period attendance, corrections | Correction approval and audit |
| Examinations | Exams, marks, grading and results | Result approval and publication controls |
| Fees & Accounts | Fee plans, invoices, payments, refunds | Financial separation of duties |
| Staff & HR | Staff profiles, employment and payroll | Sensitive HR/payroll permissions |
| Transport | Routes, stops, vehicles and assignments | Student/guardian scope |
| Library | Catalogue, circulation and fines | Borrower and librarian scope |
| Hostel | Facilities, beds, wardens, leave and mess | Feature-gated, facility-separated access |
| Communication | Announcements, messages and templates | Audience and consent checks |
| Welfare & Safety | Incidents, counselling and medical records | Highly restricted case-level access |
| Inventory & Facilities | Assets, stock and maintenance | Department/facility scope |
| Visitors & Reception | Visitor registration and approvals | Purpose limitation and retention |
| Reports | Operational and academic reporting | Field-level and row-level authorization |
| Audit | Security and business audit events | Append-only access pattern |
| AI Gateway | AI policies, retrieval and tool mediation | Same authorization as source action |

### 5.3 Recommended module folder pattern

```text
apps/api/src/
├── app.ts
├── server.ts
├── config/
├── middleware/
│   ├── authenticate.ts
│   ├── authorize.ts
│   ├── validate-request.ts
│   ├── request-id.ts
│   ├── rate-limit.ts
│   └── error-handler.ts
├── modules/
│   ├── identity/
│   │   ├── identity.routes.ts
│   │   ├── identity.controller.ts
│   │   ├── identity.service.ts
│   │   ├── identity.repository.ts
│   │   ├── identity.schema.ts
│   │   └── identity.policy.ts
│   ├── students/
│   ├── guardians/
│   ├── admissions/
│   ├── academics/
│   ├── attendance/
│   ├── examinations/
│   ├── finance/
│   ├── hostel/
│   └── ...
├── integrations/
│   ├── email/
│   ├── sms/
│   ├── payments/
│   ├── storage/
│   └── ai/
├── shared/
│   ├── database/
│   ├── errors/
│   ├── logging/
│   ├── security/
│   └── types/
└── tests/
```

Each module should expose a narrow service interface. Controllers should remain thin and should not contain SQL or complex business logic.

### 5.4 Request lifecycle

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Express Router
    participant V as Validation
    participant A as Authentication
    participant Z as Authorization
    participant S as Domain Service
    participant D as Database
    B->>R: HTTP request
    R->>V: Validate schema and parameters
    V->>A: Continue with validated input
    A->>Z: Attach verified identity and session
    Z->>Z: Check permission and record scope
    Z->>S: Authorized command/query
    S->>D: Execute repository operation
    D-->>S: Result
    S-->>B: Standard API response
```

The implementation order of middleware must be consistent and tested. Public routes may omit authentication only when explicitly declared public and reviewed.

### 5.5 Controller, service and repository responsibilities

| Layer | Responsibilities | Must not do |
|---|---|---|
| Route | URL, HTTP method, middleware composition | Business logic |
| Controller | Translate HTTP request/response | Direct SQL or permission shortcuts |
| Validation | Parse and validate untrusted input | Trust TypeScript types alone |
| Policy | Evaluate permission and resource scope | Rely on UI visibility |
| Service | Business rules, orchestration, transactions | Handle raw HTTP details |
| Repository | Database queries and persistence | Decide user authorization |
| Integration adapter | Provider-specific API calls | Expose provider secrets to clients |

### 5.6 API conventions

- Base path: `/api/v1`.
- Content type: `application/json`, except approved upload endpoints.
- Use plural resource names and consistent nouns.
- Use pagination for list endpoints.
- Validate path parameters, query parameters and request bodies.
- Use stable error codes from the API Error Codes document.
- Use ISO 8601 timestamps in API payloads; display formatting follows school settings.
- Represent money using integer minor units or an explicitly agreed decimal strategy. **PENDING FINANCE DECISION**; never use floating-point arithmetic for money.
- Use idempotency keys for payment creation and other retry-sensitive operations.
- Use optimistic concurrency/version checks for sensitive updates where needed.
- Generate request/correlation IDs and include them in logs and error responses.
- Do not expose stack traces, SQL errors, secrets or internal provider payloads to clients.

### 5.7 Standard response envelope (proposed)

Success:

```json
{
  "success": true,
  "data": {},
  "meta": {
    "requestId": "req_example",
    "timestamp": "2026-12-05T10:00:00+05:30"
  }
}
```

Error:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request could not be processed.",
    "details": []
  },
  "meta": {
    "requestId": "req_example",
    "timestamp": "2026-12-05T10:00:00+05:30"
  }
}
```

These are proposed shapes and must be reconciled with the existing API Specification before implementation.

---

## 6. Database Implementation Specification

### 6.1 Database principles

- PostgreSQL is the system of record.
- Neon is the proposed managed hosting provider.
- Drizzle ORM/Kit is the proposed typed data access and migration tool.
- UUIDs are proposed for internal identifiers.
- Use foreign keys, unique constraints, check constraints and indexes.
- Keep business state transitions explicit.
- Preserve academic history; do not overwrite prior-year records during promotion.
- Keep financial transactions auditable and traceable.
- Restrict access to sensitive welfare, medical, HR and payroll data.
- Do not expose database credentials to the browser.
- Do not use production data as development seed data.

### 6.2 Logical database domains

| Domain | Example entities / records |
|---|---|
| Institution | institution, school_settings, academic_year |
| Identity | users, accounts, sessions, role_assignments |
| Authorization | roles, permissions, role_permissions, scoped_assignments |
| Student | students, student_admissions, enrollments, student_status_history |
| Guardian | guardians, student_guardians, relationship_verifications, pickup_authorizations |
| Academics | grades, sections, subjects, class_subjects, teacher_assignments |
| Attendance | attendance_sessions, attendance_records, attendance_corrections |
| Examinations | exams, exam_subjects, marks, grading_scales, result_publications |
| Finance | fee_heads, fee_plans, invoices, invoice_items, payments, allocations, refunds, deposits |
| HR | staff, employment_records, payroll_runs, payslips |
| Transport | vehicles, routes, stops, route_assignments |
| Library | books, copies, loans, returns, fines |
| Hostel | facilities, rooms, beds, allocations, leave_requests, visitor_logs |
| Communication | announcements, messages, templates, delivery_attempts |
| Welfare | cases, incidents, medical_events, access_grants |
| Operations | inventory_items, stock_movements, assets, maintenance_requests |
| Audit | audit_events, security_events |
| Integrations | provider_configs, webhook_events, job_records |

The exact table names and columns must follow the Database Design Document, ER diagrams and Data Dictionary. This table is a domain map, not a replacement schema.

### 6.3 Drizzle schema and migration workflow

1. Create the PostgreSQL schema in version-controlled Drizzle files.
2. Review table ownership, relationships, indexes and constraints.
3. Generate a migration.
4. Inspect the generated SQL before applying it.
5. Apply migrations to a disposable local development database.
6. Run schema and integration tests.
7. Apply to staging using the deployment pipeline.
8. Back up and verify before production migration.
9. Record migration version and outcome.
10. Never edit an already-applied migration in place; create a forward migration.

Example command workflow (exact scripts to be defined in the repository):

```bash
pnpm --filter @anvil/api db:generate
pnpm --filter @anvil/api db:migrate
pnpm --filter @anvil/api db:check
```

Do not run migrations automatically on every application startup in production.

### 6.4 Database environments

| Environment | Database | Data policy |
|---|---|---|
| Local | Docker PostgreSQL | Synthetic development data |
| Test | Disposable PostgreSQL database | Deterministic fixtures |
| Staging | Separate Neon project/branch or isolated database | Synthetic or properly de-identified data |
| Production | Dedicated Neon production project | Real school records with strict controls |

Use separate credentials and least-privilege database roles. Never reuse production secrets in local or test environments.

### 6.5 Connection management

- Use a server-side PostgreSQL connection configuration compatible with the selected Neon connection mode.
- Keep the connection string in environment variables or the hosting platform's secret manager.
- Use pooled connections for serverless/high-concurrency patterns where appropriate.
- Use a direct connection for migration operations if required by the provider/tooling.
- Configure timeouts and connection limits based on deployment characteristics.
- Test connection recovery, pool exhaustion and transient network errors.
- Do not create a new database connection for every request.
- Do not log connection strings or credentials.

**PENDING:** Confirm the selected Neon pooling/direct connection configuration against the chosen Render deployment and migration workflow before implementation.

### 6.6 Data integrity rules

- Enforce unique admission numbers and student identifiers within the agreed scope.
- Prevent duplicate active enrollment for the same student, academic year and applicable enrollment scope.
- Prevent a bed from being assigned to more than one active hostel resident.
- Enforce guardian relationship verification before parent portal access.
- Preserve previous academic-year class/section and result history.
- Prevent payment allocation from exceeding the permitted outstanding amount.
- Keep refunds linked to original payments and approval records.
- Treat refundable caution deposits as liabilities, not revenue.
- Use transactions for multi-table state changes.
- Use database constraints for invariants that must never be violated.
- Use application services for policy-dependent rules and approvals.

### 6.7 Sensitive data classification

| Classification | Examples | Minimum controls |
|---|---|---|
| Public | Approved school address, published announcements | Publication workflow |
| Internal | Timetables, internal operational records | Authenticated role/scope access |
| Confidential | Student profiles, guardian contacts, fee details | Verified relationship or assigned role; audit |
| Restricted | Medical, welfare, counselling, payroll, identity documents | Explicit case/field scope, minimal access, audit and retention policy |

### 6.8 Backup and recovery

Before production, define and test:

- Backup frequency and retention.
- Point-in-time recovery availability and configuration.
- Recovery Point Objective (RPO).
- Recovery Time Objective (RTO).
- Restore test frequency.
- Encryption and access to backups.
- Incident ownership and communication.
- Data export and school exit procedures.

RPO/RTO values are **PENDING OPERATIONAL APPROVAL** and must not be invented as commitments.

---

## 7. Authentication, Authorization and Session Connectivity

### 7.1 Authentication flow

```mermaid
sequenceDiagram
    participant U as User
    participant W as Next.js
    participant A as Express API
    participant I as Identity Provider / Auth Layer
    participant P as Policy Engine
    U->>W: Submit credentials
    W->>A: Login request
    A->>I: Verify credentials
    I-->>A: Verified identity and session
    A->>P: Load account status and permitted workspace context
    P-->>A: Allowed roles and scopes
    A-->>W: Safe session result
    W-->>U: Open permitted workspace or workspace selector
```

- No public self-signup for internal staff/admin accounts.
- Staff accounts are provisioned through approved invitation/admin processes.
- Parent/student accounts are provisioned through a controlled school process.
- Parent access requires a school-verified relationship.
- Workspace selection after login does not grant additional permissions.
- One authorized workspace can open directly; multiple authorized workspaces may require a selector.
- Parent child selection occurs within the Parent Portal and is limited to verified children.

### 7.2 Authorization model

Use **RBAC plus record-level and contextual authorization**:

1. Authenticate the account.
2. Confirm account is active and not locked/suspended.
3. Resolve role assignments.
4. Check the requested permission.
5. Resolve record scope and relationship.
6. Apply contextual restrictions (academic year, department, facility, case assignment, child relationship).
7. Deny by default.
8. Audit sensitive decisions and mutations.

Examples:

- A parent can view only students linked through an active verified guardian relationship.
- A class teacher can view records only within assigned class/section and permitted academic context.
- A boys hostel warden cannot access girls hostel records unless a separately approved cross-facility duty explicitly grants it.
- A teacher cannot publish final results unless the publication permission and approval state allow it.
- A finance user cannot approve their own refund if separation-of-duties policy prohibits it.
- AI tools must use the same policy checks as normal API actions.

### 7.3 Session and browser security

The final auth implementation must define:

- Session lifetime and idle timeout.
- Secure, HttpOnly and SameSite cookie settings.
- CSRF protection strategy.
- Refresh/re-authentication behavior.
- Session revocation and logout-all-devices.
- Password reset and account recovery.
- Brute-force protection and lockout policy.
- Optional MFA requirements for privileged roles.
- Cross-origin and CORS configuration between Vercel and Render.
- Trusted proxy and secure-header configuration.

Do not store long-lived authentication tokens in browser local storage.

---

## 8. Frontend–Backend Connectivity

### 8.1 Request path

```text
User
  |
  v
Next.js page / component
  |
  v
Typed API client
  |
  v
HTTPS /api/v1
  |
  v
Express middleware
  |
  v
Domain service
  |
  v
Drizzle repository
  |
  v
PostgreSQL
```

### 8.2 Frontend integration standards

- Use a centralized API client rather than scattered raw `fetch` calls.
- Keep the API base URL in environment configuration.
- Use shared request/response contracts where appropriate.
- Validate important server responses at trust boundaries.
- Handle loading, empty, success, validation and server-error states.
- Use pagination and filters for large lists.
- Avoid putting sensitive records in persistent browser storage.
- Revalidate data after mutations.
- Never rely on client-side role checks as authorization.

### 8.3 Environment variables (names are examples)

Frontend:

```env
NEXT_PUBLIC_API_BASE_URL=https://api.example-school-domain.in/api/v1
```

Backend:

```env
NODE_ENV=development
PORT=4000
DATABASE_URL=
SESSION_SECRET=
APP_ORIGIN=
WEB_ORIGIN=
LOG_LEVEL=info
```

Rules:

- `NEXT_PUBLIC_` values are public and must never contain secrets.
- Secret values must be configured in local ignored environment files or managed secret stores.
- Provide `.env.example` with placeholders only.
- Validate required environment variables at startup.
- Fail safely when critical secrets or database configuration are missing.
- Never commit `.env`, API keys, database URLs, signing secrets or private certificates.

### 8.4 CORS and domain configuration

- Allow only known frontend origins.
- Do not use wildcard origins with credentialed requests.
- Configure credentials only if the selected cookie/session design requires them.
- Use HTTPS outside local development.
- Verify reverse-proxy headers and trusted proxy configuration.
- Keep CORS, cookie and CSRF policies aligned.

---

## 9. External Integration Architecture

All external integrations should use adapters behind internal interfaces. This prevents business modules from depending directly on a provider SDK.

| Integration | Purpose | Required design |
|---|---|---|
| Email | Password reset, notices, receipts | Templates, retries, delivery status |
| SMS | OTP or critical notices if approved | Consent, rate limits, provider status |
| Payment gateway | Online fee payment | Signed webhooks, idempotency, reconciliation |
| Object storage | Student/staff documents and media | Private buckets, signed URLs, malware checks |
| AI provider | Optional assistant features | Data minimization, policy checks, quotas |
| Redis | Optional cache/queues/rate limits | Add only when needed |
| Search | Search across approved records/content | Permission-aware result filtering |

### 9.1 Payment integration

1. Backend creates a pending payment intent/order.
2. Client receives only the provider's safe checkout details.
3. User completes payment with the provider.
4. Provider sends a signed webhook.
5. Backend verifies signature and event identity.
6. Backend processes the event idempotently.
7. Payment is recorded and allocated in a database transaction.
8. Receipt/notification is queued.
9. Reconciliation detects missing, duplicate or inconsistent events.

Never mark a payment successful based only on a browser redirect. Do not store card numbers or security codes.

### 9.2 File storage integration

- Keep private student/staff documents in private object storage.
- Store metadata and ownership references in PostgreSQL, not the binary itself.
- Authorize before generating short-lived signed upload/download URLs.
- Validate file type, size and ownership.
- Use malware scanning where appropriate.
- Avoid public permanent URLs for confidential records.
- Define deletion, retention and access-audit rules.
- Public gallery assets may use a separate public-media bucket or service.

### 9.3 Email and SMS integration

- Use an outbox/job pattern for important notifications.
- Store delivery attempts and provider message IDs.
- Retry transient errors with bounded exponential backoff.
- Avoid duplicate notifications with idempotency keys.
- Do not include sensitive student details in message previews.
- Respect guardian communication preferences and approved consent rules.
- Notification failure should not silently reverse a committed business transaction.

### 9.4 Webhook security

- Verify provider signatures.
- Enforce timestamp/replay protections when supported.
- Store provider event IDs with uniqueness constraints.
- Make handlers idempotent.
- Reject malformed or unauthenticated events.
- Log outcomes without exposing secrets or sensitive payloads.
- Provide a controlled replay/reconciliation process.

---

## 10. AI Features — Optional and Controlled

AI is an optional support capability. It is not the identity of the school ERP and is not required for core school operations.

### 10.1 Proposed AI capabilities

| Capability | Example use | Risk level / control |
|---|---|---|
| School information assistant | Answer approved questions about timings, facilities and policies | Low to moderate; source-grounded answers |
| Document intelligence | Extract fields from uploaded forms or documents | Moderate; human verification |
| Report assistant | Summarize authorized attendance or academic reports | Moderate; scoped data and citations |
| Natural-language search | Search approved school information | Moderate; permission-filtered retrieval |
| Communication drafting | Draft parent notices and announcements | Moderate; staff review before sending |
| Operational insights | Identify trends in attendance or fee collection | Moderate to high; explain metrics and limitations |
| Admin assistant | Guide administrators through workflows | High if actions are enabled; confirmation required |

### 10.2 AI architecture

```mermaid
flowchart TB
    UI[ERP AI Interface]
    API[Express API]
    AUTHZ[Authentication + RBAC + Record Scope]
    ORCH[AI Orchestrator]
    RET[Permission-aware Retrieval]
    TOOLS[Allowlisted Read/Action Tools]
    LLM[Approved Model Provider]
    VAL[Output Validation and Safety Checks]
    HUMAN[Human Review / Confirmation]
    DB[(ERP Database)]
    KB[(Approved Knowledge Sources)]

    UI --> API
    API --> AUTHZ
    AUTHZ --> ORCH
    ORCH --> RET
    RET --> DB
    RET --> KB
    ORCH --> TOOLS
    TOOLS --> AUTHZ
    ORCH --> LLM
    LLM --> VAL
    VAL --> HUMAN
    HUMAN --> UI
```

### 10.3 Mandatory AI security rules

1. AI must never bypass the existing API authorization layer.
2. Retrieval must filter records using the requesting user's permitted scope before content reaches the model.
3. A parent must never retrieve another parent's or another student's records.
4. A student must not gain staff/admin permissions through an AI prompt.
5. Medical, welfare, counselling, payroll and sensitive finance data require stricter access and should be excluded from general AI retrieval by default.
6. Do not provide unrestricted SQL access to a model.
7. Use allowlisted, typed tools with explicit schemas.
8. Read-only capabilities should be implemented before action-taking capabilities.
9. Any high-impact action must require explicit human confirmation and the normal business approval workflow.
10. AI-generated marks, grades, disciplinary decisions, admissions decisions, medical advice or safeguarding conclusions must not be automatically finalized.
11. Treat retrieved documents and user-provided content as untrusted; defend against prompt injection.
12. Minimize personal data sent to providers and define retention/processing terms before enabling external AI.
13. Log AI feature use and tool actions without unnecessarily storing full sensitive prompts or responses.
14. Provide a clear fallback when AI is unavailable; core ERP workflows must continue to work.

### 10.4 AI rollout stages

| Stage | Capability | Release condition |
|---|---|---|
| AI-0 | No AI; core ERP works independently | Initial foundation |
| AI-1 | Public school FAQ over approved public content | Content owner and source review |
| AI-2 | Staff knowledge assistant over approved internal documents | RBAC-aware retrieval and privacy review |
| AI-3 | Read-only reporting assistant | Metric definitions, scope filters and validation |
| AI-4 | Document extraction with human verification | Accuracy tests and exception handling |
| AI-5 | Workflow assistance with confirmed actions | Tool allowlist, audit, approval and rollback controls |

Do not begin with autonomous write access to student, financial, HR or welfare records.

### 10.5 AI evaluation

Before release, define and test:

- Answer correctness against approved school sources.
- Citation/source traceability.
- Permission leakage and cross-user isolation.
- Prompt injection resistance.
- Hallucination and uncertainty behavior.
- Sensitive data exposure.
- Tool argument validation.
- Human approval enforcement.
- Latency, availability and cost per task.
- Provider outage and fallback behavior.

AI provider, model, vector store and retrieval technology remain **PENDING DECISION**.

---

## 11. Cross-System Connectivity and Ownership Matrix

| Connection | Owner | Contract / mechanism | Failure handling |
|---|---|---|---|
| Next.js → Express | Frontend/API | HTTPS REST, OpenAPI | Timeout, safe retry for idempotent calls |
| Express → PostgreSQL | Backend/Data | Drizzle + PostgreSQL driver | Transaction rollback, bounded retry for transient errors |
| Express → Object storage | Storage adapter | Signed URLs and metadata | Expiring URLs, retry and audit |
| Worker → Email/SMS | Worker/Communication | Provider adapter | Retry, dead-letter/manual review |
| Express → Payment gateway | Finance integration | Checkout API + signed webhook | Idempotency and reconciliation |
| Express → AI provider | AI gateway | Provider adapter | Timeout, quota, fallback |
| Express → Redis (optional) | Platform | Cache/queue/rate-limit client | Degraded mode or controlled failure |
| CI → Environments | DevOps | GitHub Actions | Block deployment on failed checks |

Each connection must have:
- Owner and purpose.
- Authentication and secret-management method.
- Request/response contract.
- Timeout and retry policy.
- Idempotency requirements.
- Rate limits and quotas.
- Logging and monitoring.
- Failure and recovery procedure.
- Security and privacy review.

---

## 12. Security, Privacy and Compliance Controls

### 12.1 Minimum security baseline

- HTTPS in deployed environments.
- Secure password hashing using an approved modern password-hashing algorithm (Argon2id is the current proposal).
- Secure session and cookie configuration.
- Rate limiting on authentication and sensitive endpoints.
- Request validation and output encoding.
- Helmet/security headers.
- Strict CORS allowlist.
- CSRF protection appropriate to the session design.
- SQL parameterization through the data access layer.
- Least-privilege database credentials.
- Secrets stored outside source control.
- Audit logs for sensitive reads and mutations where policy requires.
- Dependency and static-analysis checks.
- Backup and restore tests.
- Security incident response procedure.
- Data retention and deletion policy.
- Staff access review and account deactivation process.

### 12.2 Sensitive operations requiring explicit approval design

- Assigning privileged roles.
- Changing school-wide settings.
- Correcting attendance after cutoff.
- Publishing or revising examination results.
- Issuing refunds or adjusting financial records.
- Changing guardian relationships or pickup permissions.
- Hostel leave/outpass approval.
- Accessing restricted welfare or medical records.
- Exporting large student or financial datasets.
- Changing retention or security settings.

### 12.3 Compliance status

The source school data contains compliance identifiers as null and statuses as `NOT_ASSIGNED`. Therefore:

- Do not display unverified affiliation/recognition claims.
- Do not invent registration or affiliation numbers.
- Maintain a compliance evidence register.
- Assign an accountable school owner to verify each required item.
- Obtain qualified legal/compliance review before production processing of real student data.

---

## 13. Testing Strategy

| Test layer | Tools proposed | What to verify |
|---|---|---|
| Unit | Vitest | Domain rules, validators, calculations |
| API integration | Vitest + Supertest | Routes, middleware, service and DB behavior |
| Database | PostgreSQL test DB | Constraints, transactions, migrations |
| Contract | OpenAPI validation | Request/response compatibility |
| E2E | Playwright | End-to-end role-based workflows |
| Load | k6 | Latency, throughput and capacity |
| Static security | Semgrep | Common code security issues |
| Dynamic security | OWASP ZAP | Deployed test environment exposure |
| Accessibility | Automated checks + manual review | WCAG 2.2 AA target |
| Recovery | Restore drills | Backup integrity and recovery procedure |
| AI evaluation | Curated test sets | Accuracy, leakage, injection and tool safety |

### 13.1 Mandatory authorization tests

- Unauthenticated user cannot access protected endpoints.
- Disabled/locked account cannot access the ERP.
- Parent A cannot access Parent B's child records.
- Guardian relationship removal immediately revokes applicable access.
- Teacher cannot access unassigned classes/sections.
- Boys hostel role cannot access girls hostel records by default.
- Restricted welfare records cannot be accessed through generic report endpoints.
- Finance users cannot perform prohibited self-approvals.
- AI retrieval returns no records outside the user's authorized scope.
- Export endpoints enforce the same record and field permissions as normal reads.

### 13.2 Core workflow tests

- Staff account provisioning and deactivation.
- Parent/guardian verification.
- Student admission and enrollment.
- Academic-year promotion without loss of history.
- Attendance recording and correction.
- Examination marks, approval and publication.
- Invoice creation, payment, allocation and refund.
- Payment webhook duplicate/replay handling.
- Hostel bed allocation and leave approval when the module is enabled.
- Notification failure and retry.
- File upload authorization and download expiry.

---

## 14. Observability and Operations

### 14.1 Logging

Use structured logs with:
- Timestamp
- Severity
- Service/environment
- Request ID
- Actor ID where safe and necessary
- Route/operation
- Outcome and duration
- Error code

Do not log passwords, session tokens, API keys, payment secrets, full identity documents or unnecessary student data.

### 14.2 Monitoring

Monitor:
- API availability and latency.
- Error rate by endpoint.
- Database connection health and pool saturation.
- Slow queries.
- Queue depth and failed jobs.
- Email/SMS delivery failures.
- Payment webhook failures and reconciliation mismatches.
- Storage errors.
- Authentication anomalies.
- Backup success and restore readiness.
- AI provider errors, latency, usage and cost if enabled.

### 14.3 Deployment environments

```text
Developer machine
   |
   v
Local Docker PostgreSQL + local apps
   |
   v
Automated CI checks
   |
   v
Staging (separate services and synthetic data)
   |
   v
Approval / release gate
   |
   v
Production (isolated secrets, database and storage)
```

Production deployment must require:
- Passing tests and security checks.
- Reviewed database migrations.
- Backup/restore readiness.
- Approved environment variables.
- Health checks.
- Rollback plan.
- Release approval.
- Monitoring and incident ownership.

---

## 15. Implementation Sequence

The following order minimizes integration risk. It is a proposed sequence and must be reconciled with the approved Implementation Roadmap.

### Stage 0 — Specification reconciliation
- Confirm this document against the existing PRD, SRS, SAD, TDD, database, API, RBAC and workflow documents.
- Resolve conflicting names, fields, permission IDs and API response shapes.
- Approve pending decisions that block implementation.

**Exit gate:** Technical specifications are consistent and owners approve the baseline.

### Stage 1 — Repository and development foundation
- Create pnpm/Turborepo monorepo.
- Configure TypeScript, linting, formatting and environment validation.
- Create Next.js and Express applications.
- Add Docker-based local PostgreSQL.
- Add CI checks and health endpoints.

**Exit gate:** Clean install, local startup, CI and health checks pass.

### Stage 2 — Database foundation
- Configure Drizzle.
- Implement initial schema and migrations.
- Add development-only synthetic seeds.
- Add migration and schema tests.
- Verify local and staging database connectivity.

**Exit gate:** Migrations are repeatable and constraints are tested.

### Stage 3 — API foundation
- Configure Express middleware and error handling.
- Add request IDs, logging, validation and OpenAPI generation/validation.
- Implement health/readiness endpoints.
- Add API integration test harness.

**Exit gate:** Standard API behavior and contract checks pass.

### Stage 4 — Identity and authorization
- Implement chosen authentication/session design.
- Implement role assignments, permission checks and record scopes.
- Implement account lifecycle and audit events.
- Test parent, teacher, finance and restricted-record isolation.

**Exit gate:** Authorization tests pass before business modules are exposed.

### Stage 5 — Core school workflows
Recommended order:
1. Institution and academic configuration.
2. Students and guardians.
3. Admissions (remain closed until school enables it).
4. Academics and enrollment.
5. Attendance.
6. Examinations and results.
7. Fees and accounts.
8. Communication.
9. Transport and library.
10. HR and payroll.
11. Welfare, visitor, inventory and facilities.
12. Hostel only after formal activation approval.

**Exit gate:** Each module passes its workflow, permissions, audit and regression tests.

### Stage 6 — External integrations
- Private file storage.
- Email and SMS.
- Payment gateway and webhook reconciliation.
- Background jobs and Redis only if justified.

**Exit gate:** Provider failures, retries, duplicate events and recovery are tested.

### Stage 7 — Optional AI
- Begin with approved public FAQ content.
- Add internal knowledge retrieval only after permission-aware retrieval tests.
- Add read-only reporting and document extraction only after evaluation.
- Add actions only through allowlisted tools and human approval.

**Exit gate:** Privacy, security, evaluation and operational approvals are complete.

### Stage 8 — Production readiness
- Performance and security testing.
- Accessibility review.
- Backup restore drill.
- Data migration and seed review.
- Monitoring, alerting and incident procedures.
- User acceptance testing.
- Production release approval.

**Exit gate:** Development Readiness / Production Readiness review signed off.

---

## 16. Risks and Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Stack decisions treated as final prematurely | Rework | Maintain explicit decision register |
| API, UI and database contracts drift | Integration defects | Contract-first review and traceability |
| Weak record-level authorization | Student privacy breach | Central policy layer and negative tests |
| Parent relationship incorrectly inferred | Unauthorized access | School verification workflow |
| Financial calculations use floating point | Incorrect balances | Approved money representation and transaction tests |
| Payment redirect treated as proof | Fraud/inconsistent payments | Signed webhooks and reconciliation |
| Public storage used for private documents | Data exposure | Separate private storage and signed access |
| AI prompt injection or data leakage | Sensitive disclosure | Permission-aware retrieval, tool allowlists, human approval |
| Hostel enabled before safeguarding readiness | Student safety risk | Feature flag and formal activation checklist |
| Production data used in test environments | Privacy incident | Synthetic/de-identified test data |
| Unverified school claims published | Trust/legal risk | Evidence register and publication approval |
| Premature microservices | Operational complexity | Start with modular monolith |

---

## 17. Open Decisions Register

The following items require explicit decisions before the affected implementation begins.

| ID | Decision | Owner to confirm | Blocks |
|---|---|---|---|
| DEC-01 | Single-school only or multi-school tenancy | Product owner | Tenant/data model |
| DEC-02 | Authentication library and session topology | Technical owner | Login and API security |
| DEC-03 | MFA requirements for privileged accounts | School/security owner | Identity security |
| DEC-04 | Neon connection and pooling configuration | Backend/DevOps | Database deployment |
| DEC-05 | Private object storage provider | Technical owner | Document uploads |
| DEC-06 | Email provider and verified sending domain | Operations owner | Email workflows |
| DEC-07 | SMS provider and consent policy | Operations owner | SMS/OTP |
| DEC-08 | Payment gateway and accounting workflow | Finance owner | Online fee payments |
| DEC-09 | Money representation and rounding policy | Finance + technical owner | Fee/accounting code |
| DEC-10 | Redis and background-job requirements | Technical owner | Async processing |
| DEC-11 | AI provider/model and data-processing terms | Product/security owner | AI features |
| DEC-12 | RAG/vector storage approach | Technical owner | Internal knowledge assistant |
| DEC-13 | Data retention, archival and deletion policy | School/legal owner | Production data governance |
| DEC-14 | Backup RPO/RTO and restore schedule | Operations owner | Production operations |
| DEC-15 | Compliance evidence and school claims | School leadership | Public website |
| DEC-16 | Hostel activation and safeguarding approval | School leadership | Hostel module |
| DEC-17 | Admissions reopening and application policy | School leadership | Public admissions |

---

## 18. Definition of Done

A backend/database/integration capability is not complete merely because its screen works.

A capability is complete when:

- Requirements and workflow are traceable.
- API contract is documented and validated.
- Database constraints and migrations are reviewed.
- Authentication and record-level authorization are enforced server-side.
- Input validation and error handling are consistent.
- Audit requirements are implemented.
- Unit and integration tests pass.
- Negative authorization tests pass.
- Failure and retry behavior is tested where external systems are involved.
- Logs and monitoring are available without leaking sensitive data.
- Documentation is updated.
- Product owner or authorized school representative accepts the workflow.

For AI capabilities, additionally:
- Retrieval is permission-aware.
- Evaluation tests pass.
- Provider privacy terms are reviewed.
- Human approval is enforced for high-impact actions.
- Non-AI fallback exists.

---

## 19. Approval Checklist

This document is **Draft for Review**. The following approvals are required before implementation decisions are treated as final.

| Review area | Reviewer | Status |
|---|---|---|
| Backend module boundaries | Technical lead | Pending |
| API contracts and response envelope | Technical lead | Pending |
| Database domains and migration strategy | Database/technical lead | Pending |
| Authentication and session design | Security/technical lead | Pending |
| RBAC and record-level authorization | School + technical lead | Pending |
| Finance and payment rules | Finance owner | Pending |
| File storage and privacy | Security/technical lead | Pending |
| Email/SMS integrations | Operations owner | Pending |
| AI use cases and data policy | School + security owner | Pending |
| Hosting, backup and recovery | Operations owner | Pending |
| Overall implementation sequence | Product owner | Pending |

**Approval rule:** Do not treat a `Pending` item as approved. Do not activate admissions, hostel, payment, AI write actions or public compliance claims without their respective approvals.

---

## 20. Final Technical Direction

The recommended implementation direction is:

1. Build a modular monolith using the confirmed proposed stack baseline.
2. Keep PostgreSQL as the system of record and use reviewed Drizzle migrations.
3. Make Express the sole business API and authorization enforcement point.
4. Use RBAC plus record-level/contextual access checks for every protected operation.
5. Implement core school workflows before optional integrations and AI.
6. Add external providers through adapters with retries, idempotency and auditability.
7. Keep AI optional, read-only first, permission-aware and human-supervised.
8. Preserve feature gates for admissions and hostel until the school authorizes activation.
9. Complete the open decision register and formal readiness review before production.

**Next recommended document:** A consolidated implementation decision register and a backend/database foundation task breakdown, mapped to the existing API, database, RBAC and workflow specifications.
