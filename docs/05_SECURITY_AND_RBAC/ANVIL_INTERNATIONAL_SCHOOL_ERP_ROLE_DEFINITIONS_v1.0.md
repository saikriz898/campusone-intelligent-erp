# ANVIL International School ERP
# Role Definitions and Responsibility Boundaries

**Version:** 1.0  
**Status:** Draft for review — not approved  
**Scope:** Initial single-school deployment

> The first 14 role codes below are defined in the supplied institutional JSON and SRS. All additional roles are proposed templates. A role template must not be interpreted as confirmation that a corresponding employee or appointment exists.

## 1. Role design principles

- Roles describe job responsibilities; permissions describe allowed actions.
- A role does not grant unrestricted access to all records in its module.
- Every assignment must include a scope and effective dates.
- Users may hold multiple roles where duties justify it.
- High-risk duties should be separated between requestor and approver.
- Custom roles should be built from the approved permission catalog.
- Role assignment, changes and revocation must be audited.
- No user can grant themselves permissions through ordinary workflows.

## 2. Source-defined role templates

### 2.1 `SUPER_ADMIN`
**Status:** Source-defined role code.  
**Purpose:** Platform-level administration and technical support.  
**May be granted:** platform configuration, integration health, account lifecycle administration and approved system operations.  
**Must not automatically receive:** unrestricted student welfare, medical, payroll, finance or private document access.  
**Scope:** `PLATFORM_SCOPE`, plus separately approved operational scopes.  
**Controls:** privileged MFA recommended; all privileged changes audited; no self-escalation.

### 2.2 `SCHOOL_ADMIN`
**Status:** Source-defined role code.  
**Purpose:** School-wide administrative operations.  
**May be granted:** authorized user administration, institutional configuration, operational workflows and school-level reporting.  
**Must not automatically receive:** unrestricted welfare/medical case notes or payroll details.  
**Scope:** institution-wide only for approved administrative resources; otherwise domain-specific.

### 2.3 `CORRESPONDENT`
**Status:** Source-defined role code.  
**Purpose:** Institutional oversight and management review.  
**May be granted:** approved dashboards, institutional reports, selected policy/configuration review and oversight approvals.  
**Must not automatically receive:** routine access to private student case notes, medical records or payroll details.  
**Scope:** approved management dashboards and reports.

### 2.4 `PRINCIPAL`
**Status:** Source-defined role code.  
**Purpose:** Academic and school leadership.  
**May be granted:** academic oversight, student lifecycle approvals, attendance/result oversight, school-level academic reports and approved student administration.  
**Must not automatically receive:** every sensitive welfare/medical record; access must be purpose- and case-scoped.  
**Scope:** institution-wide or delegated academic scope as approved.

### 2.5 `VICE_PRINCIPAL`
**Status:** Source-defined role code.  
**Purpose:** Delegated academic and operational coordination.  
**May be granted:** assigned academic/operational approvals, class/section oversight and delegated workflows.  
**Must not automatically receive:** finance, payroll or sensitive welfare access.  
**Scope:** explicit delegation from school leadership, with effective dates.

### 2.6 `HEAD_OF_DEPARTMENT`
**Status:** Source-defined role code.  
**Purpose:** Department-level academic oversight.  
**May be granted:** department subject/teacher coordination, assigned department reports and department-level academic review.  
**Must not automatically receive:** unrelated department or school-wide sensitive records.  
**Scope:** assigned department and relevant grades/sections.

### 2.7 `ACCOUNTANT`
**Status:** Source-defined role code.  
**Purpose:** Fees and finance operations.  
**May be granted:** fee configuration tasks as assigned, invoices, payment reconciliation, receipts, allocations and finance reports.  
**Must not automatically receive:** welfare/medical records, full HR files or payroll unless separately assigned.  
**Scope:** `FINANCE_SCOPE`; student profile fields limited to billing identity.

### 2.8 `ADMISSION_OFFICER`
**Status:** Source-defined role code.  
**Purpose:** Admission application processing.  
**May be granted:** application review, document verification, applicant communication and authorized admission decisions.  
**Must not automatically receive:** full student academic history before admission or finance administration outside admission-related fees.  
**Scope:** assigned admission cases and academic-year intake.

### 2.9 `TEACHER`
**Status:** Source-defined role code.  
**Purpose:** Teaching and assigned class/subject operations.  
**May be granted:** assigned class rosters, relevant student learning fields, attendance recording, assigned subject marks and class communications.  
**Must not automatically receive:** unrelated classes, finance, payroll, medical or welfare case notes.  
**Scope:** `SECTION` and `SUBJECT_ASSIGNMENT`.

### 2.10 `CLASS_TEACHER`
**Status:** Source-defined role code.  
**Purpose:** Additional coordination for an assigned class.  
**May be granted:** class-level attendance review, authorized student coordination, guardian communication and class reports.  
**Must not automatically receive:** other sections or sensitive records without separate authorization.  
**Scope:** one or more explicitly assigned sections.

### 2.11 `LIBRARIAN`
**Status:** Source-defined role code.  
**Purpose:** Library catalogue and circulation operations.  
**May be granted:** catalogue management, physical copy inventory, loans, returns, reservations and approved library reports.  
**Must not automatically receive:** broad student profile data; only minimal member identity needed for circulation.  
**Scope:** `LIBRARY_SCOPE`.

### 2.12 `TRANSPORT_MANAGER`
**Status:** Source-defined role code.  
**Purpose:** Transport route, vehicle and assignment operations.  
**May be granted:** route/stop/vehicle/driver management and authorized student transport assignment data.  
**Must not automatically receive:** academic, finance or welfare records.  
**Scope:** `TRANSPORT_SCOPE`.

### 2.13 `PARENT`
**Status:** Source-defined role code.  
**Purpose:** Access permitted information and requests for verified linked children.  
**May be granted:** child-specific attendance, published results, announcements, fee balances/payments, transport information and permitted requests.  
**Must not automatically receive:** another child's records, private records belonging to another guardian, internal staff notes, unrestricted medical/welfare case notes.  
**Scope:** `VERIFIED_CHILD` for each active verified relationship.

### 2.14 `STUDENT`
**Status:** Source-defined role code.  
**Purpose:** Access own learning and school information.  
**May be granted:** own timetable, permitted attendance, published results, library loans, announcements and age/stage-appropriate functions.  
**Must not receive:** another student's records, admin functions or unrestricted sensitive records.  
**Scope:** `OWN_RECORD`.

## 3. Proposed additional role templates

### 3.1 `EXAMINATION_CONTROLLER`
Owns examination setup, assessment configuration, mark-entry coordination, moderation and result workflow administration. Result publication should require designated approval. Scope: examinations, assigned academic year and approved grades.

### 3.2 `HR_MANAGER`
Manages employee lifecycle, employment documents, department assignments, leave and HR reports. Payroll access is restricted to explicitly granted fields/workflows. Scope: `HR_SCOPE`.

### 3.3 `PAYROLL_OFFICER`
Processes payroll runs and approved payroll adjustments. Does not automatically manage general HR records or student finance. Scope: payroll periods and authorized employee payroll records.

### 3.4 `HOSTEL_WARDEN`
Manages residents, hostel attendance, room/bed occupancy, leave/outpass and visitor operations for the assigned facility only. The role is inactive until hostel approval and feature enablement. Boys/girls facility segregation is mandatory.

### 3.5 `HOSTEL_SUPERVISOR`
Supports hostel operations under an assigned facility and delegated duties. Cannot approve their own high-risk exceptions unless policy permits. Conditional and disabled by default.

### 3.6 `SCHOOL_NURSE`
Records and accesses minimum necessary medical support information and emergency events. No general access to academic, finance or welfare case notes unless separately authorized.

### 3.7 `COUNSELLOR`
Accesses assigned student welfare/counselling cases and notes only. Case assignment and purpose limitation are mandatory. No broad student record access.

### 3.8 `SPORTS_COORDINATOR`
Manages approved sports activities, participation lists, schedules and relevant equipment. Access to student information is limited to activity administration and safety needs.

### 3.9 `ACTIVITY_COORDINATOR`
Manages clubs, events and extracurricular participation. Access is limited to assigned activities, rosters and approved communications.

### 3.10 `FACILITY_MANAGER`
Manages campus spaces, maintenance requests, work orders and facility assets. No default access to student profiles or sensitive records.

### 3.11 `INVENTORY_MANAGER`
Manages inventory catalogue, stock movements, reorder levels and approved purchasing records. Finance approval remains separate where required.

### 3.12 `FRONT_OFFICE_STAFF`
Handles reception workflow, enquiries, approved directory lookups and front-office requests. Access to student/guardian data is minimal and purpose-limited.

### 3.13 `RECEPTIONIST`
Registers visitors, check-in/check-out, host notifications and visitor badges. Does not receive unrestricted access to student or staff directories.

### 3.14 `PARENT_SUPPORT`
Handles parent account support and relationship-verification workflow assistance. Must not independently verify a relationship if the policy requires a separate verifier. Cannot access child records beyond minimum support metadata.

### 3.15 `IT_SUPPORT`
Provides technical troubleshooting for accounts, devices, integrations and service health. Must use impersonation only if explicitly approved, time-limited, user-visible where feasible and fully audited. No routine access to sensitive business records.

### 3.16 `READ_ONLY_AUDITOR`
Reviews only approved datasets, periods and evidence. No create/update/delete/approve/publish permissions. Sensitive data access must be explicitly approved and minimized.

## 4. Role combinations and conflicts

Possible combinations require approval and conflict review. Examples:
- Teacher + Class Teacher: allowed for the same assigned section.
- Teacher + HOD: allowed for assigned teaching and department scope.
- Accountant + Refund Approver: avoid for the same transaction; separate approval preferred.
- Marks Enterer + Result Publisher: separate where practical.
- User Provisioner + Privileged Role Approver: separate where practical.
- Warden + School Nurse: only if actual duties justify it; medical access remains independently permissioned.

## 5. Role lifecycle

1. Role template is approved.
2. User identity is verified.
3. Authorized administrator creates an assignment.
4. Assignment receives explicit scope and effective dates.
5. User is notified of assigned duties.
6. Access is reviewed periodically and on job change.
7. Assignment is suspended/revoked when duties end.
8. Audit history is retained according to approved policy.

## 6. Review questions

- Which proposed roles actually exist at the school?
- Which leadership roles may approve which workflows?
- Which staff members are assigned to which departments/classes?
- Which roles may see student medical or welfare records?
- Who may approve refunds and fee plan changes?
- Who will administer the boys' and girls' hostels if they become operational?
- What audit datasets may an external/internal auditor access?

## 7. Approval

| Role | Name | Decision | Date |
|---|---|---|---|
| School leadership | Pending | Pending | Pending |
| Administration | Pending | Pending | Pending |
| Academic leadership | Pending | Pending | Pending |
| Finance/HR | Pending | Pending | Pending |
| Technical/security | Pending | Pending | Pending |
