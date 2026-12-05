# ANVIL International School ERP
# Workflow, Role, Approval and Notification Matrix

**Document ID:** ANV-WRN-001  
**Version:** 1.0  
**Status:** Draft for review — not approved

> This is a proposed responsibility matrix. Role templates are not proof of actual school appointments. Final approvers, escalation paths, notification channels and consent policies require school approval.

## 1. Purpose

Connect each workflow to:
- the initiating role;
- responsible operational role;
- approval authority;
- notification recipients;
- audit events;
- scope restrictions.

## 2. Responsibility notation

- **I** — initiates/requester.
- **R** — responsible for processing.
- **A** — accountable approver.
- **C** — consulted.
- **N** — receives notification.
- **—** — no default responsibility.

A role may perform multiple functions only when the separation-of-duties policy permits it. The matrix does not override backend RBAC or record-level scope.

## 3. Workflow responsibility matrix

| Workflow | Initiator (I) | Responsible (R) | Approver (A) | Consulted (C) | Notifications (N) |
|---|---|---|---|---|---|
| Authentication | User | Auth service | — | IT support for incidents | User; security admin for risk events |
| User provisioning | School admin | School admin | Separate privileged-role approver | IT support | Invited user; relevant admin |
| Admission enquiry/application | Parent/applicant | Admission officer | — for submission | Parent support | Applicant; admission team |
| Admission decision | Admission officer | Admission officer | Principal/delegate or approved authority | Relevant academic staff | Applicant/guardian; admission team |
| Student registration | Admission officer/admin | School admin | Authorized student-record approver if configured | Guardian | Guardian; class administration |
| Guardian verification | Guardian/admin | Assigned verifier | Authorized verifier | Parent support | Guardian; authorized school staff |
| Academic year setup | School admin | Academic admin | Principal/delegate | HODs | Teachers; relevant staff |
| Student enrolment | Academic admin | Academic admin | Authorized academic approver | Admission office | Guardian; class teacher |
| Student promotion | Academic admin | Academic admin | Principal/delegate | HOD/class teachers | Guardian; student; teachers |
| Attendance marking | Teacher/class teacher | Assigned teacher | No approval for routine mark | Class teacher | Parent/student per policy |
| Attendance correction | Teacher/staff | Authorized reviewer | Separate authorized approver | Class teacher | Requester; affected parent/student where policy permits |
| Timetable publication | Academic admin | Academic admin | Principal/delegate | HODs/teachers | Affected teachers/students/guardians |
| Exam setup | Exam controller | Exam controller | Principal/delegate | HODs | Teachers; academic staff |
| Marks entry | Assigned teacher | Assigned teacher | — at entry stage | HOD/exam controller | Exam controller |
| Result approval/publication | Exam controller | Exam controller | Principal/delegate | HODs | Students/guardians; teachers |
| Fee plan configuration | Accountant | Accountant | Authorized finance/school approver | School admin | Finance/admin |
| Invoice generation | Accountant/system job | Accountant/finance service | Approval only if policy requires | Parent/guardian | Payer; finance |
| Payment | Parent/cashier | Payment service/accountant | Reconciliation authority | Provider | Payer; finance |
| Refund | Parent/finance | Accountant | Separate refund approver | School admin | Requester; finance |
| Parent portal access | Parent/guardian | Identity/parent support | School relationship verifier | Admission/admin | Guardian; affected admin |
| Announcement | Authorized staff | Communications publisher | Authorized publisher | Relevant department | Selected audience |
| Transport assignment | Transport manager | Transport manager | School admin/delegate if policy requires | Parent/class admin | Guardian; student; transport staff |
| Library circulation | Student/member | Librarian | — for routine issue/return | — | Borrower; librarian |
| Staff leave | Staff member | HR/manager | Assigned leave approver | Department head | Staff; HR |
| Payroll | Payroll officer | Payroll officer | Authorized payroll approver | HR/finance | Staff via restricted payslip; payroll |
| Hostel application | Guardian/student | Warden/admission staff | Hostel authority | Parent; school admin | Guardian; warden |
| Hostel bed allocation | Warden | Warden | Hostel supervisor/authority if required | Guardian | Resident; guardian; warden |
| Hostel leave/outpass | Resident/guardian | Warden | Warden plus guardian approval where required | Hostel supervisor | Guardian; resident; warden |
| Visitor access | Visitor/host | Receptionist | Host/authorized staff | Security/front office | Host; visitor; reception |
| Welfare/medical case | Authorized staff | Assigned nurse/counsellor | Designated safeguarding/medical authority | Only necessary authorized roles | Only policy-approved recipients |
| Inventory purchase | Department/requester | Inventory manager | Budget/finance approver | Facility manager | Requester; finance |
| Maintenance | Staff/facility requestor | Facility manager | Based on threshold/policy | Inventory manager | Requester; assigned technician |

## 4. Approval separation rules

| Operation | Requestor | Approver | Required separation |
|---|---|---|---|
| Privileged role assignment | User administrator | Separate authorized approver | Recommended mandatory |
| Attendance correction | Teacher/staff | Authorized reviewer | Separate where policy requires |
| Mark correction after submission | Assigned teacher | Exam controller/HOD | Separate approval |
| Result publication | Exam controller | Principal/delegate | Separate |
| Fee plan change | Accountant | Authorized finance/school approver | Separate |
| Refund | Accountant/parent | Authorized refund approver | Separate for high-risk |
| Payroll finalization | Payroll officer | Authorized payroll approver | Separate |
| Hostel exception/outpass | Resident/guardian/warden | Approved hostel authority/guardian as policy dictates | School policy |
| Restricted bulk export | Data user | Data owner/approver | Separate for sensitive data |

## 5. Notification matrix

| Event | Recipient | Channel | Timing | Privacy rule |
|---|---|---|---|---|
| Account invitation | Invited user | Email/SMS as configured | Immediate | Single-use secure invitation |
| Password reset | Account owner | Verified channel | Immediate | Never include password |
| Admission application submitted | Applicant/guardian; admission team | In-app/email/SMS | After successful commit | Reference/status only |
| Document correction requested | Applicant/guardian | Configured channel | After review | Do not expose internal reviewer notes |
| Admission decision | Applicant/guardian | Configured channel | After decision commit | Approved communication template |
| Guardian relationship verified/rejected | Guardian | Configured channel | After verification | Do not disclose another guardian's private data |
| Student enrolment/promotion | Guardian/student as permitted; class staff | In-app/email | After commit | Linked/own student only |
| Attendance alert | Verified guardian/student as policy permits | In-app/SMS | Configurable | Child-specific, no bulk disclosure |
| Attendance correction | Requester and authorized affected parties | In-app | After transition | Include limited reason/status |
| Timetable published/changed | Affected users | In-app | After publication | Assigned audience only |
| Exam/result published | Permitted students/guardians | In-app | After publication | Never notify before publish state |
| Invoice issued | Payer/verified guardian | In-app/email | After issue | Financial details only to authorized payer |
| Payment receipt | Payer/finance | In-app/email | After reconciliation | Do not expose payment secrets |
| Payment exception | Finance; payer with safe status | In-app/email | On exception | No provider secrets |
| Refund status | Requester/finance | In-app/email | On transition | Scoped financial details |
| Announcement | Selected audience | In-app/email/SMS | At publish/schedule time | Audience resolved server-side |
| Transport change | Affected guardian/student/staff | In-app/SMS | Before effective change where possible | Route-specific minimum data |
| Library due/overdue reminder | Borrower; guardian if approved | In-app/email | Configured schedule | Own loan only |
| Leave decision | Staff requester | In-app/email | After approval/rejection | Own request |
| Payslip available | Staff member | Secure portal notification | After finalization | No payslip attachment to unverified channel |
| Hostel outpass decision | Resident/guardian/warden | In-app/SMS | On transition | Facility-scoped |
| Visitor arrival | Host/reception | In-app | On check-in request | Minimum visitor details |
| Welfare/medical event | Designated authorized recipients only | Secure in-app channel | Policy-driven | No broad notification content |
| Inventory/maintenance update | Requester/assignee | In-app | On assignment/status | Operational details only |

## 6. Notification delivery rules

1. A notification is a side effect, not proof that the business workflow succeeded.
2. Persist the business transaction before dispatching notifications.
3. Use an outbox/queue pattern for reliable delivery where appropriate.
4. Retry transient failures with bounded backoff.
5. Record delivery attempts and final status.
6. Avoid duplicate notifications through event IDs/idempotency.
7. Respect user preferences and legally required notices.
8. Do not put sensitive student, welfare, medical, payroll or financial details in SMS/push previews.
9. Re-check audience scope when generating messages.
10. Failed delivery must not roll back an already committed admission, payment or result operation.

## 7. Escalation and service-level decisions

The following are OPEN and must be approved:
- admission review turnaround;
- guardian verification turnaround;
- attendance correction window;
- result approval deadline;
- payment reconciliation exception handling;
- refund processing timeline;
- visitor escalation;
- welfare/medical emergency escalation;
- hostel curfew and emergency contact escalation;
- notification retry and escalation thresholds.

Do not hard-code unapproved SLA hours or emergency contacts.

## 8. Audit event matrix

| Event category | Required audit information |
|---|---|
| Authentication | Actor/account, timestamp, outcome, source context, correlation ID |
| Role assignment | Actor, target user, role, scope, effective dates, before/after |
| Guardian verification | Verifier, guardian, student, evidence reference, decision, timestamp |
| Admission | Application, actor, state transition, reason, timestamp |
| Student lifecycle | Student, academic year, state transition, actor |
| Attendance | Student, class/session, before/after, actor, correction reason |
| Examination | Exam, subject, class, marks change, approver, publication version |
| Finance | Invoice/payment/refund/deposit IDs, amount/currency, state, actor, provider reference as safe |
| Sensitive records | Actor, target record, purpose/context, action, outcome |
| Hostel | Facility, resident, bed/leave/outpass/visitor event, actor |
| Export/file | Actor, dataset/file, scope, purpose, approval, result |
| Configuration | Setting, before/after, actor, approval, effective date |

Never log passwords, session tokens, provider secrets, full card data or unnecessary sensitive note contents.

## 9. Responsibility and notification open decisions

- Confirm actual school job roles and named approvers.
- Define delegated approval limits.
- Confirm guardian communication preferences and consent.
- Decide whether students receive attendance/exam notifications by grade.
- Select email/SMS/push providers.
- Define retry policies and message retention.
- Define safeguarding and emergency escalation recipients.
- Confirm hostel warden/supervisor structure before enabling hostel.
- Define external auditor notification/access arrangements.

## 10. Approval

| Reviewer | Decision | Date |
|---|---|---|
| School leadership | Pending | Pending |
| Academic leadership | Pending | Pending |
| Admissions | Pending | Pending |
| Finance/HR | Pending | Pending |
| Operations/safeguarding | Pending | Pending |
| Technical/security | Pending | Pending |
