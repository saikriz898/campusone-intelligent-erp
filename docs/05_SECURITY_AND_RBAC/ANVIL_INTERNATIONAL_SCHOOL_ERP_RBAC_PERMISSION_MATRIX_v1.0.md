# ANVIL International School ERP
# RBAC Permission Matrix

**Document ID:** ANV-RBAC-001  
**Version:** 1.0  
**Status:** Draft for review — not approved  
**Prepared:** 05 December 2026  
**Scope:** Single-school initial deployment; hostel conditional and disabled

> This matrix translates the SRS, TDD, Database Design and API Specification into proposed authorization rules. The supplied institutional JSON defines 14 initial role codes. Additional role templates in this document are proposals, not source-defined institutional appointments. Final assignments must be approved by school leadership.

## 1. Purpose

Define who may perform which actions, against which records, under which conditions. Authorization is enforced by the backend on every protected request. Hiding a menu item or button is not authorization.

## 2. Authorization principles

1. **Deny by default:** no explicit permission and valid scope means access is denied.
2. **Least privilege:** grant only permissions needed for current duties.
3. **RBAC + scope:** role permission bundles are combined with record, relationship, attribute and context checks.
4. **Separation of duties:** sensitive actions may require a different approver.
5. **No implicit superuser access:** `SUPER_ADMIN` and `SCHOOL_ADMIN` do not automatically gain unrestricted access to all student welfare, medical, payroll or financial content.
6. **Server-side enforcement:** every API operation and every record lookup is checked.
7. **Time-bounded access:** assignments can have effective start/end dates and be revoked.
8. **Auditable administration:** role, permission, scope and sensitive-access changes are logged.
9. **Relationship verification:** parent access depends on a current verified student–guardian relationship.
10. **Feature gating:** hostel permissions cannot activate hostel operations while the feature is disabled.
11. **No self-escalation:** users cannot grant themselves permissions except through a separately approved, audited emergency process.
12. **Field minimization:** a permission to read a resource does not automatically authorize every field.

## 3. Permission action vocabulary

| Action | Key suffix | Meaning |
|---|---|---|
| Create | `.create` | Create a new record |
| Read | `.read` | Read permitted records/fields |
| Update | `.update` | Change permitted fields |
| Archive/deactivate | `.archive` / `.deactivate` | End active use without destructive deletion |
| Delete | `.delete` | Physical deletion only where explicitly permitted |
| Approve | `.approve` | Approve a workflow or request |
| Reject | `.reject` | Reject a workflow or request |
| Publish | `.publish` | Publish an approved result/content item |
| Export | `.export` | Export scoped records |
| Assign | `.assign` | Assign a user/resource |
| Configure | `.configure` | Change module configuration |
| Manage | `.manage` | Domain-specific administration; does not imply unrestricted access |
| Record | `.record` | Create operational event such as attendance |
| Correct | `.correct` | Request or perform correction under workflow |
| Reconcile | `.reconcile` | Reconcile external or financial state |

Avoid generic `*` permissions for sensitive domains.

## 4. Scope vocabulary

| Scope | Meaning | Example |
|---|---|---|
| `INSTITUTION` | Approved institution-wide operational scope | School-wide academic calendar |
| `DEPARTMENT` | Assigned department only | Science department |
| `GRADE` | Assigned grade level(s) | Grades 6–8 |
| `SECTION` | Assigned class section(s) | Grade 7-A |
| `SUBJECT_ASSIGNMENT` | Assigned subject/section | Mathematics in 7-A |
| `OWN_RECORD` | User's own record | Staff leave request |
| `VERIFIED_CHILD` | Child linked through active verified guardian relationship | Parent sees child's attendance |
| `ADMISSION_CASE` | Assigned admission application/case | Admission officer |
| `FINANCE_SCOPE` | Approved fee/accounting functions and records | Accountant |
| `HOSTEL_FACILITY` | Assigned hostel building/facility and category | Boys hostel warden |
| `WELFARE_CASE` | Specifically assigned case | Counsellor |
| `HR_SCOPE` | Approved employee/HR records | HR manager |
| `LIBRARY_SCOPE` | Library operations | Librarian |
| `TRANSPORT_SCOPE` | Assigned routes/vehicles/students | Transport manager |
| `VISITOR_SCOPE` | Reception/visitor records | Receptionist |
| `AUDIT_SCOPE` | Approved audit datasets/time windows | Read-only auditor |
| `PLATFORM_SCOPE` | Platform configuration only, not automatic business-record access | Technical platform admin |

A scope is evaluated against the target record, not accepted as an arbitrary client-supplied value.

## 5. Role catalogue status

### 5.1 Initial roles from supplied institutional JSON

These 14 role codes are source-defined:
`SUPER_ADMIN`, `SCHOOL_ADMIN`, `CORRESPONDENT`, `PRINCIPAL`, `VICE_PRINCIPAL`, `HEAD_OF_DEPARTMENT`, `ACCOUNTANT`, `ADMISSION_OFFICER`, `TEACHER`, `CLASS_TEACHER`, `LIBRARIAN`, `TRANSPORT_MANAGER`, `PARENT`, `STUDENT`.

### 5.2 Proposed additional role templates

The following are proposed templates and require school approval before assignment:
`EXAMINATION_CONTROLLER`, `HR_MANAGER`, `PAYROLL_OFFICER`, `HOSTEL_WARDEN`, `HOSTEL_SUPERVISOR`, `SCHOOL_NURSE`, `COUNSELLOR`, `SPORTS_COORDINATOR`, `ACTIVITY_COORDINATOR`, `FACILITY_MANAGER`, `INVENTORY_MANAGER`, `FRONT_OFFICE_STAFF`, `RECEPTIONIST`, `PARENT_SUPPORT`, `IT_SUPPORT`, `READ_ONLY_AUDITOR`.

A role template is not proof that the school employs or appoints someone to that position.

## 6. High-level role-to-domain matrix

Legend:
- `M` = may manage domain within assigned scope and granular permissions.
- `A` = may administer/approve selected workflows, not blanket access.
- `R` = read permitted records only.
- `O` = own/verified-child records only.
- `—` = no default access.
- `C` = conditional; inactive until feature approval.
- `*` = access still subject to explicit permission, record scope and field restrictions.

| Role | Institution / Platform | Admissions | Students | Academics | Attendance | Exams | Finance | HR / Payroll | Transport | Library | Welfare / Medical | Hostel | Operations | Audit |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SUPER_ADMIN | M* | —* | —* | —* | —* | —* | —* | —* | —* | —* | —* | C* | M* | R* |
| SCHOOL_ADMIN | M* | A* | M* | M* | M* | A* | R* | R* | M* | M* | —* | C* | M* | R* |
| CORRESPONDENT | R/A* | R* | R* | R* | R* | R* | R* | R* | R* | R* | — | C* | R* | R* |
| PRINCIPAL | A* | A* | M* | M* | A* | A* | R* | R* | R* | R* | restricted* | C* | R* | R* |
| VICE_PRINCIPAL | delegated* | A* | M* | M* | M* | A* | — | — | R* | R* | restricted* | C* | R* | R* |
| HEAD_OF_DEPARTMENT | — | — | R* | M* | R* | R* | — | — | — | — | — | — | — | — |
| ACCOUNTANT | — | fee-only* | fee-only* | — | — | — | M* | payroll only if separately assigned | — | — | — | C fee-only* | — | finance audit* |
| ADMISSION_OFFICER | — | M* | limited* | — | — | — | application fees* | — | — | — | — | — | — | admission audit* |
| TEACHER | — | — | R* | R* | record* | enter assigned* | — | own leave only | limited* | assigned* | — | — | — | — |
| CLASS_TEACHER | — | — | R/M* | R* | record/correct request* | assigned* | — | own leave only | limited* | assigned* | — | — | — | — |
| LIBRARIAN | — | — | minimal* | — | — | — | library fines only if assigned | — | — | M* | — | — | — | library audit* |
| TRANSPORT_MANAGER | — | — | transport fields* | — | transport events* | — | transport billing read* | — | M* | — | — | — | vehicle/facility* | transport audit* |
| PARENT | — | own application | O | O | O | published O | O | — | O | O | policy-dependent O | C/O | — | — |
| STUDENT | — | — | O | O | O | published O | limited O | — | O | O | policy-dependent O | C/O | — | — |
| EXAMINATION_CONTROLLER | — | — | roster fields* | assigned* | — | M/A* | — | — | — | — | — | — | — | exam audit* |
| HR_MANAGER | — | — | minimal staff-related only | — | staff attendance* | — | payroll coordination* | M* | — | — | — | — | — | HR audit* |
| PAYROLL_OFFICER | — | — | — | — | staff attendance summary* | — | payroll M* | payroll M* | — | — | — | — | — | payroll audit* |
| HOSTEL_WARDEN | — | — | assigned residents* | — | hostel attendance* | — | hostel fee read only if assigned | own HR only | — | emergency minimum* | C/M* | visitor/meal/room scope* | hostel audit* |
| HOSTEL_SUPERVISOR | — | — | assigned residents* | — | hostel attendance* | — | — | own HR only | — | emergency minimum* | C/M* | facility scope* | hostel audit* |
| SCHOOL_NURSE | — | — | medical minimum* | — | — | — | — | — | — | — | M* | medical room* | restricted audit* |
| COUNSELLOR | — | — | assigned case only* | — | — | — | — | — | — | — | — | — | — | restricted audit* |
| SPORTS_COORDINATOR | — | — | assigned participants* | activity scope* | activity scope* | — | activity budget read* | — | — | — | — | — | sports assets* | — |
| ACTIVITY_COORDINATOR | — | — | assigned participants* | activity scope* | activity scope* | — | activity budget read* | — | — | — | — | — | activity assets* | — |
| FACILITY_MANAGER | — | — | — | — | — | — | facility purchasing only if assigned | — | — | — | — | — | M* | facility audit* |
| INVENTORY_MANAGER | — | — | — | — | — | — | purchasing scope* | — | — | — | — | — | M* | inventory audit* |
| FRONT_OFFICE_STAFF | — | enquiry only* | directory minimum* | — | — | — | receipt lookup only if assigned | — | — | — | — | — | visitor scope* | — |
| RECEPTIONIST | — | enquiry only* | directory minimum* | — | — | — | — | — | — | — | — | — | visitor M* | visitor audit* |
| PARENT_SUPPORT | — | assigned enquiries* | minimum relationship support* | — | — | — | payment status support only* | — | — | — | — | — | — | support audit* |
| IT_SUPPORT | platform technical* | — | — | — | — | — | — | — | — | — | — | — | technical logs* | technical audit* |
| READ_ONLY_AUDITOR | — | R* | R* | R* | R* | R* | R* | R* | R* | R* | only explicitly approved* | C/R* | R* | R* |

**Important:** This matrix is a role-template starting point, not an automatic grant list. Every `M`, `A`, `R`, `O` or `C` entry must be decomposed into specific permission keys, approved record scopes and field-level policies. Blank/`—` means no default permission.

## 7. Action-level matrix by role family

| Capability | Leadership | HOD | Teacher | Accountant | Admission Officer | HR/Payroll | Parent | Student | Warden | Auditor |
|---|---|---|---|---|---|---|---|---|---|---|
| Read school dashboard | Approved | Department | Assigned | Finance | Admissions | HR | Child-safe | Own | Facility | Approved |
| Create student | Approve/authorized workflow | — | — | — | conversion only if authorized | — | — | — | — | — |
| Read student profile | School scope* | Department scope* | Assigned class* | Finance fields only* | Application scope* | — | Verified child* | Own* | Assigned residents* | Approved scope* |
| Update student profile | Authorized fields* | — | Limited assigned fields* | — | application fields* | — | own contact/request only* | own permitted fields* | — | — |
| Record attendance | Oversight | Review | Assigned class | — | — | Staff attendance only if assigned | — | — | Hostel attendance if enabled | — |
| Correct attendance | Approve | Review/approve delegated | Request/limited | — | — | own staff request | — | — | Hostel correction if enabled | — |
| Enter marks | Approve workflow | Department scope | Assigned subject | — | — | — | — | — | — | — |
| Publish results | Approve if delegated | — | — | — | — | — | — | — | — | — |
| Create invoice | Oversight only | — | — | Authorized | Application fee workflow only | — | — | — | — | — |
| Collect/reconcile payment | Oversight read | — | — | Authorized | Application fee only if assigned | — | initiate own child payment | own permitted payment | — | — |
| Approve refund | Separate approver | — | — | Only if separation-of-duties policy permits | — | — | request only | request only | — | review only |
| Read payroll | Explicitly approved minimum | — | own payslip only if enabled | — | — | HR/Payroll scope | — | — | — | explicitly approved |
| Read welfare case | Specifically authorized | — | assigned case only if appointed | — | — | — | policy-dependent | policy-dependent | emergency minimum if authorized | approved audit scope only |
| Export records | Explicitly approved | Department | assigned class and purpose | finance | admissions | HR | own child where allowed | own data where allowed | assigned facility | audit scope |

## 8. Sensitive domain restrictions

### 8.1 Student and guardian data
- Parent access requires an active, school-verified relationship.
- Relationship verification is separate from identity/account verification.
- Multiple guardians per student and multiple children per guardian are supported.
- Legal guardian status, primary contact, consent and pickup authorization are separate attributes.
- Revocation/dispute must immediately affect subsequent authorization decisions.
- Do not disclose one guardian's private contact or legal documents to another guardian by default.

### 8.2 Medical and welfare
- Separate `medical.records.*` and `welfare.cases.*` permissions.
- Access must be case-, purpose- and role-scoped.
- School leadership does not automatically receive unrestricted case notes.
- Parent/student access is policy-dependent and requires school/legal review.
- Every read, export, update and disclosure of restricted records must be audited.

### 8.3 Finance
- Separate payment initiation, reconciliation, allocation, refund request and refund approval.
- Do not let the same actor approve their own high-risk refund unless a formally approved exception exists.
- Finance access does not grant HR payroll or welfare access.
- Refundable deposits are separate from earned fee revenue.

### 8.4 Hostel
- Hostel feature remains disabled until institutional approval.
- `HOSTEL_WARDEN` and `HOSTEL_SUPERVISOR` require a specific `HOSTEL_FACILITY` assignment.
- Boys' and girls' facilities are independent scopes.
- No cross-facility access by default.
- Warden medical visibility is emergency-minimum and policy-controlled.
- Hostel permission grants do not bypass parent consent or outpass workflow.

## 9. Permission assignment rules

- Roles are assigned to users with effective dates and a scope.
- A user may hold multiple roles; permissions are combined only after scope and conflict checks.
- Role assignments cannot be self-approved.
- A user cannot assign a permission they do not have authority to delegate.
- Delegation must be time-bound, scope-limited, revocable and audited.
- Expired or revoked assignments must not authorize requests.
- Custom roles can be created only from approved permission catalog entries.
- System roles and high-risk permissions require privileged approval.
- Avoid role explosion: use scoped assignments and permission bundles rather than creating a separate role for every class or person.

## 10. Separation of duties

At minimum, consider separate actors for:
- creating a user and approving their privileged role assignment;
- entering marks and approving/publishing final results;
- initiating and approving refunds;
- creating/modifying fee configuration and approving its effective version;
- requesting and approving attendance/mark corrections;
- initiating a data export and approving restricted bulk export;
- changing feature flags and approving activation of conditional modules.

Final thresholds and exceptions require school approval.

## 11. Backend enforcement requirements

Every protected API request must:
1. authenticate the user;
2. verify account and session status;
3. resolve effective role assignments;
4. resolve permissions for the action;
5. resolve trusted resource scope from server-side data;
6. verify relationship/assignment/feature state;
7. enforce field-level allowlists;
8. execute the domain operation transactionally where required;
9. write audit events for sensitive actions;
10. return only the authorized response projection.

Do not trust client-supplied `scopeId`, `studentId`, `guardianId`, `sectionId`, `hostelType`, or role claims without database-backed verification.

## 12. Acceptance criteria

- Backend denies access when no explicit permission and valid scope exist.
- Parent cannot access a student without a verified active relationship.
- Guardian revocation removes future access.
- Teacher cannot read or modify unassigned classes.
- HOD cannot cross department scope without an explicit assignment.
- Accountant cannot read welfare/medical notes.
- Warden cannot access unassigned hostel facility or the other facility.
- Hostel endpoints remain unavailable while disabled.
- Sensitive exports require explicit permission and are audited.
- Role changes and permission changes are auditable.
- Users cannot grant themselves permissions.
- High-risk workflows enforce separation of duties.
- Custom roles can only contain approved permissions.
- Authorization is tested with both allowed and denied cases.

## 13. Open decisions

| ID | Decision | Owner |
|---|---|---|
| RBAC-OD-01 | Approve additional role templates and actual job appointments | School leadership |
| RBAC-OD-02 | Final role-permission grants | Product + school |
| RBAC-OD-03 | Scope assignments for each staff role | Department heads |
| RBAC-OD-04 | Parent/student visibility policy by grade/stage | School leadership |
| RBAC-OD-05 | Welfare/medical authorized roles and disclosure policy | School leadership |
| RBAC-OD-06 | Refund and fee-plan separation-of-duties thresholds | Finance |
| RBAC-OD-07 | Hostel activation and gender/facility assignment | School leadership |
| RBAC-OD-08 | Auditor data scope and retention | Governance |
| RBAC-OD-09 | Emergency/break-glass access approval process | Security + school |
| RBAC-OD-10 | Permission review cadence | School administration |

## 14. Review and approval

| Reviewer | Name | Decision | Date |
|---|---|---|---|
| Product owner | Pending | Pending | Pending |
| School leadership | Pending | Pending | Pending |
| Academic representative | Pending | Pending | Pending |
| Finance representative | Pending | Pending | Pending |
| HR representative | Pending | Pending | Pending |
| Security/technical lead | Pending | Pending | Pending |

**Status remains Draft until formally reviewed and approved.**
