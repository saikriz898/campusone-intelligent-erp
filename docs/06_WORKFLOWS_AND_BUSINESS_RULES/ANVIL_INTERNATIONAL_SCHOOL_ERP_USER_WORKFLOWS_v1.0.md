# ANVIL International School ERP
# User Workflows Specification

**Document ID:** ANV-WF-001  
**Version:** 1.0  
**Status:** Draft for review — not approved  
**Scope:** Single-school initial deployment; hostel workflows conditional/disabled  
**Source basis:** Current project SRS, API Specification, Database Design, RBAC and Authorization Policy.

> This document describes proposed application workflows. It does not prove that the school has approved the policies, fee amounts, staffing, facilities or operational procedures shown. Values and policy choices requiring institutional confirmation are marked OPEN or PROPOSED.

## 1. Purpose

Describe how users move through the ERP, what triggers each process, which roles participate, which validations apply, where approvals occur, and how exceptions are handled.

## 2. Workflow conventions

- **Actor:** person or system initiating an action.
- **Precondition:** condition required before an action.
- **Decision:** a rule evaluated by the backend.
- **Approval:** explicit authorization by an assigned approver.
- **Audit:** durable event recording actor, action, target, time, outcome and correlation ID.
- **Notification:** delivery attempt; notification delivery does not itself change the business record.
- **Scope:** the actor's permitted institution, department, class, student relationship, facility or case.
- **Status:** persisted lifecycle state. UI labels must map to canonical backend states.

All diagrams are conceptual process maps. The backend remains authoritative for validation, transitions and permissions.

## 3. Workflow index

| ID | Workflow | Primary actor(s) | Status |
|---|---|---|---|
| WF-01 | Authentication and session | User, authentication service | Core |
| WF-02 | User provisioning and role assignment | Authorized administrator | Core |
| WF-03 | Admission enquiry and application | Parent/applicant, admission officer | Admissions currently closed |
| WF-04 | Admission decision and student conversion | Admission officer, approver | Conditional on admission opening |
| WF-05 | Student and guardian registration | School administrator, guardian | Core |
| WF-06 | Academic year, grade and section setup | School admin, academic admin | Core |
| WF-07 | Student enrolment and promotion | Academic admin, principal | Core |
| WF-08 | Student attendance | Teacher, class teacher | Core |
| WF-09 | Attendance correction | Teacher, authorized approver | Core |
| WF-10 | Timetable management | Academic admin, teacher | Core |
| WF-11 | Examination setup and marks entry | Examination controller, teacher | Core |
| WF-12 | Result approval and publication | Examination controller, principal/delegate | Core |
| WF-13 | Fee plan and invoice generation | Accountant | Core |
| WF-14 | Payment collection and reconciliation | Parent, accountant, payment provider | Gateway pending |
| WF-15 | Refund request and processing | Parent, accountant, approver | Core workflow; policy pending |
| WF-16 | Parent portal access | Guardian, school verifier | Core |
| WF-17 | Announcement and communication | Authorized staff | Core |
| WF-18 | Transport assignment | Transport manager | Core |
| WF-19 | Library circulation | Librarian, student | Core |
| WF-20 | Staff HR, leave and payroll | Staff, HR, payroll officer | Core; policy pending |
| WF-21 | Hostel admission, allocation and operations | Guardian, warden | Conditional/disabled |
| WF-22 | Visitor registration and campus access | Receptionist, host | Proposed operational workflow |
| WF-23 | Welfare/medical support case | Authorized staff | Restricted; policy pending |
| WF-24 | Inventory and maintenance | Inventory/facility manager | Proposed operational workflow |

The 20 primary domains approved for this phase are covered; WF-22 to WF-24 document adjacent operational flows already in the product scope and are proposed pending school confirmation.

## 4. WF-01 — Authentication and session

**Objective:** Authenticate a provisioned user and establish a secure session.  
**Actors:** Staff, parent, student; authentication service.  
**Preconditions:** Account exists, is active and has an approved authentication method. Public self-signup is disabled for internal ERP accounts.

```mermaid
flowchart TD
 A[Open login] --> B[Enter credentials]
 B --> C{Credentials valid?}
 C -->|No| D[Generic login failure]
 D --> E[Rate limit / lockout policy]
 C -->|Yes| F{Account active?}
 F -->|No| G[Access denied]
 F -->|Yes| H[Create secure session]
 H --> I[Resolve roles and scopes]
 I --> J[Load authorized dashboard]
 J --> K[Logout / expiry / revocation]
 K --> L[Invalidate session]
```

**Rules**
1. Do not reveal whether an account exists in generic login failure responses.
2. Enforce rate limits and configured lockout controls.
3. Verify account status and session revocation on protected requests.
4. Resolve roles and scopes server-side.
5. Password reset tokens must be single-use, short-lived and securely stored.
6. Session cookies must use secure settings in production.
7. MFA policy for privileged roles is OPEN and requires approval.

**Exceptions:** invalid credentials, inactive account, expired password-reset token, rate limit, revoked session, authentication provider outage.  
**Audit:** successful/failed login outcome, logout, reset initiation/completion, lockout, session revocation. Never log passwords or tokens.  
**Completion:** active authenticated session with server-resolved permissions.

## 5. WF-02 — User provisioning and role assignment

**Objective:** Create accounts through controlled school administration, then assign approved roles and scopes.  
**Actors:** authorized school administrator; user; role approver where required.

```mermaid
flowchart TD
 A[Admin requests account] --> B[Verify identity and person record]
 B --> C{Identity valid?}
 C -->|No| D[Reject / request evidence]
 C -->|Yes| E[Create invitation]
 E --> F[User verifies account]
 F --> G[Admin proposes role and scope]
 G --> H{Approver authorized?}
 H -->|No| I[Reject assignment]
 H -->|Yes| J[Activate time-bounded assignment]
 J --> K[Notify user and audit]
```

**Rules**
- No public self-signup for staff/admin.
- Parent/student accounts are provisioned through the school's controlled identity and relationship process.
- Role assignments require explicit scope and effective dates.
- The requester cannot approve their own privileged assignment.
- Custom roles may contain only approved permission catalog entries.
- Role changes, expiry and revocation must invalidate authorization caches.
- Account creation does not automatically establish a parent-child relationship.

## 6. WF-03 — Admission enquiry and application

**Objective:** Capture and process prospective student enquiries/applications when the admission window is open.  
**Actors:** Parent/applicant, admission officer.  
**Current configuration:** `applicationsEnabled = false`, admission status `CLOSED`.

```mermaid
flowchart TD
 A[Parent opens Admissions] --> B{Applications enabled?}
 B -->|No| C[Show admissions closed]
 C --> D[Do not accept or persist submission]
 B -->|Yes| E[Create enquiry / application draft]
 E --> F[Enter applicant and guardian details]
 F --> G[Validate required fields]
 G --> H[Upload required documents]
 H --> I[Submit application]
 I --> J[Issue application reference]
 J --> K[Notify applicant and admission team]
```

**Rules**
- While closed, the server rejects submission regardless of frontend state.
- Public pages may display status and verified reopening information only.
- Application eligibility must use approved, versioned school policy; source age bands are not legal eligibility rules.
- Required documents are configurable and must be verified by authorized staff.
- Application fee amount and payment requirement must use approved effective fee configuration.
- Duplicate detection should flag likely matches for review, not automatically merge records.
- Application submission does not equal admission.

**Exceptions:** closed window, invalid input, unsupported file, duplicate candidate warning, payment failure, upload failure.  
**Audit:** application created/submitted, document verification, decision, fee events.  
**Completion:** submitted application receives a unique reference and a defined review state.

## 7. WF-04 — Admission decision and student conversion

**Objective:** Review a complete application, record a decision and convert an approved applicant into a student without duplicating identity.

```mermaid
flowchart TD
 A[Submitted application] --> B[Document review]
 B --> C{Complete and valid?}
 C -->|No| D[Request correction]
 D --> B
 C -->|Yes| E[Eligibility and capacity review]
 E --> F[Authorized decision]
 F --> G{Approved?}
 G -->|No| H[Record rejection and notify]
 G -->|Yes| I[Issue offer]
 I --> J[Complete required acceptance steps]
 J --> K[Convert application transactionally]
 K --> L[Create/link student and guardian]
 L --> M[Create enrolment]
```

**Rules**
- Decision-maker must have admission approval permission and case scope.
- Eligibility/capacity rules must be school-approved and versioned.
- Rejected applications cannot be converted.
- Conversion must be idempotent and transactional.
- A single application must not create duplicate student/person records.
- Admission, student registration and class enrolment are separate records/stages.
- Conversion must preserve application history and documents.
- Fee payment is a prerequisite only if approved policy says so; no assumption is made here.

## 8. WF-05 — Student and guardian registration

**Objective:** Create/maintain student identity and verified guardian relationships.

```mermaid
flowchart TD
 A[Authorized student creation] --> B[Find or create person]
 B --> C[Create student profile]
 C --> D[Add guardian candidate]
 D --> E[Verify guardian identity and authority]
 E --> F{Verification accepted?}
 F -->|No| G[Pending / rejected / dispute]
 F -->|Yes| H[Activate student-guardian link]
 H --> I[Record consent and contact preferences]
 I --> J[Record pickup authorization separately]
```

**Rules**
- Support multiple guardians per student and multiple children per guardian.
- Parent access requires an active school-verified relationship.
- Phone, address or surname match is insufficient proof.
- Legal guardian, primary contact, emergency contact, communication recipient and authorized pickup person are distinct concepts.
- Record verification evidence reference, verifier, timestamp and status.
- Revocation/dispute must affect future access.
- Minimize collected personal data and restrict document access.

## 9. WF-06 — Academic year, grade and section setup

**Objective:** Configure academic structure before enrolment and timetable assignment.

**Steps**
1. Authorized administrator creates academic year with start/end dates.
2. Configure grade levels and section identifiers.
3. Configure capacity and applicable curriculum/subjects.
4. Assign teachers and class teachers.
5. Review conflicts and missing assignments.
6. Approve/publish configuration for operational use.

**Rules**
- Academic years must not overlap unless explicitly supported by an approved policy.
- Historical academic structure must be preserved.
- Do not edit a closed year's records as if they belong to the current year.
- Section capacity must be checked during enrolment.
- Grade/subject changes must be versioned or effective-dated.
- Curriculum source currently states CBSE, but affiliation/recognition status is unverified and must not be inferred.

## 10. WF-07 — Student enrolment and promotion

```mermaid
flowchart TD
 A[Approved student] --> B[Select academic year]
 B --> C[Select grade and section]
 C --> D{Eligibility and capacity valid?}
 D -->|No| E[Block / send for review]
 D -->|Yes| F[Create enrolment]
 F --> G[Record effective dates]
 G --> H[End-of-year review]
 H --> I{Promotion decision approved?}
 I -->|No| J[Retain / other approved outcome]
 I -->|Yes| K[Create next-year enrolment]
 K --> L[Preserve prior-year history]
```

**Rules**
- A student may have multiple historical enrolments but only policy-permitted active enrolments.
- Promotion must create a new academic-year enrolment; never overwrite prior grade history.
- Promotion rules, pass criteria, age rules, retention and exceptional promotion require school approval.
- Age is computed dynamically from DOB and approved cutoff configuration.
- No automatic promotion based solely on an assumed pass percentage.
- Capacity, prerequisite and student status checks run server-side.
- Bulk promotion must support preview, validation report and authorized commit.

## 11. WF-08 — Student attendance

**Actors:** assigned teacher/class teacher.  
**Steps:** open assigned class/date → load roster → mark present/absent/late/approved status per configured vocabulary → validate completeness → submit → lock/close according to approved cutoff → notify relevant audiences if configured.

**Rules**
- Actor must be assigned to the class/section and academic period.
- Prevent duplicate attendance for the same student, session and attendance grain.
- Attendance status vocabulary and half-day/session model are OPEN.
- Backdated entries require policy checks.
- Parent sees only permitted attendance for verified child.
- Attendance summaries must respect record scope.

## 12. WF-09 — Attendance correction

```mermaid
flowchart TD
 A[Correction requested] --> B[Record reason and evidence]
 B --> C[Validate requester scope]
 C --> D[Approver review]
 D --> E{Approved?}
 E -->|No| F[Reject with reason]
 E -->|Yes| G[Apply correction]
 G --> H[Append correction history]
 H --> I[Notify affected parties]
```

**Rules**
- Do not silently overwrite the original attendance event.
- Store before/after values, reason, requester, approver and timestamps.
- Requester should not approve their own correction where separation is required.
- Correction windows and evidence requirements are OPEN.
- Audit both approval and applied change.

## 13. WF-10 — Timetable management

**Steps:** create draft → choose academic year/grade/section/subject/teacher/room/time → validate conflicts → review → publish version → notify affected users.

**Rules**
- Prevent teacher, room and section time conflicts.
- Draft changes do not affect published timetable until publication.
- Published timetable changes create a new version and preserve history.
- Only authorized roles publish.
- Timetable timezone is `Asia/Kolkata`.
- Substitute-teacher and temporary timetable rules are OPEN.

## 14. WF-11 — Examination setup and marks entry

```mermaid
flowchart TD
 A[Create exam] --> B[Configure subjects and components]
 B --> C[Assign classes and exam dates]
 C --> D[Review configuration]
 D --> E[Authorize exam]
 E --> F[Teacher enters assigned marks]
 F --> G[Validate range and completeness]
 G --> H[Submit marks for review]
```

**Rules**
- Exam configuration is tied to an academic year and applicable grades/subjects.
- Mark ranges, grading scales, weightages, absent/exempt treatment and moderation rules require school approval.
- Teacher can enter marks only for assigned subject/class.
- Validate values against configured maximum and allowed status.
- Corrections after submission follow a controlled workflow.
- Unpublished marks are not visible to parents/students by default.

## 15. WF-12 — Result approval and publication

```mermaid
flowchart TD
 A[Marks submitted] --> B[Completeness and calculation]
 B --> C[Academic verification]
 C --> D[Approval]
 D --> E{Approved?}
 E -->|No| F[Return for correction]
 F --> A
 E -->|Yes| G[Publish result version]
 G --> H[Notify permitted users]
 H --> I[Later correction via new approved version]
```

**Rules**
- Result calculations use a versioned grading formula.
- Result publication requires explicit permission and approval.
- Entering marks and publishing results should be separated where practical.
- Published result snapshots are immutable; corrections create an auditable revision.
- Parents/students see only published results for linked/own records.
- No AI or automated system may make autonomous pass/fail or promotion decisions.

## 16. WF-13 — Fee plan and invoice generation

**Steps:** configure fee components and effective dates → approve configuration → assign applicable fee plan → calculate charge lines → generate invoice draft → validate student/period/discount → issue invoice → notify payer.

**Rules**
- Fee values in the source JSON are demo values pending institutional verification.
- Fee configuration must be effective-dated and versioned.
- Discounts, scholarships, concessions, installment plans and waivers require approval rules.
- Do not alter issued invoices in place; use adjustment/credit/debit workflow.
- Refundable deposits must be represented separately from earned revenue.
- Invoice generation must be idempotent for the same billing event.
- Tax/accounting treatment requires qualified review before production.

## 17. WF-14 — Payment collection and reconciliation

```mermaid
flowchart TD
 A[Invoice issued] --> B[Parent selects payment method]
 B --> C[Create payment attempt]
 C --> D[Payment provider / authorized cashier]
 D --> E{Provider outcome?}
 E -->|Pending| F[Await verified callback/reconciliation]
 E -->|Failed| G[Mark failed; allow retry]
 E -->|Success| H[Verify provider reference]
 H --> I[Reconcile payment]
 I --> J[Allocate to invoice]
 J --> K[Issue receipt]
```

**Rules**
- Payment gateway/provider is not yet selected.
- Browser redirect alone is not proof of payment success.
- Verify signed provider callbacks and reconcile provider reference, amount and currency.
- Do not mark invoice paid until settlement/reconciliation rules are met.
- Prevent duplicate callback processing and duplicate allocation.
- Store provider references and status history; never store card secrets.
- Manual/cash payment workflow requires cashier identity, receipt sequence and reconciliation policy.
- Payment allocation may be partial or split only if approved financial design supports it.

## 18. WF-15 — Refund request and processing

**Steps:** payer submits request → finance checks payment/credit eligibility → request is reviewed → authorized approver approves/rejects → refund is processed through original/approved channel → reconciliation confirms outcome → ledger and invoice balances update.

**Rules**
- Refund request and approval are distinct permissions.
- Requester must not approve their own refund where separation is required.
- Refund amount cannot exceed eligible refundable balance.
- Refundable deposits are not fee revenue.
- Failed/returned refunds remain unresolved until reconciled.
- Refund reason, approver, provider reference and outcome are audited.
- Refund time limits and thresholds are OPEN.

## 19. WF-16 — Parent portal access

**Steps:** school provisions/invites account → guardian verifies account identity → school verifies relationship and authority → relationship becomes active → parent accesses permitted child view → revocation/dispute updates access.

**Rules**
- Authentication verification is not the same as relationship verification.
- One guardian may be linked to multiple children, each separately verified.
- A verified link to one child does not imply access to siblings.
- Parent cannot view another guardian's private details by default.
- Access is immediately restricted after relationship revocation/dispute according to policy.
- Student welfare/medical visibility is not automatically included.
- Parent-visible fields are allowlisted per resource.

## 20. WF-17 — Announcement and communication

**Steps:** authorized user drafts message → selects permitted audience → system previews audience count and content → authorized publisher approves/publishes → notification jobs deliver via configured channels → delivery results are recorded.

**Rules**
- Audience resolution must enforce role and student/guardian relationship scopes.
- Sensitive information must not be included in broad announcements.
- Notification delivery is asynchronous and may fail/retry.
- Store delivery status without exposing recipients' private contact details to unauthorized users.
- School communication preferences and consent rules must be respected.
- Public website publication is a separate permission from internal announcement publication.

## 21. WF-18 — Transport assignment

**Steps:** transport manager configures route/stops/vehicle/driver → validates capacity and schedule → assigns eligible students → confirms guardian-facing details → updates changes with effective date.

**Rules**
- Transport assignment is separate from fee payment status.
- Student data is limited to transport requirements.
- Vehicle capacity and driver/vehicle assignment validity must be checked.
- Route changes preserve history and trigger notifications.
- Live GPS tracking is not assumed in this scope.
- Transport fee slabs in the source are demo values pending verification.

## 22. WF-19 — Library circulation

**Steps:** librarian manages catalogue/copies → student/member lookup → issue copy → due date calculated → return or renew → overdue/fine rules applied if approved.

**Rules**
- Track title separately from physical copy.
- Prevent issuing an unavailable copy.
- Member identity lookup returns minimal fields.
- Loan history is preserved.
- Fine amounts, borrowing limits, renewal rules and grace periods are OPEN.
- Student portal exposes only own permitted loans.

## 23. WF-20 — Staff HR, leave and payroll

**Steps:** HR creates staff profile → assigns department/position → staff requests leave → manager reviews → attendance/payroll inputs are validated → payroll officer prepares run → authorized approver finalizes → payslip access is restricted.

**Rules**
- Employment records and payroll records have separate permissions.
- Staff may view own permitted profile and leave data.
- Payroll officer does not automatically receive full HR documents.
- Payroll calculation rules, statutory deductions, tax, salary structures and payslip retention require qualified review.
- Payroll finalization should be controlled and auditable.
- No salary figures or statutory rules are inferred by this workflow.

## 24. WF-21 — Hostel admission, allocation and operations (conditional)

**Current source baseline:** Day School; hostel unavailable. This workflow is a proposed future capability and must remain disabled until school approval, facilities, staffing, safeguarding, fee and operating policies are verified.

```mermaid
flowchart TD
 A[Hostel interest/application] --> B{Hostel feature enabled?}
 B -->|No| C[Show unavailable / do not accept]
 B -->|Yes| D[Review eligibility and guardian consent]
 D --> E[Approve hostel placement]
 E --> F[Select approved facility]
 F --> G[Check room/bed availability]
 G --> H[Allocate bed transactionally]
 H --> I[Resident check-in]
 I --> J[Attendance / meal / complaint operations]
 J --> K[Leave request]
 K --> L[Guardian and warden approvals]
 L --> M[Outpass / checkout]
 M --> N[Check-in return and close]
```

**Rules**
- No hostel operations while feature flag is disabled.
- Boys' and girls' facilities require independent scope and access control.
- Prevent double allocation with database constraints/transactional checks.
- Parent/guardian consent and authorized pickup must be verified.
- Outpass requires approved reason, destination/contact data as policy permits, approver and check-out/check-in records.
- Emergency, curfew, visitor, medical, complaint and incident policies require school approval.
- Hostel fees previously discussed are illustrative and are not official fee configuration.

## 25. WF-22 — Visitor registration and campus access (proposed)

**Steps:** visitor arrives → receptionist records minimum identity/purpose → host is notified → approval/check-in → badge issued if used → checkout recorded → visitor log retained under policy.

**Rules:** do not expose student schedules; visitor access must be limited to approved areas; pickup authorization is separately verified; emergency visitor process requires school policy.

## 26. WF-23 — Welfare and medical support (restricted)

**Steps:** authorized staff records concern/event → case assigned to authorized role → minimum necessary information recorded → action/escalation follows approved policy → closure reviewed → restricted record retained.

**Rules:** role and case scope required; general student endpoints must not expose notes; every sensitive read/update/export is audited; disclosure and retention policies require qualified institutional/legal review. No autonomous AI decisions.

## 27. WF-24 — Inventory and maintenance (proposed)

**Steps:** request asset/stock → validate authority and budget → approve purchase if required → receive and record stock/asset → issue/use/transfer → maintenance request → completion and audit.

**Rules:** separate requestor and approver where required; stock movement must be traceable; finance approval is not implied by inventory permission; disposal requires authorization.

## 28. Cross-workflow exception handling

| Exception | Expected behavior |
|---|---|
| Unauthorized actor | Deny; do not reveal protected record details |
| Invalid state transition | Reject with conflict response and current allowed next steps where safe |
| Duplicate submission | Return existing result or safe duplicate conflict; do not duplicate records |
| Concurrent update | Detect conflict; require refresh/review |
| Notification failure | Preserve business transaction; queue retry and record delivery failure |
| External provider timeout | Keep payment pending; reconcile before marking settled |
| File upload failure | Do not mark document verified |
| Approval unavailable | Keep request pending; escalate according to approved policy |
| Feature disabled | Reject server-side even if UI/API route is manually called |
| Bulk operation partial failure | Provide row-level results; commit atomically where required by domain |
| Audit write failure | For critical operations, fail closed or use a durable transactional outbox; exact strategy to be finalized |

## 29. Workflow completion criteria

A workflow is complete only when:
- its business record reaches a valid terminal or explicitly pending state;
- required approvals are persisted;
- side effects are transactionally consistent;
- audit events are recorded;
- notifications are queued where required;
- the actor receives an accurate result;
- retries cannot create duplicate business effects.

## 30. Open decisions

- Admission opening dates, eligibility and document policy.
- Student identity matching and duplicate review thresholds.
- Academic year dates, section capacity and promotion rules.
- Attendance statuses, sessions, cutoff and correction window.
- Timetable conflict and substitution policy.
- Examination grading, moderation and result publication authority.
- Fee approval, concession, installment and accounting policies.
- Payment gateway, cash handling and reconciliation.
- Refund thresholds and approval hierarchy.
- Parent/student visibility policy.
- Communication consent and notification channels.
- Transport capacity, safety and route-change rules.
- Library lending/fine policy.
- HR, leave and payroll policy.
- Hostel operating and safeguarding policies.
- Visitor, welfare, medical, inventory and maintenance procedures.

## 31. Approval

| Reviewer | Decision | Date |
|---|---|---|
| Product owner | Pending | Pending |
| School leadership | Pending | Pending |
| Academic representative | Pending | Pending |
| Admissions representative | Pending | Pending |
| Finance representative | Pending | Pending |
| HR/operations representative | Pending | Pending |
| Technical/security lead | Pending | Pending |
