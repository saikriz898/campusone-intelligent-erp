# ANVIL International School ERP
# Testing & Quality Implementation Plan
**Version:** 1.0  
**Status:** Draft for Review — Execution Baseline  
**Document Type:** Testing Implementation and Quality Assurance Plan  
**Prepared:** 05 December 2026

---

## 1. Purpose

This document converts ANVIL's existing testing and quality documentation into an actionable testing implementation plan.

It defines:

- What must be tested.
- Which test levels and test types are required.
- Which tools are proposed for the confirmed technical baseline.
- How test cases, test data, environments and evidence are managed.
- How testing is integrated into development and CI/CD.
- What must pass before a module or release can be accepted.

This is an execution companion. It does **not** replace the existing `TEST_STRATEGY.md`, `TEST_CASES.md`, `DEFINITION_OF_DONE.md`, security documentation, API specification, database design or implementation gates.

## 2. Existing Testing Documentation — Audit Check

The ANVIL repository audit report supplied in the project records identifies these existing documents:

| Existing document | Reported location | Purpose |
|---|---|---|
| `TEST_STRATEGY.md` | `docs/phase-3-security-quality/` | Overall test approach |
| `TEST_CASES.md` | `docs/phase-3-security-quality/` | Defined test scenarios/cases |
| `DEFINITION_OF_DONE.md` | `docs/phase-4-delivery-operations/` | Completion and acceptance rules |
| `CI_CD_SPECIFICATION.md` | `docs/phase-4-delivery-operations/` | Automated pipeline expectations |
| `SECURITY_ARCHITECTURE.md` | `docs/phase-3-security-quality/` | Security controls to verify |
| `THREAT_MODEL.md` | `docs/phase-3-security-quality/` | Threats and abuse cases |
| `DISASTER_RECOVERY_PLAN.md` | `docs/phase-3-security-quality/` | Backup and recovery validation |

The supplied Phase 0 audit report states that the repository was **documentation-only**, with no application code, no `package.json`, and no test code at the time of that audit. It also records that tests/builds were not executed for that reason.

### 2.1 Important source limitation

The audit report confirms the existence and names of the above documents, but the full contents of the repository's `TEST_STRATEGY.md`, `TEST_CASES.md` and related files were not available for a line-by-line comparison while preparing this execution plan.

Therefore:

- Existing test documents are treated as the canonical sources to reconcile.
- This document does not claim that every listed test case already exists in those files.
- Before implementation, compare this plan with the actual repository files and preserve existing test IDs and terminology.
- Do not duplicate, delete or silently overwrite existing test cases.
- Where this plan adds ANVIL-specific scenarios, mark them as proposed additions until reconciled.

### 2.2 What the earlier audit proves — and does not prove

| Item | Audit evidence |
|---|---|
| Testing strategy document exists | Reported present |
| Test cases document exists | Reported present and reviewed during the audit |
| Definition of Done exists | Reported present and reviewed during the audit |
| Test directory scaffold exists | `tests/unit/`, `tests/integration/`, `tests/e2e/` were reported |
| Automated test implementation exists | No; audit reported `.gitkeep` scaffolds only |
| Test suite passes | Not established |
| Build passes | Not established |
| Security testing passes | Not established |
| Production readiness | Not established |

A document, test file or CI workflow is not proof of successful verification. Only an executed test with a recorded result and evidence counts as a test result.

---

## 3. Testing Objectives

1. Verify that implemented behavior matches approved requirements and business rules.
2. Detect defects early, beginning at requirements and design review.
3. Protect student, guardian, staff, financial and institutional data.
4. Verify role-based and record-level access on the server.
5. Prevent regressions across school workflows.
6. Validate database constraints, transactions and migrations.
7. Verify external integration behavior, including provider failures and duplicate events.
8. Validate usability, responsive behavior and accessibility.
9. Establish repeatable evidence for module acceptance and release approval.
10. Keep core ERP operations functional when optional integrations or AI services are unavailable.

## 4. Testing Principles

- **Risk-based:** prioritize student safety, privacy, authorization, financial correctness and data integrity.
- **Shift-left:** review requirements, acceptance criteria, API contracts and data constraints before implementation.
- **Automation-first where stable:** automate repeatable unit, API, integration and critical browser workflows.
- **Human verification where needed:** visual quality, accessibility, safeguarding workflows and user acceptance need human review.
- **Independent evidence:** test results must come from actual execution, not assumptions.
- **Fail closed:** authorization and security failures must not grant access.
- **No production data in test environments:** use synthetic or properly de-identified data.
- **Traceability:** every critical requirement must map to at least one test or documented verification activity.
- **No false green status:** skipped, flaky, blocked or unexecuted tests must not be reported as passed.

---

## 5. Test Pyramid

```mermaid
flowchart TB
    E2E["E2E / User Journey Tests\nFew, high-value, slower"]
    INT["Integration / API / Database Tests\nFocused, broad business coverage"]
    UNIT["Unit Tests\nMany, fast, isolated"]
    STATIC["Static Checks / Types / Lint\nRun continuously"]

    STATIC --> UNIT
    UNIT --> INT
    INT --> E2E
```

| Layer | Main focus | Proposed tools |
|---|---|---|
| Static checks | Formatting, lint, type safety, dependency and secret checks | ESLint, TypeScript, Semgrep, package audit |
| Unit | Pure functions, validation, policies and domain rules | Vitest |
| API/service integration | Express routes, middleware, services, database transactions | Vitest, Supertest, PostgreSQL test database |
| Contract/schema | OpenAPI, request/response schemas and compatibility | OpenAPI validator/linter, Zod tests |
| E2E | Complete user journeys and role-specific UI behavior | Playwright |
| Performance | API latency, concurrency and workload behavior | k6 |
| Security | Authorization, injection, misconfiguration and common web risks | Semgrep, OWASP ZAP, manual threat-based tests |
| Accessibility | Keyboard, focus, labels, contrast and screen-reader behavior | Automated browser checks plus manual review |
| Recovery | Backup restore and operational recovery | Documented restore drills and verification scripts |

**Tool status:** These tools are proposed for the ANVIL technical baseline. Exact package versions and scripts must be selected during repository foundation setup.

---

## 6. Test Scope by Application Layer

### 6.1 Frontend — Next.js 16 / React 19

Test:

- Route access and navigation.
- Login, logout and session-expired states.
- Role-aware navigation and page visibility.
- Form validation and error messages.
- Loading, empty, success and failure states.
- Pagination, filtering, sorting and search.
- Mobile, tablet, desktop and wide-screen layouts.
- Keyboard navigation and visible focus.
- Dialog, drawer and bottom-sheet behavior.
- API timeout and unavailable-service handling.
- Prevention of sensitive information being stored in unsafe browser storage.
- Correct handling of server-side authorization failures.

Frontend visibility is not authorization. Every protected API operation must independently enforce permissions.

### 6.2 Backend — Express 5

Test:

- Route registration and HTTP methods.
- Authentication middleware.
- Permission and record-scope middleware.
- Input parsing and validation.
- Service-level business rules.
- Error mapping and response envelope.
- Rate limiting and abuse handling.
- Transaction boundaries.
- Idempotency behavior.
- Audit-event creation.
- Provider adapter failure handling.
- Request IDs and safe structured logging.

### 6.3 Database — PostgreSQL / Drizzle

Test:

- Schema creation and migration from a clean database.
- Migration upgrade from the previous schema version.
- Foreign-key integrity.
- Unique and check constraints.
- Index behavior for common queries.
- Transaction commit and rollback.
- Concurrent updates and duplicate submission protection.
- Referential behavior when records are archived or deactivated.
- Academic history preservation.
- Payment allocation and refund integrity.
- Hostel bed-allocation uniqueness when hostel is enabled.
- Backup restore and post-restore consistency.

### 6.4 Integrations

Test:

- Valid and invalid provider credentials.
- Timeouts and connection errors.
- Rate-limit responses.
- Retry behavior.
- Duplicate webhook delivery.
- Invalid webhook signatures.
- Out-of-order provider events where applicable.
- Provider outage and recovery.
- Notification delivery failures.
- Expired or unauthorized file access links.
- AI provider timeout and fallback, if AI is enabled.

---

## 7. ANVIL Critical Business Test Areas

The following are proposed domain test groups to map to the existing `TEST_CASES.md` IDs during reconciliation.

| Test group | Critical behaviors |
|---|---|
| Identity and sessions | Login, logout, lockout, expiry, revocation, password reset |
| RBAC and record scope | Role permissions, class/section scope, parent-child relationship, facility scope |
| Admissions | Status gating, application validation, review and decision transitions |
| Students | Profile creation, duplicate detection, status and history |
| Guardians | Relationship verification, multiple guardians, access revocation, pickup authorization |
| Academics | Academic-year setup, grade/section assignment, promotion and historical records |
| Attendance | Duplicate prevention, authorized correction, correction audit |
| Examinations | Mark entry, validation, approval, publication and revision controls |
| Fees and accounts | Fee plans, invoices, payments, allocations, refunds, deposits and receipts |
| Transport | Route assignment, capacity and authorized student visibility |
| Library | Issue, return, renewal, availability and fine calculation |
| HR and payroll | Restricted access, payroll calculation and approval separation |
| Hostel | Feature gate, room/bed allocation, gender/facility separation, leave/outpass and guardian approval |
| Welfare and medical | Restricted case access, audit and safe disclosure boundaries |
| Communication | Audience selection, guardian preferences, delivery and retry |
| Visitors | Registration, host approval, check-in/out and retention |
| Inventory/facilities | Stock movement, asset assignment and maintenance state |
| Reports and exports | Correct filters, permission scope, totals and export authorization |
| AI (optional) | Permission-aware retrieval, prompt injection, tool allowlist and human approval |

---

## 8. Mandatory Security and Authorization Test Scenarios

These scenarios are release-critical. They must be implemented as automated negative tests wherever technically practical.

| ID | Scenario | Expected result |
|---|---|---|
| SEC-001 | Unauthenticated user calls protected endpoint | Request rejected |
| SEC-002 | Suspended or locked account calls protected endpoint | Request rejected |
| SEC-003 | Parent A requests Parent B's student record | Access denied |
| SEC-004 | Guardian relationship is revoked, then old session requests child data | Access denied according to current policy |
| SEC-005 | Teacher requests an unassigned class/section record | Access denied |
| SEC-006 | Student attempts a staff/admin endpoint | Access denied |
| SEC-007 | Boys hostel warden requests girls hostel records without explicit grant | Access denied |
| SEC-008 | User attempts a restricted welfare/medical record read | Access denied unless explicitly scoped |
| SEC-009 | User changes a record ID in URL/body to another person's record | Access denied |
| SEC-010 | User calls an export endpoint without export permission | Access denied |
| SEC-011 | User attempts privileged role assignment without permission | Access denied and security event recorded |
| SEC-012 | AI retrieval requests records outside caller's scope | No unauthorized records returned to model |
| SEC-013 | AI suggests a high-impact action without confirmation | No action is executed |
| SEC-014 | Invalid or forged payment webhook is submitted | Rejected; no payment state change |
| SEC-015 | Replayed payment webhook is submitted | Idempotent; no duplicate payment/allocation |

The implementation must test both direct endpoint access and indirect access through search, reports, exports, dashboards, background jobs and AI retrieval.

---

## 9. Feature-Gate and Configuration Tests

The audit and project baseline identify admissions and hostel as conditional capabilities. Their state must be tested explicitly.

### 9.1 Admissions

- When admissions are disabled, public UI must not offer an active submission flow.
- Direct API submission while disabled must be rejected.
- A stale browser form must not bypass the server-side feature gate.
- Authorized administrators may view/configure status only with the required permission.
- Reopening must require the approved school process and configuration.

### 9.2 Hostel

- Hostel routes and APIs must remain disabled when the feature flag is off.
- Disabled hostel state must not expose resident, room, warden or fee data.
- Enabling hostel must not automatically grant access to staff.
- Boys/girls facility access must remain separated by policy.
- Bed allocation must prevent duplicate active assignment.
- Leave/outpass approval and guardian notification must follow configured rules.

---

## 10. Test Data Strategy

### 10.1 Data rules

- Use synthetic students, guardians, staff, fee records and contact details.
- Never copy real student records into local, CI or general staging environments.
- Do not use real phone numbers, email addresses, identity documents or payment credentials in fixtures.
- Keep test data deterministic and reproducible.
- Create data through factories/fixtures that satisfy database constraints.
- Clean up test data safely between test runs.
- Use isolated databases or schemas for parallel test execution.

### 10.2 Required test personas

| Persona | Test purpose |
|---|---|
| Super Admin | Platform-wide administrative permissions |
| School Admin | School configuration and operations |
| Principal | Academic approvals and reports |
| Teacher | Assigned class/section scope |
| Class Teacher | Class-level attendance and student workflows |
| Accountant | Finance operations and separation of duties |
| Admission Officer | Admission workflow |
| Parent A | Verified access to Child A |
| Parent B | Must not access Child A |
| Student | Age/stage-appropriate student access |
| Boys Warden | Boys hostel facility scope |
| Girls Warden | Girls hostel facility scope |
| Restricted Case Officer | Assigned welfare case scope |
| Read-only Auditor | Authorized read-only audit access |

Use clearly synthetic identifiers, such as `TEST-STU-0001`, and non-routable example email domains.

### 10.3 Test data lifecycle

1. Create a clean test database.
2. Apply current migrations.
3. Seed required role and permission fixtures.
4. Create synthetic users and school records.
5. Execute tests.
6. Capture evidence and test results.
7. Tear down or reset the isolated database.
8. Never run destructive cleanup against staging or production.

---

## 11. Test Environment Strategy

| Environment | Purpose | Data | Test activity |
|---|---|---|---|
| Local development | Fast developer feedback | Synthetic | Unit, local API and database tests |
| CI test | Repeatable automated checks | Generated fixtures | Lint, typecheck, unit, integration, contract |
| Preview | Review a feature branch/build | Synthetic | Targeted browser and smoke tests |
| QA/Staging | Integrated application verification | Synthetic/de-identified only | E2E, integration, security and UAT |
| Pre-production | Release candidate validation | Approved synthetic dataset | Regression, performance, release checks |
| Production | Live school operation | Real controlled records | Monitoring and approved smoke checks only |

Production must not be used as a general test environment. Any production verification must be approved, non-destructive and use designated safe test paths/accounts.

---

## 12. Test Case Format and Traceability

Every test case should include:

| Field | Required information |
|---|---|
| Test ID | Stable unique identifier |
| Title | Short scenario name |
| Requirement ID | PRD/SRS requirement reference |
| Acceptance ID | Acceptance criterion reference |
| Workflow ID | Related workflow/business process |
| Priority | Critical / High / Medium / Low |
| Type | Unit / API / Integration / E2E / Security / etc. |
| Preconditions | Required account, state and configuration |
| Test data | Synthetic records and values |
| Steps | Reproducible execution steps |
| Expected result | Observable pass condition |
| Environment | Local / CI / Preview / Staging |
| Automation | Automated / Manual / Hybrid |
| Evidence | Test report, screenshot, log or trace |
| Actual result | Recorded after execution |
| Status | Not Run / Pass / Fail / Blocked / Skipped |
| Defect reference | Issue ID when failed |

### 12.1 Traceability chain

```text
PRD / SRS Requirement
        |
        v
Acceptance Criterion
        |
        v
Workflow / Business Rule
        |
        v
API / Database / UI Component
        |
        v
Test Case ID
        |
        v
Execution Result + Evidence
        |
        v
Release Gate Decision
```

Critical requirements must not be marked covered merely because a nearby screen or endpoint has a test.

---

## 13. Automation and CI Pipeline

### 13.1 Proposed pull-request pipeline

```mermaid
flowchart TD
    PR[Pull Request]
    INSTALL[Install locked dependencies]
    FORMAT[Format check + lint]
    TYPE[TypeScript typecheck]
    STATIC[Secret/dependency/static checks]
    UNIT[Unit tests]
    CONTRACT[Schema + OpenAPI validation]
    DB[Start PostgreSQL + apply migrations]
    INT[Integration/API tests]
    BUILD[Build web and API]
    E2E[Critical Playwright tests]
    REPORT[Publish test reports and artifacts]
    GATE{Required checks pass?}
    MERGE[Eligible for review/merge]
    BLOCK[Block merge and report failures]

    PR --> INSTALL --> FORMAT --> TYPE --> STATIC --> UNIT
    UNIT --> CONTRACT --> DB --> INT --> BUILD --> E2E --> REPORT --> GATE
    GATE -->|Yes| MERGE
    GATE -->|No| BLOCK
```

The pipeline may be split into fast pull-request checks and longer scheduled/release checks. Do not make expensive performance or full security scans block every small change unless the repository's CI capacity and risk policy support it.

### 13.2 Proposed command categories

Exact scripts must be created in `package.json` during repository foundation setup.

```bash
pnpm lint
pnpm typecheck
pnpm test
pnpm test:unit
pnpm test:integration
pnpm test:e2e
pnpm build
```

These are proposed command names, not claims that the commands currently exist.

### 13.3 Pipeline rules

- Use the lockfile and reproducible dependency installation.
- Fail on lint/type errors.
- Fail on test failures.
- Fail on migration errors.
- Publish test reports, logs and Playwright traces when a run fails.
- Keep secrets out of logs and artifacts.
- Require review for migration and security-sensitive changes.
- Require a release approval before production deployment.
- Never automatically deploy production solely because tests passed unless an authorized owner has explicitly approved that deployment policy.

---

## 14. Test Execution Schedule Across the SDLC

| Development activity | Required testing |
|---|---|
| Requirement review | Testability review, acceptance criteria and risk analysis |
| Architecture/design | Threat scenarios, contract review, data integrity review |
| Database implementation | Migration, constraint and transaction tests |
| Backend implementation | Unit, API, authorization and integration tests |
| Frontend implementation | Component behavior, responsive and accessibility tests |
| Module integration | Cross-module API and workflow tests |
| External provider integration | Contract, webhook, timeout, retry and idempotency tests |
| Release candidate | Regression, security, performance, accessibility and UAT |
| Production release | Approved smoke tests and monitoring |
| Post-release | Defect monitoring, incident review and regression additions |

---

## 15. Defect Management

### 15.1 Defect lifecycle

```text
New
 |
 v
Triage
 |
 +--> Rejected / Duplicate / Deferred
 |
 v
Assigned
 |
 v
In Progress
 |
 v
Fixed
 |
 v
Retest
 |
 +--> Failed: Reopen
 |
 v
Verified
 |
 v
Closed
```

### 15.2 Severity guidance

| Severity | Meaning | Example |
|---|---|---|
| Critical | Safety, privacy, security or major data-integrity failure | Parent can access another child's records |
| High | Core workflow blocked or financial data materially incorrect | Payment duplicated or result published incorrectly |
| Medium | Important feature degraded with workaround | Attendance report filter incorrect |
| Low | Minor visual, copy or non-blocking behavior | Small spacing inconsistency |

Severity and priority are separate: severity describes impact; priority describes urgency.

### 15.3 Defect report minimum

- Defect ID and title.
- Environment/build/commit.
- Severity and priority.
- Related requirement/test ID.
- Preconditions and synthetic test account.
- Reproduction steps.
- Expected vs actual result.
- Evidence: screenshot, trace, log or request ID.
- Security/privacy impact.
- Workaround, if any.
- Owner and resolution status.

Never include real student personal data or secrets in defect reports.

---

## 16. Quality Metrics and Reporting

Track metrics as evidence, not as vanity scores.

| Metric | Meaning | Reporting rule |
|---|---|---|
| Requirement coverage | Critical requirements linked to verification | Show uncovered requirements explicitly |
| Test execution | Tests run versus planned | Separate not-run, skipped and blocked |
| Pass/fail rate | Results among executed tests | Do not count skipped as passed |
| Defect trend | New, open, reopened and closed defects | Segment by severity |
| Escaped defects | Defects found after release | Link to missed test/requirement where known |
| Automation coverage | Stable automated cases versus selected regression scope | Define denominator clearly |
| Authorization coverage | Protected operations with positive and negative access tests | Critical access paths must be covered |
| Migration verification | Migrations applied and validated | Include clean install and upgrade path |
| Performance | Latency, throughput, error rate under defined workload | Record workload and environment |
| Accessibility | Issues by severity and affected screens | Include manual review findings |

### 16.1 Threshold policy

Numeric quality thresholds such as overall pass rate, code coverage, response-time targets, concurrent-user targets and defect leakage limits must be approved after workload and risk analysis.

Do not invent a blanket “100% test coverage” or “90% quality score” requirement. A high aggregate score cannot override a critical security defect or failed release gate.

---

## 17. Performance and Load Testing

Use k6 for controlled, repeatable workload tests after representative APIs and workflows exist.

### 17.1 Candidate workloads

- Login/session validation.
- Student directory search and pagination.
- Attendance list and submission.
- Timetable and academic record reads.
- Fee invoice listing and payment status.
- Parent dashboard for verified children.
- Report generation and export.
- Notification queue throughput.
- File metadata and signed-link generation.

### 17.2 Measurements

- p50, p95 and p99 latency.
- Throughput/requests per second.
- Error rate.
- Database connection utilization.
- Slow query count.
- Worker queue depth and job age.
- CPU and memory utilization.
- External provider latency.

### 17.3 Workload assumptions

Do not select production capacity targets without school size, user concurrency, peak attendance/fee windows, report volumes and hosting limits. Record the workload model before each benchmark.

---

## 18. Accessibility, Responsive and Browser Testing

Target: **WCAG 2.2 AA**, consistent with the UI/UX design baseline.

Validate:

- Keyboard-only navigation.
- Logical focus order and visible focus.
- Accessible labels and instructions.
- Error identification and announcement.
- Color contrast.
- Dialog focus management.
- Screen-reader semantics.
- Zoom and text resizing.
- Reduced-motion behavior.
- Touch target usability.
- Mobile keyboard behavior and viewport resizing.
- Table alternatives or contained scrolling.
- Responsive layouts across small mobile, mobile, tablet, desktop and wide desktop.

Browser coverage should include current supported versions of Chromium-based browsers, Firefox and Safari/WebKit, subject to the project's support policy.

Automated accessibility scans are helpful but do not replace manual keyboard and screen-reader testing.

---

## 19. AI-Specific Testing (Only If AI Is Enabled)

AI features are optional. Core ERP acceptance must not depend on AI availability.

Test:

- Grounded answer correctness against approved sources.
- Citation/source traceability.
- Cross-parent and cross-student data isolation.
- Teacher/class/section scope enforcement.
- Restricted welfare, medical, payroll and finance data exclusion.
- Prompt injection in user input and retrieved documents.
- Tool allowlist and typed argument validation.
- Refusal or escalation for unsupported high-impact decisions.
- Human confirmation before write actions.
- Provider timeout, quota and outage behavior.
- Sensitive prompt/response logging minimization.
- Cost and latency under representative use.

Do not automatically finalize admissions, grades, discipline, medical or safeguarding decisions using AI output.

---

## 20. Backup, Restore and Disaster-Recovery Testing

Before production:

1. Confirm backup schedule and retention.
2. Confirm encryption and access control.
3. Create a test backup or provider-supported recovery point.
4. Restore into an isolated environment.
5. Validate schema, record counts and representative relationships.
6. Verify student, guardian, academic and finance consistency.
7. Verify application startup and critical read workflows.
8. Record actual recovery duration.
9. Compare observed recovery with approved RPO/RTO.
10. Record gaps and corrective actions.

RPO/RTO values remain pending operational approval. A backup configuration without a successful restore drill is not sufficient evidence of recoverability.

---

## 21. Release Quality Gates

| Gate | Required evidence | Failure outcome |
|---|---|---|
| QG-0 Requirements readiness | Approved requirements, acceptance criteria and testability review | Do not begin affected implementation |
| QG-1 Code quality | Lint, formatting, typecheck and review | Block merge |
| QG-2 Unit verification | Relevant unit tests pass | Block merge |
| QG-3 API/database verification | Contract, integration, migration and transaction tests pass | Block merge/release |
| QG-4 Security verification | Critical authorization and security tests pass; no unresolved critical findings | Block release |
| QG-5 Workflow verification | Critical E2E workflows pass | Block module acceptance |
| QG-6 UX/accessibility | Responsive and accessibility review complete | Block affected screen acceptance |
| QG-7 Release readiness | Regression, performance, backup/restore, monitoring and UAT evidence | Block production release |
| QG-8 Post-release verification | Approved smoke checks and monitoring review | Rollback/escalation according to runbook |

**Override rule:** A critical security, student-safety, privacy, financial-integrity or data-loss finding blocks release regardless of aggregate test metrics. Any exception requires a documented risk decision by an authorized owner; legal or safeguarding obligations cannot be waived by a software score.

---

## 22. Module Acceptance Checklist

A module is ready for acceptance only when:

- [ ] Requirements and business rules are traceable.
- [ ] API contract is reviewed and validated.
- [ ] Database constraints and migration are reviewed.
- [ ] Unit tests cover important domain rules.
- [ ] API/integration tests cover success and failure paths.
- [ ] Positive and negative authorization tests pass.
- [ ] Critical user workflow E2E tests pass.
- [ ] Error, empty, loading and retry states are verified.
- [ ] Audit events are verified for sensitive actions.
- [ ] Responsive behavior is reviewed.
- [ ] Accessibility checks are completed.
- [ ] No unresolved critical/high defects remain without an approved risk disposition.
- [ ] Test evidence is attached to the module/release record.
- [ ] Product/school owner accepts the workflow.

---

## 23. Initial Testing Implementation Tasks

These tasks should be added to the existing implementation task/dependency documents after reconciliation.

| Task ID | Task | Dependency | Deliverable |
|---|---|---|---|
| QA-001 | Reconcile existing test strategy, test cases and DoD | Repository access | Test-document reconciliation report |
| QA-002 | Define test ID and traceability conventions | QA-001 | Test case template and ID register |
| QA-003 | Configure Vitest | Repository foundation | Unit test runner |
| QA-004 | Configure Supertest and API test harness | Express app foundation | API integration harness |
| QA-005 | Provision isolated PostgreSQL test database | Database foundation | Repeatable DB test environment |
| QA-006 | Add migration tests | Drizzle schema/migrations | Clean-install and upgrade tests |
| QA-007 | Add authorization test fixtures | Identity/RBAC implementation | Synthetic personas and scope fixtures |
| QA-008 | Implement critical negative authorization tests | QA-004, QA-007 | Security regression suite |
| QA-009 | Configure Playwright | Web application foundation | Browser test harness |
| QA-010 | Automate critical school workflows | Stable UI/API workflows | E2E regression suite |
| QA-011 | Configure k6 baseline scenarios | Stable API endpoints | Performance test scripts |
| QA-012 | Configure Semgrep and dependency checks | CI foundation | Static/security pipeline jobs |
| QA-013 | Add OWASP ZAP staging scan | Deployed staging environment | Dynamic scan report |
| QA-014 | Add accessibility verification | UI screens implemented | Accessibility report |
| QA-015 | Add test reporting and artifacts to CI | CI foundation | Reproducible test evidence |
| QA-016 | Conduct backup restore drill | Backup environment available | Restore verification report |
| QA-017 | Establish release quality gate review | QA-001 to QA-016 as applicable | Signed release gate record |

---

## 24. Definition of Testing Complete

Testing is complete for a release only when:

1. The planned test scope is recorded.
2. All critical requirements have traceable verification.
3. Required automated tests have executed in the intended environment.
4. Results include commands, environment/build identity and exit status.
5. Failed, skipped and blocked tests are explained.
6. Critical authorization and privacy scenarios pass.
7. Required integration and migration tests pass.
8. Critical user workflows pass.
9. Security and accessibility findings are reviewed.
10. Performance results are compared with approved workload targets.
11. Backup/restore evidence exists when required by the release gate.
12. Defects are triaged and residual risks are approved by the correct owner.
13. Test reports and supporting evidence are retained.
14. The authorized owner approves the release gate.

A test file existing, a successful local build, or a green screenshot alone does not prove the complete system is safe or production-ready.

---

## 25. Open Decisions

| ID | Decision | Why it matters |
|---|---|---|
| TST-DEC-01 | Reconcile actual repository `TEST_STRATEGY.md` and `TEST_CASES.md` contents | Avoid duplicate or conflicting test IDs |
| TST-DEC-02 | Confirm exact package versions and test scripts | Reproducible CI |
| TST-DEC-03 | Define supported browser/device policy | Compatibility scope |
| TST-DEC-04 | Approve workload model and performance targets | Meaningful k6 tests |
| TST-DEC-05 | Approve code coverage reporting policy | Avoid misleading coverage targets |
| TST-DEC-06 | Select test report/artifact retention | Evidence and audit |
| TST-DEC-07 | Approve staging data policy | Privacy |
| TST-DEC-08 | Approve RPO/RTO and restore test schedule | Recovery readiness |
| TST-DEC-09 | Confirm security scan policy and triage ownership | Release security gate |
| TST-DEC-10 | Define AI evaluation scope if AI features are enabled | AI safety and quality |

---

## 26. Final Recommendation

For ANVIL, implement the testing foundation alongside the repository and backend foundation rather than waiting until the ERP is almost complete.

Recommended order:

1. Reconcile the existing testing documents.
2. Configure lint, formatting and type checks.
3. Configure Vitest and unit-test conventions.
4. Configure PostgreSQL integration tests and migration verification.
5. Add Supertest API tests.
6. Add authorization negative tests before exposing sensitive modules.
7. Add Playwright critical workflows as screens become stable.
8. Add Semgrep, dependency checks and staging security scans.
9. Add k6 performance tests when representative APIs and workload assumptions exist.
10. Add accessibility and restore drills before release.
11. Enforce quality gates for every module and production release.

**Current status:** This is a proposed execution plan. No tests have been executed by this document's creation, and the earlier repository audit reported that application code and test implementation were not yet present.
