# ANVIL International School ERP
# Technical Design Document (TDD)

**Document ID:** ANV-TDD-001  
**Version:** 1.0  
**Status:** Draft for technical review — not approved for implementation  
**Prepared:** 05 December 2026  
**Product:** ANVIL International School Digital Platform and ERP  
**Parent documents:** PRD v1.0, SRS v1.0, SAD v1.0  
**Academic baseline:** 2027–2028  
**Environment baseline:** DEMO  
**Initial product scope:** Single-school deployment  
**Timezone:** Asia/Kolkata  

> **Document status and evidence:** This TDD is based on the current PRD, SRS, SAD and ANVIL project configuration baseline. The PRD and SRS are review documents, not formally approved requirements. This TDD proposes an implementation stack and engineering standards; it does not constitute approval of school policies, production data, vendors, hosting regions, security controls or deployment. Technology choices are explicitly classified as **Proposed**, **Required design control**, **Optional**, or **Pending decision**.

---

## Document Control

| Field | Value |
|---|---|
| Document owner | Project / Engineering Team |
| Reviewers | Project owner, lead engineer, school management, security/privacy reviewer, QA |
| Approval authority | Authorized project owner; school management for institutional policies |
| Current status | Draft |
| Change control | Versioned review; technical decisions recorded in ADRs |
| Parent architecture | `ANVIL_International_School_ERP_SYSTEM_ARCHITECTURE_v1.0.md` |

### Revision History

| Version | Date | Description | Status |
|---|---|---|---|
| 1.0 | 05-12-2026 | Initial technical design and engineering standards | Draft |

## 1. Purpose and Scope

This document translates the proposed ANVIL system architecture into concrete technical implementation guidance. It defines the proposed technology stack, repository organization, application structure, API conventions, identity and authorization controls, database access, rate limiting, file security, background processing, observability, testing, CI/CD and deployment practices.

### 1.1 In scope

- Next.js frontend and Express API technical boundaries.
- TypeScript and monorepo engineering standards.
- REST API conventions and validation.
- Authentication, sessions and authorization design.
- Rate limiting and abuse prevention.
- PostgreSQL, Neon and Drizzle usage.
- Cache, background jobs and file storage.
- Payment and notification integration patterns.
- Security, privacy, audit and operational controls.
- Automated testing, quality gates and deployment workflow.

### 1.2 Out of scope

- Final relational schema, table definitions, indexes and ERD (Database Design phase).
- Complete endpoint-by-endpoint API contract (API Specification phase).
- Final role/permission matrix (RBAC Matrix phase).
- Final UI wireframes and screen specifications.
- Legal advice or final determination of regulatory obligations.
- Vendor contracts, production service-level agreements and hosting-region approval.
- Production secrets, credentials or actual student data.

## 2. Source Basis, Constraints and Decisions

### 2.1 Source documents inspected

| Source | Technical information used | Status |
|---|---|---|
| PRD v1.0 | Product scope, modules, workflows, privacy, security, performance, reliability, delivery priorities and open decisions | Review baseline; approval pending |
| SRS v1.0 | Functional requirements, interfaces, NFRs, acceptance criteria and constraints | Draft; approval pending |
| SAD v1.0 | Modular monolith, domain boundaries, data boundaries, trust boundaries, integrations, deployment and ADRs | Draft; review pending |
| ANVIL project baseline | Proposed Next.js/React/TypeScript/Tailwind, Node/Express, PostgreSQL/Neon, Drizzle, Redis and Vercel/Render baseline | Proposed; not implemented |
| Original configuration JSON | DEMO institutional data and initial configuration | Not independently verified |

### 2.2 Source-established constraints

- The first configuration is DEMO data.
- The original configuration identifies a Day School and `hostelAvailable: false`.
- Admissions are CLOSED and applications are disabled.
- CBSE affiliation/recognition identifiers are unassigned in the supplied configuration.
- No public self-signup is allowed for internal ERP users.
- Protected operations require authentication and server-side authorization.
- Record-level access must be enforced server-side.
- The final technical stack and integration vendors were not fixed by the SRS.
- The PRD states that multi-school tenancy is not a first-release requirement.
- Hostel is conditional and must remain disabled until school management verifies facilities, staffing, safeguarding, policies and fees.
- Optional AI is not the product identity and requires separate approval and data controls.

### 2.3 Technology classification

| Classification | Meaning |
|---|---|
| Proposed | Recommended for ANVIL; requires technical review and approval |
| Required design control | A control the implementation must provide, independent of vendor |
| Optional | Add only when an approved need or measured workload justifies it |
| Pending decision | Must be resolved before the affected implementation begins |

## 3. Recommended Technology Stack

### 3.1 Core application stack

| Layer | Technology | Status | Reason / notes |
|---|---|---|---|
| Frontend framework | Next.js 16, App Router | Proposed | Public site and authenticated portal experiences |
| UI library | React 19 | Proposed | Component-based interface |
| Language | TypeScript, strict mode | Proposed | Shared type safety |
| Styling | Tailwind CSS v4 | Proposed | Utility-first design system |
| UI primitives | shadcn/ui + Radix UI | Proposed | Accessible reusable components; review each component |
| Forms | React Hook Form | Proposed | Form state and validation integration |
| Schema validation | Zod | Proposed | Shared runtime validation schemas |
| Data tables | TanStack Table | Proposed | Complex ERP tables with server-side pagination |
| Backend runtime | Node.js LTS line | Proposed | Confirm supported LTS release at implementation freeze |
| Backend framework | Express 5 | Proposed | Dedicated REST API |
| API contract | OpenAPI 3.x | Required design control | Contract documentation and client integration |
| Primary database | PostgreSQL | Proposed | Relational integrity and transactions |
| Managed database | Neon | Proposed | Proposed managed PostgreSQL provider |
| ORM/query layer | Drizzle ORM | Proposed | Typed SQL-oriented database access |
| Migration tooling | Drizzle Kit | Proposed | Versioned schema migrations |
| Monorepo package manager | pnpm | Proposed | Workspace dependency management |
| Build orchestration | Turborepo | Proposed | Monorepo task caching and orchestration |
| Unit tests | Vitest | Proposed | Fast TypeScript test runner |
| API tests | Supertest | Proposed | Express integration tests |
| Browser E2E | Playwright | Proposed | Critical workflow tests |
| Formatting/linting | ESLint + Prettier | Proposed | Consistent engineering quality |

### 3.2 Security and operations stack

| Capability | Technology / approach | Status |
|---|---|---|
| Password hashing | Argon2id using a maintained implementation | Required design control |
| Authentication/session library | Select a maintained solution compatible with Next.js and Express | Pending decision |
| Session storage | Server-side session store or securely designed session mechanism | Required design control |
| Security headers | Helmet for Express; appropriate frontend response headers | Proposed |
| Rate limiting | express-rate-limit with shared Redis store when horizontally scaled | Proposed |
| WAF / edge protection | Cloudflare WAF and DDoS controls, subject to plan/configuration | Proposed |
| Cache / shared counters | Redis / Upstash | Optional; likely useful for distributed limits and jobs |
| Background jobs | BullMQ + Redis | Optional; introduce for asynchronous workloads |
| Structured logging | Pino | Proposed |
| Error tracking | Sentry | Proposed |
| Traces and metrics | OpenTelemetry | Proposed |
| Load testing | k6 | Proposed |
| Security testing | OWASP ZAP + Semgrep | Proposed |
| Dependency scanning | GitHub Dependabot / dependency review | Required design control |
| Containers | Docker + Docker Compose for local services | Proposed |
| CI/CD | GitHub Actions | Proposed |
| Frontend hosting | Vercel | Proposed |
| Backend hosting | Render | Proposed |
| Database hosting | Neon | Proposed |
| Public media | Cloudinary or ImageKit | Pending provider choice |
| Private documents | Private object storage with signed access | Required design control; provider pending |

### 3.3 Version policy

- Use supported stable releases at implementation start; do not blindly use `latest`.
- Pin exact dependency versions in the lockfile.
- Use an actively supported Node.js LTS release compatible with all selected packages.
- Keep frontend and backend TypeScript versions compatible.
- Upgrade framework majors through a planned dependency update and regression-test process.
- Record actual installed versions in `docs/TECH_STACK_VERSIONS.md` when the repository is initialized.
- Do not put unverified future versions into a production manifest.
- Review security advisories before adding a new dependency.

## 4. Architecture and Design Patterns

### 4.1 Application style

Use a **modular monolith**: one logical backend application with explicit business modules and a separately deployable worker only when needed. Do not create a microservice per ERP module in the initial release.

### 4.2 Required patterns

- Layered architecture: routes/controllers, application services, domain rules, repositories/adapters.
- Dependency inversion at external integration boundaries.
- Repository/query abstraction where it protects module ownership; avoid generic abstractions that hide SQL complexity.
- Explicit state machines for admissions, student lifecycle, attendance corrections, results, payments, guardian verification and hostel leave.
- Transactional outbox for events that must be published after a database transaction.
- Idempotent handlers for payment callbacks, imports and retryable jobs.
- Adapter pattern for payment, messaging, storage and optional AI providers.
- Feature flags for conditional modules and staged rollout.
- Maker-checker / dual approval for high-risk actions where policy requires it.

### 4.3 Do not introduce by default

- Microservices or Kubernetes.
- GraphQL where REST meets the current use cases.
- Event streaming infrastructure without a demonstrated need.
- Redis caching of sensitive records without a measured requirement and invalidation design.
- A dedicated search engine before database search is insufficient.
- AI in critical decision workflows.

## 5. Development Environment and Prerequisites

### 5.1 Developer prerequisites

| Tool | Purpose |
|---|---|
| Node.js supported LTS | Runtime |
| pnpm | Package manager |
| Git | Version control |
| Docker Desktop / Docker Engine | Local PostgreSQL and optional Redis |
| VS Code or equivalent | Development environment |
| PostgreSQL client | Database inspection and troubleshooting |
| Playwright browsers | Browser automation tests |

### 5.2 Local development principles

- Use synthetic DEMO data only.
- Provide `.env.example` files containing variable names and safe placeholders, never secrets.
- Use Docker Compose for local PostgreSQL and optional Redis.
- Local development must not connect to production databases.
- Seed data must be deterministic and safe to reset.
- Provide one documented command sequence for install, migrate, seed, dev and test.
- Use separate local database credentials with minimum privileges.

## 6. Monorepo Structure

### 6.1 Proposed repository

```text
anvil-erp/
├── apps/
│   ├── web/                       # Next.js public site and portals
│   ├── api/                       # Express REST API
│   └── worker/                    # Background jobs; add when required
├── packages/
│   ├── ui/                        # Shared UI components and tokens
│   ├── contracts/                 # Shared API contracts and DTOs
│   ├── validation/                # Shared Zod schemas
│   ├── types/                     # Stable shared domain types
│   ├── config/                    # Shared safe configuration
│   ├── eslint-config/
│   └── tsconfig/
├── database/
│   ├── schema/                    # Drizzle schema, organized by domain
│   ├── migrations/
│   └── seeds/
├── infrastructure/
│   ├── docker/
│   ├── deployment/
│   └── scripts/
├── docs/
│   ├── product/
│   ├── architecture/
│   ├── technical/
│   ├── database/
│   ├── api/
│   ├── security/
│   └── operations/
├── .github/workflows/
├── docker-compose.yml
├── pnpm-workspace.yaml
├── turbo.json
├── package.json
└── README.md
```

### 6.2 Dependency rules

- `apps/web` may depend on shared UI, contracts, validation and safe shared types.
- `apps/api` owns authentication, authorization, domain services and data access.
- Browser bundles must never import server-only secrets, database clients or privileged code.
- `packages/contracts` must contain transport-safe types/schemas, not database entities or secrets.
- Domain modules must not import one another's repositories directly.
- `apps/worker` must call application services or explicit job handlers, not duplicate business logic.
- Avoid circular workspace dependencies.

### 6.3 Naming conventions

- Files/folders: consistent kebab-case unless framework conventions require otherwise.
- React components: PascalCase.
- Functions/variables: camelCase.
- Types/interfaces: PascalCase.
- Environment variables: UPPER_SNAKE_CASE.
- Database identifiers: one consistent snake_case convention.
- API paths: plural nouns, lowercase and versioned.
- Requirement and ADR IDs: stable, never reused after retirement.

## 7. Frontend Technical Design

### 7.1 Application responsibilities

The Next.js application contains distinct experiences:
- Public school website and CMS-rendered pages.
- Staff ERP dashboard.
- Parent/guardian portal.
- Student portal.

These may use route groups and shared components initially. The final route and layout map is a UI specification deliverable.

### 7.2 Rendering and data-fetching rules

- Use server rendering for public content where it improves delivery and discoverability.
- Use authenticated server-side data access only through trusted backend boundaries.
- Do not expose service credentials in browser code.
- Use client components only where interactivity requires them.
- Do not treat server components or hidden routes as substitutes for backend authorization.
- Avoid duplicating business rules in the frontend; backend remains authoritative.
- Use bounded pagination and server-side filtering for large ERP lists.
- Define cache policy per route/data classification. Authenticated student/guardian data should not be placed in shared public caches.

### 7.3 Forms and UI validation

- Use React Hook Form with Zod for complex forms.
- Client validation improves usability; repeat all security/business validation on the API.
- Display field-specific errors and preserve safe user input after validation failures.
- Do not reveal whether a sensitive account exists in public password-reset responses.
- Use accessible labels, keyboard navigation, focus management and clear status text.

### 7.4 Frontend data and error handling

- Define a typed API client around the OpenAPI contract or shared request/response schemas.
- Centralize authentication expiry, request correlation and error normalization.
- Avoid logging full request bodies from student, guardian, finance, HR or welfare forms.
- Provide loading, empty, success, partial-failure and retry states.
- Use optimistic updates only for reversible low-risk interactions; do not optimistically mark fees paid, results published or attendance finalized.

### 7.5 Design system

Use the approved project baseline palette:
- Primary navy `#142747`
- Deep navy `#0B1930`
- Burgundy `#8B3A45`
- Soft burgundy `#F5EDEF`
- Ivory `#F9F5EF`
- White `#FFFFFF`
- Slate `#64748B`
- Border `#E2E8F0`
- Inter typography

Maintain separate navigation patterns for public, staff, parent and student experiences. Target WCAG 2.2 AA as a quality goal, subject to testing.

## 8. Backend Technical Design

### 8.1 Express application structure

```text
apps/api/src/
├── app.ts
├── server.ts
├── config/
├── middleware/
│   ├── authentication/
│   ├── authorization/
│   ├── rate-limit/
│   ├── validation/
│   ├── error/
│   └── request-context/
├── modules/
│   ├── identity/
│   ├── institution/
│   ├── website/
│   ├── admissions/
│   ├── students/
│   ├── guardians/
│   ├── staff/
│   ├── academics/
│   ├── attendance/
│   ├── examinations/
│   ├── finance/
│   ├── transport/
│   ├── library/
│   ├── welfare/
│   ├── reception/
│   ├── inventory/
│   ├── facilities/
│   ├── hostel/                 # Conditional; disabled by default
│   ├── communication/
│   ├── reports/
│   └── system/
├── integrations/
│   ├── payments/
│   ├── messaging/
│   ├── storage/
│   └── ai/                     # Optional and disabled by default
├── shared/
│   ├── database/
│   ├── audit/
│   ├── events/
│   ├── errors/
│   └── observability/
└── tests/
```

### 8.2 Module internal structure

A module may use:

```text
students/
├── student.routes.ts
├── student.controller.ts
├── student.service.ts
├── student.repository.ts
├── student.policy.ts
├── student.schema.ts
├── student.mapper.ts
├── student.errors.ts
└── student.test.ts
```

Keep controllers thin. Controllers parse transport input and call application services. Services enforce workflow and business rules. Policies perform authorization checks. Repositories perform persistence. Mappers prevent raw database records from leaking into API responses.

### 8.3 Middleware order

The final order must be validated in implementation. A typical order is:

1. Request ID / correlation context.
2. Trusted proxy configuration and secure transport assumptions.
3. Security headers.
4. CORS allowlist.
5. Request body size limits and content-type checks.
6. Global abuse controls.
7. Route-specific rate limits.
8. Authentication.
9. Authorization.
10. Request validation.
11. Route/controller.
12. Central error handler.

Webhook routes may need raw-body handling for signature verification and must be configured before JSON parsing changes the body. Never disable security middleware globally to accommodate one webhook.

## 9. API Design Standards

### 9.1 API structure

- Base path: `/api/v1`
- Resource-oriented REST endpoints.
- JSON request/response bodies unless a documented upload/download interface requires another format.
- OpenAPI contract maintained with the API.
- Authentication and authorization documented per operation.
- No database table names or internal stack traces exposed in public errors.

Example resource paths (illustrative, not final API specification):

```text
/api/v1/auth/sessions
/api/v1/students
/api/v1/guardians
/api/v1/attendance
/api/v1/examinations
/api/v1/fee-invoices
/api/v1/payments
/api/v1/notifications
```

### 9.2 Response conventions

Success responses should have a consistent envelope where useful, with:
- `data`
- `meta` for pagination/correlation when applicable

Errors should include:
- Stable machine-readable `code`
- Safe human-readable `message`
- Optional field validation details
- `requestId` or correlation identifier

Do not include stack traces, SQL messages, provider secrets, session tokens or private records in error responses.

### 9.3 Pagination and query bounds

- Use server-side pagination for large lists.
- Enforce maximum page size.
- Validate sort fields against an allowlist.
- Validate filter fields and operators.
- Restrict report date ranges and export sizes.
- Prefer cursor pagination for large or frequently changing datasets where offset pagination becomes inefficient.
- Never accept raw SQL fragments from query parameters.

### 9.4 Idempotency and concurrency

- Require idempotency keys for payment creation and other non-repeatable financial operations.
- Store key, actor, operation scope, request fingerprint and result with a defined expiry/retention policy.
- Reject reuse of the same key with a different request body.
- Use database constraints and transactions to prevent duplicates even if the client retries.
- Use optimistic concurrency/version checks for records where concurrent edits are possible.
- Do not rely only on disabled buttons to prevent duplicate submissions.

### 9.5 API versioning and deprecation

- Begin with `/api/v1`.
- Make backward-compatible additive changes where possible.
- Document breaking changes and migration windows.
- Track active clients before retiring an endpoint.
- Keep frontend and backend deployment compatibility during staged releases.

## 10. Authentication and Session Implementation

### 10.1 Account lifecycle

- Internal staff accounts are created by authorized provisioning or invitation.
- Parent/student accounts are activated only through a school-controlled process.
- No public self-signup for internal ERP users.
- Account states must include appropriate inactive, invited, active, locked/suspended and revoked states.
- Disablement and relationship revocation must invalidate or restrict relevant sessions.

### 10.2 Password and recovery controls

- Use Argon2id with parameters selected and benchmarked for the production runtime.
- Never store plaintext passwords or reversible password values.
- Password reset tokens must be random, single-use, short-lived and stored safely (for example, as hashes).
- Password reset responses must not disclose account existence.
- Apply rate limits to login, reset and verification flows.
- Require re-authentication for high-risk account/security changes where appropriate.

### 10.3 Session design

**Pending decision:** select a maintained authentication/session library after a compatibility review of Next.js App Router, Express API, cookie handling, session revocation, MFA and operational support.

Required controls:
- HTTP-only cookies for browser session credentials.
- Secure cookies in production.
- Appropriate SameSite policy.
- CSRF protection for state-changing cookie-authenticated requests.
- Session rotation after authentication and privilege changes.
- Idle and absolute expiration.
- Server-side revocation and logout-all support.
- Session inventory for privileged users where policy requires it.
- No long-lived bearer tokens in localStorage.
- Refresh/session token secrets must not be logged.

### 10.4 MFA

MFA is strongly recommended for privileged accounts and must be considered in the final access policy. The exact factor (TOTP, passkeys or another supported mechanism), recovery process and rollout are pending TDD/security review. Recovery must not become a weaker bypass.

## 11. Authorization and RBAC

### 11.1 Authorization model

Use RBAC with relationship-, attribute- and context-based checks. A role is a permission bundle, not proof that a user may access every record in a module.

Each protected action should evaluate:
- Account status.
- Role and explicit permission.
- Action and resource type.
- Record scope (class, section, department, facility or assigned records).
- Parent/guardian relationship verification and current status.
- Student age/grade policy where relevant.
- Record sensitivity.
- Workflow state and approval authority.
- Time-bound delegation and emergency restrictions where applicable.

### 11.2 Enforcement points

- Route middleware for coarse permission checks.
- Domain service policy for business-specific decisions.
- Query/repository layer for record-level filtering.
- Response mapper for field-level filtering.
- Worker identity and scope for background tasks.
- Audit service for sensitive access and changes.

### 11.3 Special protections

- Parent access only to school-verified linked children and permitted fields.
- Teacher access only to assigned classes and authorized student records.
- Finance access must not imply welfare/medical access.
- Welfare, medical and safeguarding information has narrower access.
- Hostel access is facility-scoped and gender/facility-separated if the school approves residential operations.
- System administrators do not automatically receive unrestricted access to all school records.
- Emergency break-glass access, if approved, must be justified, time-limited, notified and audited.

The detailed permission matrix is a separate deliverable and must be approved before protected modules are considered complete.

## 12. Rate Limiting and Abuse Prevention

### 12.1 Recommended implementation

- Use `express-rate-limit` for route-level policies.
- Use a shared Redis-backed store when more than one API instance is deployed or counters must be shared.
- In a single-instance local environment, an in-memory store may be used for development only; it is not a distributed production control.
- Configure reverse-proxy trust precisely. Do not blindly trust arbitrary forwarded IP headers.
- Apply edge/WAF controls in addition to application-level limits.
- Use account-, IP-, device/session- and operation-aware controls as appropriate.
- Return HTTP `429` with a safe error body and appropriate retry information.
- Monitor limit triggers without logging secrets or unnecessary personal data.

### 12.2 Initial policy proposal

These values are starting points for load/security testing, not approved final thresholds. Tune them to school usage, provider limits and abuse observations.

| Endpoint / operation | Initial example limit | Additional controls |
|---|---|---|
| Login | 5 failed attempts per 15 minutes per account/IP combination | Progressive delay, generic errors, alerting; avoid permanent lockout abuse |
| Password reset | 3 requests per hour per account and IP guard | Generic response; single-use token |
| OTP / verification | 5 attempts per 10 minutes | Expiring codes, resend cooldown |
| Public enquiry | 5 submissions per hour per IP | CAPTCHA/risk challenge if abuse is observed |
| General authenticated API | 100 requests per minute per user | Per-route overrides and role-aware limits |
| File uploads | 10 uploads per 10 minutes per user | Size/type limits and storage quotas |
| Report generation | 5 submissions per 10 minutes per user | Queue, concurrency and date-range caps |
| Bulk import/export | Strict role-based quota | Asynchronous jobs and approval where needed |
| Payment initiation | Strict per-user and per-invoice controls | Idempotency key and transaction constraints |
| Webhooks | Provider-specific throughput controls | Signature validation and idempotent processing |

### 12.3 Rate-limit design cautions

- A single IP limit can block a school behind a shared network; combine signals and provide safe escalation.
- Account-only limits can be abused to deny service to a known user; use progressive protections and avoid permanent attacker-triggered lockouts.
- Rate limiting does not replace authorization, validation, bot protection or business constraints.
- Test limits across multiple API instances and after Redis restart/failure.
- Define fail-open versus fail-closed behaviour per endpoint. Sensitive authentication and payment operations should not silently lose abuse protection when the shared store fails; operational fallback must be explicit.

## 13. Input Validation, Output Encoding and Application Security

- Validate all request params, query values, headers and bodies against explicit schemas.
- Enforce request body size limits by route.
- Allowlist enum values, sort fields, file types and state transitions.
- Normalize data only where domain rules require it; preserve original evidence where legally/operationally necessary.
- Use parameterized database queries through Drizzle or safe SQL bindings.
- Never concatenate untrusted input into SQL, shell commands, file paths or HTML.
- Encode output according to context; React escaping is not a substitute for safe handling of HTML-rich content.
- Sanitize rich text with a maintained allowlist sanitizer if rich HTML is allowed.
- Protect against CSRF where cookie sessions are used.
- Apply SSRF controls to any server-side URL fetch feature: destination allowlists, private-network blocking, redirect limits and timeouts.
- Avoid unsafe redirects; allowlist redirect destinations.
- Set appropriate content security policy and other security headers after validating Next.js asset and integration requirements.
- Use generic production errors and correlation IDs.

## 14. Database and ORM Technical Standards

### 14.1 Database stack

- PostgreSQL as the primary transactional database.
- Neon as proposed managed provider.
- Drizzle ORM and Drizzle Kit as proposed schema/query/migration tooling.
- Final connection mode and pooling strategy must be validated against the selected runtime and deployment model.

### 14.2 Database access rules

- Only backend and worker services connect to the database.
- Never expose database credentials or direct database access to browser code.
- Use separate database roles/credentials for migration, runtime and read-only reporting where practical.
- Runtime credentials should have minimum required privileges.
- Keep database access inside repositories/query modules.
- Use parameterized SQL and reviewed raw SQL only where needed.
- Define transaction boundaries for payments, attendance finalization, results publication and bed allocation.
- Use foreign keys, unique constraints, check constraints and indexes to enforce integrity.
- Avoid destructive cascading deletes for historical school and financial records.

### 14.3 Schema and migration process

1. Update schema definitions in a feature branch.
2. Generate migration files.
3. Review generated SQL for destructive or locking operations.
4. Test migration against a disposable database with representative data.
5. Back up production before risky migrations.
6. Deploy backward-compatible migrations where possible.
7. Deploy application code compatible with old/new schema during transition.
8. Remove obsolete schema only in a later controlled release.
9. Record migration version and outcome.

Do not use schema push or ad-hoc production SQL as the normal release mechanism.

### 14.4 Data integrity rules

- Stable internal primary keys; do not use names or phone numbers as primary keys.
- Unique scoped admission/student identifiers.
- Version academic and fee configuration with effective dates.
- Preserve historical enrolment, class placement and results.
- Posted financial records are corrected through reversal/adjustment workflows, not destructive edits.
- Refundable deposits are not treated as earned revenue.
- Enforce non-overlapping active bed allocations if hostel is enabled.
- Maintain guardian relationship verification and revocation history.
- Detailed schema and ERD are a separate Database Design deliverable.

## 15. Caching Strategy

### 15.1 Initial policy

Start without a mandatory application cache unless a specific use case justifies one. PostgreSQL remains the source of truth.

Potential cache candidates:
- Public, approved website content.
- Static configuration that changes infrequently.
- Non-sensitive reference lists.
- Rate-limit counters and distributed coordination.
- Short-lived job metadata.

### 15.2 Sensitive-data rules

- Do not place student, guardian, finance, welfare or HR responses into shared public caches.
- Authenticated cache keys must include the correct user/scope context if caching is explicitly approved.
- Define TTL, invalidation and stale-data behaviour.
- Never use cache as the only storage for critical transactions.
- Redis/Upstash is optional until an operational need is approved.

## 16. Background Jobs and Scheduling

### 16.1 When to use jobs

Use asynchronous jobs for:
- Bulk imports and exports.
- Large report generation.
- Email/SMS/push delivery.
- Fee reminders.
- Payment reconciliation.
- Document processing and scanning.
- Scheduled summaries.
- Other operations that exceed normal interactive request budgets.

### 16.2 Proposed tooling

BullMQ with Redis is a proposed option if job volume and retry requirements justify it. A worker process can be deployed separately from the API. Do not introduce a queue for every simple operation.

### 16.3 Job requirements

- Idempotent handlers.
- Bounded retries with exponential backoff and jitter.
- Dead-letter/failed-job visibility.
- Job ownership, status and timestamps.
- Concurrency and per-tenant/per-module quotas as appropriate.
- Safe replay and operator controls.
- Correlation IDs and structured logs.
- No sensitive payloads in queue metadata unless strictly necessary.
- Durable business state remains in PostgreSQL.

### 16.4 Scheduled jobs

Scheduled tasks must use a single controlled scheduler or distributed lock to prevent duplicate execution across instances. Each job needs a defined timezone, daylight/time interpretation, idempotency strategy, failure alert and manual recovery process. School-local schedules use Asia/Kolkata unless a documented requirement says otherwise.

## 17. File Upload and Document Security

### 17.1 Storage separation

- Public website images: public optimized media service may be used.
- Student certificates, identity documents, medical records, HR files and other confidential documents: private object storage only.
- Store file metadata and access ownership in PostgreSQL.
- Provider choice between Cloudinary, ImageKit or another storage service is pending; public media and private document storage need not use the same provider.

### 17.2 Upload pipeline

1. Authenticate the uploader.
2. Authorize the document type and target record.
3. Enforce file count and byte-size limits.
4. Validate extension, declared MIME type and file signature.
5. Generate a random object key; never trust the client filename as a storage path.
6. Quarantine or scan files for malware where supported.
7. Store privately.
8. Record metadata, checksum, uploader, owner, classification and scan state.
9. Make the file available only after required checks pass.
10. Serve through a permission-checked endpoint or short-lived signed URL.

### 17.3 Download controls

- Verify access to the parent record on every request.
- Signed URLs must be short-lived and scoped to one object/action.
- Avoid predictable public URLs for private files.
- Log access to high-sensitivity documents.
- Prevent cross-origin exposure where not needed.
- Apply retention and deletion policy to both metadata and stored bytes.

## 18. Payment Integration and Financial Integrity

### 18.1 Adapter architecture

Finance module calls an internal payment adapter. The adapter isolates provider-specific SDK/API details. Provider selection is pending.

### 18.2 Payment flow

1. Backend verifies the actor's permission and invoice state.
2. Backend creates a unique payment attempt and idempotency key.
3. Provider checkout details are returned without exposing secret credentials.
4. Provider sends a signed callback/webhook.
5. Backend verifies signature and provider event identity.
6. Backend verifies payment status server-to-server where supported.
7. A database transaction records the verified payment and receipt state.
8. Duplicate callbacks are ignored safely.
9. Reconciliation compares internal transactions to provider settlement reports.
10. Refunds and reversals follow separate permission and approval workflows.

A browser redirect or frontend success message is never sufficient proof of payment.

### 18.3 Financial controls

- Maintain immutable or append-oriented posted transaction history.
- Use reversals/adjustments rather than deleting posted entries.
- Separate refundable deposits from income.
- Record actor, reason and approval for discounts, waivers, refunds and manual adjustments.
- Restrict access to payment secrets and provider dashboards.
- Do not log full card/bank credentials or payment secrets.
- Accounting, invoice, tax and receipt requirements require review by the school's finance owner.

## 19. Notifications and Communication

- Central notification service with email/SMS/push adapters.
- Store templates with versioning and approval where required.
- Respect communication preferences, consent and guardian/student restrictions.
- Do not include sensitive medical, welfare, safeguarding or financial details in message previews.
- Queue non-urgent notifications; record delivery state and provider reference.
- Retry transient errors; do not retry permanent rejection indefinitely.
- Avoid sending duplicate messages after job retries.
- Provide a manual review path for high-impact communications.
- Record the notification purpose, recipient relationship and delivery result under approved retention rules.

## 20. Logging, Audit and Observability

### 20.1 Proposed tooling

- Pino for structured application logs.
- Sentry for exception tracking, subject to data scrubbing and provider review.
- OpenTelemetry for traces and metrics.
- Hosting and database metrics for infrastructure signals.
- Dedicated audit records for business/security events.

### 20.2 Log fields

Use structured fields such as:
- Timestamp and severity.
- Environment and application/module.
- Request/correlation ID.
- Actor/service identity where appropriate.
- Operation name and outcome.
- Duration and safe error code.

Never log passwords, session cookies, access tokens, API keys, full payment secrets or unnecessary student/guardian details. Disable or scrub request-body capture for sensitive routes.

### 20.3 Audit events

Audit important events such as:
- Account provisioning, disablement and role changes.
- Login/security events where policy requires.
- Guardian verification, dispute and revocation.
- Student identity/profile changes.
- Attendance corrections.
- Marks moderation and result publication.
- Fee adjustments, payments, refunds and deposit changes.
- Sensitive welfare/medical access and changes.
- Student pickup approvals and exceptions.
- Hostel bed allocation and leave, if enabled.
- Configuration, policy and feature-flag changes.
- Import/export and privileged access.

Audit records should include actor, action, target, time, outcome, reason/approval where required and correlation ID. Protect audit history from ordinary user alteration. Restrict audit search/export and audit access to audit records.

### 20.4 Operational alerts

Alert on:
- Sustained API error/latency increases.
- Authentication abuse spikes.
- Unusual authorization denials.
- Database saturation or connectivity failure.
- Failed migrations.
- Payment webhook backlog or reconciliation mismatch.
- Background job failures/backlog.
- Notification provider outage.
- File scanning/storage failures.
- Backup failure and failed restore drills.
- Production security findings.

## 21. Performance and Scalability

### 21.1 Source performance targets

The SRS defines these proposed targets under an agreed normal-load test profile:
- 95% of standard authenticated reads within 2 seconds, excluding external provider latency.
- 95% of standard writes within 3 seconds, excluding external provider latency.
- Initial meaningful page rendering within 3 seconds on an agreed reference device/network profile.
- Large lists use server-side pagination or equivalent bounded retrieval.
- Report generation and bulk imports must not block unrelated interactive requests beyond agreed resource limits.

These are targets, not measured guarantees. The PRD also contains a separate proposed common-read API target of p95 ≤1 second; the discrepancy must be reconciled and the accepted target recorded before performance sign-off.

### 21.2 Engineering practices

- Measure before optimizing.
- Use server-side pagination and bounded filters.
- Add indexes based on query plans and actual access patterns.
- Avoid N+1 queries and over-fetching.
- Set request and database query timeouts.
- Move large exports, imports and reports to workers.
- Optimize image formats, sizes and caching for public content.
- Use database pooling appropriate to the selected Neon connection mode.
- Avoid introducing cache/search/read replicas without measured justification.
- Load test peak attendance, fee collection, report-card and notification periods.

### 21.3 Performance test profile

Before release, define:
- Expected students, guardians, staff and records.
- Concurrent active users by role.
- Peak API operations and request mix.
- Data volume and academic-year history.
- Device/browser and network reference profiles.
- Test duration, warm-up and acceptable error rates.
- p50/p95/p99 latency and throughput reporting.

## 22. Error Handling and Reliability

- Use centralized error mapping.
- Distinguish validation, authentication, authorization, conflict, rate-limit, provider and internal errors.
- Return safe messages and stable error codes.
- Use timeouts for external providers and database operations.
- Retry only transient and safe/idempotent operations.
- Do not automatically retry non-idempotent payment or financial writes without idempotency protection.
- Use transaction boundaries for critical writes.
- Record provider failure state and allow safe reconciliation.
- Expose health and readiness endpoints without leaking infrastructure secrets.
- Define graceful shutdown for API and worker processes.
- Ensure worker shutdown does not silently abandon in-flight jobs.

## 23. Privacy, Data Protection and Child Safety

### 23.1 Technical controls

- Collect only information needed for documented school purposes.
- Classify data and restrict access by sensitivity.
- Verify guardian relationships before linking accounts.
- Support multiple guardians, legal relationships, consent and revocation.
- Use age-/grade-appropriate student experiences and access policies.
- Restrict student communication and external contact according to approved policy.
- Keep welfare, counselling, medical and safeguarding records in narrower access scopes.
- Keep non-public student/guardian information off public pages and public analytics.
- Provide controlled correction, access revocation, retention and deletion workflows.
- Mask or synthesize data in non-production environments.
- Review third-party provider data handling before sending student data externally.

### 23.2 Policy/legal dependencies

The PRD/SRS require legal and school-policy review before production processing of real student data. This TDD does not determine the applicable legal requirements. School management and qualified legal/privacy stakeholders must approve privacy notices, consent, retention, data access/correction/deletion, provider contracts, data location and incident procedures.

## 24. Environment Variables and Secrets Management

### 24.1 Environment separation

- `development`
- `test`
- `staging`
- `production`

Each environment has separate database credentials, session secrets, provider credentials and storage configuration.

### 24.2 Configuration rules

- Keep a typed environment schema and fail fast on missing required variables.
- Commit `.env.example` with placeholders only.
- Ignore real `.env` files.
- Never put server secrets in `NEXT_PUBLIC_*` variables.
- Use hosting-managed secret storage or a dedicated secret manager.
- Restrict production secret access to named operators.
- Rotate credentials after suspected exposure and on a defined schedule.
- Do not print secret values during startup or debugging.
- Use separate credentials for database migrations and runtime.
- Keep test provider credentials separate from production.

### 24.3 Example variable names (no values)

```text
NODE_ENV
APP_ENV
WEB_BASE_URL
API_BASE_URL
DATABASE_URL
DATABASE_MIGRATION_URL
SESSION_SECRET
REDIS_URL
OBJECT_STORAGE_ENDPOINT
OBJECT_STORAGE_BUCKET_PRIVATE
OBJECT_STORAGE_ACCESS_KEY
OBJECT_STORAGE_SECRET_KEY
PAYMENT_PROVIDER_SECRET
PAYMENT_WEBHOOK_SECRET
EMAIL_PROVIDER_API_KEY
SMS_PROVIDER_API_KEY
SENTRY_DSN
```

Actual names must be standardized during repository setup. Secrets must never be added to this document or source control.

## 25. Docker and Local Development

- Docker Compose should provide local PostgreSQL and optional Redis.
- Local database data must be disposable and seeded with synthetic records.
- Pin container image versions; do not use floating `latest` tags for reproducible environments.
- Health checks must be configured for local dependencies.
- Keep development-only services inaccessible from public interfaces.
- Provide scripts for database start, migration, seed, reset, test and shutdown.
- Do not use production backups as local seed data.

## 26. CI/CD and Code Quality

### 26.1 Pull request checks

Every pull request should run:
1. Dependency installation using lockfile.
2. Formatting check.
3. ESLint.
4. TypeScript type check.
5. Unit tests.
6. API integration tests where relevant.
7. Build verification.
8. Dependency vulnerability review.
9. Secret scanning.
10. Static security analysis (Semgrep or approved equivalent).
11. Migration validation for database changes.

### 26.2 Release pipeline

```mermaid
flowchart TD
    Commit[Developer commit]
    PR[Pull request]
    Checks[Lint / types / tests / security / build]
    Review[Code review and approval]
    Staging[Deploy to staging]
    UAT[Smoke / E2E / stakeholder UAT]
    Approval[Release approval]
    Prod[Production deployment]
    Verify[Health checks and monitoring]
    Rollback[Rollback / forward-fix decision]

    Commit --> PR --> Checks
    Checks -->|Pass| Review
    Checks -->|Fail| PR
    Review --> Staging --> UAT --> Approval --> Prod --> Verify
    Verify -->|Failure| Rollback
```

### 26.3 Release controls

- Protect main branch.
- Require reviewed pull requests.
- Block release on unresolved critical/high security findings unless a documented risk acceptance is approved by the proper owner.
- Use staging before production.
- Require database backup and migration review for risky schema changes.
- Keep deployment and rollback instructions.
- Use feature flags for hostel and optional AI; both remain off by default.
- Do not auto-enable admissions or change official fee policies through deployment.

## 27. Deployment Design

### 27.1 Proposed providers

| Component | Proposed provider | Status |
|---|---|---|
| Next.js frontend | Vercel | Proposed |
| Express API | Render | Proposed |
| PostgreSQL | Neon | Proposed |
| Private object storage | Provider pending | Pending |
| Public media | Cloudinary or ImageKit | Pending |
| Redis | Upstash | Optional |
| CI/CD | GitHub Actions | Proposed |
| Edge WAF/DDoS | Cloudflare | Proposed |

Provider selection must consider region/data location, security controls, backup/restore, networking, cost, operational support and contract terms. No provider is formally approved by this document.

### 27.2 Environment topology

| Environment | Purpose | Data |
|---|---|---|
| Local | Developer work | Synthetic only |
| CI | Automated validation | Ephemeral synthetic data |
| Staging/UAT | Review and acceptance | Synthetic or explicitly approved masked data |
| Production | Live school operations | Verified institutional data only |

### 27.3 Deployment safeguards

- Separate projects/services and secrets by environment.
- Use HTTPS and secure headers.
- Configure trusted proxies and CORS explicitly.
- Restrict database network access where provider capabilities permit.
- Use health checks and graceful shutdown.
- Keep production debug mode disabled.
- Ensure no demo accounts or seed endpoints are enabled in production.
- Validate migration and rollback strategy.
- Confirm provider region and data processing terms before real student data is stored.

## 28. Backup, Disaster Recovery and Incident Response

### 28.1 Backup controls

- Enable approved managed database backups and point-in-time recovery where available.
- Protect backups with encryption and restricted access.
- Define backup coverage for database, private documents, configuration and required deployment artifacts.
- Monitor backup completion/failure.
- Test restore procedures periodically and before production approval.
- Maintain documented restore instructions and named owners.

### 28.2 RPO/RTO

RPO and RTO are **pending stakeholder and infrastructure approval** in the SRS. Do not invent service commitments. The school and technical owner must define acceptable data loss and recovery time for the production service.

### 28.3 Incident response

Prepare response procedures for:
- Suspected account takeover.
- Unauthorized student/guardian data access.
- Data exposure or accidental export.
- Payment fraud or reconciliation mismatch.
- Malware or malicious document upload.
- Database outage or corruption.
- Provider outage.
- Lost or compromised production secret.
- Failed deployment or migration.

Each procedure must identify incident owner, containment action, evidence preservation, communication/notification authority, recovery steps and post-incident review. Legal notification requirements must be reviewed by qualified stakeholders.

## 29. Testing Strategy and Quality Gates

### 29.1 Proposed testing tools

| Test level | Tool | Purpose |
|---|---|---|
| Unit | Vitest | Domain rules and utilities |
| API integration | Supertest + test database | Routes, middleware, service and persistence |
| Browser E2E | Playwright | User journeys across portals |
| Load/performance | k6 | Normal and peak workload |
| Security scanning | Semgrep, OWASP ZAP | Static and dynamic security checks |
| Dependency | Dependabot / dependency review | Vulnerable dependencies |
| Accessibility | axe-core + manual keyboard/screen-reader review | Accessibility checks |

### 29.2 Critical security tests

- Parent cannot access a child without a verified active relationship.
- Parent cannot access another parent's child by changing an identifier.
- Teacher cannot access unassigned classes or records.
- Finance role cannot read restricted welfare/medical details.
- Disabled account cannot continue using revoked sessions.
- Student cannot access staff/admin endpoints.
- Warden cannot access an unassigned facility; hostel tests remain conditional.
- Rate limits work across multiple API instances.
- Malformed, oversized and disallowed uploads are rejected.
- CSRF protection works for cookie-authenticated mutations.
- CORS does not allow arbitrary origins with credentials.
- Webhook signature failures are rejected.
- Duplicate/replayed payment callbacks do not duplicate transactions.
- Idempotency keys prevent duplicate financial writes.
- SQL injection, XSS, SSRF and unsafe redirect cases are tested where applicable.
- Audit logs capture required privileged changes without storing secrets.

### 29.3 Business integrity tests

- Admission submission is rejected while admissions are CLOSED.
- Student promotion preserves historical class and academic-year records.
- Attendance correction follows the configured approval process.
- Results cannot be published before required approval.
- Payment status is not determined by a browser redirect.
- Refunds and deposit adjustments preserve transaction history.
- Duplicate student/admission identifiers are rejected.
- Hostel bed overlap is prevented if hostel is enabled.
- Guardian revocation removes future access according to policy.

### 29.4 Release gates

- No unresolved critical security issue.
- High findings are fixed or formally risk-accepted by authorized owner.
- All P0 acceptance tests pass.
- Backup/restore test passes.
- Payment and webhook test suite passes before enabling online payment.
- Accessibility review completed for critical workflows.
- Performance test results meet the approved workload targets.
- Staging UAT and release approval completed.

## 30. Coding Standards and Engineering Conventions

### 30.1 General standards

- TypeScript strict mode; avoid `any` unless documented and isolated.
- Keep functions focused and modules cohesive.
- Prefer explicit types and clear domain names.
- Validate all external input.
- Keep business rules out of route/controller files.
- Use dependency injection or explicit adapters at external boundaries.
- Avoid global mutable state.
- Do not duplicate domain logic between frontend, API and worker.
- Keep comments focused on rationale, invariants and non-obvious behaviour.
- Add tests for bug fixes and critical business rules.
- Review accessibility and responsive behaviour with UI changes.

### 30.2 Database standards

- Use migrations for all schema changes.
- Add constraints for invariants that the database can enforce.
- Name indexes and constraints consistently.
- Avoid destructive deletion of historical/financial records.
- Review raw SQL.
- Capture query plans for slow queries.

### 30.3 Git standards

- Short-lived feature branches.
- Descriptive commits.
- Pull request templates with scope, tests, migration/security impact and screenshots where useful.
- No secrets, production exports or real student documents in commits.
- Require code review for sensitive modules and migration changes.

### 30.4 Definition of done for a feature

A feature is not complete until:
- Requirements and workflow states are understood.
- Authorization and record scope are implemented server-side.
- Input/output validation is present.
- Audit events are added where required.
- Error, loading, empty and retry states are handled.
- Unit/integration/E2E tests appropriate to risk pass.
- Accessibility and responsive behaviour are checked.
- Logs avoid sensitive data.
- API and technical documentation are updated.
- Migration and rollback implications are reviewed.
- Acceptance criteria are demonstrated in staging.

---

## 31. Technical Decisions Pending Approval

| ID | Decision | Current recommendation | Owner / gate |
|---|---|---|---|
| TDD-OD-001 | Confirm initial single-school scope | Single school for first release; multi-school SaaS not a first-release requirement per PRD | Project owner |
| TDD-OD-002 | Authentication/session library | Select after Next.js + Express compatibility and security review | Lead engineer |
| TDD-OD-003 | MFA method and rollout | Require for privileged accounts where approved; choose mechanism | Security owner |
| TDD-OD-004 | Exact Node.js LTS and package versions | Pin at repository initialization | Lead engineer |
| TDD-OD-005 | Neon region, plan, pooling and recovery capabilities | Validate against data-location and operational requirements | Infrastructure owner |
| TDD-OD-006 | Cloudflare/WAF plan and rules | Proposed; validate cost and configuration | Infrastructure owner |
| TDD-OD-007 | Redis/Upstash | Optional; needed for distributed limits/jobs if multi-instance | Lead engineer |
| TDD-OD-008 | BullMQ worker deployment | Add when asynchronous workload is implemented | Lead engineer |
| TDD-OD-009 | Private document storage provider | Select after privacy, region, access and scanning review | Security/infra |
| TDD-OD-010 | Public media provider | Cloudinary or ImageKit | Product/engineering |
| TDD-OD-011 | Payment provider | Pending school finance and provider approval | Finance owner |
| TDD-OD-012 | Email/SMS providers | Pending sender identity, delivery, cost and privacy review | Operations owner |
| TDD-OD-013 | Sentry and telemetry providers | Review data scrubbing, retention and region | Security/infra |
| TDD-OD-014 | Final API rate thresholds | Load test and tune; examples in Section 12 are provisional | Lead engineer |
| TDD-OD-015 | RPO/RTO and availability | Pending stakeholder approval | School management |
| TDD-OD-016 | Production support and incident ownership | Assign named owners and escalation contacts | Project owner |
| TDD-OD-017 | Data retention and privacy policies | Legal and school-policy review required | School management |
| TDD-OD-018 | AI provider and approved use cases | Optional and disabled pending approval | Project owner/privacy reviewer |

## 32. Technical Readiness Checklist

### Foundation
- [ ] PRD and SRS approved or formally baselined.
- [ ] SAD reviewed and approved.
- [ ] Initial single-school scope confirmed.
- [ ] Stack and exact supported versions approved.
- [ ] Repository and monorepo conventions approved.
- [ ] Local development environment reproducible.

### Security
- [ ] Authentication/session library selected.
- [ ] Password hashing, MFA and recovery policy defined.
- [ ] RBAC and record-level authorization matrix approved.
- [ ] Rate-limit policies and distributed store strategy approved.
- [ ] CSRF, CORS, CSP, headers and proxy trust configured.
- [ ] Secrets management and rotation process defined.
- [ ] File upload/download security reviewed.
- [ ] Threat model and privacy review completed.

### Data and integrations
- [ ] Database schema and ERD approved.
- [ ] Migration and rollback process tested.
- [ ] Payment provider and webhook design approved before online payments.
- [ ] Email/SMS provider and communication rules approved.
- [ ] Private document storage provider approved.
- [ ] Import/migration data ownership and cleansing plan defined.

### Quality and operations
- [ ] Unit, integration, E2E, load and security tests configured.
- [ ] Logging, monitoring and alerting configured.
- [ ] Backup and restore tested.
- [ ] RPO/RTO approved.
- [ ] Staging/UAT and production release process documented.
- [ ] Incident response and support ownership assigned.
- [ ] Accessibility and performance acceptance profiles agreed.

## 33. Downstream Documents

After this TDD is reviewed, prepare:

1. Database Design Document and ERD.
2. API Specification / OpenAPI contract.
3. Detailed RBAC Permission Matrix.
4. Workflow and Business Rules Specification.
5. Security and Privacy Architecture / Threat Model.
6. UI/UX Design System and screen-by-screen specification.
7. Testing and Quality Strategy.
8. Infrastructure and Deployment Runbook.
9. Data Migration and Import Plan.
10. Implementation Roadmap and Development Readiness Review.

## 34. Review and Approval Record

| Role | Name | Decision | Date | Comments |
|---|---|---|---|---|
| Project Owner | Pending | Pending | Pending | |
| Lead Engineer | Pending | Pending | Pending | |
| School Management Representative | Pending | Pending | Pending | |
| Security / Privacy Reviewer | Pending | Pending | Pending | |
| QA Reviewer | Pending | Pending | Pending | |

**Current decision:** Draft for technical review. No implementation or production approval is implied.

---

## Appendix A — SRS-to-TDD Traceability (High Level)

| SRS requirement area | TDD sections |
|---|---|
| Authentication and account management | 10 |
| User, role and permission management | 11 |
| Public website and admissions | 7, 9, 23 |
| Student and guardian management | 11, 23 |
| Academics, attendance and examinations | 8, 9, 14, 29 |
| Fees and finance | 9, 14, 18, 29 |
| Transport, library, HR and operations | 8, 14 |
| Communication and notifications | 16, 19 |
| Student safety and welfare | 11, 23, 29 |
| Conditional hostel | 2, 8, 11, 29 |
| Reports and analytics | 7, 16, 21 |
| Security and privacy NFRs | 10–13, 17, 23, 29 |
| Performance NFRs | 7, 9, 12, 15, 16, 21, 29 |
| Reliability and availability | 18, 20, 22, 26–28 |
| Backup and disaster recovery | 14, 28 |
| Error handling and audit | 13, 20, 22 |

## Appendix B — Glossary

| Term | Meaning |
|---|---|
| ABAC | Attribute-Based Access Control |
| ADR | Architecture Decision Record |
| API | Application Programming Interface |
| CSRF | Cross-Site Request Forgery |
| CSP | Content Security Policy |
| E2E | End-to-End testing |
| IDOR | Insecure Direct Object Reference |
| MFA | Multi-Factor Authentication |
| ORM | Object-Relational Mapper |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| RBAC | Role-Based Access Control |
| SSRF | Server-Side Request Forgery |
| WAF | Web Application Firewall |

---
**End of document — ANVIL Technical Design Document v1.0**
