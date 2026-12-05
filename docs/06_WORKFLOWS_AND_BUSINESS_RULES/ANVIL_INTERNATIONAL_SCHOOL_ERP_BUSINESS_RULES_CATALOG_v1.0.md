# ANVIL International School ERP
# Business Rules Catalog

**Document ID:** ANV-BR-001  
**Version:** 1.0  
**Status:** Draft for review — not approved

> Rules are proposed system behavior derived from the current project source documents. School policy, statutory obligations, fee values and operating procedures remain subject to institutional verification. A rule marked OPEN must not be silently converted into a production default.

## 1. Rule classification

- **SOURCE:** directly supported by current project source configuration/documents.
- **SECURITY:** required by the approved design principles in the current project documents.
- **PROPOSED:** recommended behavior requiring product/school review.
- **OPEN:** no definitive policy is available; must be decided before implementation of the affected feature.
- **CONDITIONAL:** applies only after a feature is formally approved and enabled.

## 2. Institution and configuration

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-001 | Initial institution scope is ANVIL International School, single-school deployment. | SOURCE | Configuration |
| BR-002 | Institution timezone is `Asia/Kolkata`. | SOURCE | Backend/date-time |
| BR-003 | Currency is INR. | SOURCE | Finance |
| BR-004 | Date display format is DD-MM-YYYY; persist dates in unambiguous database types/ISO API format. | SOURCE/PROPOSED | API/UI |
| BR-005 | Demo identity, contact, leadership, fees and school claims must be verified before production/public claims. | SOURCE | Release gate |
| BR-006 | CBSE curriculum label does not establish verified CBSE affiliation/recognition. | SOURCE | Public content/compliance |
| BR-007 | Configuration changes affecting historical calculations must be versioned/effective-dated. | PROPOSED | Configuration service |

## 3. Authentication, accounts and access

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-010 | No public self-signup for internal staff/admin accounts. | SOURCE | Auth API |
| BR-011 | Parent/student accounts are provisioned through controlled school processes. | SOURCE | Identity workflow |
| BR-012 | Protected operations require active account and valid session. | SECURITY | Middleware/service |
| BR-013 | Authorization is evaluated server-side for every protected request. | SECURITY | API/service |
| BR-014 | Deny by default when permission, scope or relationship is absent. | SECURITY | Authorization service |
| BR-015 | Role assignment includes scope and effective dates. | SECURITY/PROPOSED | User management |
| BR-016 | Users cannot grant themselves permissions through ordinary workflows. | SECURITY | Role service |
| BR-017 | Privileged role changes and sensitive access are audited. | SECURITY | Audit service |
| BR-018 | Frontend visibility is not a security boundary. | SECURITY | API/service |
| BR-019 | Custom roles contain only approved permission catalog entries. | PROPOSED | Role service |
| BR-020 | Role changes/revocation must invalidate relevant cached authorization. | SECURITY | Cache/session |

## 4. Admissions

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-030 | Current admissions status is CLOSED. | SOURCE | Website/API |
| BR-031 | `applicationsEnabled=false`; server rejects application submission while disabled. | SOURCE | Admissions API |
| BR-032 | Public website must not imply applications are open while backend configuration is closed. | SECURITY/PROPOSED | Website/API |
| BR-033 | Application submission and admission approval are distinct events. | PROPOSED | Admissions service |
| BR-034 | Only authorized staff may review/approve/reject applications. | SECURITY | Authorization |
| BR-035 | Required document types are configurable and verification is recorded. | SOURCE/PROPOSED | Admissions |
| BR-036 | Duplicate candidate matches are flagged for human review; do not auto-merge. | PROPOSED | Admissions |
| BR-037 | Application conversion is idempotent and must not create duplicate student records. | SECURITY | Transaction |
| BR-038 | Admission eligibility and age rules must use approved, versioned policy. | OPEN | Eligibility service |
| BR-039 | Source age bands are descriptive and not automatically legal admission cutoffs. | SOURCE | Eligibility service |
| BR-040 | Application fee and admission fee amounts are demo values until verified. | SOURCE | Finance configuration |

## 5. Student and guardian records

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-050 | Student identity and authentication account are separate entities. | SOURCE | Data model |
| BR-051 | Student records preserve academic lifecycle history. | SOURCE | Student service |
| BR-052 | A student may have multiple guardian relationships. | SOURCE | Data model |
| BR-053 | A guardian may be linked to multiple students. | SOURCE | Data model |
| BR-054 | Parent access requires an active, school-verified relationship. | SECURITY | Authorization |
| BR-055 | Phone/address/surname match alone is insufficient to verify guardian relationship. | SECURITY | Verification |
| BR-056 | Legal guardian, primary contact, emergency contact and pickup authorization are distinct attributes. | SOURCE/SECURITY | Guardian service |
| BR-057 | Relationship revocation/dispute affects subsequent access decisions. | SECURITY | Authorization |
| BR-058 | One guardian's access to one child does not grant access to another child without a separate verified link. | SECURITY | Authorization |
| BR-059 | Student age is computed from DOB and approved cutoff configuration, not hard-coded. | SOURCE | Eligibility |
| BR-060 | Age cutoff, relaxation and exception authority are OPEN pending approved policy. | OPEN | Eligibility |

## 6. Academic structure and enrolment

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-070 | Academic years, grades, sections and subject assignments are effective-dated/versioned where needed. | PROPOSED | Academic service |
| BR-071 | Historical enrolments are retained; promotion creates a new enrolment. | SOURCE | Enrolment service |
| BR-072 | Section capacity is checked before enrolment. | PROPOSED | Enrolment service |
| BR-073 | Student cannot have conflicting active enrolments for the same academic year unless an approved exception exists. | PROPOSED | Database/service |
| BR-074 | Promotion criteria and approval authority require school approval. | OPEN | Promotion service |
| BR-075 | Do not assume pass percentage, retention or automatic promotion policy. | OPEN | Promotion service |
| BR-076 | Bulk promotion supports preview, validation and authorized commit. | PROPOSED | Academic service |
| BR-077 | Curriculum configured as CBSE does not imply affiliation status. | SOURCE | Public/compliance |

## 7. Attendance

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-080 | Attendance actor must be assigned to the target class/section or approved operational scope. | SECURITY | Authorization |
| BR-081 | Duplicate attendance is prevented for the configured attendance grain. | PROPOSED | Unique constraint/service |
| BR-082 | Attendance status vocabulary and session/half-day model are OPEN. | OPEN | Attendance |
| BR-083 | Corrections retain original value and append correction history. | SECURITY | Attendance |
| BR-084 | Correction includes reason, requester, approver and timestamps. | PROPOSED | Attendance |
| BR-085 | Requester should not approve own correction where separation-of-duties policy applies. | SECURITY/OPEN | Approval |
| BR-086 | Parent attendance view is limited to verified child records. | SECURITY | Authorization |

## 8. Timetable

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-090 | Timetable draft is not operational until published. | PROPOSED | Timetable |
| BR-091 | Prevent conflicting teacher, room and section allocations. | PROPOSED | Timetable validation |
| BR-092 | Published changes create a new version and preserve prior version. | PROPOSED | Timetable |
| BR-093 | Substitute teacher and temporary schedule rules are OPEN. | OPEN | Timetable |

## 9. Examinations and results

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-100 | Exam setup is tied to academic year and applicable grade/subject. | PROPOSED | Examination |
| BR-101 | Marks entry is limited to assigned subject/class. | SECURITY | Authorization |
| BR-102 | Marks must be validated against configured maximum and allowed statuses. | PROPOSED | Validation |
| BR-103 | Grading scales, weightages, absent/exempt rules and moderation are OPEN. | OPEN | Exam configuration |
| BR-104 | Unpublished marks are not visible to parents/students by default. | SECURITY | API projection |
| BR-105 | Result publication requires explicit permission and approval. | SECURITY | Result workflow |
| BR-106 | Published result snapshots are immutable; corrections create an auditable revision. | PROPOSED | Result service |
| BR-107 | Mark entry and result publication should be separated where practical. | SECURITY/PROPOSED | RBAC |
| BR-108 | No autonomous AI pass/fail or promotion decisions. | SOURCE/SECURITY | Product boundary |

## 10. Finance and payments

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-110 | Source fee amounts are demo values until school verifies them. | SOURCE | Finance config |
| BR-111 | Fee plans and components are versioned/effective-dated. | PROPOSED | Finance |
| BR-112 | Issued invoices are not silently overwritten; use adjustment workflow. | PROPOSED | Finance |
| BR-113 | Payment initiation, provider reconciliation and invoice allocation are distinct operations. | SECURITY | Finance |
| BR-114 | Browser redirect alone is not proof of payment success. | SECURITY | Payment service |
| BR-115 | Provider callbacks are authenticated and idempotently processed. | SECURITY | Payment service |
| BR-116 | Invoice is not marked settled until configured reconciliation condition is met. | SECURITY/OPEN | Finance |
| BR-117 | Payment gateway and merchant setup are pending selection/approval. | SOURCE | Integration |
| BR-118 | Refund request, approval and processing are separate actions. | SECURITY | Finance |
| BR-119 | Refund requester and approver should be separate for high-risk transactions. | SECURITY/OPEN | Finance |
| BR-120 | Refundable deposits are liabilities, not earned fee revenue. | SOURCE | Accounting |
| BR-121 | Tax/accounting treatment requires qualified review before production. | OPEN | Finance |
| BR-122 | Fee concessions, scholarships, installments and waiver rules require school approval. | OPEN | Finance |

## 11. HR and payroll

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-130 | HR profile and payroll record access are separately permissioned. | SECURITY | Authorization |
| BR-131 | Staff self-service is limited to own permitted data. | SECURITY | Authorization |
| BR-132 | Payroll calculations, deductions, statutory rules and retention require qualified review. | OPEN | Payroll |
| BR-133 | Payroll finalization is an authorized, auditable workflow. | PROPOSED | Payroll |
| BR-134 | Payroll officer does not automatically receive all HR documents. | SECURITY | Authorization |

## 12. Transport, library and communication

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-140 | Transport manager sees only assigned transport scope and minimum student fields. | SECURITY | Authorization |
| BR-141 | Vehicle capacity and route/driver assignment validity are checked. | PROPOSED | Transport |
| BR-142 | Transport fee values in source are demo values pending verification. | SOURCE | Finance |
| BR-143 | Live GPS tracking is not assumed in initial scope. | SOURCE/PROPOSED | Product scope |
| BR-144 | Library title and physical copy are separate records. | PROPOSED | Library |
| BR-145 | An unavailable copy cannot be issued. | PROPOSED | Library |
| BR-146 | Borrowing limits, fines, renewals and grace periods are OPEN. | OPEN | Library |
| BR-147 | Announcement audience resolution enforces authorization scope. | SECURITY | Communication |
| BR-148 | Notification delivery failure does not roll back a completed business transaction. | PROPOSED | Notification jobs |
| BR-149 | Public website publishing is separate from internal announcement publishing. | SECURITY | CMS/RBAC |

## 13. Hostel (conditional)

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-150 | Source configuration identifies a day school and hostel unavailable. | SOURCE | Feature flag |
| BR-151 | Hostel feature remains disabled until formal institutional approval. | CONDITIONAL | Feature gate |
| BR-152 | Boys' and girls' hostel records have independent facility scopes. | SECURITY | Authorization |
| BR-153 | Warden access is restricted to assigned facility. | SECURITY | Authorization |
| BR-154 | Prevent double bed allocation transactionally and with database constraints. | SECURITY | Database/service |
| BR-155 | Guardian consent and pickup authorization are verified before relevant leave/outpass actions. | CONDITIONAL | Hostel workflow |
| BR-156 | Hostel fee figures previously discussed are illustrative, not official. | SOURCE | Finance config |
| BR-157 | Curfew, visitor, emergency, medical and safeguarding procedures require school approval. | OPEN | Hostel policy |

## 14. Welfare, medical, visitors and operations

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-160 | Welfare cases are case-scoped and restricted. | SECURITY | Authorization |
| BR-161 | Medical records use minimum-necessary access. | SECURITY | Authorization |
| BR-162 | General student endpoints do not expose welfare/medical notes. | SECURITY | API projection |
| BR-163 | Sensitive read/update/export is audited. | SECURITY | Audit |
| BR-164 | Visitor registration exposes no unnecessary student schedule or personal information. | PROPOSED | Reception |
| BR-165 | Pickup authorization is separately checked at student release. | SECURITY/PROPOSED | Student safety |
| BR-166 | Inventory stock movements are traceable. | PROPOSED | Inventory |
| BR-167 | Asset disposal and high-value purchases require approved workflow. | OPEN | Operations |

## 15. Data integrity, audit and platform operations

| ID | Rule | Class | Enforcement |
|---|---|---|---|
| BR-170 | Critical multi-record operations are transactional. | SECURITY | Database |
| BR-171 | Retried requests must not create duplicate business effects. | SECURITY | Idempotency |
| BR-172 | Sensitive exports require separate permission and audit. | SECURITY | Export service |
| BR-173 | Private files require record-level authorization at download time. | SECURITY | File service |
| BR-174 | Audit events record actor, action, target, timestamp, outcome and correlation context. | SECURITY | Audit service |
| BR-175 | Secrets, passwords and payment credentials are not written to logs. | SECURITY | Logging |
| BR-176 | Audit retention period and deletion/legal hold rules are OPEN. | OPEN | Governance |
| BR-177 | Database RLS, if adopted, is defence in depth and does not replace application authorization. | SOURCE | Database/security |
| BR-178 | Feature-disabled APIs reject direct calls even when a UI control is hidden. | SECURITY | API |
| BR-179 | Bulk imports provide validation preview and controlled commit. | PROPOSED | Import service |
| BR-180 | Backup/restore and disaster recovery objectives require operational approval. | OPEN | Operations |

## 16. Rule implementation lifecycle

1. Assign each rule an owner.
2. Confirm source classification and policy authority.
3. Approve the rule.
4. Map it to requirements, API operations, database constraints and UI behavior.
5. Implement server-side validation.
6. Add positive and negative tests.
7. Audit sensitive outcomes.
8. Version the rule when changed.
9. Review impacted historical records and workflows.

## 17. Approval

| Reviewer | Decision | Date |
|---|---|---|
| School leadership | Pending | Pending |
| Academic leadership | Pending | Pending |
| Admissions | Pending | Pending |
| Finance | Pending | Pending |
| HR/operations | Pending | Pending |
| Technical/security | Pending | Pending |
