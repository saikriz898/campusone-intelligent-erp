# ANVIL International School ERP
# State Transition Specification

**Document ID:** ANV-STS-001  
**Version:** 1.0  
**Status:** Draft for review — not approved

> States and transitions below are proposed canonical application behavior. Exact labels, exceptional transitions, deadlines and approval authorities require institutional review. State names are API/database concepts; the UI may display friendlier labels.

## 1. State machine principles

1. Every stateful resource has a documented lifecycle.
2. The backend validates every transition; clients cannot set arbitrary status values.
3. Each transition identifies actor permission, preconditions and side effects.
4. Critical transitions are transactional and auditable.
5. Rejected/withdrawn/cancelled records retain history.
6. Published/posted records are corrected through revisions, reversals or adjustment workflows, not silent overwrite.
7. Idempotency protects retryable transitions.
8. Terminal states cannot be reopened except through an explicit authorized transition.

## 2. Transition notation

`SOURCE_STATE --[event / permission / condition]--> TARGET_STATE`

- `*` indicates a proposed state requiring confirmation.
- `CONDITIONAL` means the feature remains disabled until approved.
- Permission keys align conceptually with the Permission Catalog; exact key mapping must be reconciled with API contracts before implementation.

## 3. Authentication and account lifecycle

```mermaid
stateDiagram-v2
 [*] --> INVITED
 INVITED --> PENDING_VERIFICATION
 PENDING_VERIFICATION --> ACTIVE: verify account
 PENDING_VERIFICATION --> INVITATION_EXPIRED: expiry
 ACTIVE --> SUSPENDED: authorized suspension
 SUSPENDED --> ACTIVE: authorized reactivation
 ACTIVE --> DEACTIVATED: authorized deactivation
 SUSPENDED --> DEACTIVATED: authorized deactivation
 DEACTIVATED --> [*]
```

**Rules**
- `INVITED` is created by authorized provisioning.
- Verification tokens are single-use and expire.
- Suspended/deactivated users cannot access protected resources.
- Reactivation requires authorization and may require identity review.
- Deactivated accounts are not physically deleted by ordinary account workflows.
- Session revocation occurs on suspension/deactivation.

## 4. Guardian relationship lifecycle

```mermaid
stateDiagram-v2
 [*] --> PROPOSED
 PROPOSED --> PENDING_VERIFICATION
 PENDING_VERIFICATION --> VERIFIED: school verifier approves
 PENDING_VERIFICATION --> REJECTED: verifier rejects
 VERIFIED --> DISPUTED: dispute raised
 DISPUTED --> VERIFIED: dispute resolved and re-approved
 VERIFIED --> REVOKED: authorized revocation
 REJECTED --> PROPOSED: resubmission if permitted
 REVOKED --> [*]
```

**Rules**
- A relationship in `PROPOSED`, `PENDING_VERIFICATION`, `REJECTED`, `DISPUTED` or `REVOKED` does not grant ordinary parent portal access.
- Only `VERIFIED` and active relationships can satisfy the relationship condition, subject to consent/authority and resource policy.
- Verification and revocation events are append-only history.
- Re-verification after revocation requires an explicit policy decision.

## 5. Admission application lifecycle

```mermaid
stateDiagram-v2
 [*] --> DRAFT
 DRAFT --> SUBMITTED: submit / applications enabled
 SUBMITTED --> UNDER_REVIEW: assign reviewer
 UNDER_REVIEW --> DOCUMENTS_PENDING: missing evidence
 DOCUMENTS_PENDING --> UNDER_REVIEW: applicant resubmits
 UNDER_REVIEW --> VERIFIED: required checks complete
 VERIFIED --> APPROVED: authorized decision
 VERIFIED --> REJECTED: authorized decision
 UNDER_REVIEW --> REJECTED: authorized decision
 DRAFT --> WITHDRAWN: applicant withdraws
 SUBMITTED --> WITHDRAWN: permitted withdrawal
 APPROVED --> OFFER_ISSUED: issue offer
 OFFER_ISSUED --> ACCEPTED: applicant accepts
 OFFER_ISSUED --> OFFER_EXPIRED: expiry policy
 ACCEPTED --> CONVERTED: transactional student conversion
 REJECTED --> [*]
 WITHDRAWN --> [*]
 CONVERTED --> [*]
```

**Critical guard:** `DRAFT -> SUBMITTED` is blocked while `applicationsEnabled=false`. The current source configuration is closed/disabled. Reopening requires an authorized configuration change and verified dates/policy.

**Open decisions:** resubmission after rejection, appeal, waitlist, offer expiry, acceptance requirements and whether fee payment is a conversion prerequisite.

## 6. Student lifecycle

Proposed student status model:

```mermaid
stateDiagram-v2
 [*] --> PROSPECT
 PROSPECT --> ADMITTED: admission approved
 ADMITTED --> ACTIVE: registration and enrolment complete
 ACTIVE --> ON_LEAVE: approved leave
 ON_LEAVE --> ACTIVE: return
 ACTIVE --> TRANSFER_PENDING: transfer initiated
 TRANSFER_PENDING --> TRANSFERRED_OUT: transfer completed
 ACTIVE --> WITHDRAWAL_PENDING: withdrawal initiated
 WITHDRAWAL_PENDING --> WITHDRAWN: authorized completion
 ACTIVE --> COMPLETED: final program completion
```

**Rules**
- Student lifecycle status is distinct from academic enrolment status.
- A transfer/withdrawal does not erase history or outstanding financial records.
- Re-entry rules are OPEN.
- `COMPLETED`, `TRANSFERRED_OUT` and `WITHDRAWN` are terminal for the current student lifecycle instance unless an approved reactivation/re-admission process exists.

## 7. Academic enrolment lifecycle

```mermaid
stateDiagram-v2
 [*] --> PLANNED
 PLANNED --> PENDING_VALIDATION
 PENDING_VALIDATION --> ACTIVE: validation passed
 PENDING_VALIDATION --> BLOCKED: validation failed
 BLOCKED --> PENDING_VALIDATION: corrected
 ACTIVE --> COMPLETED: academic year closed
 ACTIVE --> CANCELLED: authorized cancellation
 COMPLETED --> [*]
 CANCELLED --> [*]
```

**Rules**
- Enrolment is tied to a specific academic year, grade and section.
- Promotion creates a new enrolment; it does not mutate the old one.
- A new enrolment is blocked if required capacity/eligibility checks fail.
- Historical enrolments remain queryable under authorized scope.

## 8. Promotion decision lifecycle

`DRAFT -> VALIDATION_PENDING -> READY_FOR_APPROVAL -> APPROVED -> EXECUTED`

Alternative:
- `VALIDATION_PENDING -> BLOCKED`
- `READY_FOR_APPROVAL -> REJECTED`
- `DRAFT -> CANCELLED`

**Rules**
- Promotion criteria and approver are OPEN.
- Bulk promotion requires preview and row-level validation.
- Execution creates next-year enrolments transactionally and idempotently.
- Partial commit behavior must be explicitly selected; default recommendation is batch validation first, then controlled commit with row-level failure reporting or all-or-nothing transaction where practical.

## 9. Attendance record lifecycle

Proposed attendance status values are business values, not workflow state:
`PRESENT`, `ABSENT`, `LATE`, `EXCUSED`, `HALF_DAY`, `NOT_MARKED` — **OPEN for school approval**.

Record workflow:
`NOT_MARKED -> DRAFT -> SUBMITTED -> LOCKED`

Correction:
`SUBMITTED/LOCKED -> CORRECTION_REQUESTED -> CORRECTION_APPROVED -> CORRECTED`

Alternative:
`CORRECTION_REQUESTED -> CORRECTION_REJECTED`

**Rules**
- Original event and correction history are preserved.
- Exact attendance grain (daily, session, period) is OPEN.
- Lock cutoff and backdating policy are OPEN.
- Parent/student views are scoped to own/verified-child records.

## 10. Timetable lifecycle

`DRAFT -> VALIDATION_PENDING -> READY_TO_PUBLISH -> PUBLISHED -> SUPERSEDED`

Alternative:
- `VALIDATION_PENDING -> CONFLICTS_FOUND`
- `DRAFT -> CANCELLED`

**Rules**
- Only `PUBLISHED` timetable version is operational.
- A change after publication creates a new version.
- Conflict checks include teacher, room, section and time.
- Temporary substitution workflow is OPEN.

## 11. Examination lifecycle

`DRAFT -> CONFIGURED -> APPROVED -> SCHEDULED -> IN_PROGRESS -> COMPLETED -> ARCHIVED`

Alternative:
- `CONFIGURED -> CHANGES_REQUESTED`
- `SCHEDULED -> CANCELLED`

**Rules**
- Exam structure and grading rules are versioned.
- Marks entry is available only for authorized assigned exam/subject/section.
- Exam cancellation requires authorized reason and audit.

## 12. Marks submission lifecycle

`NOT_STARTED -> IN_PROGRESS -> SUBMITTED -> UNDER_REVIEW -> APPROVED`

Alternative:
- `UNDER_REVIEW -> CHANGES_REQUESTED -> IN_PROGRESS`
- `UNDER_REVIEW -> REJECTED`

**Rules**
- Marks values are validated against configured maximum.
- Submitted marks are not silently overwritten.
- Corrections after approval require a separate authorized correction workflow.

## 13. Result publication lifecycle

`CALCULATING -> VALIDATION_PENDING -> READY_FOR_APPROVAL -> APPROVED -> PUBLISHED`

Correction/revision:
`PUBLISHED -> REVISION_REQUESTED -> REVISION_APPROVED -> REPUBLISHED`

**Rules**
- `PUBLISHED` is visible only to permitted audiences.
- Publication requires explicit approval.
- A published result version remains historically available to authorized auditors.
- Result revision must preserve prior version and reason.
- No automated system independently decides pass/fail or promotion.

## 14. Invoice lifecycle

`DRAFT -> VALIDATED -> ISSUED -> PARTIALLY_PAID -> PAID`

Alternative:
- `DRAFT -> CANCELLED`
- `ISSUED/PARTIALLY_PAID -> ADJUSTMENT_PENDING -> ISSUED/PARTIALLY_PAID`
- `ISSUED -> OVERDUE` when configured due-date policy applies.
- `OVERDUE -> PARTIALLY_PAID/PAID` after verified allocation.

**Rules**
- `PAID` is reached only when the outstanding balance is zero under approved accounting rules.
- Issued invoices are not silently edited.
- Adjustment/reversal history is retained.
- Overdue status depends on approved due-date and grace-period policy.

## 15. Payment lifecycle

`CREATED -> PENDING -> AUTHORIZED -> SETTLED -> RECONCILED -> ALLOCATED`

Alternative:
- `PENDING -> FAILED`
- `PENDING -> EXPIRED`
- `AUTHORIZED -> FAILED` if settlement fails
- `SETTLED -> RECONCILIATION_EXCEPTION`
- `RECONCILIATION_EXCEPTION -> RECONCILED` after resolution
- `SETTLED/RECONCILED -> REFUND_PENDING` through refund workflow

**Rules**
- Provider status mapping is integration-specific and OPEN until gateway selection.
- Browser redirect cannot directly set `SETTLED`.
- Provider callbacks must be verified and idempotent.
- `ALLOCATED` requires valid invoice allocation and accounting transaction.
- A payment may settle before allocation; keep those states distinct.

## 16. Refund lifecycle

`REQUESTED -> UNDER_REVIEW -> APPROVED -> PROCESSING -> PROCESSED -> RECONCILED`

Alternative:
- `UNDER_REVIEW -> REJECTED`
- `PROCESSING -> FAILED`
- `FAILED -> PROCESSING` after authorized retry

**Rules**
- Request, approval and processing are distinct.
- Refund amount cannot exceed refundable balance.
- Requester/approver separation applies according to approved threshold.
- Refundable deposit and fee refund accounting are distinct.
- Failure does not erase the request or original payment.

## 17. Staff leave lifecycle

`DRAFT -> SUBMITTED -> UNDER_REVIEW -> APPROVED`

Alternative:
- `UNDER_REVIEW -> REJECTED`
- `SUBMITTED -> WITHDRAWN`
- `APPROVED -> CANCEL_REQUESTED -> CANCELLED` subject to policy.

**Rules**
- Staff may submit own request.
- Approver scope follows reporting hierarchy/assignment.
- Leave categories, balances, evidence and cancellation windows are OPEN.
- Approved leave may feed staff attendance/payroll only through validated integration.

## 18. Payroll run lifecycle

`DRAFT -> CALCULATING -> VALIDATION_PENDING -> READY_FOR_APPROVAL -> APPROVED -> FINALIZED -> PAID`

Alternative:
- `VALIDATION_PENDING -> BLOCKED`
- `READY_FOR_APPROVAL -> REJECTED`
- `FINALIZED -> PAYMENT_EXCEPTION`

**Rules**
- Payroll calculation and statutory treatment require qualified review.
- Finalized runs are not silently edited; use controlled adjustment.
- Payroll visibility is restricted.
- Exact state model and payment integration are OPEN.

## 19. Transport assignment lifecycle

`DRAFT -> VALIDATED -> ACTIVE -> CHANGE_PENDING -> SUPERSEDED`

Alternative:
- `ACTIVE -> SUSPENDED`
- `ACTIVE -> ENDED`

**Rules**
- Effective dates and route/vehicle/driver capacity are validated.
- Assignment changes preserve history and notify permitted audiences.
- Transport assignment does not imply payment settlement.

## 20. Library loan lifecycle

`AVAILABLE -> RESERVED -> ISSUED -> RETURNED`

Alternative:
- `ISSUED -> OVERDUE`
- `OVERDUE -> RETURNED`
- `RESERVED -> CANCELLED`
- `ISSUED -> LOST/DAMAGED` via authorized process.

**Rules**
- Physical copy availability is authoritative.
- Renewal/fine/waiver policies are OPEN.
- A returned copy becomes available only after any required inspection/status update.

## 21. Hostel lifecycle (conditional/disabled)

Hostel application:
`DRAFT -> SUBMITTED -> UNDER_REVIEW -> APPROVED/REJECTED -> ACCEPTED`

Bed allocation:
`UNALLOCATED -> RESERVED -> ALLOCATED -> OCCUPIED -> RELEASE_PENDING -> RELEASED`

Leave/outpass:
`REQUESTED -> WARDEN_REVIEW -> GUARDIAN_APPROVAL_PENDING -> APPROVED -> CHECKED_OUT -> CHECKED_IN -> CLOSED`

Alternative:
- `WARDEN_REVIEW -> REJECTED`
- `GUARDIAN_APPROVAL_PENDING -> REJECTED`
- `APPROVED -> EXPIRED/CANCELLED` according to policy.

**Rules**
- Entire hostel state machine is inactive until hostel feature approval and enablement.
- Facility scope is mandatory.
- Boys/girls facility isolation is mandatory.
- Bed allocation must be concurrency-safe.
- Guardian consent and authorized pickup must be checked according to policy.
- Curfew and time rules are OPEN.

## 22. Visitor lifecycle

`EXPECTED (optional) -> REGISTERED -> APPROVED -> CHECKED_IN -> CHECKED_OUT`

Alternative:
- `REGISTERED -> DENIED`
- `APPROVED -> CANCELLED`
- `CHECKED_IN -> INCIDENT_REVIEW` where policy requires.

**Rules:** visitor identity data is minimized; host approval and restricted campus access rules are school-defined; retain audit history.

## 23. Welfare/medical case lifecycle

`OPENED -> ASSIGNED -> IN_PROGRESS -> ACTION_REQUIRED -> REVIEW_PENDING -> CLOSED`

Alternative:
- `IN_PROGRESS -> ESCALATED`
- `REVIEW_PENDING -> REOPENED` by authorized role.

**Rules:** case status is distinct from sensitive note access; case assignment, purpose and role determine access. Exact safeguarding escalation, disclosure and retention procedures require qualified institutional/legal review.

## 24. Inventory and maintenance lifecycle

Inventory receipt:
`REQUESTED -> APPROVED -> ORDERED -> RECEIVED -> VERIFIED -> STOCKED`

Maintenance:
`OPEN -> ASSIGNED -> IN_PROGRESS -> COMPLETED -> VERIFIED -> CLOSED`

Alternative:
- `REQUESTED -> REJECTED`
- `IN_PROGRESS -> ON_HOLD`
- `COMPLETED -> REOPENED`

**Rules:** approval thresholds, asset disposal, stock write-off and purchasing controls are OPEN.

## 25. Transition implementation contract

Each transition implementation must define:
- resource type and ID;
- current state;
- requested event;
- target state;
- required permission and scope;
- guard conditions;
- actor and approver;
- transaction boundary;
- idempotency key where applicable;
- audit event;
- notification event;
- failure response;
- retry behavior.

## 26. Global invalid-transition handling

- Reject invalid transition with a stable API error code.
- Do not mutate the record.
- Return current state and allowed next actions only if safe to disclose.
- Record security-relevant invalid attempts where appropriate.
- Do not reveal protected record existence to unauthorized users.
- Use optimistic concurrency/version checks to prevent lost updates.

## 27. Approval and open decisions

School review is required for admission states, student lifecycle, promotion, attendance vocabulary/grain/lock, grading/result revision, invoice/payment/refund accounting, leave/payroll, hostel operations, visitor policy, welfare escalation, inventory approvals and retention.

| Reviewer | Decision | Date |
|---|---|---|
| Product owner | Pending | Pending |
| School leadership | Pending | Pending |
| Academic leadership | Pending | Pending |
| Finance/HR | Pending | Pending |
| Operations/safeguarding | Pending | Pending |
| Technical/security | Pending | Pending |
