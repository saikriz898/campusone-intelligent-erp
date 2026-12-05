# ANVIL International School ERP
# Master Implementation Roadmap and Missing-Work Audit
**Version:** 1.0  
**Date:** 05 December 2026  
**Status:** Planning Baseline — Not an implementation completion report  
**Repository:** `saikriz898/anvil-school-erp`  
**Branch recorded in audit:** `main`

---

# 1. Purpose

This document consolidates the implementation sequence for ANVIL International School ERP. It is intended to answer:

- What has already been documented or scaffolded?
- What is still missing from the repository?
- What must be implemented first?
- How should the frontend demo, backend, database and real integration be delivered?
- Where do rate limiting, connectivity, debugging, testing and security belong?
- What must pass before moving to the next phase?

This is a plan and gap assessment based on the available Phase 0 repository audit report and project records. It is **not** a fresh live GitHub checkout, and it does not claim that any new application code has been implemented or tested.

# 2. Executive Status

## 2.1 What the available audit says

The Phase 0 audit report records:

- Repository: `saikriz898/anvil-school-erp`.
- Branch: `main`.
- Latest audited commit: `22fa70d` — `chore: initialize Phase 2.1 repository folder structure`.
- A prior README creation/push was recorded at commit `a0a89345`.
- Repository was documentation-only plus an empty folder scaffold at the time of audit.
- No `package.json`, lockfile, `.env*`, `tsconfig.json`, application source code or test implementation was found.
- `apps/web`, `apps/api`, shared packages, `tests/` and public asset directories were folder scaffolds.
- 65 documentation/manifest files were reported present.
- Ten implementation-control documents were created under `docs/implementation/`.
- No actual school logo, favicon, campus image, font, illustration or other media asset was found.
- The audit explicitly states that application builds and tests were not executed because application code and package manifests did not exist.

## 2.2 Status by workstream

| Workstream | Status supported by audit/project records | What that means |
|---|---|---|
| Git repository | Exists | Repository and branch are established |
| Root README | Exists; prior creation/push recorded | Review and improve it; do not recreate blindly |
| Folder structure | Scaffold exists | Directories are not working applications |
| Product/engineering documents | Large documentation baseline reported | Documents still need approval and reconciliation |
| Implementation control pack | Ten files reported created | Confirm they are present, tracked and current |
| Frontend | Not implemented in audited repository | Build from approved UI specifications |
| Backend | Not implemented in audited repository | Build API and domain services |
| Database runtime/schema | Not implemented in audited repository | Create migrations, schema and seed system |
| Frontend/backend integration | Not implemented | Requires API contract and running services |
| Authentication/RBAC runtime | Not implemented | Security-critical implementation work remains |
| Rate limiting | Not implemented | Design and configure before public exposure |
| Debugging/observability | No runtime implementation reported | Establish early and expand continuously |
| Automated tests | No test implementation reported | Build test harness and tests |
| Production deployment | Not evidenced | Deployment plan is not a deployment |

**Important:** “Document exists” is not the same as “feature is implemented”; “folder exists” is not the same as “application is built”; “test file exists” is not the same as “test passed”.

# 3. Existing Documentation and Control Files

## 3.1 Existing repository documentation reported by the audit

The audit reports the following documentation groups:

### Phase 1 — Product requirements
- `PRD.md`
- `SRS.md`
- `FEATURE_SPECIFICATION.md`
- `USER_ROLES_PERMISSION_MATRIX.md`
- `BUSINESS_RULES.md`
- `DATA_DICTIONARY.md`
- `NOTIFICATION_SPECIFICATION.md`
- Seven additional gap-closure specifications

### Phase 2 — System engineering
- `SYSTEM_ARCHITECTURE.md`
- `DATABASE_DESIGN.md`
- `API_SPECIFICATION.md`
- `INTEGRATION_SPECIFICATION.md`
- `FILE_MANAGEMENT_SPECIFICATION.md`
- `BACKGROUND_JOBS_SPECIFICATION.md`
- Seven additional gap-closure specifications

### Phase 3 — Security and quality
- `SECURITY_ARCHITECTURE.md`
- `THREAT_MODEL.md`
- `DATA_PRIVACY_POLICY.md`
- `TEST_STRATEGY.md`
- `TEST_CASES.md`
- `DISASTER_RECOVERY_PLAN.md`
- Six additional gap-closure specifications

### Phase 4 — Delivery and operations
- `DEVELOPMENT_SETUP.md`
- `CI_CD_SPECIFICATION.md`
- `DEPLOYMENT_ARCHITECTURE.md`
- `MONITORING_AND_OBSERVABILITY.md`
- `IMPLEMENTATION_ROADMAP.md`
- `DEFINITION_OF_DONE.md`
- Seven additional gap-closure specifications

### Supporting references
- `TECH_STACK.md`
- `AUTHENTICATION_AUTHORIZATION.md`
- `PAGE_INVENTORY.md`
- `FRONTEND_DESIGN_AND_ENGINEERING_STANDARD.md`
- `APPLICATION_WORKFLOWS_AND_PAGE_UX_SPECIFICATION.md`
- `INSTITUTION_CONFIGURATION_AUDIT.md`
- `institution-config.demo.json`
- Two further reference documents reported in the manifest

The exact file contents and current Git state must be checked in the working repository before modifying these documents.

## 3.2 Implementation control pack reported as created

The Phase 0 report records these ten files under `docs/implementation/`:

1. `MASTER_IMPLEMENTATION_PLAN.md`
2. `IMPLEMENTATION_PHASE_BREAKDOWN.md`
3. `TASK_DEPENDENCY_MATRIX.md`
4. `REQUIREMENTS_TRACEABILITY_MATRIX.md`
5. `IMPLEMENTATION_GATES.md`
6. `AGENT_ASSIGNMENT_MATRIX.md`
7. `ASSET_INTEGRATION_PLAN.md`
8. `IMPLEMENTATION_STATUS.md`
9. `DEVELOPMENT_EXECUTION_GUIDE.md`
10. `PHASE_ACCEPTANCE_CHECKLISTS.md`

Before implementation, verify these files still exist, are current, are included in the intended Git changes and agree with this roadmap. Do not generate competing copies with different phase numbering.

## 3.3 New supporting document from this planning session

- `ANVIL_International_School_ERP_TESTING_QUALITY_IMPLEMENTATION_PLAN_v1.0.md`

It was generated as a separate downloadable planning artifact. It must be copied into the repository's canonical quality documentation location and reconciled with the existing `TEST_STRATEGY.md`, `TEST_CASES.md` and `DEFINITION_OF_DONE.md` before it is treated as part of the repository baseline.

# 4. Missing Work — What Is Not Yet Built

The table below distinguishes missing implementation from missing documentation. It is based on the supplied audit report, not a live repository scan.

## 4.1 Application foundation

| Item | Audit status | Required action |
|---|---|---|
| Root `package.json` | Missing | Create workspace scripts and package metadata |
| `pnpm-workspace.yaml` | Missing | Establish pnpm workspace |
| `pnpm-lock.yaml` | Missing | Generate and commit lockfile |
| `turbo.json` | Missing | Configure task pipeline |
| TypeScript base configs | Missing | Create strict shared configuration |
| ESLint/Prettier configs | Missing | Configure lint and formatting |
| `.gitignore` | Verify | Ensure secrets, build outputs and local files are excluded |
| `.editorconfig` | Verify/create | Normalize editor behavior |
| `.nvmrc` or runtime policy | Missing/not evidenced | Pin supported Node.js runtime |
| Docker Compose | Missing/not evidenced | Define local PostgreSQL and optional Redis |
| `.env.example` | Missing | Document variable names only, with safe placeholders |
| Environment validation | Missing | Validate required variables at startup |
| CI workflow | Folder scaffold only | Implement GitHub Actions checks |
| Workspace package manifests | Missing | Initialize each app/package |

## 4.2 Frontend

- Next.js application manifest and source code.
- App Router route structure.
- Public website pages.
- Authentication screens and session states.
- ERP shell, sidebar, topbar and responsive navigation.
- Dashboard pages and widgets.
- Module screens from the Phase 12 UI/UX specification.
- Reusable components and design tokens.
- Forms, tables, filters, dialogs, drawers and feedback states.
- API client, typed contracts and error handling.
- Mock/demo data layer kept separate from real API data.
- Loading, empty, error, unauthorized and offline states.
- Accessibility and responsive verification.
- Frontend unit/component and Playwright tests.

## 4.3 Backend

- Express application entry point and bootstrap.
- Route registry and API versioning.
- Request validation and response contracts.
- Authentication/session implementation.
- Authorization and record-level scope enforcement.
- Domain services and repositories.
- Database transaction boundaries.
- Central error handling.
- Request ID and structured logging.
- Rate limiting and abuse controls.
- Audit trail for sensitive actions.
- Health, readiness and dependency checks.
- File access authorization.
- Background jobs and notification adapters, where required.
- API integration and security tests.

## 4.4 Database

- Drizzle configuration and schema source files.
- Initial PostgreSQL migrations.
- Migration runner and rollback/recovery procedure.
- Constraints, indexes and foreign keys.
- Reference/master data seed scripts.
- Synthetic demo student, guardian, staff and academic records.
- Test fixtures separate from demo seed data.
- Database connection pooling configuration.
- Backup/restore verification.
- Migration tests and data-integrity tests.

## 4.5 Security and operations

- Password/session implementation and secure cookie policy.
- MFA policy for privileged users (decision and implementation).
- RBAC and record-level authorization runtime.
- CSRF/CORS/security-header configuration appropriate to deployment topology.
- Input validation and output encoding.
- SQL injection/XSS/CSRF/SSRF and file-upload defenses.
- Login and API abuse controls.
- Secret management and rotation procedure.
- Dependency/SAST/DAST scanning.
- Security event logging and alerting.
- Audit log integrity and access policy.
- Data retention, deletion and privacy workflows.
- Incident response and recovery runbooks.
- Rate-limit tests and distributed limit storage if multiple API instances are used.

## 4.6 Assets

The audit reports zero real assets. Missing assets include:

- ANVIL primary logo and monochrome variants.
- Favicons and app icons.
- Approved school/campus photography.
- Facility images and banners.
- Approved font files if self-hosting is required.
- Approved placeholder imagery.

Use clearly labelled placeholders in the demo. Never fabricate real campus photographs, affiliations, school achievements, staff credentials or contact claims.

# 5. Architecture and Technology Baseline

The following is the proposed baseline from project discussions. It remains subject to final repository/ADR confirmation.

| Layer | Proposed technology |
|---|---|
| Monorepo | pnpm workspaces + Turborepo |
| Frontend | Next.js 16, React 19, TypeScript |
| UI | Tailwind CSS v4, shadcn/ui |
| Backend | Node.js LTS, Express 5, TypeScript |
| API | REST `/api/v1`, OpenAPI contract |
| Database | PostgreSQL |
| Hosting database | Neon proposed |
| ORM/migrations | Drizzle ORM + Drizzle Kit |
| Cache/rate-limit store | Redis/Upstash where distributed limits or caching require it |
| Frontend hosting | Vercel proposed |
| API hosting | Render proposed |
| Unit/integration tests | Vitest, Supertest |
| Browser tests | Playwright |
| Load tests | k6 |
| Security checks | Semgrep, dependency audit, OWASP ZAP and manual testing |
| Logging/monitoring | Pino, Sentry, OpenTelemetry proposed |
| CI/CD | GitHub Actions |

### 5.1 Monorepo target

```text
anvil-school-erp/
├── apps/
│   ├── web/                    # Next.js frontend
│   └── api/                    # Express backend
├── packages/
│   ├── config/                 # Shared lint/TS/tooling config
│   ├── shared/                 # Shared types, schemas and utilities
│   ├── ui/                     # Shared UI components
│   └── database/               # Drizzle schema, migrations, seeds
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   ├── security/
│   └── performance/
├── scripts/
├── docs/
├── public/
│   ├── branding/
│   ├── school/
│   └── assets/
├── .github/
│   └── workflows/
├── .env.example
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── turbo.json
├── tsconfig.base.json
├── README.md
└── docker-compose.yml
```

This is a target layout, not a claim that these files currently exist.

# 6. Master Implementation Sequence

The sequence deliberately separates a frontend demonstration from the production-backed ERP. Mock data must never be confused with persisted school records.

## Phase 0 — Repository and Documentation Baseline

**Goal:** Confirm the repository state and establish one canonical source of truth.

Tasks:
1. Clone/open the correct GitHub repository.
2. Inspect branch, commit, remotes and working tree.
3. Preserve user changes; do not overwrite uncommitted files.
4. Verify README and all documentation against the manifest.
5. Verify the ten implementation-control files.
6. Verify all current folders and placeholders.
7. Reconcile the master roadmap with the existing 18-phase execution plan.
8. Add the testing quality plan to the canonical docs tree.
9. Record unresolved decisions and source conflicts.

Deliverables:
- Repository audit report.
- Updated document manifest.
- Approved implementation baseline.
- Git status and commit reference.

Exit gate:
- No unexplained missing source documents.
- No conflicting phase numbering.
- User changes preserved.

## Phase 1 — Repository Foundation and Toolchain

**Goal:** Turn the folder scaffold into a reproducible development workspace.

Tasks:
1. Initialize pnpm workspaces and Turborepo.
2. Create root package scripts.
3. Initialize `apps/web` and `apps/api` package manifests.
4. Initialize shared packages.
5. Configure strict TypeScript.
6. Configure ESLint and Prettier.
7. Add `.editorconfig`, `.gitignore`, Node version policy.
8. Add `.env.example` and runtime environment validation.
9. Add Docker Compose for local PostgreSQL; add Redis only when needed.
10. Add GitHub Actions for install, lint, typecheck and build.
11. Add basic app health/start commands.
12. Verify clean install from lockfile.

Deliverables:
- Working monorepo.
- Reproducible install.
- Empty but runnable web and API applications.
- CI foundation.

Exit gate:
- Clean install succeeds.
- Lint/typecheck/build succeed.
- CI passes from a clean branch.

## Phase 2 — README and Developer Documentation

**Goal:** Make the repository understandable and runnable by another developer.

The existing README is already reported as created and pushed. Review and update it; do not replace it blindly.

README must include:
- Product purpose and scope.
- Demo/production status warning.
- Feature overview.
- Architecture diagram.
- Technology stack.
- Monorepo structure.
- Prerequisites and supported versions.
- Installation steps.
- Environment setup.
- Local database startup.
- Migration and seed commands.
- Frontend and backend development commands.
- Test/lint/typecheck/build commands.
- API documentation location.
- Demo accounts policy (synthetic only; no real credentials).
- Security reporting and contribution guidance.
- Deployment overview.
- Known limitations and feature flags.

Additional developer docs:
- `docs/DEVELOPMENT_SETUP.md`
- `docs/ENVIRONMENT_VARIABLES.md`
- `docs/LOCAL_DEVELOPMENT.md`
- `docs/COMMON_ERRORS.md`
- `docs/DEBUGGING_GUIDE.md`

Exit gate:
- A new developer can follow the README to start the app without undocumented steps.
- Commands are tested, not merely written.

## Phase 3 — Design System and Frontend Application Shell

**Goal:** Implement the shared frontend foundation before individual modules.

Tasks:
1. Install and configure Tailwind CSS v4 and UI primitives.
2. Implement ANVIL design tokens and typography.
3. Build buttons, inputs, selects, badges, cards, tables, dialogs, drawers, tabs and toasts.
4. Build responsive public header/footer.
5. Build ERP sidebar, topbar, breadcrumbs and page container.
6. Add route groups and layouts.
7. Add role-aware navigation presentation (visual only; backend remains authoritative).
8. Add shared loading, empty, error, unauthorized and not-found states.
9. Add theme and reduced-motion behavior as specified.
10. Add component-level tests and accessibility checks.

Deliverables:
- Reusable design system.
- Public and ERP shells.
- Responsive navigation.
- Shared component library.

Exit gate:
- Core components are responsive, accessible and tested.
- No real API dependency is required yet.

## Phase 4 — Complete Frontend Demo with Synthetic Data

**Goal:** Build a navigable, visually complete demo while backend services are still under development.

Tasks:
1. Implement public website pages from approved page inventory.
2. Implement login/forgot-password/reset-password UI states (no fake authentication security).
3. Implement ERP dashboard and navigation.
4. Implement module screen shells from Phase 12 screen specification.
5. Implement forms, filters, tables and responsive layouts.
6. Add synthetic demo fixtures for students, guardians, teachers, classes, attendance and fee summaries.
7. Create a mock data adapter with the same interfaces expected from the future API client.
8. Clearly label demo mode and synthetic records.
9. Add loading/error/empty states.
10. Add Playwright navigation and visual smoke tests.

Important restrictions:
- Do not store real student data in mock files.
- Do not imply mock login is secure authentication.
- Do not allow demo UI to create real school claims.
- Admissions and hostel states must follow approved configuration and feature flags.
- CBSE affiliation/recognition must not be claimed as verified while identifiers/status are unassigned.

Deliverables:
- Complete frontend demonstration.
- Synthetic dataset.
- Mock adapter isolated from production API adapter.
- Frontend smoke-test report.

Exit gate:
- All approved demo routes navigate.
- Main screens render on mobile/tablet/desktop.
- No mock data is mixed into the real database or production configuration.

## Phase 5 — Backend Foundation and API Core

**Goal:** Build the real server and stable API contracts.

Tasks:
1. Create Express application bootstrap.
2. Add `/api/v1` route structure.
3. Add configuration and environment validation.
4. Add request ID and structured Pino logging.
5. Add centralized error handling.
6. Add request parsing and Zod validation.
7. Implement health and readiness endpoints.
8. Publish/validate OpenAPI contract.
9. Add service/repository/domain separation.
10. Add API test harness using Vitest and Supertest.
11. Add CORS and security headers based on actual frontend/API origins.
12. Add safe error response conventions; never expose stack traces or secrets to clients.

Deliverables:
- Runnable API.
- OpenAPI contract.
- Validation and error middleware.
- API integration test harness.

Exit gate:
- API starts and reports health.
- Invalid requests return consistent safe errors.
- API tests run in CI.

## Phase 6 — Database Implementation Foundation

**Goal:** Turn the approved logical data design into a real PostgreSQL schema.

Tasks:
1. Reconcile `DATABASE_DESIGN.md`, ERDs, data dictionary and API contracts.
2. Confirm unresolved data decisions: tenancy, ID strategy, money representation, academic history, attendance grain, retention, deletion/archive and RLS.
3. Configure Drizzle ORM and Drizzle Kit.
4. Implement schema modules and relations.
5. Add foreign keys, unique constraints, check constraints and indexes.
6. Add migrations from an empty database.
7. Add migration upgrade tests.
8. Add database transaction helpers.
9. Add connection pooling and safe connection lifecycle.
10. Add test database provisioning.
11. Add migration rollback/recovery guidance.

Deliverables:
- Drizzle schema.
- Versioned migrations.
- Database connection module.
- Migration verification report.

Exit gate:
- Empty database can migrate successfully.
- Upgrade path is tested.
- Constraints prevent known duplicate/inconsistent records.

## Phase 7 — Authentication, Sessions and Authorization

**Goal:** Establish secure identity and access control before exposing sensitive modules.

Tasks:
1. Select and document the authentication library/session topology.
2. Implement password hashing using Argon2id or an approved equivalent.
3. Implement secure session lifecycle and revocation.
4. Implement password reset with expiring, single-use tokens.
5. Implement account status and lockout policy.
6. Implement privileged-user MFA policy.
7. Implement RBAC permissions and contextual record scopes.
8. Implement school-verified parent/guardian relationship access.
9. Implement class/section/subject assignment scopes.
10. Implement separate hostel facility scopes when enabled.
11. Add authorization audit events.
12. Add positive and negative authorization tests for every protected domain.

Critical rule:
- Frontend role visibility is not security.
- The API must enforce permissions and record-level access on every request.
- Deny by default.
- Do not rely on IDs supplied by the browser to establish ownership.

Deliverables:
- Authentication/session services.
- Authorization middleware/policy layer.
- Permission seed data.
- Security regression tests.

Exit gate:
- Cross-parent, cross-student, cross-class and cross-facility access tests pass.
- No protected route relies only on frontend checks.

## Phase 8 — Backend/Database Connection and Seed Data

**Goal:** Make the API persist and retrieve real records from PostgreSQL.

Tasks:
1. Connect Express services to PostgreSQL through the Drizzle package.
2. Add database readiness checks.
3. Implement repositories for the first vertical slice.
4. Implement transaction and error handling.
5. Create versioned seed scripts.
6. Seed school configuration and synthetic reference data.
7. Seed synthetic academic year, grades, sections and subjects.
8. Seed synthetic users, role assignments and students.
9. Seed synthetic guardian relationships.
10. Seed synthetic attendance and fee records where useful.
11. Ensure seed scripts are idempotent and environment-aware.
12. Prohibit demo seeds from running against production by default.
13. Add integration tests that verify records persisted and can be queried.

Deliverables:
- Working API/database connection.
- Migration and seed commands.
- Synthetic demo database.
- Persistence integration tests.

Exit gate:
- API can create/read/update permitted test records.
- Seed can be safely rerun.
- No production data is seeded from demo fixtures.

## Phase 9 — Frontend/Backend Connectivity

**Goal:** Replace mock data in selected workflows with real API data.

Tasks:
1. Define typed API client and base URL handling.
2. Integrate session-aware request handling.
3. Implement safe token/cookie strategy consistent with auth architecture.
4. Add request cancellation and timeout handling.
5. Add consistent API error mapping.
6. Add loading, empty, retry and unauthorized states.
7. Connect login/session UI.
8. Connect dashboard summaries.
9. Connect institution/master data.
10. Connect student and guardian vertical slice.
11. Connect attendance vertical slice.
12. Remove mock adapter from real routes while retaining explicit demo mode if required.
13. Add E2E tests across browser → API → database.

Deliverables:
- Real frontend/API connection.
- First complete vertical slice.
- API connectivity and E2E evidence.

Exit gate:
- A user action in the browser is persisted through the API to PostgreSQL and retrieved again.
- Authorization is enforced server-side.
- UI handles API failure without leaking internal errors.

## Phase 10 — Core ERP Modules

Implement one module at a time, following the same vertical-slice process: schema → API → permission → UI → tests → acceptance.

Recommended order:
1. Institution and academic master data.
2. User/staff management.
3. Students and guardians.
4. Admissions workflow (feature-gated by approved status).
5. Classes, sections, subjects and timetable.
6. Attendance.
7. Examinations, marks and result approval/publication.
8. Fees, invoices, payments, allocations and refunds.
9. Transport.
10. Library.
11. Communication and notifications.
12. HR/payroll.
13. Inventory and facility management.
14. Reception and visitor management.
15. Student welfare and medical records with stricter scopes.
16. Hostel only after explicit activation and safeguarding approval.
17. Reports and exports.

For every module:
- Define requirements and state transitions.
- Define schema and constraints.
- Define API contracts.
- Define permissions and record scope.
- Implement backend services.
- Implement frontend screens.
- Add unit, integration, security and E2E tests.
- Add audit events for sensitive actions.
- Pass module acceptance gate.

## Phase 11 — Rate Limiting, Abuse Protection and Connectivity Hardening

**Goal:** Protect the application from abuse and ensure predictable behavior across services.

Rate limiting is a cross-cutting security control. Add basic limits during the backend foundation and complete distributed limits here before public release.

Tasks:
1. Define separate rate-limit policies by route risk.
2. Protect login, password reset, OTP/MFA, public forms and expensive exports.
3. Protect general API traffic with sensible per-user and per-IP limits.
4. Use a shared Redis/Upstash store when multiple API instances must share limits.
5. Define safe behavior when the rate-limit store is unavailable.
6. Add request body size and upload size limits.
7. Add pagination and query complexity limits.
8. Add concurrency limits for expensive jobs.
9. Add webhook signature validation and replay protection.
10. Add outbound connection timeouts and retry budgets.
11. Add circuit breakers where justified for unstable providers.
12. Add idempotency keys for payment and other retry-sensitive operations.
13. Add CORS origin allowlist and cookie policy verification.
14. Add rate-limit headers and safe `429` response.
15. Test distributed behavior across multiple API instances.

Do not use one global rate limit for every endpoint. Authentication, public, read-heavy, write, export and webhook routes have different risk profiles.

Exit gate:
- Abuse scenarios are tested.
- Limits work across deployed instances where required.
- Provider failures do not cause retry storms or duplicate financial operations.

## Phase 12 — Debugging, Observability and Operational Diagnostics

**Goal:** Make failures traceable and diagnosable from browser to API to database and providers.

Debugging must start in Phase 1/5, not be postponed until the end.

Tasks:
1. Add structured Pino logs.
2. Generate and propagate request/correlation IDs.
3. Add frontend error boundaries.
4. Add centralized API error middleware.
5. Add Sentry or approved error tracking with PII scrubbing.
6. Add OpenTelemetry traces across API/database/provider boundaries.
7. Add metrics for latency, error rate, throughput, DB pool, queue depth and rate-limit events.
8. Add health (`/health`) and readiness (`/ready`) checks.
9. Add safe diagnostic endpoints restricted to operators.
10. Add alert rules and operational dashboards.
11. Add redaction for passwords, tokens, student identifiers and sensitive records.
12. Add incident runbooks and common-error guide.
13. Add database slow-query diagnostics.
14. Add background-job failure and retry visibility.
15. Test that logs and traces do not leak sensitive data.

Deliverables:
- Debugging guide.
- Error tracking and structured logs.
- Health/metrics/tracing.
- Alert and incident runbooks.

Exit gate:
- A failed request can be traced by request ID across relevant services.
- No secret or sensitive student data appears in logs.
- Operators can distinguish app failure from database/provider failure.

## Phase 13 — High-Assurance Security Engineering

**Goal:** Build layered defenses appropriate for an ERP handling minors' personal, academic, financial and welfare data.

Security must be implemented from the first phase and independently reviewed before release. “High-end security” is not one library or one final scan.

### Identity and access
- Secure password hashing and credential policy.
- MFA for privileged roles.
- Session rotation, expiry, revocation and secure cookie flags.
- Account lockout and abuse monitoring.
- Least privilege and deny-by-default permissions.
- Record-level authorization on every data path.
- Separation of duties for refunds, payroll, result publication and role grants.
- Privileged action re-authentication where risk warrants it.

### Application security
- Strict request schemas and allowlisted fields.
- Output encoding and safe rendering.
- CSRF protection where cookie-authenticated state-changing requests require it.
- CORS allowlist; never wildcard credentials.
- Security headers and CSP appropriate to the app.
- SQL parameterization through ORM/query builder.
- SSRF protection for any server-side URL fetching.
- File type/size validation, malware scanning strategy and private storage.
- Safe redirects and URL validation.
- Rate limiting and bot/abuse protections.
- Secure error responses and no stack traces to clients.

### Data security and privacy
- TLS in transit and encryption at rest through approved providers.
- Secret manager for production secrets; no secrets in Git.
- Field-level protection for highly sensitive data where justified.
- Minimize collected personal data.
- Explicit retention and deletion policy.
- Access logging for sensitive records.
- Restricted medical/welfare/payroll visibility.
- Synthetic data in development/test.
- Backup encryption and restore access control.
- Export authorization and watermark/audit policy where appropriate.

### Infrastructure and supply chain
- Least-privilege cloud/service credentials.
- Separate dev, preview, staging and production environments.
- Dependency pinning and vulnerability monitoring.
- Secret scanning and SAST in CI.
- Container/image scanning if containers are deployed.
- Hardened runtime configuration.
- Database network access restrictions.
- Key rotation and incident revocation procedures.
- Protected branches and required reviews.
- Signed/reproducible release artifacts where supported.

### Security verification
- Threat model review and abuse-case tests.
- OWASP ASVS-aligned verification; select a target level based on risk and scope.
- OWASP Top 10 testing.
- Semgrep/static analysis.
- Dependency vulnerability scan.
- OWASP ZAP/DAST against staging.
- Manual authorization/IDOR testing.
- Session and CSRF testing.
- File-upload and webhook testing.
- Penetration test by qualified independent tester before production handling of real student data.
- Remediation and retest evidence.

**Security release blockers:** cross-student data access, unauthorized privilege escalation, credential/session compromise, sensitive-data exposure, payment integrity failure, critical vulnerability, or unresolved high-risk safeguarding issue.

## Phase 14 — Testing, UAT and Regression

Use the separate Testing & Quality Implementation Plan as the detailed test companion after it is reconciled into the repository.

Required:
- Unit tests.
- API/integration tests.
- Database migration/constraint tests.
- Contract/OpenAPI tests.
- E2E critical workflows.
- RBAC and IDOR negative tests.
- Responsive and accessibility tests.
- Security tests.
- Performance/load tests against approved workload assumptions.
- Backup/restore drills.
- School-owner UAT.
- Regression suite for every release.

Exit gate:
- Critical requirements are traceable to executed evidence.
- No unresolved critical release blocker.
- UAT approval is recorded.
- Skipped/blocked tests are disclosed.

## Phase 15 — Public Website and Content Verification

This can be developed in parallel with the ERP shell, but public claims must be approved before publication.

Tasks:
- Implement public pages and responsive behavior.
- Add approved logo and school assets.
- Validate contact, leadership and fee data with the school owner.
- Keep demo and public configuration separate.
- Ensure admissions state is controlled by server configuration.
- Keep hostel page hidden or informational until verified.
- Do not claim CBSE affiliation/recognition until official details are verified.
- Add privacy, terms and contact policies reviewed by the institution.
- Validate SEO metadata and accessibility.

## Phase 16 — Optional AI Capabilities

AI is an optional supporting capability, not the product identity and not a prerequisite for core ERP operation.

Potential scope:
- School policy/handbook assistant.
- Document search and summarization.
- Authorized report explanation.
- Administrative analytics assistance.
- Communication drafting with human approval.

Controls:
- Retrieve only records the caller is authorized to access.
- Do not expose student/guardian/medical/welfare/payroll data across scopes.
- No unrestricted SQL or arbitrary tool execution.
- Validate tool arguments and allowlist actions.
- Human approval for writes and high-impact actions.
- Prompt-injection testing and output validation.
- Provider outage must not break core ERP workflows.

## Phase 17 — Deployment, Release and Recovery

Tasks:
1. Confirm hosting and environment topology.
2. Configure staging and production secrets.
3. Configure CI/CD with approval gates.
4. Configure database migration release procedure.
5. Configure backups and retention.
6. Run restore drill and approve RPO/RTO.
7. Configure monitoring, alerting and on-call ownership.
8. Run staging regression and security scans.
9. Prepare rollback plan.
10. Obtain school owner approval.
11. Deploy production.
12. Run non-destructive smoke tests.
13. Monitor and record release outcome.

No production deployment is implied by this plan.

# 7. Frontend Demo-to-Production Transition

Keep the demo and real API modes explicit.

```text
Frontend screens
      |
      v
Application service interfaces
      |
      +--------------------+
      |                    |
      v                    v
Mock adapter           Real API adapter
(demo only)            (authenticated)
      |                    |
Synthetic fixtures         v
                       Express API
                           |
                    Auth + Authorization
                           |
                       Domain services
                           |
                       Drizzle layer
                           |
                       PostgreSQL
```

Rules:
- UI components must not directly import mock fixtures.
- Demo adapter and API adapter must implement the same interface.
- Real API mode must never silently fall back to mock data after a server error.
- Demo mode must be visibly labelled.
- Mock users are not real authenticated identities.
- Seeded records must be synthetic and marked as demo data.

# 8. Database and Seed Strategy

## 8.1 Separate seed categories

| Seed type | Purpose | Environment |
|---|---|---|
| Reference seed | Roles, permissions, grade levels, default configuration | Local/test/staging as approved |
| Demo seed | Synthetic students, guardians, staff, attendance and fee data | Local/demo only |
| Test fixtures | Minimal deterministic records per test | Isolated test DB |
| Production bootstrap | Minimal approved institution setup | Production, controlled and reviewed |

## 8.2 Seed safety requirements

- Idempotent: rerunning does not duplicate records.
- Environment-aware: demo seed refuses production.
- Deterministic: known test identities and relationships.
- No real student/guardian data.
- Passwords must be generated or set through secure bootstrap, never committed as reusable plaintext credentials.
- Use migrations for schema changes; seed scripts must not mutate schema.
- Record seed version and dataset purpose.

# 9. Rate Limiting and Service Connectivity Matrix

| Surface | Control | Failure behavior |
|---|---|---|
| Login | Per-IP and per-account throttling; progressive delay/lockout policy | Generic safe error |
| Password reset | Strict throttling and one-time expiring token | Do not reveal account existence |
| MFA/OTP | Attempt and resend limits | Temporary block and audit |
| Public forms | IP/session throttling, validation and bot controls as justified | Safe rejection |
| General API | Per-user and per-IP limits | HTTP 429 |
| Search/report/export | Query, page-size and concurrency limits | Reject expensive request |
| File upload | Size/type limits, private storage and scanning strategy | Reject unsafe upload |
| Payment/webhook | Signature, idempotency and replay protection | No duplicate state transition |
| AI endpoints | User/tenant quota, token/cost budget and concurrency cap | Graceful degradation |
| Background jobs | Retry budget, backoff and dead-letter handling | Alert and operator review |
| Database | Pool limits, statement timeout and slow-query monitoring | Controlled failure; no unbounded retry |
| Redis rate-limit store | Shared limits across instances | Explicit fail-open/fail-closed policy by route risk |

The fail-open/fail-closed decision must be route-specific. For login, payment, privileged actions and abuse-sensitive endpoints, do not casually bypass controls when Redis is unavailable. Document the chosen behavior and test it.

# 10. Debugging and Observability Architecture

```text
Browser
  | request ID
  v
Next.js UI + Error Boundary
  |
  v
Express API
  |-- structured logs (Pino)
  |-- centralized errors
  |-- auth/authorization audit events
  |-- metrics and traces
  |
  +----> PostgreSQL / Drizzle
  |
  +----> Redis / rate limiter
  |
  +----> Email/SMS/payment/file/AI providers
           |
           v
     Error tracking + metrics + traces + alerts
```

Every production issue should be diagnosable using:
- Environment and release version.
- Request/correlation ID.
- Timestamp.
- Safe actor identifier or pseudonymous ID.
- Route and operation.
- Error category and dependency.
- Trace span where available.
- Relevant audit event.
- No passwords, access tokens, raw session cookies or unnecessary student details.

# 11. Security Priority Register

| Priority | Area | Required control |
|---|---|---|
| P0 | Parent/student IDOR | Server-side relationship and record-scope authorization |
| P0 | Privilege escalation | Deny-by-default RBAC, protected role grants, audit |
| P0 | Student/welfare data | Strict field and record-level access, sensitive audit |
| P0 | Session compromise | Secure cookies, rotation, expiry, revocation, MFA for privileged users |
| P0 | Financial integrity | Transactions, idempotency, reconciliation and approval separation |
| P0 | Secrets | Secret manager, scanning, rotation and no Git secrets |
| P1 | Injection/XSS/CSRF/SSRF | Validation, encoding, CSRF/CORS and outbound URL controls |
| P1 | Abuse/DoS | Layered rate limits, payload/query caps, timeouts |
| P1 | File security | Private storage, validation, malware scanning strategy, expiring access |
| P1 | Audit integrity | Append-only or tamper-evident design appropriate to requirements |
| P1 | Backup/recovery | Encrypted backups, restricted access and restore drills |
| P1 | Supply chain | Dependency scanning, lockfile and protected CI |
| P2 | Monitoring/response | Alerting, runbooks, incident drills and security dashboards |

Security work is continuous. Phase 13 is a hardening and verification milestone, not the first time security is considered.

# 12. Dependencies and Critical Path

```mermaid
flowchart TD
    A[Phase 0: Repository Audit] --> B[Phase 1: Repo Foundation]
    B --> C[Phase 2: README and Developer Docs]
    B --> D[Phase 3: Design System and App Shell]
    D --> E[Phase 4: Frontend Demo]
    B --> F[Phase 5: Backend Foundation]
    F --> G[Phase 6: Database Implementation]
    F --> H[Phase 7: Authentication and RBAC]
    G --> I[Phase 8: Backend DB Connection and Seeds]
    H --> I
    E --> J[Phase 9: Frontend/API Integration]
    I --> J
    J --> K[Phase 10: ERP Modules]
    F --> L[Phase 11: Rate Limit and Connectivity Hardening]
    B --> M[Phase 12: Debugging/Observability]
    K --> N[Phase 13: Security Hardening]
    L --> N
    M --> N
    N --> O[Phase 14: Testing and UAT]
    O --> P[Phase 17: Deployment and Release]
    D --> Q[Phase 15: Public Website]
    K --> R[Phase 16: Optional AI]
```

Phases 11 and 12 are cross-cutting: start their foundations earlier and complete the hardening milestones before release.

# 13. Approval Gates

| Gate | Approval condition |
|---|---|
| G0 — Baseline | Repository audit, docs and working-tree state accepted |
| G1 — Foundation | Workspace installs, CI, lint/typecheck/build pass |
| G2 — Frontend demo | UI routes and synthetic demo workflows accepted |
| G3 — Backend/database | API, schema, migrations and seed verification pass |
| G4 — Identity/security baseline | Authentication and negative authorization tests pass |
| G5 — Integrated ERP | Browser → API → DB vertical slices pass |
| G6 — Release quality | Security, regression, accessibility, performance and recovery evidence reviewed |
| G7 — Production release | School owner approval, deployment/rollback readiness and smoke tests |

No phase advances based only on generated files or an agent's claim. Each gate requires inspectable evidence.

# 14. Repository Completion Checklist

## Foundation
- [ ] Root package manifest
- [ ] pnpm workspace
- [ ] lockfile
- [ ] Turborepo config
- [ ] shared TypeScript config
- [ ] lint/format config
- [ ] environment validation
- [ ] Docker Compose
- [ ] GitHub Actions CI
- [ ] clean install/build verification

## Frontend
- [ ] Next.js app runs
- [ ] design system
- [ ] public site
- [ ] login/session screens
- [ ] ERP shell
- [ ] dashboard
- [ ] module screens
- [ ] mock adapter
- [ ] API adapter
- [ ] responsive/accessibility checks
- [ ] Playwright smoke tests

## Backend
- [ ] Express app runs
- [ ] OpenAPI contract
- [ ] validation/error middleware
- [ ] health/readiness
- [ ] auth/session
- [ ] RBAC and record scope
- [ ] domain services
- [ ] audit logging
- [ ] rate limiting
- [ ] integration tests

## Database
- [ ] Drizzle config
- [ ] schema modules
- [ ] migrations
- [ ] constraints/indexes
- [ ] seed scripts
- [ ] synthetic demo fixtures
- [ ] isolated test DB
- [ ] migration tests
- [ ] backup/restore test

## Connectivity
- [ ] frontend to API
- [ ] API to PostgreSQL
- [ ] API to Redis if enabled
- [ ] API to private file storage
- [ ] notifications
- [ ] payment provider if in scope
- [ ] AI provider only if enabled
- [ ] timeouts/retries/idempotency
- [ ] end-to-end request tracing

## Security and operations
- [ ] secure sessions
- [ ] MFA policy
- [ ] authorization negative tests
- [ ] CSRF/CORS/security headers
- [ ] secret scanning
- [ ] dependency scanning
- [ ] SAST/DAST
- [ ] upload security
- [ ] rate-limit tests
- [ ] audit logs
- [ ] privacy/retention policy
- [ ] error tracking and alerts
- [ ] incident and recovery runbooks
- [ ] independent security review

# 15. Separate OpenClone Workstream — Not Part of ANVIL Runtime

OpenClone may be used as a separate engineering-assistance framework if the user chooses. It must remain an independent repository/workstream.

Rules:
- Do not add OpenClone as an ANVIL application dependency.
- Do not put OpenClone agents, runtime, prompts or internal framework code inside ANVIL's production packages.
- Do not make ANVIL build, test or deploy depend on OpenClone being available.
- Do not give OpenClone direct production credentials by default.
- If used for development assistance, give it scoped repository access and require human review for changes.
- Keep its own README, configuration, agents, skills, versioning, security review and release process in its own repository.
- ANVIL remains buildable and maintainable without OpenClone.

A separate OpenClone adoption/usage plan can define how it assists with planning, implementation, testing, code review and documentation. That plan is intentionally excluded from the ANVIL phase dependencies and deliverables.

# 16. Decisions That Must Be Closed Before Production

1. Confirm single-school versus future multi-school tenancy model.
2. Confirm authentication library and session topology for separate Next.js and Express apps.
3. Confirm exact database connection and pooling configuration.
4. Confirm role catalogue reconciliation between demo JSON and canonical RBAC docs.
5. Resolve demo configuration conflicts for admissions and hostel.
6. Verify school leadership, contact, fees, schedule and public claims.
7. Confirm CBSE affiliation/recognition details before making claims.
8. Approve student/guardian data retention and privacy policy.
9. Approve file storage provider and access model.
10. Approve payment provider and webhook design if online payments are in scope.
11. Approve email/SMS providers and consent rules.
12. Approve RPO/RTO, backup retention and recovery ownership.
13. Define expected users, concurrency and performance workload.
14. Define production support and incident ownership.
15. Approve AI feature scope and data policy if AI is enabled.
16. Approve hostel safeguarding, staffing, access and operational policy before activation.

# 17. Final Status and Next Action

**Current status supported by the available audit:** Repository and documentation baseline exist; application implementation, database runtime, backend, frontend, authentication, real connectivity, automated tests and production deployment were not evidenced in the audited state.

**Do not start by building all modules at once.** Start with Phase 0 re-verification, then Phase 1 repository foundation. Preserve the existing README and documentation. Build the frontend demo separately from the production data path, then implement backend, database, authentication and a complete vertical slice before expanding to all ERP modules.

The next execution task should be a fresh repository audit of the current Git working tree and the exact contents of the implementation control pack. Only after that audit should the team update the master phase/status documents and begin Phase 1.
