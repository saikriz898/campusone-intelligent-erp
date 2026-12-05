# CampusOne — Complete Application Page Inventory
## UI/UX FloorPlan Planning Document

| Field | Value |
|---|---|
| Product | CampusOne — Intelligent School ERP |
| Demonstration institution | ANVIL International School |
| Document | Complete Application Page Inventory |
| Version | 1.0 |
| Prepared | 05 December 2026 |
| Status | **Planning draft — review and approval required** |
| Primary use | Sitemap, page-level UX planning, Google Stitch screen generation, and design handoff |

---

## 1. Purpose

This document defines the proposed page and screen inventory for the CampusOne application, using the ANVIL International School ERP PRD v1.0, SRS v1.0, and project baseline as its requirements basis.

It is intended to support:

1. A complete application sitemap and navigation plan.
2. Screen-by-screen planning before visual design.
3. Role-aware navigation and access planning.
4. Google Stitch screen and prototype generation.
5. UI/UX review, approval, and subsequent engineering handoff.

This is a **page inventory and design-planning artifact**, not a claim that every listed screen is already implemented or approved.

## 2. Source and interpretation rules

### 2.1 Source hierarchy

Use the following source hierarchy when a design decision is disputed:

1. Approved and signed product requirements, when available.
2. ANVIL ERP PRD v1.0 (currently a review baseline; approval pending).
3. ANVIL ERP SRS v1.0 (currently a draft; approval pending).
4. ANVIL project baseline and institutional configuration.
5. This page inventory, which decomposes source modules into proposed screens.

### 2.2 Labels used in this document

| Label | Meaning |
|---|---|
| **PRD scope** | The module or page group is explicitly named in the PRD. |
| **SRS requirement** | The capability is supported by the SRS functional or interface requirements. |
| **Derived screen** | A practical screen breakdown proposed to make a source module usable. It is not necessarily a separately named PRD page. |
| **Conditional** | Design and navigation may be prepared, but the capability must remain disabled until the stated condition is approved. |
| **Optional** | A later or optional capability; do not treat it as MVP scope. |
| **Pending confirmation** | Requires a school owner, policy owner, or product owner decision. |

### 2.3 Important institutional constraints

- The current institutional configuration is **Day School** and `hostelAvailable = false`.
- Hostel capability is conditional. Do not activate hostel navigation, publish hostel claims, or create live hostel workflows until school management verifies facilities, staffing, safeguarding arrangements, policies, and fee schedules.
- Admissions are currently configured as **CLOSED** with `applicationsEnabled = false`. Public application submission must remain disabled while this configuration remains in force.
- ANVIL contact, leadership, fee, facility, and other configuration values may be demo values. Verify before publication or production use.
- CBSE affiliation/recognition claims and compliance identifiers must not be presented as verified unless evidence is supplied and approved.
- Internal ERP accounts are provisioned through authorized workflows. Do not add public self-registration for staff/internal accounts.
- Parent/guardian access must be restricted to verified linked students and approved record scope.
- Student access must be age-/grade-aware and limited to approved information.
- AI Intelligence is optional. It must not make autonomous admission, fee, leave, discipline, examination, or student-risk decisions.
- The PRD and SRS are not yet approved implementation baselines. This inventory must pass stakeholder review before it becomes binding.

---

## 3. Application information architecture

```text
CampusOne
|
+-- A. Public Website
|   +-- Home
|   +-- About
|   +-- Academics
|   +-- Admissions
|   +-- Hostel (conditional / hidden by default)
|   +-- Campus & Facilities
|   +-- Clubs & Activities
|   +-- Gallery
|   +-- News & Events
|   +-- Leadership
|   +-- Contact
|   +-- Legal / Privacy
|   +-- Login
|
+-- B. Authentication & Account Access
|   +-- Login
|   +-- Forgot / Reset Password
|   +-- Account Verification
|   +-- Invitation Acceptance
|   +-- Session Management
|   +-- Access Denied / Account Suspended
|
+-- C. Protected School Workspace
|   +-- Role-specific Dashboard
|   +-- Administration
|   +-- Academics
|   +-- Students
|   +-- Parents & Guardians
|   +-- Teachers & Staff
|   +-- Admissions
|   +-- Attendance
|   +-- Timetable & Learning
|   +-- Examinations
|   +-- Fees & Accounts
|   +-- Transport
|   +-- Library
|   +-- HR & Payroll
|   +-- Communication
|   +-- Student Safety & Welfare
|   +-- Inventory
|   +-- Campus & Facilities
|   +-- Reception & Visitors
|   +-- Alumni
|   +-- Reports & Analytics
|   +-- Hostel (conditional / disabled)
|
+-- D. System Management
|   +-- Users
|   +-- Roles & Permissions
|   +-- Audit & Security
|   +-- Import / Export
|   +-- Backup / Restore
|   +-- Integrations / Jobs
|   +-- System Health / Errors
|
+-- E. Application Settings
    +-- General / Branding
    +-- Academic / Admissions / Fees
    +-- Transport / Hostel
    +-- Communication / Website / AI
    +-- Security / Preferences
    +-- IDs / Guardian Authorization
    +-- Promotion / Attendance / Approvals
    +-- Privacy / Consent / Retention
```

The public website, protected ERP, system management, and settings should be treated as distinct navigation contexts. A user's role and record scope determine which protected pages and records they can access.

---

## 4. Page ID and route conventions

The IDs and routes below are **proposed design conventions**, not routes prescribed by the PRD or SRS. They may be adjusted during frontend architecture planning, but IDs should remain stable once design review begins.

| Convention | Meaning | Example |
|---|---|---|
| `PUB-###` | Public website page | `PUB-001` |
| `AUTH-###` | Authentication/account page | `AUTH-001` |
| `APP-###` | Shared protected application page | `APP-001` |
| `ADM-###` | Administration page | `ADM-001` |
| `ACD-###` | Academics page | `ACD-001` |
| `STU-###` | Student page | `STU-001` |
| `PAR-###` | Parent/guardian page | `PAR-001` |
| `STF-###` | Teacher/staff page | `STF-001` |
| `ENR-###` | Admissions page | `ENR-001` |
| `ATT-###` | Attendance page | `ATT-001` |
| `LRN-###` | Timetable/learning page | `LRN-001` |
| `EXM-###` | Examination page | `EXM-001` |
| `FIN-###` | Finance page | `FIN-001` |
| `TRN-###` | Transport page | `TRN-001` |
| `LIB-###` | Library page | `LIB-001` |
| `HR-###` | HR/payroll page | `HR-001` |
| `COM-###` | Communication page | `COM-001` |
| `WEL-###` | Student safety/welfare page | `WEL-001` |
| `INV-###` | Inventory page | `INV-001` |
| `FAC-###` | Campus/facilities page | `FAC-001` |
| `REC-###` | Reception/visitor page | `REC-001` |
| `ALU-###` | Alumni page | `ALU-001` |
| `RPT-###` | Reports/analytics page | `RPT-001` |
| `HOS-###` | Hostel page | `HOS-001` |
| `SYS-###` | System management page | `SYS-001` |
| `SET-###` | Settings page | `SET-001` |

Suggested route shape:

- Public: `/`, `/about`, `/academics`, `/admissions`
- Authentication: `/login`, `/forgot-password`, `/reset-password`
- Protected workspace: `/app/dashboard`, `/app/students`, `/app/attendance`
- System management: `/app/system/users`, `/app/system/audit-logs`
- Settings: `/app/settings/general`

Routes are suggestions only. Enforce authorization on the server/API and at the record level; hiding a menu item is not sufficient security.

---

# 5. Public Website Page Inventory

The PRD explicitly names the core public website sections. The legal pages, individual content detail pages, and CMS editing surfaces below are supporting/derived screens.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| PUB-001 | Home | `/` | PRD scope | Institutional introduction, approved hero media, key sections and calls to action. |
| PUB-002 | About Us | `/about` | PRD scope | School overview and approved institutional history. |
| PUB-003 | Academics | `/academics` | PRD scope | Approved curriculum and academic information; avoid unverified affiliation claims. |
| PUB-004 | Admissions | `/admissions` | PRD scope | Show current admission state. With admissions closed, do not expose an active application submission flow. |
| PUB-005 | Hostel Information | `/hostel` | Conditional | Hidden by default or show only an approved informational state until availability is verified. |
| PUB-006 | Campus & Facilities | `/campus-facilities` | PRD scope | Publish only verified facilities and approved descriptions. |
| PUB-007 | Clubs & Activities | `/clubs-activities` | PRD scope | Approved clubs, activities, and participation information. |
| PUB-008 | Gallery | `/gallery` | PRD scope | Approved images/media, captions, consent and privacy checks. |
| PUB-009 | News & Events | `/news-events` | PRD scope | Published news, events and notices. |
| PUB-010 | Leadership | `/leadership` | PRD scope | Verified leadership profiles and approved portraits. |
| PUB-011 | Contact Us | `/contact` | PRD scope | Approved contact details and accessible enquiry form. |
| PUB-012 | Login entry | `/login` | PRD scope | Link to provisioned-account login. |
| PUB-013 | News / Event Detail | `/news-events/[slug]` | Derived screen | Individual published item. |
| PUB-014 | Gallery Album Detail | `/gallery/[album]` | Derived screen | Album view with accessible captions/alt text. |
| PUB-015 | Facility Detail | `/campus-facilities/[slug]` | Derived screen | Only if the content structure requires individual facility pages. |
| PUB-016 | Club / Activity Detail | `/clubs-activities/[slug]` | Derived screen | Only for approved content requiring a detail page. |
| PUB-017 | Privacy Policy | `/privacy` | SRS requirement | Publish approved privacy notice. |
| PUB-018 | Terms & Conditions | `/terms` | Derived / pending | Publish only after legal/owner review. |
| PUB-019 | Accessibility Statement | `/accessibility` | Proposed | Optional public statement; confirm owner and content. |
| PUB-020 | Public Not Found | `/404` | UX support | Branded not-found state. |
| PUB-021 | Public Error | `/error` | UX support | Friendly error and recovery path. |

### Public website shared components

- Header and primary navigation.
- Mobile navigation drawer.
- Footer and contact block.
- Breadcrumbs where useful.
- Page hero/banner.
- News/event cards.
- Gallery media viewer.
- Enquiry form with validation, spam protection and consent notice.
- Admission-state banner.
- Cookie/privacy notice only if required by the approved privacy implementation.
- Loading, empty, validation, success and error states.

---

# 6. Authentication and Account Access

The PRD explicitly identifies the authentication page group. Some individual pages below are derived to make the required account states and flows understandable.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| AUTH-001 | Login | `/login` | PRD scope | Secure login for provisioned accounts. |
| AUTH-002 | Forgot Password | `/forgot-password` | PRD scope | Response must not reveal whether an account exists. |
| AUTH-003 | Reset Password | `/reset-password` | PRD scope | Expiring, single-use reset token. |
| AUTH-004 | Account Verification | `/verify-account` | PRD scope | Verification where required. |
| AUTH-005 | Invitation Acceptance | `/accept-invitation` | SRS/PRD capability | Expiry, resend and revocation rules apply. |
| AUTH-006 | Session Management | `/app/security/sessions` | PRD scope | Authorized view/termination of sessions. |
| AUTH-007 | Sign-out confirmation/state | `/signed-out` | PRD scope | Clear completion and return-to-login action. |
| AUTH-008 | Access Denied | `/access-denied` | PRD scope | Explain lack of permission without exposing protected data. |
| AUTH-009 | Account Suspended | `/account-suspended` | PRD scope | Explain account state and approved support route. |
| AUTH-010 | Account Locked | `/account-locked` | Derived from account state | Show safe recovery guidance; do not expose security internals. |
| AUTH-011 | Verification Pending | `/verification-pending` | Derived | State and resend action where policy permits. |
| AUTH-012 | Session Expired | `/session-expired` | Derived | Preserve safe navigation context where possible; require re-authentication. |
| AUTH-013 | Invitation Expired | `/invitation-expired` | Derived | Explain next step without allowing expired token reuse. |

**Authentication UX requirements**

- No public self-registration for internal ERP accounts.
- Clear validation and generic recovery responses.
- Session expiry and server-side revocation.
- Rate limiting and security-event logging.
- MFA for privileged roles where enabled.
- Never display passwords, reset tokens or secrets in UI/logs.

---

# 7. Shared Protected Application Shell

These screens provide the common workspace experience across authorized roles.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| APP-001 | Role-specific Dashboard | `/app/dashboard` | PRD scope | Dashboard content is permission- and role-aware. |
| APP-002 | My Profile | `/app/profile` | Derived | User's own permitted profile information. |
| APP-003 | My Notifications | `/app/notifications` | Derived from communication needs | Read/unread and delivery state where available. |
| APP-004 | Notification Detail | `/app/notifications/[id]` | Derived | Detail view with audience and linked action if authorized. |
| APP-005 | My Tasks / Pending Actions | `/app/tasks` | Derived from dashboard workflows | Only tasks relevant to the signed-in user's permissions. |
| APP-006 | Global Search | `/app/search` | Proposed | Search only records the user is authorized to discover. |
| APP-007 | Help / Support | `/app/help` | Proposed | Support information; ownership and channels pending. |
| APP-008 | User Preferences | `/app/preferences` | Derived | Personal display/notification preferences where supported. |
| APP-009 | Not Found | `/app/404` | UX support | Protected-app not-found state. |
| APP-010 | Application Error | `/app/error` | UX support | Safe error and retry/support path. |

### Dashboard design rule

The dashboard is not one universal layout. Build a shared dashboard framework with role-specific widgets and data scopes. PRD dashboard widgets include pending tasks, attendance, admissions, collections, events and alerts, with freshness and loading/empty/error states.

---

# 8. Administration

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| ADM-001 | Administration Overview | `/app/administration` | Derived | Summary of permitted administrative operations. |
| ADM-002 | School Profile | `/app/administration/school-profile` | PRD scope | Restrict official identity/compliance changes. |
| ADM-003 | Organizational Structure | `/app/administration/organization` | PRD scope | Departments, designations and organizational hierarchy. |
| ADM-004 | Departments | `/app/administration/departments` | Derived | List/create/edit/archive according to permissions. |
| ADM-005 | Department Detail | `/app/administration/departments/[id]` | Derived | Department information and assigned staff. |
| ADM-006 | Designations | `/app/administration/designations` | Derived | Designation catalogue. |
| ADM-007 | Academic Year Management | `/app/administration/academic-years` | PRD scope | Open/close academic years with controlled workflow. |
| ADM-008 | Academic Year Detail | `/app/administration/academic-years/[id]` | Derived | Dates, status and linked academic structure. |
| ADM-009 | School Calendar | `/app/administration/calendar` | PRD scope | Calendar, holidays, working days and events. |
| ADM-010 | Calendar Event Detail / Form | `/app/administration/calendar/events/[id]` | Derived | Create/edit/review event where permitted. |
| ADM-011 | Templates & Letterheads | `/app/administration/templates` | PRD scope | Approved templates, letterheads and signatories. |
| ADM-012 | Template Editor | `/app/administration/templates/[id]` | Derived | Controlled editing and preview. |
| ADM-013 | Circulars & Internal Announcements | `/app/administration/announcements` | PRD scope | Internal audience and publication controls. |
| ADM-014 | Announcement Composer | `/app/administration/announcements/new` | Derived | Draft, review and publish according to permissions. |
| ADM-015 | Approval Workflow Configuration | `/app/administration/approval-workflows` | PRD scope | Configure approved workflow rules. |

---

# 9. Academics

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| ACD-001 | Academics Overview | `/app/academics` | Derived | Academic operations summary. |
| ACD-002 | Academic Years | `/app/academics/years` | PRD scope | Academic-year records and status. |
| ACD-003 | Classes / Grades | `/app/academics/classes` | PRD scope | Configured grade/class catalogue. |
| ACD-004 | Class Detail | `/app/academics/classes/[id]` | Derived | Sections, class teacher and subject overview. |
| ACD-005 | Sections | `/app/academics/sections` | PRD scope | Section management. |
| ACD-006 | Section Detail | `/app/academics/sections/[id]` | Derived | Roster and permitted section configuration. |
| ACD-007 | Subjects | `/app/academics/subjects` | PRD scope | Subject catalogue. |
| ACD-008 | Subject Detail | `/app/academics/subjects/[id]` | Derived | Subject metadata and allocations. |
| ACD-009 | Class Teacher Allocation | `/app/academics/class-teachers` | Derived | Assignments and effective dates. |
| ACD-010 | Subject Allocation | `/app/academics/subject-allocations` | Derived | Teacher/class/subject mapping. |
| ACD-011 | Academic Calendar | `/app/academics/calendar` | PRD scope | Academic dates and events. |
| ACD-012 | Year Rollover | `/app/academics/year-rollover` | PRD scope | Controlled promotion and year-transition workflow. |
| ACD-013 | Year Rollover Review | `/app/academics/year-rollover/review` | Derived | Preview impact before confirmation. |

---

# 10. Students

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| STU-001 | Student Dashboard | `/app/students` | Derived | Summary of permitted student records and tasks. |
| STU-002 | Student Directory | `/app/students/directory` | PRD scope | Search, filters and pagination. |
| STU-003 | Add Student | `/app/students/new` | Derived from student record creation | Unique identifier and duplicate checks. |
| STU-004 | Student Profile | `/app/students/[studentId]` | Derived | Overview with permission-aware tabs. |
| STU-005 | Personal Information | `/app/students/[studentId]/personal` | Derived | Restricted personal information. |
| STU-006 | Admission & Enrollment Details | `/app/students/[studentId]/enrollment` | Derived | Admission, class, section, academic year and status. |
| STU-007 | Academic History | `/app/students/[studentId]/academic-history` | PRD capability | Preserve historical academic records. |
| STU-008 | Guardian & Family Links | `/app/students/[studentId]/guardians` | PRD capability | Verified guardian relationships and sibling links. |
| STU-009 | Student Documents | `/app/students/[studentId]/documents` | PRD capability | Secure upload, validation, review and access. |
| STU-010 | Attendance History | `/app/students/[studentId]/attendance` | Derived | Authorized attendance records. |
| STU-011 | Examination & Results | `/app/students/[studentId]/results` | Derived | Published/authorized result information. |
| STU-012 | Fee Summary | `/app/students/[studentId]/fees` | Derived | Permission-restricted financial summary. |
| STU-013 | Activities, Houses & Awards | `/app/students/[studentId]/activities` | PRD capability | Houses, clubs, activities and awards. |
| STU-014 | Student ID Card | `/app/students/[studentId]/id-card` | PRD capability | Generate approved ID card. |
| STU-015 | Missing / Expiring Documents | `/app/students/document-status` | PRD capability | Follow-up list. |
| STU-016 | Promotion / Retention | `/app/students/promotion` | PRD capability | Authorized, reviewable student lifecycle action. |
| STU-017 | Transfer / Withdrawal | `/app/students/lifecycle` | PRD capability | Controlled status transition and history. |
| STU-018 | Transfer Certificate | `/app/students/[studentId]/certificates` | PRD capability | Generate approved document. |
| STU-019 | Duplicate Student Review | `/app/students/duplicate-review` | PRD capability | Review possible duplicates; do not auto-merge. |
| STU-020 | Student Import | `/app/students/import` | PRD capability | Preview, validation, error report and confirmation. |
| STU-021 | Student Import Result | `/app/students/import/[jobId]` | Derived | Import outcome and row-level errors. |

---

# 11. Parents & Guardians

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| PAR-001 | Parent / Guardian Dashboard | `/app/guardians` | Derived | Linked children and relevant tasks only. |
| PAR-002 | Guardian Directory | `/app/guardians/directory` | PRD scope | Restricted to authorized staff. |
| PAR-003 | Guardian Profile | `/app/guardians/[guardianId]` | Derived | Identity and verified contact information. |
| PAR-004 | Guardian Verification Queue | `/app/guardians/verification` | PRD capability | Verify relationship and evidence. |
| PAR-005 | Student-Guardian Relationships | `/app/guardians/relationships` | PRD capability | Multiple guardians per student and students per guardian. |
| PAR-006 | Guardian Consent Records | `/app/guardians/consents` | SRS data requirement | Consent state and history; exact forms/policies pending. |
| PAR-007 | Authorized Pickup Persons | `/app/guardians/pickup-authorizations` | PRD capability | Record and verify approved pickup people. |
| PAR-008 | Guardian Communication | `/app/guardians/communications` | Derived | Communication history within scope. |
| PAR-009 | Parent Portal Home | `/portal/parent` | Derived portal entry | Only verified linked students. |
| PAR-010 | Parent Child Overview | `/portal/parent/children/[studentId]` | Derived | Student overview limited to guardian entitlement. |

---

# 12. Teachers & Staff

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| STF-001 | Staff Dashboard | `/app/staff` | Derived | Staff operations overview. |
| STF-002 | Staff Directory | `/app/staff/directory` | PRD scope | Search/filter by permitted organization scope. |
| STF-003 | Add Staff Member | `/app/staff/new` | Derived | Create staff record with duplicate checks. |
| STF-004 | Staff Profile | `/app/staff/[staffId]` | Derived | Permission-aware profile. |
| STF-005 | Employment Details | `/app/staff/[staffId]/employment` | Derived | Confidential employment information. |
| STF-006 | Staff Documents | `/app/staff/[staffId]/documents` | Derived | Secure document access. |
| STF-007 | Staff Attendance | `/app/staff/attendance` | PRD scope | Attendance capture and review. |
| STF-008 | Staff Leave | `/app/staff/leave` | PRD capability | Leave requests and authorized review. |
| STF-009 | Staff Assignments | `/app/staff/assignments` | Derived | Class, subject and operational assignments. |
| STF-010 | Teacher Workspace | `/portal/teacher` | Derived | Teacher-specific landing page and assigned classes. |
| STF-011 | Teacher Class View | `/portal/teacher/classes/[classId]` | Derived | Only assigned class/section records. |

---

# 13. Admissions & Enquiries

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| ENR-001 | Admissions Dashboard | `/app/admissions` | PRD scope | Enquiry/application pipeline and permitted metrics. |
| ENR-002 | Enquiry List | `/app/admissions/enquiries` | SRS/PRD capability | Enquiry assignment and follow-up. |
| ENR-003 | Create Enquiry | `/app/admissions/enquiries/new` | Derived | Staff-created enquiry. |
| ENR-004 | Enquiry Detail | `/app/admissions/enquiries/[id]` | Derived | Contact history, status and follow-up. |
| ENR-005 | Application List | `/app/admissions/applications` | PRD capability | Only when application workflow is enabled. |
| ENR-006 | Application Detail | `/app/admissions/applications/[id]` | Derived | Applicant and submitted information. |
| ENR-007 | Application Document Review | `/app/admissions/applications/[id]/documents` | Derived | Validate documents and record review. |
| ENR-008 | Admission Review Queue | `/app/admissions/review` | PRD capability | Human review and decision. |
| ENR-009 | Admission Decision | `/app/admissions/applications/[id]/decision` | Derived | Authorized decision with traceability. |
| ENR-010 | Admission Status Board | `/app/admissions/status` | Derived | Status pipeline. |
| ENR-011 | Convert to Student | `/app/admissions/applications/[id]/enroll` | PRD capability | Controlled enrollment conversion. |
| ENR-012 | Campus Visit Requests | `/app/admissions/visits` | SRS capability | Appointment requests and scheduling. |
| ENR-013 | Campus Visit Detail | `/app/admissions/visits/[id]` | Derived | Appointment details and outcome. |

**Current operating state:** Admissions are configured CLOSED and applications disabled. The UI must clearly communicate the closed state and prevent submission. Enquiry capture may be enabled only if approved and configured; do not assume that it is currently active.

---

# 14. Attendance

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| ATT-001 | Attendance Dashboard | `/app/attendance` | PRD scope | Attendance summary by permitted date/class/section. |
| ATT-002 | Student Attendance | `/app/attendance/students` | PRD scope | Register and submit attendance. |
| ATT-003 | Class Attendance Register | `/app/attendance/classes/[classId]` | Derived | Date/class/section register. |
| ATT-004 | Attendance Session Detail | `/app/attendance/sessions/[id]` | Derived | Status, submitter and timestamps. |
| ATT-005 | Staff Attendance | `/app/attendance/staff` | PRD scope | Staff attendance. |
| ATT-006 | Attendance Reports | `/app/attendance/reports` | PRD scope | Authorized filters and exports. |
| ATT-007 | Attendance Correction Requests | `/app/attendance/corrections` | PRD capability | Review and approval workflow. |
| ATT-008 | Attendance Correction Detail | `/app/attendance/corrections/[id]` | Derived | Before/after values, reason and decision. |
| ATT-009 | Leave Requests | `/app/attendance/leave-requests` | PRD capability | Student/staff leave according to policy and permissions. |
| ATT-010 | Leave Request Detail | `/app/attendance/leave-requests/[id]` | Derived | Review, decision and audit. |

Attendance flow to represent in prototype:

`Open Register → Select Date/Class → Record → Validate → Submit → Notify (if configured) → Correction Request → Approval → Audit`

---

# 15. Timetable & Learning

This section decomposes the PRD's academic operations scope and SRS learning-related requirements into proposed screens.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| LRN-001 | Learning Overview | `/app/learning` | Derived | Summary of timetable and learning tasks. |
| LRN-002 | Timetable Overview | `/app/timetable` | PRD phase scope | View timetable within authorized scope. |
| LRN-003 | Class Timetable | `/app/timetable/classes/[classId]` | Derived | Class/section timetable. |
| LRN-004 | Teacher Timetable | `/app/timetable/teachers/[staffId]` | Derived | Teacher schedule. |
| LRN-005 | Period Management | `/app/timetable/periods` | Derived | Configure periods and time slots. |
| LRN-006 | Timetable Allocation | `/app/timetable/allocations` | Derived | Allocate class, teacher, subject and room as configured. |
| LRN-007 | Timetable Conflict Review | `/app/timetable/conflicts` | Proposed UX screen | Surface scheduling conflicts for human resolution. |
| LRN-008 | Homework | `/app/learning/homework` | PRD phase scope | Homework list and detail. |
| LRN-009 | Create / Edit Homework | `/app/learning/homework/new` | Derived | Teacher-authorized creation. |
| LRN-010 | Assignments | `/app/learning/assignments` | PRD phase scope | Assignment list and detail. |
| LRN-011 | Assignment Detail | `/app/learning/assignments/[id]` | Derived | Instructions, due date and permitted submissions. |
| LRN-012 | Lesson Plans | `/app/learning/lesson-plans` | PRD phase scope | Lesson plan management. |
| LRN-013 | Lesson Plan Detail | `/app/learning/lesson-plans/[id]` | Derived | Plan content and review state. |

---

# 16. Examinations & Results

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| EXM-001 | Examination Dashboard | `/app/examinations` | PRD scope | Examination cycle overview. |
| EXM-002 | Examination List | `/app/examinations/list` | Derived | Search and filter examinations. |
| EXM-003 | Create / Edit Examination | `/app/examinations/new` | Derived | Authorized exam setup. |
| EXM-004 | Examination Detail | `/app/examinations/[examId]` | Derived | Configuration and status. |
| EXM-005 | Examination Schedule | `/app/examinations/[examId]/schedule` | PRD scope | Schedule and publish as authorized. |
| EXM-006 | Exam Attendance | `/app/examinations/[examId]/attendance` | Derived | Record exam attendance where required. |
| EXM-007 | Marks Entry | `/app/examinations/[examId]/marks` | PRD scope | Controlled marks entry. |
| EXM-008 | Marks Validation | `/app/examinations/[examId]/validation` | Derived | Validate missing/out-of-range marks. |
| EXM-009 | Verification / Moderation | `/app/examinations/[examId]/verification` | PRD capability | Independent review. |
| EXM-010 | Result Approval | `/app/examinations/[examId]/approval` | PRD capability | Results cannot publish without configured approval. |
| EXM-011 | Result Publication | `/app/examinations/[examId]/publish` | Derived | Authorized publication action. |
| EXM-012 | Report Cards | `/app/examinations/report-cards` | PRD scope | Generate and manage report cards. |
| EXM-013 | Student Performance | `/app/examinations/performance` | PRD capability | Permission-aware performance view. |
| EXM-014 | Student Result View | `/portal/student/results` | Derived portal view | Published results only. |
| EXM-015 | Parent Result View | `/portal/parent/children/[studentId]/results` | Derived portal view | Published results for verified linked student only. |

Examination flow:

`Create Exam → Schedule → Attendance → Marks Entry → Validation → Verification/Moderation → Approval → Publish → Parent/Student Access → Archive`

---

# 17. Fees & Accounts

Financial screens must clearly distinguish fee demands, payments, receipts, refunds, adjustments and reconciliation. Use explicit confirmation and audit for sensitive financial actions.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| FIN-001 | Finance Dashboard | `/app/finance` | PRD scope | Collections, outstanding balances and permitted summaries. |
| FIN-002 | Fee Structure | `/app/finance/fee-structures` | PRD scope | Configure approved fee heads/structures. |
| FIN-003 | Fee Structure Detail | `/app/finance/fee-structures/[id]` | Derived | Versioned structure detail. |
| FIN-004 | Student Fee Details | `/app/finance/student-fees` | PRD scope | Authorized student fee account view. |
| FIN-005 | Fee Demand List | `/app/finance/demands` | PRD scope | Generated fee demands. |
| FIN-006 | Generate Fee Demand | `/app/finance/demands/generate` | Derived | Preview and confirmation before generation. |
| FIN-007 | Fee Demand Detail | `/app/finance/demands/[id]` | Derived | Line items, due date and status. |
| FIN-008 | Payment Recording | `/app/finance/payments/new` | PRD scope | Record payment with validation. |
| FIN-009 | Payment Detail | `/app/finance/payments/[id]` | Derived | Transaction details and reconciliation status. |
| FIN-010 | Receipts | `/app/finance/receipts` | PRD scope | Search and issue authorized receipts. |
| FIN-011 | Receipt Detail / Print | `/app/finance/receipts/[id]` | Derived | Approved receipt output. |
| FIN-012 | Outstanding Fees | `/app/finance/outstanding` | PRD scope | Authorized balance view and filters. |
| FIN-013 | Refund Management | `/app/finance/refunds` | PRD scope | Separate approved refund workflow. |
| FIN-014 | Refund Request Detail | `/app/finance/refunds/[id]` | Derived | Review, approval, execution and audit. |
| FIN-015 | Adjustments / Reversals | `/app/finance/adjustments` | PRD capability | Controlled corrections; no silent mutation of posted records. |
| FIN-016 | Deposits | `/app/finance/deposits` | PRD data domain | Include only when the school finance process requires it. |
| FIN-017 | Reconciliation | `/app/finance/reconciliation` | PRD scope | Match payment records and deposits. |
| FIN-018 | Finance Reports | `/app/finance/reports` | PRD scope | Permission-aware report and export. |
| FIN-019 | Parent Fee View | `/portal/parent/children/[studentId]/fees` | Derived portal view | Only verified linked-student fee information. |

Fee flow:

`Configure Fee → Generate Demand → Notify Guardian → Receive Payment → Reconcile → Issue Receipt → Update Balance → Report`

Refund/reversal is a separate approved workflow. Never use fabricated fee values in production UI.

---

# 18. Transport

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| TRN-001 | Transport Dashboard | `/app/transport` | PRD scope | Transport operations overview. |
| TRN-002 | Vehicles | `/app/transport/vehicles` | PRD capability | Vehicle records. |
| TRN-003 | Vehicle Detail | `/app/transport/vehicles/[id]` | Derived | Approved vehicle information and status. |
| TRN-004 | Drivers | `/app/transport/drivers` | PRD data domain | Driver records and permitted documents. |
| TRN-005 | Routes | `/app/transport/routes` | PRD capability | Route management. |
| TRN-006 | Route Detail | `/app/transport/routes/[id]` | Derived | Stops and assigned vehicle/driver. |
| TRN-007 | Stops | `/app/transport/stops` | PRD data domain | Stop catalogue. |
| TRN-008 | Student Transport Assignments | `/app/transport/assignments` | PRD data domain | Student-route assignment. |
| TRN-009 | Transport Fee Plan | `/app/transport/fee-plans` | PRD data domain | Configure only if transport fees are used. |
| TRN-010 | Transport Reports | `/app/transport/reports` | Derived | Authorized operations reports. |

GPS tracking is an optional integration category, not an assumed baseline feature.

---

# 19. Library

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| LIB-001 | Library Dashboard | `/app/library` | PRD scope | Circulation and catalogue overview. |
| LIB-002 | Catalogue | `/app/library/catalogue` | PRD capability | Searchable library catalogue. |
| LIB-003 | Catalogue Item Detail | `/app/library/catalogue/[id]` | Derived | Item metadata and copy availability. |
| LIB-004 | Add / Edit Catalogue Item | `/app/library/catalogue/new` | Derived | Authorized catalogue maintenance. |
| LIB-005 | Copies / Inventory | `/app/library/copies` | PRD data domain | Individual copy tracking. |
| LIB-006 | Issue / Return | `/app/library/circulation` | PRD capability | Issue, renew and return workflows. |
| LIB-007 | Borrower Records | `/app/library/borrowers` | PRD data domain | Student/staff borrower scope. |
| LIB-008 | Overdue Items | `/app/library/overdue` | Derived | Overdue circulation list. |
| LIB-009 | Library Reports | `/app/library/reports` | Derived | Circulation and catalogue reports. |

---

# 20. HR & Payroll

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| HR-001 | HR Dashboard | `/app/hr` | PRD scope | HR overview, permission-restricted. |
| HR-002 | Employee Directory | `/app/hr/employees` | Derived | Employee records. |
| HR-003 | Employee Detail | `/app/hr/employees/[id]` | Derived | Confidential employment information. |
| HR-004 | Employee Documents | `/app/hr/employees/[id]/documents` | Derived | Restricted document access. |
| HR-005 | Leave Management | `/app/hr/leave` | PRD capability | Leave workflow. |
| HR-006 | Payroll Overview | `/app/hr/payroll` | PRD scope | Include only for approved payroll operations. |
| HR-007 | Payroll Period Detail | `/app/hr/payroll/[periodId]` | Derived | Restricted payroll period data. |
| HR-008 | Payslip View | `/app/hr/payslips/[id]` | Derived | Employee-specific access. |
| HR-009 | HR Reports | `/app/hr/reports` | Derived | Restricted reports and exports. |

Payroll scope, calculations, statutory handling and approval rules require finance/HR owner review before implementation.

---

# 21. Communication

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| COM-001 | Communication Dashboard | `/app/communication` | PRD scope | Message and delivery overview. |
| COM-002 | Announcements | `/app/communication/announcements` | PRD scope | Audience-targeted announcements. |
| COM-003 | Create Announcement | `/app/communication/announcements/new` | Derived | Draft/review/publish permissions. |
| COM-004 | Message Composer | `/app/communication/messages/new` | Derived | Authorized audience and channel selection. |
| COM-005 | Message History | `/app/communication/history` | Derived | Sent messages and delivery state where provider supports it. |
| COM-006 | Message Detail | `/app/communication/messages/[id]` | Derived | Content, audience and delivery outcomes. |
| COM-007 | Notification Templates | `/app/communication/templates` | Derived | Approved reusable templates. |
| COM-008 | Communication Preferences | `/app/communication/preferences` | Derived | User preferences within policy. |
| COM-009 | Delivery Failures | `/app/communication/delivery-failures` | Derived | Retry/escalation where supported. |

Email/SMS/payment vendors are not selected in the source baseline. Do not design vendor-specific workflows as fixed requirements.

---

# 22. Student Safety & Welfare

This module contains sensitive and restricted information. It requires separate record-level permissions, audit, careful copy, and minimal exposure in dashboards/search/exports.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| WEL-001 | Safety & Welfare Overview | `/app/welfare` | PRD scope | Show only aggregated or role-authorized information. |
| WEL-002 | Incident Reporting | `/app/welfare/incidents/new` | PRD capability | Restricted incident intake. |
| WEL-003 | Incident List | `/app/welfare/incidents` | Derived | Strictly restricted case visibility. |
| WEL-004 | Restricted Case Detail | `/app/welfare/incidents/[caseId]` | Derived | Authorized case team only; audit access. |
| WEL-005 | Case Triage & Assignment | `/app/welfare/triage` | Derived | Authorized triage and assignment. |
| WEL-006 | Medical Visit Records | `/app/welfare/medical` | PRD data domain | Restricted medical information. |
| WEL-007 | Counselling / Support Records | `/app/welfare/support` | Proposed screen decomposition | Restricted; exact scope and roles pending approval. |
| WEL-008 | Escalation & Resolution | `/app/welfare/escalations` | Derived | Controlled escalation and closure. |
| WEL-009 | Welfare Reports | `/app/welfare/reports` | Derived | Aggregated/authorized reporting only. |

Incident flow:

`Report → Restricted Case → Triage → Authorized Assignment → Investigation/Support → Escalation → Resolution → Restricted Closure → Retention`

Do not introduce automated student-risk scoring or AI-driven disciplinary/safeguarding decisions.

---

# 23. Inventory Management

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| INV-001 | Inventory Dashboard | `/app/inventory` | PRD scope | Inventory overview. |
| INV-002 | Item Catalogue | `/app/inventory/items` | PRD capability | Item records. |
| INV-003 | Item Detail | `/app/inventory/items/[id]` | Derived | Quantity, location and custodian. |
| INV-004 | Add / Edit Item | `/app/inventory/items/new` | Derived | Authorized item maintenance. |
| INV-005 | Stock Movements | `/app/inventory/movements` | PRD data domain | Record movement with traceability. |
| INV-006 | Locations | `/app/inventory/locations` | PRD data domain | Storage/location catalogue. |
| INV-007 | Custodian Assignments | `/app/inventory/custodians` | PRD data domain | Assignment history. |
| INV-008 | Inventory Reports | `/app/inventory/reports` | Derived | Authorized reports. |

---

# 24. Campus & Facility Management

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| FAC-001 | Facilities Dashboard | `/app/facilities` | PRD scope | Facility and maintenance overview. |
| FAC-002 | Buildings / Areas | `/app/facilities/buildings` | PRD data domain | Verified campus areas. |
| FAC-003 | Building Detail | `/app/facilities/buildings/[id]` | Derived | Rooms and facilities. |
| FAC-004 | Rooms / Spaces | `/app/facilities/rooms` | PRD data domain | Room inventory. |
| FAC-005 | Facility Register | `/app/facilities/register` | PRD scope | Facility records. |
| FAC-006 | Maintenance Requests | `/app/facilities/maintenance` | Derived | Request and status tracking. |
| FAC-007 | Maintenance Request Detail | `/app/facilities/maintenance/[id]` | Derived | Assignment, notes and resolution. |
| FAC-008 | Facility Reports | `/app/facilities/reports` | Derived | Authorized reports. |

---

# 25. Reception & Visitor Management

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| REC-001 | Reception Dashboard | `/app/reception` | PRD scope | Reception operations overview. |
| REC-002 | Visitor Check-in | `/app/reception/check-in` | PRD capability | Visitor identity, purpose and host. |
| REC-003 | Visitor Register | `/app/reception/visitors` | PRD capability | Authorized visitor records. |
| REC-004 | Visitor Detail | `/app/reception/visitors/[id]` | Derived | Visit details and status. |
| REC-005 | Visitor Check-out | `/app/reception/check-out` | Derived | Record departure. |
| REC-006 | Visit Approvals | `/app/reception/approvals` | Derived | Host/authorized approval where required. |
| REC-007 | Student Handover / Pickup Verification | `/app/reception/pickup` | PRD capability | Verify authorized person and student before handover. |
| REC-008 | Visitor Reports | `/app/reception/reports` | Derived | Restricted visitor history. |

Unverified visitors must never receive a student. Student handover must verify the authorized person and record the handover time and responsible staff identity.

---

# 26. Alumni Management

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| ALU-001 | Alumni Dashboard | `/app/alumni` | PRD scope | Alumni management overview. |
| ALU-002 | Alumni Directory | `/app/alumni/directory` | Derived | Approved alumni records. |
| ALU-003 | Alumni Profile | `/app/alumni/[id]` | Derived | Access and contact preferences. |
| ALU-004 | Alumni Engagement / Events | `/app/alumni/engagement` | Proposed screen decomposition | Confirm alumni engagement scope. |
| ALU-005 | Alumni Reports | `/app/alumni/reports` | Derived | Authorized reports. |

---

# 27. Reports & Analytics

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| RPT-001 | Reports Dashboard | `/app/reports` | PRD scope | Cross-domain reporting with permission enforcement. |
| RPT-002 | Student Reports | `/app/reports/students` | Derived | Authorized student summaries. |
| RPT-003 | Admissions Reports | `/app/reports/admissions` | Derived | Enquiry/application reporting. |
| RPT-004 | Attendance Reports | `/app/reports/attendance` | Derived | Attendance trends and summaries. |
| RPT-005 | Academic Reports | `/app/reports/academics` | Derived | Academic progress summaries. |
| RPT-006 | Examination Reports | `/app/reports/examinations` | Derived | Results and performance reports. |
| RPT-007 | Fee & Collection Reports | `/app/reports/finance` | Derived | Financial reporting with restricted access. |
| RPT-008 | Staff Reports | `/app/reports/staff` | Derived | Restricted staff reporting. |
| RPT-009 | Transport Reports | `/app/reports/transport` | Derived | Transport operations. |
| RPT-010 | Library Reports | `/app/reports/library` | Derived | Library activity. |
| RPT-011 | Inventory & Facility Reports | `/app/reports/operations` | Derived | Operational reporting. |
| RPT-012 | Communication Reports | `/app/reports/communication` | Derived | Delivery outcomes where supported. |
| RPT-013 | Custom Report Builder | `/app/reports/builder` | Proposed | Build only after data governance and access controls are defined. |
| RPT-014 | Export History | `/app/reports/exports` | Derived | Export audit and status. |

All reports and exports must enforce source-record permissions. Do not treat a report screen as a way to bypass module permissions.

---

# 28. Optional AI Intelligence

AI is an optional capability and should not dominate the core product experience. It must be role-aware, data-minimizing, auditable, and subject to human review.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| AI-001 | AI Assistant Entry | `/app/ai` | Optional | Only if approved and enabled. |
| AI-002 | Document Search | `/app/ai/document-search` | Optional | Search only authorized documents. |
| AI-003 | Drafting Assistant | `/app/ai/drafting` | Optional | Draft content for human review; no automatic sending. |
| AI-004 | AI Activity / History | `/app/ai/history` | Optional | Record usage and relevant audit events. |
| AI-005 | AI Settings | `/app/settings/ai` | Optional | Provider, scope, retention and policy configuration. |

**Hard boundaries:** AI must not autonomously decide admissions, fees/refunds, marks/results, leave, discipline, safeguarding, medical care or student-risk status. It must not bypass role permissions or publish/send official content without required human approval.

---

# 29. Conditional Hostel Management

**Current status: disabled.** The source configuration states Day School and `hostelAvailable = false`. Keep the module out of active navigation and prevent access until formal approval.

The following is a conditional future screen inventory only. It is not evidence that ANVIL currently operates a hostel or has the listed facilities.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| HOS-001 | Hostel Dashboard | `/app/hostel` | Conditional | Enable only after institutional approval. |
| HOS-002 | Hostel Buildings / Units | `/app/hostel/buildings` | Conditional | Verified residential buildings only. |
| HOS-003 | Room Register | `/app/hostel/rooms` | Conditional | Room capacity and approved configuration. |
| HOS-004 | Bed Allocation | `/app/hostel/allocations` | Conditional | Prevent double allocation. |
| HOS-005 | Resident Directory | `/app/hostel/residents` | Conditional | Separate authorized access by residential group. |
| HOS-006 | Resident Profile | `/app/hostel/residents/[id]` | Conditional | Restricted student residential information. |
| HOS-007 | Warden / Staff Assignment | `/app/hostel/staff` | Conditional | Approved staffing and responsibility. |
| HOS-008 | Roll Call / Hostel Attendance | `/app/hostel/attendance` | Conditional | Approved roll-call policy. |
| HOS-009 | Leave Requests | `/app/hostel/leave` | Conditional | Guardian/warden approvals as configured. |
| HOS-010 | Outpass / Exit Verification | `/app/hostel/outpasses` | Conditional | Verify authorized person and approvals. |
| HOS-011 | Return Check-in | `/app/hostel/returns` | Conditional | Record resident return. |
| HOS-012 | Hostel Visitor Register | `/app/hostel/visitors` | Conditional | Restricted visitor controls. |
| HOS-013 | Mess / Meal Operations | `/app/hostel/mess` | Pending confirmation | Do not assume this facility exists. |
| HOS-014 | Hostel Complaints / Maintenance | `/app/hostel/complaints` | Conditional | Define safeguarding escalation and ownership. |
| HOS-015 | Hostel Fee Accounts | `/app/hostel/fees` | Conditional | Only approved fee policy and accounting. |
| HOS-016 | Hostel Reports | `/app/hostel/reports` | Conditional | Permission-aware reports. |

If enabled in a future approved release, boys'/girls' residential records, physical spaces, staffing and permissions must be separated according to approved safeguarding policy. The UI must not imply that a residential facility is operational before approval.

---

# 30. System Management

System Management is a privileged area. Access should be limited to authorized system administrators and other explicitly approved roles.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| SYS-001 | System Dashboard | `/app/system` | PRD scope | System-level operational summary. |
| SYS-002 | User Management | `/app/system/users` | PRD scope | Provisioned account administration. |
| SYS-003 | Create / Invite User | `/app/system/users/invite` | Derived | Authorized invitation flow. |
| SYS-004 | User Detail | `/app/system/users/[id]` | Derived | Account state and permitted metadata. |
| SYS-005 | User Access / Role Assignment | `/app/system/users/[id]/access` | Derived | Controlled role assignment. |
| SYS-006 | Roles | `/app/system/roles` | PRD scope | Role definitions. |
| SYS-007 | Role Detail | `/app/system/roles/[id]` | Derived | Role metadata and assigned permissions. |
| SYS-008 | Permissions | `/app/system/permissions` | PRD scope | Permission catalogue. |
| SYS-009 | Role-Permission Matrix | `/app/system/role-permissions` | Derived | Review role-to-permission mapping. |
| SYS-010 | Audit Logs | `/app/system/audit-logs` | PRD scope | Searchable traceable events with restricted access. |
| SYS-011 | Audit Event Detail | `/app/system/audit-logs/[id]` | Derived | Actor, action, target, timestamp, outcome and reason. |
| SYS-012 | Login History | `/app/system/login-history` | PRD scope | Security-relevant login events. |
| SYS-013 | Active Sessions | `/app/system/sessions` | PRD scope | Authorized session review and termination. |
| SYS-014 | Security Monitoring | `/app/system/security` | PRD scope | Security event visibility. |
| SYS-015 | Account Lockout Management | `/app/system/account-lockouts` | PRD scope | Controlled lockout review/unlock. |
| SYS-016 | Data Import | `/app/system/import` | PRD scope | Preview, validation, error report and confirmation. |
| SYS-017 | Import Job Detail | `/app/system/import/[jobId]` | Derived | Row-level outcomes and errors. |
| SYS-018 | Data Export | `/app/system/export` | PRD scope | Authorized, audited export. |
| SYS-019 | Export History | `/app/system/export/history` | Derived | Export status and audit trail. |
| SYS-020 | Backup Management | `/app/system/backups` | PRD scope | Backup status and policy view. |
| SYS-021 | Restore Management | `/app/system/restore` | PRD scope | Highly privileged, confirmed restore workflow. |
| SYS-022 | Integration Monitoring | `/app/system/integrations` | PRD scope | Integration health and failure state. |
| SYS-023 | Integration Detail | `/app/system/integrations/[id]` | Derived | Status, configuration metadata and logs without exposing secrets. |
| SYS-024 | Background Job Monitoring | `/app/system/jobs` | PRD scope | Job state, duration and safe error summary. |
| SYS-025 | Job Detail | `/app/system/jobs/[id]` | Derived | Execution history and safe diagnostics. |
| SYS-026 | System Health | `/app/system/health` | PRD scope | Application/service health. |
| SYS-027 | Error Monitoring | `/app/system/errors` | PRD scope | Restricted error/event overview. |
| SYS-028 | Error Detail | `/app/system/errors/[id]` | Derived | Sanitized diagnostics; never expose secrets or student data unnecessarily. |

---

# 31. Application Settings

Settings are configuration surfaces. Use explicit save states, validation, change summaries, and confirmation for high-impact changes.

| ID | Page / Screen | Suggested route | Status | Notes |
|---|---|---|---|---|
| SET-001 | Settings Overview | `/app/settings` | Derived | Group settings by domain. |
| SET-002 | General Settings | `/app/settings/general` | PRD scope | Institution-wide preferences. |
| SET-003 | Branding Settings | `/app/settings/branding` | PRD scope | Approved logo, colours and brand assets. Do not redraw/alter official logo. |
| SET-004 | Academic Settings | `/app/settings/academic` | PRD scope | Academic configuration. |
| SET-005 | Admission Settings | `/app/settings/admissions` | PRD scope | Admission state and policy controls. |
| SET-006 | Fee Settings | `/app/settings/fees` | PRD scope | Approved fee configuration. |
| SET-007 | Hostel Settings | `/app/settings/hostel` | Conditional | Keep disabled until approved. |
| SET-008 | Transport Settings | `/app/settings/transport` | PRD scope | Transport configuration. |
| SET-009 | Communication Settings | `/app/settings/communication` | PRD scope | Channels and preferences; provider choice pending. |
| SET-010 | Website Settings | `/app/settings/website` | PRD scope | Public-site configuration and publishing controls. |
| SET-011 | AI Settings | `/app/settings/ai` | Optional | Only if AI capability is approved. |
| SET-012 | Security Settings | `/app/settings/security` | PRD scope | Security policies and controls. |
| SET-013 | System Preferences | `/app/settings/system` | PRD scope | System-level preferences. |
| SET-014 | Student ID / Admission Number | `/app/settings/identifiers` | PRD scope | Approved numbering formats and uniqueness. |
| SET-015 | Guardian / Pickup Authorization | `/app/settings/guardian-authorization` | PRD scope | Verification and authorization rules. |
| SET-016 | Promotion / Grading | `/app/settings/promotion-grading` | PRD scope | Approved grading and promotion policies. |
| SET-017 | Attendance Policy | `/app/settings/attendance` | PRD scope | Attendance and correction rules. |
| SET-018 | Approval Workflows | `/app/settings/approval-workflows` | PRD scope | Authorized workflow configuration. |
| SET-019 | Privacy / Consent / Retention | `/app/settings/privacy` | PRD scope | Retention periods require school/legal review. |
| SET-020 | Settings Change History | `/app/settings/change-history` | Proposed | Audit view for configuration changes. |

---

# 32. Role and navigation planning matrix

The PRD calls for role-specific dashboards and authorized data. The following is a **design planning matrix**, not a final role-permission specification. Final permissions must be approved and implemented server-side.

| Role / user type | Likely landing experience | Navigation planning notes |
|---|---|---|
| Super Admin | System dashboard | Platform/system controls only as authorized; avoid default access to sensitive school records unless explicitly granted. |
| School Admin | Administration dashboard | School configuration, user workflows and operational modules according to approved role. |
| Correspondent | Leadership dashboard | Institutional oversight and approved reports; exact access pending. |
| Principal | Principal dashboard | Academic, attendance, admissions, staff and approved school-wide summaries. |
| Vice Principal | Academic/operations dashboard | Delegated operational and academic scope; exact permissions pending. |
| HOD | Department dashboard | Department/subject/class scope assigned to the HOD. |
| Accountant | Finance dashboard | Fee, payment, receipt, refund and reconciliation permissions as approved. |
| Admission Officer | Admissions dashboard | Enquiries, applications and document review; application functions remain disabled while admissions are closed. |
| Teacher | Teacher dashboard | Assigned classes, timetable, attendance, homework and permitted student information. |
| Class Teacher | Class dashboard | Assigned class/section roster and workflows. |
| Librarian | Library dashboard | Catalogue and circulation operations. |
| Transport Manager | Transport dashboard | Transport operations within assigned scope. |
| Parent / Guardian | Parent portal | Verified linked students only; no general student directory. |
| Student | Student portal | Own permitted information only; age-/grade-aware access. |

Potential additional templates such as HR Manager, Receptionist, Counsellor, Hostel Warden and Inventory Manager are **proposed** and require role-owner approval. Do not assume they are already approved roles.

### Navigation rules

1. Show only navigation items the user is permitted to access.
2. Enforce authorization on every server/API operation and record query.
3. Scope teacher records to assigned classes/subjects as configured.
4. Scope parent/guardian records to verified linked students.
5. Scope student portal records to the signed-in student and approved data categories.
6. Restrict sensitive welfare, medical, counselling and safeguarding records separately.
7. Keep system administration separate from ordinary school operations.
8. Keep disabled modules out of active navigation.

---

# 33. Cross-page UX requirements

Every applicable page should be designed with the following states and behaviours.

## 33.1 Required interface states

- Initial loading.
- Skeleton/loading for substantial data regions.
- Empty state with a meaningful next action where permitted.
- Search with no results.
- Validation error.
- Permission denied.
- Not found.
- Save success.
- Save failure with safe retry.
- Network/server error.
- Disabled/locked state.
- Pending approval.
- Archived/deactivated state.
- Session expired.

## 33.2 Forms

- Clearly mark required fields.
- Validate inline and at submission.
- Preserve safe entered data after recoverable errors.
- Explain why an action is unavailable.
- Show confirmation for destructive or irreversible operations.
- Ask for a reason for sensitive corrections where policy requires it.
- Show save/pending/success/failure state.
- Do not silently change submitted values.

## 33.3 Tables and lists

- Search, filters and pagination where data volume requires them.
- Clear column labels and status badges.
- Row-level actions only when authorized.
- Empty and no-results states.
- Responsive behaviour; dense tables may scroll within their own content region.
- Bulk actions require preview, permission checks and confirmation.

## 33.4 Sensitive actions

Require appropriate confirmation, reason, approval and audit for actions such as:
- Student status changes, transfer, withdrawal and archival.
- Attendance corrections.
- Marks changes and result publication.
- Fee adjustments, refunds and transaction corrections.
- Guardian verification and pickup authorization.
- Welfare case access and status changes.
- User role/permission changes.
- Backup restoration and high-impact settings changes.

## 33.5 Responsive and accessibility baseline

- Desktop-first operational density without breaking tablet/mobile workflows.
- Preserve essential actions on smaller screens.
- Keyboard navigation and visible focus.
- Accessible labels and form errors.
- Sufficient text/background contrast.
- Do not rely on colour alone for status.
- Provide meaningful image alt text and captions.
- Respect reduced-motion preferences where motion is used.

---

# 34. Shared design system direction

Use the approved project baseline as the starting point:

| Token | Value |
|---|---|
| Primary Navy | `#142747` |
| Deep Navy | `#0B1930` |
| Burgundy | `#8B3A45` |
| Soft Burgundy | `#F5EDEF` |
| Ivory | `#F9F5EF` |
| White | `#FFFFFF` |
| Slate | `#64748B` |
| Light Border | `#E2E8F0` |
| Success | `#16A36A` |
| Warning | `#E5A323` |
| Error | `#DC4545` |
| Info | `#3478D4` |
| Pending | `#E58A32` |
| Disabled | `#94A3B8` |
| Typeface | Inter; weights 400, 500, 600, 700 |

### Visual direction

- Premium Institutional.
- Public website: white header, navy typography, burgundy active indicator, navy hero, ivory/white content sections and deep navy footer.
- ERP: navy sidebar, white top bar, ivory page background, white cards/forms, navy primary actions and restrained burgundy active states.
- Avoid neon, glow, circuit-board motifs and excessive gradients.
- Preserve the supplied official school logo exactly; do not redraw, recolour, distort or replace it.

---

# 35. Google Stitch design sequence

Do not ask Stitch to generate the entire product in one prompt. Use the inventory as the source of truth and generate design families in controlled batches.

| Sequence | Stitch design batch | Screens to begin with | Expected output |
|---|---|---|---|
| 1 | Design foundation | Design tokens, typography, buttons, inputs, tables, cards, status badges, dialogs | Reusable visual language and component patterns. |
| 2 | Protected app shell | Sidebar, top bar, breadcrumbs, page header, filters, responsive navigation | Approved ERP application shell. |
| 3 | Dashboard family | School Admin, Principal, Teacher, Accountant, Parent, Student | Role-specific dashboard variants. |
| 4 | Student management | Directory, add student, profile and profile tabs | Student workflow prototype. |
| 5 | Attendance | Attendance dashboard, class register, correction request/review | Attendance workflow prototype. |
| 6 | Admissions | Closed-state public admissions page, internal enquiry list/detail | Correct disabled-state and internal workflow. |
| 7 | Finance | Finance dashboard, fee demands, payment, receipt, refund review | Finance workflow prototype. |
| 8 | Academics and exams | Class/subject setup, timetable, marks entry, result approval | Academic workflow prototype. |
| 9 | Public website | Home, About, Academics, Campus, Gallery, News, Leadership, Contact | Responsive public-site prototype. |
| 10 | System and settings | User management, roles, audit, settings | Privileged administration prototype. |
| 11 | Conditional modules | Hostel screens only as non-active future concepts | Separate, clearly marked concept set; no active hostel navigation. |
| 12 | Validation and handoff | Responsive, empty, loading, error, access-denied and confirmation states | Approved design handoff. |

### Stitch generation rules

- Generate screens from approved page IDs and names.
- Keep one consistent design system across related screens.
- Use realistic but clearly fictional/demo content during design.
- Do not invent official school claims, fee amounts, policies, staff identities or compliance credentials.
- Do not design an active admissions application while admissions are closed.
- Do not show hostel as an active school service while disabled.
- Do not create backend logic or treat Stitch-generated code as production-ready.
- Review generated screens for accessibility, information hierarchy, missing states, responsive behaviour and permission boundaries.

---

# 36. Recommended FloorPlan deliverables

Create and maintain the following design documentation as the work progresses:

```text
docs/
└── design/
    ├── PAGE_INVENTORY.md                 # This document
    ├── DESIGN_SYSTEM.md
    ├── BRAND_GUIDELINES.md
    ├── UI_UX_SPECIFICATION.md
    ├── RESPONSIVE_DESIGN.md
    ├── ACCESSIBILITY_GUIDELINES.md
    ├── floorplan/
    │   ├── APPLICATION_SITEMAP.md
    │   ├── PUBLIC_WEBSITE_FLOORPLAN.md
    │   ├── ERP_FLOORPLAN.md
    │   ├── ROLE_BASED_NAVIGATION.md
    │   └── USER_JOURNEYS.md
    ├── stitch/
    │   ├── STITCH_PROJECT_REGISTER.md
    │   ├── DESIGN_REVIEW.md
    │   └── DESIGN_HANDOFF.md
    └── components/
        ├── BUTTONS.md
        ├── FORMS.md
        ├── TABLES.md
        ├── DASHBOARDS.md
        ├── NAVIGATION.md
        └── FEEDBACK_STATES.md
```

Do not create empty documentation files merely to make the tree look complete. Add each file when its content is ready for review.

---

# 37. Review and approval checklist

## Product scope

- [ ] PRD v1.0 reviewed by Product Owner.
- [ ] SRS v1.0 reviewed by Technical Lead and domain owners.
- [ ] Day School configuration reconfirmed.
- [ ] Hostel remains disabled unless formally approved.
- [ ] Admissions closed state reconfirmed before public-site design.
- [ ] Demo contact, leadership, facility, fee and compliance data verified.
- [ ] Optional AI scope and boundaries approved.

## Information architecture

- [ ] Public website sitemap approved.
- [ ] Authentication and account states approved.
- [ ] ERP module list approved.
- [ ] System Management navigation approved.
- [ ] Settings navigation approved.
- [ ] Role and record-scope matrix approved.
- [ ] Parent/student portal scope approved.
- [ ] Conditional modules excluded from active navigation.

## UX and visual design

- [ ] Design tokens approved.
- [ ] App shell approved.
- [ ] Role-specific dashboards reviewed.
- [ ] Key workflows prototyped.
- [ ] Empty/loading/error/access-denied states designed.
- [ ] Responsive layouts reviewed.
- [ ] Accessibility review completed.
- [ ] Official logo and institutional assets used without alteration.

## Security and governance

- [ ] Server-side authorization plan confirmed.
- [ ] Sensitive welfare/medical data access reviewed.
- [ ] Financial approval and audit flows reviewed.
- [ ] Examination approval and publication flows reviewed.
- [ ] Guardian verification and pickup authorization flows reviewed.
- [ ] Import/export permissions and audit reviewed.
- [ ] Retention and privacy decisions assigned to owners.

---

# 38. Recommended execution order

1. Review and approve this page inventory against the PRD and SRS.
2. Finalize the application sitemap and public website floorplan.
3. Finalize ERP navigation and role-based visibility matrix.
4. Map the critical user journeys:
   - Staff login and dashboard.
   - Student creation and guardian verification.
   - Enquiry handling while admissions are closed.
   - Attendance submission and correction approval.
   - Fee demand, payment, receipt and refund approval.
   - Marks entry, verification, approval and publication.
   - Visitor check-in and authorized student handover.
5. Establish the Stitch design system and protected app shell.
6. Design role-specific dashboards and core operational workflows.
7. Design the public website.
8. Design system management and settings.
9. Validate responsive behaviour, accessibility, permissions and all UI states.
10. Obtain stakeholder sign-off before implementation.

---

## 39. Source documents

This inventory is grounded in the following project documents:

- `ANVIL_INTERNATIONAL_SCHOOL_ERP_PRD_v1.0.md`
- `ANVIL_INTERNATIONAL_SCHOOL_ERP_SRS_v1.0.md`
- `ANVIL_ERP_PROJECT_BASELINE.md`
- `anvil-school-config.json`

The PRD and SRS remain review/draft documents pending formal approval. This page inventory must not silently override them. Any scope change must be recorded, reviewed by the appropriate owner, and reflected in the source requirements.

**End of document.**
