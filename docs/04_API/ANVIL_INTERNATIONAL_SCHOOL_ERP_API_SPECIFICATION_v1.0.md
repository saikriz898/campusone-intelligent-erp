# ANVIL International School ERP
# API Specification Document

**Document ID:** ANV-API-001  
**Version:** 1.0  
**Status:** Draft for review — not approved for implementation  
**Prepared:** 05 December 2026  
**Base path:** `/api/v1`  
**Product:** ANVIL International School Digital Platform and ERP  
**Academic baseline:** 2027–2028  
**Initial scope:** Single-school deployment  
**Timezone:** `Asia/Kolkata`

> This document defines proposed HTTP contracts and implementation rules. PRD, SRS, SAD, TDD and database documents remain review drafts. Endpoint names, role permissions, policies, provider choices and final schema must be reviewed before implementation. Examples are illustrative contracts, not evidence that an API currently exists.

---

## 1. Purpose

Define the API boundary between the ANVIL frontend, backend domain services, database and approved external integrations. The API is a versioned contract, not a direct reflection of database table names.

## 2. Source basis and constraints

The following project files were inspected for this specification:
- PRD v1.0
- SRS v1.0
- System Architecture Document v1.0
- Technical Design Document v1.0
- Database Design Document v1.0
- ER Diagrams v1.0
- Database Data Dictionary v1.0

### 2.1 Source-established constraints

- Initial deployment is single-school; multi-school tenancy is not a first-release commitment.
- Demo institutional data must not be represented as verified production information.
- Admissions are currently `CLOSED` and applications are disabled.
- Original configuration identifies a Day School and hostel unavailable; hostel remains conditional and disabled.
- Internal ERP staff/admin accounts do not have public self-signup.
- Parent and student accounts are provisioned through a controlled school-approved process.
- Parent access requires a verified guardian relationship and applicable record-level permission.
- Teachers and staff are restricted by assigned class, department, duty and scope.
- Sensitive welfare, medical, payroll, finance and child records require stricter access.
- Optional AI features are not core product identity and must not be enabled without separate approval.
- CBSE affiliation/recognition identifiers are unassigned in the supplied baseline.

## 3. API architecture

```mermaid
flowchart TD
  UI[Next.js Web / Portal] -->|HTTPS JSON| EDGE[Edge / TLS / WAF]
  EDGE --> API[Express REST API /api/v1]
  API --> AUTH[Authentication]
  AUTH --> POLICY[Authorization and Record Scope]
  POLICY --> VALID[Validation and Rate Limits]
  VALID --> ROUTES[Versioned Route Handlers]
  ROUTES --> SERVICES[Domain Application Services]
  SERVICES --> REPOS[Repositories / Drizzle]
  REPOS --> DB[(PostgreSQL)]
  SERVICES --> OUTBOX[Transactional Outbox]
  OUTBOX --> WORKER[Background Worker]
  WORKER --> PROVIDERS[Approved Email / SMS / Payment / Storage]
```

### 3.1 Responsibilities

- Frontend: presentation, client-side usability validation and API consumption. It is not a security boundary.
- API: authentication, authorization, validation, rate limits, orchestration, response shaping and audit context.
- Domain services: business rules, workflow transitions and transaction boundaries.
- Repositories: controlled database access using Drizzle/SQL.
- Worker: asynchronous notifications, imports, exports, scheduled tasks and provider callbacks where appropriate.
- Providers: external integrations behind adapters.

### 3.2 API style

- REST resource-oriented endpoints.
- HTTPS only outside local development.
- JSON request and response bodies except documented multipart uploads, downloads and webhook payloads.
- Base path `/api/v1`.
- OpenAPI 3.x contract maintained alongside implementation.
- No direct database-table exposure.
- Do not expose stack traces, SQL errors, internal storage keys or provider secrets.

## 4. URL and method conventions

| Method | Meaning | Typical use |
|---|---|---|
| GET | Read | Retrieve collection or resource |
| POST | Create or execute a non-idempotent command | Create application, issue invoice, request password reset |
| PUT | Replace a resource representation | Use sparingly for complete replacement |
| PATCH | Partial update | Update permitted profile fields |
| DELETE | Delete/deactivate | Only where policy permits; usually archive/deactivate |

Conventions:
- Use plural nouns: `/students`, `/admission-applications`.
- Use kebab-case for compound paths.
- Use nested routes only when the relationship is clear and authorization depends on it.
- Prefer explicit action subresources for workflow commands: `/approve`, `/publish`, `/revoke`, `/allocate`.
- Do not use verbs in ordinary resource paths when standard HTTP semantics suffice.
- Never accept arbitrary table names, SQL, column names or unvalidated sort expressions from clients.

## 5. Authentication and session contract

### 5.1 Session model

The exact authentication library is pending selection. The API contract assumes secure server-managed sessions or an equivalently reviewed mechanism. Prefer secure, HttpOnly, SameSite cookies for browser sessions when compatible with deployment architecture. Do not put long-lived bearer tokens in localStorage.

Cookie attributes and CSRF controls must be finalized for the actual frontend/API origin arrangement.

### 5.2 Authentication endpoints

| Method | Endpoint | Purpose | Auth |
|---|---|---|---|
| POST | `/auth/sessions` | Authenticate and create session | Public, rate-limited |
| DELETE | `/auth/sessions/current` | Logout current session | Authenticated |
| GET | `/auth/sessions/current` | Get current account/session summary | Authenticated |
| GET | `/auth/sessions` | List own active sessions | Authenticated |
| DELETE | `/auth/sessions/{sessionId}` | Revoke own eligible session or admin-authorized session | Auth + permission |
| POST | `/auth/password-reset-requests` | Request reset without account enumeration | Public, rate-limited |
| POST | `/auth/password-resets` | Consume one-time reset token | Public, rate-limited |
| POST | `/auth/account-verification-requests` | Request controlled verification | Context-dependent |
| POST | `/auth/account-verifications` | Complete verification | Token/context |
| POST | `/auth/mfa/challenges` | Start MFA challenge | Authenticated |
| POST | `/auth/mfa/challenges/verify` | Verify MFA challenge | Authenticated |
| GET | `/auth/me` | Current user profile and safe permission summary | Authenticated |

No public endpoint creates a staff or administrator account. Staff provisioning is an authorized administration workflow.

### 5.3 Login request example

```json
{
  "loginIdentifier": "staff@example.invalid",
  "password": "example-only-not-a-real-password"
}
```

Successful response example:

```json
{
  "data": {
    "user": {
      "id": "0f2f8a2a-5ef4-4d0d-9e2c-6d8c8b1d4c20",
      "displayName": "Example Staff",
      "accountStatus": "ACTIVE"
    },
    "session": {
      "expiresAt": "2027-01-01T10:00:00Z"
    }
  },
  "meta": {
    "requestId": "req_example_01"
  }
}
```

The session cookie is set through `Set-Cookie`; the raw session secret is never returned in JSON.

### 5.4 Authentication rules

- Generic login and reset messages must not reveal whether an account exists.
- Apply configurable throttling, lockout/backoff and abuse detection.
- Record successful/failed login, logout, reset, MFA and administrative revocation events.
- Reset tokens are hashed at rest, expire, are single-use and are invalidated after use.
- Deactivated/suspended users lose protected access immediately.
- Privileged-account MFA is recommended; final policy pending.

## 6. Authorization model

### 6.1 Permission decision

Each protected operation evaluates:
1. authenticated account status;
2. permission key for the requested action;
3. assigned role(s);
4. effective dates and assignment status;
5. resource scope (institution, department, grade, section, facility, case);
6. record relationship (verified guardian/student link, assigned teacher, case assignment);
7. field-level restrictions and workflow state.

Authorization must be enforced server-side on every request, including object identifiers supplied by the client. A UUID is not proof of access.

### 6.2 Permission key examples

Illustrative keys:
- `students.read`
- `students.create`
- `students.update`
- `students.archive`
- `guardians.verify`
- `attendance.record`
- `attendance.correct.request`
- `attendance.correct.approve`
- `examinations.marks.enter`
- `results.publish`
- `finance.invoices.read`
- `finance.payments.collect`
- `finance.refunds.approve`
- `welfare.cases.read`
- `welfare.cases.update`
- `hostel.beds.allocate`
- `hostel.boys.read`
- `hostel.girls.read`
- `system.users.provision`
- `system.audit.read`

The final permission catalog belongs in the RBAC Permission Matrix phase.

### 6.3 Special access constraints

- Parent/guardian: only verified relationships, active consent/authority and permitted child records.
- Student: own permitted profile and age/stage-appropriate features.
- Teacher: assigned classes/subjects and approved student fields.
- Class teacher: additional class-level responsibilities only within assigned section.
- Accountant: finance data; not automatically welfare/medical access.
- Warden: only assigned hostel facility and permitted residential records.
- Boys/girls hostel data: independently scoped; no implicit cross-facility access.
- Welfare/medical: narrowly scoped, purpose-limited access.
- System administrator: platform administration does not automatically grant unrestricted access to all sensitive business records.

## 7. Standard request rules

### 7.1 Content types

- JSON: `Content-Type: application/json`
- Multipart upload: `multipart/form-data` on documented upload endpoints.
- Downloads: streamed binary with safe `Content-Disposition`.
- Webhooks: provider-specific verified content type and signature process.

### 7.2 Common headers

| Header | Requirement |
|---|---|
| `Accept` | `application/json` for JSON endpoints |
| `Content-Type` | Required when request body exists |
| `X-Request-Id` | Optional client correlation ID; server validates/creates one |
| `Idempotency-Key` | Required for defined retry-sensitive operations |
| `If-Match` / `If-None-Match` | Optional HTTP conditional request support |
| CSRF token/header | Required for cookie-authenticated state-changing browser requests, according to chosen CSRF design |

### 7.3 Date/time conventions

- Use ISO 8601 dates (`YYYY-MM-DD`) for date-only values.
- Use RFC 3339 timestamps with timezone for instants.
- Store event instants in UTC; render using institution timezone `Asia/Kolkata`.
- Do not parse locale-formatted date strings in API contracts.
- Use explicit local date and timezone semantics for school-day events.

## 8. Standard success responses

Single resource:

```json
{
  "data": {
    "id": "0f2f8a2a-5ef4-4d0d-9e2c-6d8c8b1d4c20",
    "status": "ACTIVE"
  },
  "meta": {
    "requestId": "req_example_02"
  }
}
```

Collection:

```json
{
  "data": [],
  "meta": {
    "requestId": "req_example_03",
    "pagination": {
      "page": 1,
      "pageSize": 25,
      "totalItems": 0,
      "totalPages": 0
    }
  }
}
```

Asynchronous job:

```json
{
  "data": {
    "jobId": "2c4b6e20-7d8c-4b0f-9d44-0b11b0e0c3e0",
    "status": "QUEUED",
    "statusUrl": "/api/v1/import-jobs/2c4b6e20-7d8c-4b0f-9d44-0b11b0e0c3e0"
  },
  "meta": {
    "requestId": "req_example_04"
  }
}
```

## 9. Standard error contract

Use a stable envelope:

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more fields need attention.",
    "details": [
      {
        "field": "dateOfBirth",
        "code": "INVALID_DATE",
        "message": "Enter a valid date."
      }
    ]
  },
  "meta": {
    "requestId": "req_example_05"
  }
}
```

Rules:
- `code` is stable and machine-readable.
- `message` is safe and user-facing.
- `details` is optional and must not expose protected values.
- Include request/correlation ID.
- Never include stack traces, SQL statements, secrets, session tokens or private record contents.

## 10. HTTP status conventions

| Status | Use |
|---|---|
| 200 | Successful read/update/action with response |
| 201 | Resource created |
| 202 | Accepted for asynchronous processing |
| 204 | Successful operation with no response body |
| 400 | Malformed request or invalid query structure |
| 401 | Missing/invalid authentication |
| 403 | Authenticated but not authorized |
| 404 | Resource absent or intentionally concealed to avoid disclosure |
| 409 | State conflict, duplicate or concurrency conflict |
| 413 | Upload too large |
| 415 | Unsupported media type |
| 422 | Semantically invalid request or business rule failure |
| 429 | Rate limit exceeded |
| 500 | Unexpected internal error |
| 502 | Invalid/unavailable upstream response |
| 503 | Temporarily unavailable service |
| 504 | Upstream timeout |

Use `404` rather than `403` where disclosure of a protected resource's existence would itself be unsafe; apply consistently.

## 11. Pagination, filtering and sorting

Collection query parameters:
- `page` (1-based; default 1)
- `pageSize` (default 25; proposed maximum 100)
- `cursor` (for cursor-based endpoints)
- `sort` (allowlisted field)
- `order` (`asc` or `desc`)
- `q` (bounded search term)
- documented filters such as `status`, `academicYearId`, `gradeLevelId`, `sectionId`, `from`, `to`.

Rules:
- Server-side pagination for large collections.
- Validate all filters and sort keys against allowlists.
- Enforce maximum page size and date-range limits.
- Prefer cursor pagination for large/high-churn lists.
- Never accept raw SQL or arbitrary operators from clients.
- Sensitive reports require smaller limits and stricter permissions.

## 12. Concurrency and idempotency

- Require `Idempotency-Key` for payment creation, payment callback processing, refund initiation, admission conversion and other operations where retries could create duplicate effects.
- Store key, actor, operation scope, request fingerprint and result metadata.
- Reuse of a key with a different payload returns `409 IDEMPOTENCY_KEY_REUSED`.
- Use optimistic version checks for editable records where concurrent changes are possible.
- Use database transactions and constraints; disabled buttons are not a duplicate-prevention strategy.
- Payment provider callbacks must be signature-verified and idempotent.

## 13. API endpoint catalogue by domain

The endpoint inventory is maintained separately in `ANVIL_API_ENDPOINT_CATALOG_v1.0.md`. All endpoint rows are proposed. The inventory includes public website, authentication, users/RBAC, institution, admissions, students, guardians, academics, attendance, exams, finance, HR, transport, library, communication, welfare, hostel, operations, files, reports and system management.

## 14. Domain contract requirements

### 14.1 Public website and institution

Public endpoints expose only approved public content. No student, guardian, staff-private, financial or operational records are exposed.

- Public website content must be publication-approved.
- Public admissions status must reflect the configured state.
- While admissions are `CLOSED`, application creation returns a stable business error and does not create an application.
- Hostel page/API must not imply operational availability while hostel is disabled.
- School claims such as affiliation, approvals, leadership credentials and facilities require institutional verification before publication.

### 14.2 Admissions

- Application creation is available only when the application window is enabled and open.
- Server validates academic year, requested grade and configured eligibility policy.
- Do not hard-code statutory age cutoffs; use approved, versioned policy configuration.
- Document uploads use private file storage and malware scanning.
- Application transitions are explicit and audited.
- Only authorized staff can review, approve/reject or convert an application.
- Conversion is atomic and idempotent; one application creates at most one student.
- Admission fee values from demo configuration must be verified before live billing.

### 14.3 Students and guardians

- Student creation is an authorized admission conversion or approved administrative workflow.
- Student identifiers are generated server-side.
- Parent/guardian relationship must be school-verified.
- A guardian can have multiple students; a student can have multiple guardians.
- Revoked/disputed relationships immediately lose access according to policy.
- Parent-facing responses use field allowlists and do not serialize internal records wholesale.
- Age/stage access is derived from DOB, academic year and approved policy; no static age-based permission assumptions.

### 14.4 Academics and attendance

- Academic years, grades, sections, subjects and enrolments are versioned/historical.
- Promotion creates a new enrolment; prior enrolment is preserved.
- Class capacity and duplicate enrolment are checked transactionally.
- Attendance grain (daily, period-wise or both) remains an open decision.
- Attendance corrections preserve original value, corrected value, reason, actor and approval.
- Teachers can record attendance only within assigned scope.

### 14.5 Examinations and results

- Marks must be within configured component maximum.
- Marks entry, moderation, approval and publication are separate workflow states.
- Published results are frozen/versioned.
- Corrections after publication require explicit permission, reason, approval and audit.
- Parent/student access is restricted to the correct student and publication status.

### 14.6 Fees and finance

- Fee plans are versioned; invoices retain immutable line snapshots.
- Payment initiation requires idempotency.
- Payment settlement requires verified provider callback or approved reconciliation.
- Payment allocations cannot exceed settled payment amount or invoice outstanding balance.
- Refunds reference original payments and require configured approval.
- Refundable deposits are separate from earned fee revenue.
- Posted financial records are corrected through reversals/adjustments, not destructive edits.
- Do not store card PAN/CVV or bank credentials.
- Final gateway, accounting depth, receipt rules, taxes and reconciliation policy remain pending.

### 14.7 Staff and HR

- Staff accounts are provisioned by authorized administrators; no public signup.
- Employment, department and assignment history is preserved.
- Payroll and sensitive HR endpoints have restricted permissions and audit.
- Statutory payroll rules are not inferred by this API specification.

### 14.8 Student welfare and medical

- Case-level authorization and purpose limitation are required.
- General student endpoints must not embed medical or welfare notes.
- Read, update, export and disclosure events are audited.
- Parent disclosure depends on school policy and legal review; do not assume automatic access.

### 14.9 Hostel (conditional)

- All hostel endpoints are feature-gated and unavailable while disabled.
- Boys' and girls' facility access is separately scoped.
- Warden access is restricted to assigned facility.
- Bed allocation prevents overlapping active date ranges.
- Leave/outpass requires configured parent/school approval and check-out/check-in controls.
- Do not activate hostel endpoints until operational readiness and policy approvals are complete.

### 14.10 Files

- Upload flow: request authorization -> upload to quarantine/private storage -> inspect size/type -> malware scan -> associate owner -> mark available.
- Download flow: authenticate -> authorize owner/record access -> issue short-lived signed URL or stream -> audit where required.
- Never trust file extension or client MIME alone.
- Prevent path traversal, public bucket exposure and cross-record file access.

## 15. File upload contract

Proposed two-step pattern:
1. `POST /api/v1/files` with multipart file and metadata.
2. Server validates and scans; response contains file metadata and processing status.
3. Owner association occurs only after authorization.
4. `GET /api/v1/files/{fileId}/download` authorizes every request.

Proposed upload controls:
- Configurable size limits by document type.
- MIME sniffing and extension allowlist.
- Malware scanning/quarantine.
- Random object keys.
- Private storage by default for student/guardian/staff documents.
- Retention classification and deletion workflow.
- No permanent public URL for private records.

## 16. Webhooks and external callbacks

### 16.1 Payment webhook

`POST /api/v1/webhooks/payments/{provider}`

Requirements:
- Verify provider signature using secret manager-held secret.
- Validate timestamp/replay protection where supported.
- Store provider event ID and enforce idempotency.
- Acknowledge only after durable receipt/queueing according to provider contract.
- Reconcile final status; do not trust browser redirect.
- Never log secrets or full payment credentials.

### 16.2 Other provider callbacks

Email/SMS delivery callbacks may update delivery status after signature verification where supported. External callback endpoints are not general user APIs and must be isolated from browser session assumptions.

## 17. Reports and exports

- Reports require explicit report permissions and scoped filters.
- Large exports run asynchronously and return a job resource.
- Date range, row count, file size and concurrency limits are enforced.
- Export files are private, short-lived and audited.
- Student/guardian data exports must enforce the same record-level authorization as interactive APIs.
- Report aggregates must not leak restricted case details or identify students in unauthorized audiences.

## 18. Rate limiting and abuse prevention

Initial rate-limit values are not final. TDD contains provisional policy examples; final limits must be load-tested and approved.

Apply layered limits:
- IP/network limits for public unauthenticated routes.
- Account-based limits for login/reset.
- User and permission-based limits for authenticated operations.
- Resource-specific limits for search, exports, uploads and expensive reports.
- Shared Redis-backed counters when running multiple API instances.
- Return `429` with safe retry guidance; use `Retry-After` where appropriate.
- Do not rely on IP-only throttling for authenticated users.

## 19. Security requirements

- TLS in production.
- Secure cookie/session and CSRF design.
- Password hashing with Argon2id if local passwords are used.
- Server-side RBAC and record-level authorization.
- Input validation with Zod or equivalent shared schemas.
- Output encoding and safe file handling.
- SQL injection prevention through parameterized queries/ORM.
- CORS allowlist; never wildcard credentialed origins.
- Security headers and appropriate CSP.
- Rate limits and abuse monitoring.
- Secret manager for integration credentials.
- Audit sensitive actions and access.
- Minimize child data in logs and analytics.
- No private student data in URLs, analytics events or error messages.
- Dependency scanning and security testing in CI.

## 20. Error handling and observability

Every request receives a correlation/request ID. Structured logs may include:
- request ID, route template, method, status, latency;
- authenticated actor ID where appropriate;
- domain action and outcome;
- upstream provider category and sanitized code.

Do not log:
- passwords, reset tokens, session secrets;
- full payment secrets or credentials;
- unrestricted request bodies;
- sensitive welfare/medical notes;
- unnecessary student/guardian PII.

External failures must be distinguishable from completed business operations. Background jobs expose safe status and retry behavior.

## 21. API versioning and deprecation

- Initial version `/api/v1`.
- Additive, backward-compatible changes preferred.
- Breaking changes require new version or approved migration plan.
- Document deprecation date, replacement, migration steps and active client usage.
- Maintain frontend/backend compatibility during staged deployments.
- OpenAPI document is version-controlled and reviewed in pull requests.

## 22. Testing requirements

- Unit tests for domain services and validation.
- API integration tests for route/middleware/service/database behavior.
- Contract tests against OpenAPI.
- Authorization negative tests for cross-student, cross-guardian, cross-class, cross-department, welfare and hostel access.
- Workflow tests for admission closure, admission conversion, attendance correction, result publication, payment idempotency, refund, guardian revocation and feature gates.
- File upload security tests.
- Rate-limit and abuse tests.
- Load tests for SRS critical journeys and agreed performance targets.
- Webhook signature, replay and duplicate-delivery tests.
- Migration tests on production-like data.
- E2E tests with non-production synthetic records only.

## 23. API acceptance criteria

1. Every implemented endpoint appears in the approved OpenAPI contract.
2. Every protected endpoint has documented permission and record scope.
3. Every write endpoint has validation, audit and explicit workflow behavior.
4. Authentication/reset flows do not disclose account existence.
5. Admissions API rejects submissions while CLOSED.
6. No public self-signup exists for staff/admin accounts.
7. Guardian endpoints enforce verified relationships and revocation.
8. Student, welfare, medical, payroll and finance data are field- and record-scoped.
9. Hostel endpoints remain unavailable while the feature is disabled.
10. Payment operations are idempotent and provider events are verified.
11. Standard success/error envelopes and status codes are used consistently.
12. Pagination, sorting and filters are allowlisted and bounded.
13. Sensitive errors and logs contain no secrets or private record contents.
14. Contract, security, integration and E2E tests pass.
15. API documentation matches deployed behavior.

## 24. Open decisions

| ID | Decision | Owner |
|---|---|---|
| API-OD-01 | Authentication/session library and cookie topology | Technical/security |
| API-OD-02 | Same-origin proxy vs separate frontend/API origins | Technical |
| API-OD-03 | CSRF strategy and cookie attributes | Security |
| API-OD-04 | Final role/permission matrix | Product + school |
| API-OD-05 | Daily vs period attendance contracts | Academic owner |
| API-OD-06 | Payment gateway and webhook contract | Finance + technical |
| API-OD-07 | Email/SMS provider and consent rules | School + technical |
| API-OD-08 | File storage provider and malware scanner | Technical |
| API-OD-09 | Single-school vs future tenant identifier | Product + technical |
| API-OD-10 | Rate-limit values and export limits | Security + QA |
| API-OD-11 | Result grading and publication workflow | Academic owner |
| API-OD-12 | Welfare/medical disclosure policy | School leadership |
| API-OD-13 | Hostel activation and warden scope | School leadership |
| API-OD-14 | Data retention and export expiry | Governance/legal |
| API-OD-15 | Public website content approval workflow | School administration |

## 25. Review and approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Product owner | Pending | Pending | Pending |
| School administration | Pending | Pending | Pending |
| Academic representative | Pending | Pending | Pending |
| Finance representative | Pending | Pending | Pending |
| Technical lead | Pending | Pending | Pending |
| Security/privacy reviewer | Pending | Pending | Pending |

**Status remains Draft until reviewed and approved.**
