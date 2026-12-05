# ANVIL International School ERP

## Product Requirements Document (PRD)

**Version:** 1.0\
**Status:** Baseline for stakeholder review and approval\
**Product:** ANVIL International School Digital Platform and ERP\
**Academic baseline:** 2027--2028\
**Location:** Pollachi, Tamil Nadu, India\
**Curriculum:** CBSE\
**Classification:** Project baseline; institutional values currently
include demo data

------------------------------------------------------------------------

## 1. Document Purpose and Requirement Language

This document is the product baseline for the complete ANVIL school
digital platform. It defines product scope, users, workflows, functional
and non-functional requirements, access controls, data governance,
acceptance criteria, delivery phases, risks and decisions requiring
approval. It is the parent document for the SRS, architecture, database,
API, UX, testing and implementation documents.

This is a product requirements document: it defines **what the product
must do**, not the final code structure or technology implementation.

Requirement terms: - **MUST**: mandatory. - **SHOULD**: expected unless
a documented exception is approved. - **MAY**: optional. - **P0**:
essential for safe operation/MVP. - **P1**: required for the complete
operational release. - **P2**: later enhancement.

Evidence labels: - **\[SOURCE\]** directly represented in the supplied
`json(1).json`. - **\[PROJECT DECISION\]** direction established in
project discussions. - **\[PROPOSED\]** recommended capability, pending
school policy approval where relevant. - **\[OPEN\]** must be verified
or decided before release.

The source JSON identifies the school as a **Day School** and sets
`hostelAvailable` to `false`. Hostel management is a later project
extension. Hostel functions must remain disabled until the school
confirms the facilities, staffing, policies and fees.

## 2. Product Overview

### 2.1 Definition

ANVIL is a unified public school website and private school ERP,
organized into five top-level areas:

1.  Public Website
2.  Authentication
3.  School ERP
4.  System Management
5.  Settings

The public website provides approved institutional information and
enquiry channels. The ERP supports academic, administrative, financial,
residential, student-care and operational work. System Management
governs users, permissions, security and platform operations. Settings
provide controlled configuration of school and application behavior.

### 2.2 Vision

Provide a reliable, secure, accessible and coherent digital operating
environment for the school, supporting students, parents, teachers,
leaders and administrative teams throughout the academic year.

### 2.3 Goals

1.  Centralize school information and operational records.
2.  Manage the complete student lifecycle from enquiry and admission to
    promotion, graduation, transfer or withdrawal.
3.  Give teachers and academic leaders dependable tools for classes,
    timetables, attendance, assignments and examinations.
4.  Give parents appropriately scoped access to their children's
    education, attendance, fees and communications.
5.  Provide accurate fee assessment, collections, receipts, refunds and
    reporting.
6.  Support transport and, if approved, separate boys' and girls' hostel
    operations.
7.  Protect students through verified guardian relationships, pickup
    authorization and restricted welfare records.
8.  Provide role-specific dashboards and workflows.
9.  Make important changes traceable and approvals accountable.
10. Allow authorized staff to manage public website content without code
    changes.
11. Provide a maintainable foundation for future integrations and
    optional intelligent assistance.

### 2.4 Product principles

-   **School-first, not AI-first:** this is a complete school management
    platform. AI is an optional supporting capability.
-   Human accountability for admission, marks, fees, refunds,
    discipline, medical and safeguarding decisions.
-   Child-centred, age-appropriate experiences.
-   Least-privilege access and server-side authorization.
-   Privacy by default.
-   Configurable policies rather than hard-coded school rules where
    practical.
-   Traceable approvals and financial operations.
-   Accessible, responsive and understandable workflows.
-   No unverified institutional claims or fabricated data.

## 3. Scope

### 3.1 In scope

-   Public website and CMS.
-   Authentication, account provisioning and session management.
-   Roles, permissions and audit.
-   Student, guardian, teacher and staff records.
-   Admissions and enquiries.
-   Academic structure, classes, sections, subjects and timetables.
-   Student/staff attendance.
-   Homework, assignments, lesson plans and progress.
-   Examinations, marks, moderation, approval and report cards.
-   Fee structures, demands, payment recording, receipts, refunds and
    financial reporting.
-   Hostel management, conditional on approval.
-   Transport, library, HR/payroll, communication and notifications.
-   Student safety and welfare.
-   Inventory, campus/facility and reception/visitor management.
-   Alumni records.
-   Reports and analytics.
-   System health, backups, security and configuration.
-   Optional governed AI assistance.

### 3.2 Out of scope unless separately approved

-   Public self-signup for internal ERP accounts.
-   Replacing classroom teaching with a full LMS.
-   Public student directories or public student records.
-   Automated high-stakes admission, promotion, discipline, medical or
    safeguarding decisions.
-   Autonomous AI communication or consequential record changes.
-   Full statutory accounting/tax filing without a separate
    specification.
-   Biometric devices, GPS hardware, payment gateway, SMS provider or
    identity provider before selection.
-   Native mobile apps in the initial baseline; responsive web is the
    baseline.
-   Multi-school tenancy in the first release.
-   Any claim of regulatory certification merely because the software
    exists.

## 4. Institutional Baseline

### 4.1 Supplied configuration \[SOURCE\]

  Attribute            Value
  -------------------- ------------------------------------
  Institution ID       ANVIL-001
  Name / short name    ANVIL International School / ANVIL
  Tagline              Shaping Minds. Building Futures.
  Type                 Private co-educational school
  Board / curriculum   CBSE
  Education system     K--12
  Medium               English
  Location             Pollachi, Tamil Nadu, India
  Academic year        2027--2028
  Time zone            Asia/Kolkata
  Currency             INR
  Environment          DEMO

Address in source:
`12/3, Periyar Street, Subbegoundenpudur, Pollachi, Tamil Nadu - 642002, India`.
The source includes phone numbers and `@anvil.com` email addresses; the
website field is null. All contact details are demo and must be verified
before use.

Leadership records in source: - Correspondent --- Thiru. R. Muthusamy -
Principal --- Dr. S. Kalaivani - Vice Principal --- Tmt. K. Meenakshi -
Secretary --- Thiru. M. Senthil Kumar - Headmistress -- Primary --- Tmt.
P. Revathi

Names, qualifications and contacts require institutional confirmation
before publication.

### 4.2 Identity

The supplied vision focuses on developing knowledgeable, creative,
confident and responsible global citizens. Mission themes include
quality education, critical thinking, ethics, academic excellence,
sports, arts, technology, leadership and lifelong learning. Core values:
Excellence, Integrity, Innovation, Respect, Discipline, Empathy and
Collaboration.

### 4.3 Academic structure \[SOURCE\]

  Level              Classes           Source age band
  ------------------ --------------- -----------------
  Pre-Primary        Pre-KG                       3--4
  Kindergarten       LKG, UKG                     4--6
  Primary            Grades 1--5                 6--11
  Middle             Grades 6--8                11--14
  Secondary          Grades 9--10               14--16
  Higher Secondary   Grades 11--12              16--18

Grade 11--12 streams: Science--Mathematics, Science--Biology and
Commerce. Source subject lists are the initial catalogue and require
academic review.

### 4.4 Facilities and clubs \[SOURCE\]

Facilities listed: Smart Classrooms, Science Laboratory, Computer
Laboratory, Library, Auditorium, Sports Ground, Indoor Sports
Facilities, Cafeteria, School Transportation, Medical Room, Reception,
Administrative Office and Staff Room.

Clubs listed: Robotics, Coding, Artificial Intelligence, Science,
Mathematics, Literary, Eco, Innovation, Sports Academy, Arts and
Culture.

Only verified, available facilities and activities may be shown
publicly.

### 4.5 Schedule \[SOURCE\]

Academic session June--April; Monday--Saturday working; Sunday holiday;
school 08:30--15:30; assembly 08:30--08:45; lunch 12:30--13:15. All
schedule values must be configurable by academic year.

### 4.6 Admissions \[SOURCE\]

Academic year 2027--2028; status `CLOSED`; `applicationsEnabled=false`;
modes ONLINE and OFFLINE; expected commencement May 2027 and reopening
June 2027 are marked proposed. Eligible classes listed Pre-KG through
Grade 12. Source application fee ₹500, admission fee ₹5,000 and
registration fee ₹1,000. Documents: birth certificate, previous school
transfer certificate, previous academic records, photographs,
parent/guardian details and address proof.

The public site must show admissions closed and must not accept
applications while disabled.

### 4.7 Fees \[SOURCE\]

Annual tuition:

  Class        Annual tuition
  ---------- ----------------
  Pre-KG              ₹24,000
  LKG                 ₹26,000
  UKG                 ₹28,000
  Grade 1             ₹32,000
  Grade 2             ₹33,000
  Grade 3             ₹34,000
  Grade 4             ₹35,000
  Grade 5             ₹36,000
  Grade 6             ₹38,000
  Grade 7             ₹39,000
  Grade 8             ₹40,000
  Grade 9             ₹44,000
  Grade 10            ₹46,000
  Grade 11            ₹52,000
  Grade 12            ₹55,000

Additional fees: Application ₹500 one-time; Admission ₹5,000 one-time;
Registration ₹1,000 one-time; refundable Caution Deposit ₹3,000
one-time; Smart Classroom ₹2,000 annual; Library ₹1,000 annual;
Laboratory ₹2,500 annual from Grade 6; Examination ₹1,500 annual;
Activity ₹1,500 annual.

Transport monthly bands: within 5 km ₹1,200; 5--10 km ₹1,600; 10--15 km
₹2,000; above 15 km ₹2,500. Tuition is four terms (June, September,
December, March), 25% each.

These are demo values, not approved tariffs. Refundable deposits are
liabilities, not revenue.

### 4.8 Compliance \[SOURCE\]

CBSE affiliation and school recognition numbers are null; statuses are
`NOT_ASSIGNED`. Do not imply verified affiliation or recognition until
official details are supplied and verified.

## 5. Users, Roles and Authorization

### 5.1 User groups

Platform administrator; school management; principal/vice principal;
administration/front office; academic leaders; teachers/class teachers;
finance; admissions; HR/payroll; transport; hostel; library;
inventory/facilities; nurse/counsellor/welfare; parents/guardians;
students; public visitors/enquirers.

### 5.2 Role catalogue

Source roles: `SUPER_ADMIN`, `SCHOOL_ADMIN`, `CORRESPONDENT`,
`PRINCIPAL`, `VICE_PRINCIPAL`, `HEAD_OF_DEPARTMENT`, `ACCOUNTANT`,
`ADMISSION_OFFICER`, `TEACHER`, `CLASS_TEACHER`, `LIBRARIAN`,
`TRANSPORT_MANAGER`, `PARENT`, `STUDENT`.

Recommended configurable role templates: `HOSTEL_WARDEN`,
`HOSTEL_SUPERVISOR`, `HR_MANAGER`, `PAYROLL_OFFICER`,
`EXAMINATION_CONTROLLER`, `SCHOOL_NURSE`, `COUNSELLOR`,
`SPORTS_COORDINATOR`, `ACTIVITY_COORDINATOR`, `FACILITY_MANAGER`,
`INVENTORY_MANAGER`, `FRONT_OFFICE_STAFF`, `RECEPTIONIST`,
`PARENT_SUPPORT`, `IT_SUPPORT`, `READ_ONLY_AUDITOR`.

These are templates, not mandatory accounts. Custom roles and permission
bundles must be supported.

### 5.3 Authorization requirements

The platform MUST combine role permissions with contextual record-level
checks. Authorization considers: - Account status, role and explicit
permission. - Assigned school, department, class, section or operational
unit. - Verified relationship to a student. - Assigned hostel/facility
scope. - Record ownership, sensitivity and workflow state. - Approval
authority and delegated/time-limited access.

All protected API operations must enforce authorization server-side.
Hiding a UI control is not security.

### 5.4 Account provisioning

-   No public self-registration for internal accounts.
-   Staff accounts are created/invited by authorized administrators.
-   Parent/student accounts are provisioned through a controlled school
    process.
-   Support invited, pending verification, active, locked, suspended and
    deactivated states.
-   Support verification, password reset, invitation expiry/revocation
    and session termination.
-   Audit role changes, permission changes and account lifecycle events.
-   Shared accounts are prohibited.

### 5.5 Parent and guardian model

Support multiple guardians per student and multiple students per
guardian; primary/secondary guardian; legal guardian; emergency contact;
authorized pickup person; verified relationship; consent; communication
preferences; access revocation and dispute handling.

A matching phone, address or surname alone must never grant student
access. The school must verify the relationship and configure permitted
access. Medical, counselling and safeguarding records require separate
permissions.

### 5.6 Age- and grade-aware student access

  -----------------------------------------------------------------------
  Stage                   Student access          Parent involvement
  ----------------------- ----------------------- -----------------------
  Pre-KG                  No independent account  Parent is primary
                          by default; optional    digital user
                          supervised activity     
                          access                  

  LKG/UKG                 Very limited,           High supervision
                          age-appropriate access  
                          if enabled              

  Grades 1--5             Guided learning,        High involvement
                          timetable and approved  
                          activities              

  Grades 6--8             Broader academic access Monitoring/approvals as
                          with controlled         configured
                          communication           

  Grades 9--10            Greater academic        Parent visibility under
                          independence            policy

  Grades 11--12           Highest student-side    Parent visibility under
                          independence            policy
  -----------------------------------------------------------------------

This is a product access model, not a legal age determination. Student
accounts never receive administrative privileges. Student-to-student
messaging and external contact remain disabled unless separately
assessed and approved.

### 5.7 Age eligibility engine

Admission age must be calculated dynamically from DOB and a configurable
reference date, not hard-coded from age bands in the JSON. Configure
academic year, class, minimum/maximum age, cutoff date,
jurisdiction/policy source, relaxation rules, evidence, approval
authority, effective date and version. The school must verify current
legal/board requirements with competent authorities before enabling
automatic eligibility decisions. The software must not present proposed
rules as legal advice.

## 6. Information Architecture

``` text
ANVIL DIGITAL PLATFORM
├── 01 PUBLIC WEBSITE
├── 02 AUTHENTICATION
├── 03 SCHOOL ERP
├── 04 SYSTEM MANAGEMENT
└── 05 SETTINGS
```

### 6.1 Public website pages

Home; About Us; Academics; Admissions; Hostel; Campus & Facilities;
Clubs & Activities; Gallery; News & Events; Leadership; Contact Us;
Login.

Hostel page must be hidden or display an approved informational state
until hostel availability is verified.

### 6.2 Authentication pages

Login; Forgot Password; Reset Password; Account Verification; Session
Management; Sign-out; Access Denied; Account Suspended.

### 6.3 ERP modules

Dashboard; Administration; Academics; Students; Parents & Guardians;
Teachers & Staff; Admissions; Attendance; Examinations; Fees & Accounts;
Hostel; Transport; Library; HR & Payroll; Communication; Reports &
Analytics; Student Safety & Welfare; Inventory Management; Campus &
Facility Management; Reception & Visitor Management; Alumni Management;
optional AI Intelligence.

### 6.4 System Management

User Management; Roles & Permissions; Audit Logs; Login History; Active
Sessions; Security; Account Lockout; Data Import/Export; Backup/Restore;
Integration Monitoring; Background Job Monitoring; System Health and
Error Monitoring.

### 6.5 Settings

General; Branding; Academic; Admission; Fee; Hostel; Transport;
Communication; Website; AI; Security; System Preferences; Student
ID/Admission Number; Guardian/Pickup Authorization; Promotion/Grading;
Attendance Policy; Approval Workflows; Privacy/Consent/Retention.

------------------------------------------------------------------------

## 7. Functional Requirements

### 7.1 Public Website and CMS

-   **WEB-001 \[P0\]** Display approved identity, branding, contact
    details and navigation.
-   **WEB-002 \[P0\]** Provide responsive pages for approved website
    sections.
-   **WEB-003 \[P0\]** Read admission state from configuration;
    disabled/closed admissions cannot accept submissions.
-   **WEB-004 \[P1\]** Capture enquiries with spam protection, consent
    notice, reference ID, assignment and follow-up status.
-   **WEB-005 \[P1\]** Support campus visit requests and appointments.
-   **WEB-006 \[P1\]** Provide CMS for pages, banners, notices, news,
    events, FAQs, gallery and downloads.
-   **WEB-007 \[P1\]** Support draft, review, approval, scheduled
    publication, unpublish and revision history.
-   **WEB-008 \[P1\]** Support SEO metadata, social metadata and
    sitemap.
-   **WEB-009 \[P1\]** Maintain media library with file validation and
    alt text.
-   **WEB-010 \[P0\]** Never expose private ERP records through public
    APIs.
-   **WEB-011 \[P1\]** Provide privacy policy, terms and accessible
    forms.
-   **WEB-012 \[P1\]** Support circulars/notices with audience and
    publication dates.
-   **WEB-013 \[P2\]** Support moderated testimonials and social links.

### 7.2 Authentication

-   **AUTH-001 \[P0\]** Secure login for provisioned accounts.
-   **AUTH-002 \[P0\]** Expiring, single-use password reset.
-   **AUTH-003 \[P0\]** Account verification where required.
-   **AUTH-004 \[P0\]** Session expiry, sign-out and server-side
    revocation.
-   **AUTH-005 \[P0\]** Account states: invited, pending verification,
    active, locked, suspended, deactivated.
-   **AUTH-006 \[P0\]** Configurable password policy and rate limiting.
-   **AUTH-007 \[P1\]** MFA for privileged roles where enabled.
-   **AUTH-008 \[P0\]** Password recovery must not reveal whether an
    account exists.
-   **AUTH-009 \[P0\]** Log security-relevant authentication events.
-   **AUTH-010 \[P1\]** Authorized session termination.
-   **AUTH-011 \[P0\]** No public self-signup for internal ERP accounts.
-   **AUTH-012 \[P1\]** Invitation expiry, resend and revocation.

### 7.3 Dashboards and administration

-   **DASH-001 \[P0\]** Role-specific dashboards with authorized data
    only.
-   **DASH-002 \[P1\]** Widgets for pending tasks, attendance,
    admissions, collections, events and alerts.
-   **DASH-003 \[P1\]** Show data freshness and loading, empty and error
    states.
-   **DASH-004 \[P1\]** Filter by academic year, class, section or
    department where permitted.
-   **ADM-001 \[P0\]** Manage school profile, departments, designations
    and organizational structure.
-   **ADM-002 \[P1\]** Manage academic-year opening/closing.
-   **ADM-003 \[P1\]** Manage calendar, holidays, working days and
    events.
-   **ADM-004 \[P1\]** Manage templates, letterheads and signatories.
-   **ADM-005 \[P1\]** Manage circulars and internal announcements.
-   **ADM-006 \[P1\]** Configure approval workflows.
-   **ADM-007 \[P0\]** Restrict official identity and compliance
    changes.

### 7.4 Student Management

-   **STU-001 \[P0\]** Create/update/archive student records with unique
    identifiers.
-   **STU-002 \[P0\]** Capture personal details, DOB, address,
    admission, class, section, year and status.
-   **STU-003 \[P0\]** Store required documents with validation and
    access controls.
-   **STU-004 \[P0\]** Link verified guardians and emergency contacts.
-   **STU-005 \[P0\]** Support sibling/family relationships.
-   **STU-006 \[P1\]** Preserve academic history across years, classes
    and schools.
-   **STU-007 \[P1\]** Support promotion, retention, transfer,
    withdrawal and graduation.
-   **STU-008 \[P1\]** Generate approved transfer certificates and
    student documents.
-   **STU-009 \[P1\]** Generate configurable student ID cards.
-   **STU-010 \[P1\]** Track missing/expiring documents.
-   **STU-011 \[P1\]** Manage houses, clubs, activities and awards.
-   **STU-012 \[P0\]** Audit important changes and status transitions.
-   **STU-013 \[P0\]** Detect possible duplicates and route for review.
-   **STU-014 \[P1\]** Bulk import with preview, validation and error
    report.
-   **STU-015 \[P0\]** No ordinary permanent deletion; use controlled
    archival/retention.

### 7.5 Parents and Guardians

-   **PAR-001 \[P0\]** Multiple guardians per student and multiple
    students per guardian.
-   **PAR-002 \[P0\]** Record relationship, legal authority, primary
    contact and verification.
-   **PAR-003 \[P0\]** Configure view, communication, leave approval and
    pickup permissions separately.
-   **PAR-004 \[P0\]** Verify relationship before granting access.
-   **PAR-005 \[P1\]** Record consent forms and history.
-   **PAR-006 \[P1\]** Manage emergency contacts and alternate pickup
    persons.
-   **PAR-007 \[P1\]** Manage communication preferences.
-   **PAR-008 \[P1\]** Suspend/revoke access and handle disputes.
-   **PAR-009 \[P0\]** Separately permission sensitive medical,
    counselling and safeguarding records.
-   **PAR-010 \[P1\]** Family view must preserve each child's access
    boundary.

### 7.6 Teachers and Staff

-   **STAFF-001 \[P0\]** Maintain employee profile, employment state,
    department and designation.
-   **STAFF-002 \[P1\]** Store qualifications, experience and employment
    documents.
-   **STAFF-003 \[P1\]** Assign teachers to subjects, classes, sections
    and years.
-   **STAFF-004 \[P1\]** Provide timetable/workload views.
-   **STAFF-005 \[P1\]** Support staff attendance and leave.
-   **STAFF-006 \[P1\]** Assign substitutes with conflict checks.
-   **STAFF-007 \[P1\]** Restrict confidential employment/salary data.
-   **STAFF-008 \[P1\]** Preserve employment history and exit records.

### 7.7 Admissions

-   **ADMIS-001 \[P0\]** Configure status, application availability,
    year and eligible classes.
-   **ADMIS-002 \[P0\]** `applicationsEnabled=false` prevents
    submission.
-   **ADMIS-003 \[P1\]** Support online/offline application registration
    when enabled.
-   **ADMIS-004 \[P1\]** Capture applicant/guardian details, class and
    documents.
-   **ADMIS-005 \[P1\]** Generate reference number and track status.
-   **ADMIS-006 \[P1\]** Review documents and request missing items.
-   **ADMIS-007 \[P1\]** Schedule assessment/interview if configured.
-   **ADMIS-008 \[P1\]** Support review, waitlist, offer, acceptance,
    rejection and withdrawal.
-   **ADMIS-009 \[P1\]** Require authorized admission decision.
-   **ADMIS-010 \[P1\]** Convert accepted applicant to student without
    duplicate re-entry.
-   **ADMIS-011 \[P0\]** Apply configured age rules and route exceptions
    for approval.
-   **ADMIS-012 \[P1\]** Assess admission fees and payment status.
-   **ADMIS-013 \[P1\]** Preserve decision history and staff notes.
-   **ADMIS-014 \[P1\]** Report enquiry/admission funnel.

### 7.8 Academics

-   **ACAD-001 \[P0\]** Configure academic years, terms, levels,
    classes, sections and subjects.
-   **ACAD-002 \[P1\]** Assign students to class/section per year.
-   **ACAD-003 \[P1\]** Assign teachers to subjects/classes/sections.
-   **ACAD-004 \[P1\]** Configure Grade 11--12 streams and subject
    combinations.
-   **ACAD-005 \[P1\]** Create class, teacher and room timetables.
-   **ACAD-006 \[P1\]** Detect teacher/class/room conflicts.
-   **ACAD-007 \[P1\]** Publish timetables with revision history.
-   **ACAD-008 \[P1\]** Track lesson plans and syllabus coverage.
-   **ACAD-009 \[P1\]** Create homework/assignments, due dates and
    attachments.
-   **ACAD-010 \[P1\]** Support submissions, feedback and evaluation
    where enabled.
-   **ACAD-011 \[P1\]** Maintain academic calendar.
-   **ACAD-012 \[P1\]** Schedule parent-teacher meetings.
-   **ACAD-013 \[P1\]** Support promotion/retention/year rollover with
    validation and approval.
-   **ACAD-014 \[P0\]** Preserve historical year/class/subject/teacher
    assignments.
-   **ACAD-015 \[P1\]** Configure grading and progress-report
    structures.

### 7.9 Attendance

-   **ATT-001 \[P0\]** Record student attendance by configured school
    day/class/section.
-   **ATT-002 \[P1\]** Support present, absent, late, half-day, excused
    and configurable states.
-   **ATT-003 \[P1\]** Bulk entry with validation.
-   **ATT-004 \[P0\]** Prevent unauthorized edits after submission.
-   **ATT-005 \[P1\]** Correction requests require reason, approval and
    audit.
-   **ATT-006 \[P1\]** Notify authorized guardians of configured events.
-   **ATT-007 \[P1\]** Daily/monthly/student/class reports.
-   **ATT-008 \[P1\]** Staff attendance separately.
-   **ATT-009 \[P1\]** Configure late and attendance thresholds.
-   **ATT-010 \[P1\]** Handle holidays and timetable exceptions.

### 7.10 Examinations

-   **EXAM-001 \[P0\]** Configure exam types, terms, subjects,
    components and marks.
-   **EXAM-002 \[P1\]** Schedule written, practical and internal
    assessments.
-   **EXAM-003 \[P1\]** Record exam attendance.
-   **EXAM-004 \[P1\]** Controlled marks entry/import.
-   **EXAM-005 \[P0\]** Validate marks and subject applicability.
-   **EXAM-006 \[P1\]** Support verification and moderation.
-   **EXAM-007 \[P0\]** Require authorized approval before publication.
-   **EXAM-008 \[P1\]** Calculate outcomes using versioned grading
    rules.
-   **EXAM-009 \[P1\]** Generate report cards/progress reports.
-   **EXAM-010 \[P1\]** Revaluation and supplementary records.
-   **EXAM-011 \[P0\]** Preserve result versions and post-publication
    audit.
-   **EXAM-012 \[P1\]** Student/class/subject performance reports.
-   **EXAM-013 \[P0\]** Restrict marks visibility until publication and
    authorization.

Result lifecycle:
`Draft → Scheduled → Marks Entry → Verification → Moderation (if enabled) → Approval → Published → Archived`.

### 7.11 Fees and Accounts

-   **FEE-001 \[P0\]** Configure fee heads, class structures, year,
    frequency and due dates.
-   **FEE-002 \[P0\]** Generate student fee demands/invoices.
-   **FEE-003 \[P0\]** Support term-wise and installment plans.
-   **FEE-004 \[P0\]** Record cash, bank, cheque, gateway and configured
    payment methods.
-   **FEE-005 \[P0\]** Generate unique receipts.
-   **FEE-006 \[P0\]** Support partial payments and balances.
-   **FEE-007 \[P1\]** Support concessions, scholarships, sibling
    discounts and waivers.
-   **FEE-008 \[P1\]** Configure late fees and due dates.
-   **FEE-009 \[P1\]** Reconcile payments and review unmatched
    transactions.
-   **FEE-010 \[P1\]** Track failed, reversed, pending and successful
    transactions.
-   **FEE-011 \[P0\]** Refunds require reason, approval and reference.
-   **FEE-012 \[P0\]** Refundable deposits are liabilities, not revenue.
-   **FEE-013 \[P0\]** Posted transactions/receipts cannot be silently
    edited/deleted; corrections use audited reversals/adjustments.
-   **FEE-014 \[P1\]** Expense records and approval if confirmed in
    finance scope.
-   **FEE-015 \[P1\]** Collection, outstanding, concession, refund and
    class reports.
-   **FEE-016 \[P0\]** Restrict financial data to authorized roles and
    linked family view.
-   **FEE-017 \[P1\]** Download receipts/statements.
-   **FEE-018 \[P1\]** Tax/accounting fields only after finance
    requirements are confirmed.

Keep invoice/demand, payment transaction, receipt, refund, adjustment,
balance and refundable deposit as distinct concepts.

### 7.12 Hostel

Hostel is not enabled in the original source configuration. It is a
proposed extension and must remain disabled until management approves
facilities, staff, policies, safety arrangements and fees.

-   **HOST-001 \[P1\]** Enable/disable hostel operations through
    approved settings.
-   **HOST-002 \[P1\]** Maintain separate Boys Hostel and Girls Hostel
    facility scopes.
-   **HOST-003 \[P1\]** Manage buildings, floors, rooms, categories and
    beds.
-   **HOST-004 \[P1\]** Prevent double bed allocation and capacity
    overbooking.
-   **HOST-005 \[P1\]** Manage applications, eligibility, allocation and
    departure.
-   **HOST-006 \[P1\]** Assign wardens to specific facilities.
-   **HOST-007 \[P1\]** Record daily and night attendance.
-   **HOST-008 \[P1\]** Support day, overnight, weekend and emergency
    leave.
-   **HOST-009 \[P1\]** Manage outpass, approval, exit and return
    confirmation.
-   **HOST-010 \[P1\]** Support guardian approval where required.
-   **HOST-011 \[P1\]** Verify pickup person before handover.
-   **HOST-012 \[P1\]** Register visitors and visit purpose.
-   **HOST-013 \[P1\]** Manage mess menu/preferences/meal attendance
    where applicable.
-   **HOST-014 \[P1\]** Track complaints and maintenance.
-   **HOST-015 \[P1\]** Record medical assistance/emergency escalation
    with restricted access.
-   **HOST-016 \[P1\]** Configure fees, billing, deposits, refunds and
    concessions.
-   **HOST-017 \[P1\]** Notify authorized guardians of configured
    events.
-   **HOST-018 \[P0\]** Enforce strict boys/girls data separation;
    wardens do not automatically see the other facility.
-   **HOST-019 \[P1\]** Provide occupancy, attendance, leave, visitor,
    fee and incident reports.
-   **HOST-020 \[P1\]** Version hostel rules, curfew and approval
    policies.

Illustrative planning figures previously discussed (not source values
and not approved): shared dorm ₹48,000/year, standard shared
₹60,000/year, premium shared ₹72,000/year; mess ₹3,500/month;
maintenance ₹6,000/year; laundry ₹500/month; admission ₹3,000;
refundable caution deposit ₹5,000. These must not be activated as
official charges without written approval. Any refundable deposit is a
liability.

### 7.13 Transport

-   **TRANS-001 \[P1\]** Maintain vehicles, registration, capacity,
    insurance and fitness records.
-   **TRANS-002 \[P1\]** Maintain routes, stops, distance bands and
    schedules.
-   **TRANS-003 \[P1\]** Allocate students to routes/stops/vehicles.
-   **TRANS-004 \[P1\]** Prevent capacity over-allocation.
-   **TRANS-005 \[P1\]** Maintain driver/attendant records and
    documents.
-   **TRANS-006 \[P1\]** Track maintenance, inspections and incidents.
-   **TRANS-007 \[P1\]** Route changes require approval and guardian
    notification.
-   **TRANS-008 \[P1\]** Support boarding/drop confirmation if adopted.
-   **TRANS-009 \[P1\]** Calculate transport fees from approved
    bands/routes.
-   **TRANS-010 \[P1\]** Provide route, vehicle, allocation and fee
    reports.
-   **TRANS-011 \[P1\]** Restrict student route/location data. GPS/live
    tracking is optional and requires privacy/safety review.

### 7.14 Library

-   **LIB-001 \[P1\]** Catalogue books, copies and classifications.
-   **LIB-002 \[P1\]** Issue, return, renew and reserve.
-   **LIB-003 \[P1\]** Configure borrowing limits.
-   **LIB-004 \[P1\]** Calculate overdue fines using approved rules.
-   **LIB-005 \[P1\]** Track lost/damaged items and approved charges.
-   **LIB-006 \[P1\]** Stock audits and acquisitions.
-   **LIB-007 \[P1\]** Circulation/inventory reports.
-   **LIB-008 \[P1\]** Restrict personal data by role.

### 7.15 HR and Payroll

-   **HR-001 \[P1\]** Maintain employee profiles, contracts,
    qualifications and documents.
-   **HR-002 \[P1\]** Manage leave, balances, approvals and calendars.
-   **HR-003 \[P1\]** Manage staff attendance.
-   **HR-004 \[P1\]** Maintain salary structures and revision history.
-   **HR-005 \[P1\]** Support payroll inputs, allowances, deductions and
    payslips if in scope.
-   **HR-006 \[P1\]** Restrict salary data.
-   **HR-007 \[P1\]** Payroll periods require status and approval.
-   **HR-008 \[P1\]** Employee onboarding/exit checklists.
-   **HR-009 \[P1\]** Headcount, leave and payroll reports.
-   **HR-010 \[P0\]** Ordinary teachers/general users cannot access
    payroll. Statutory payroll and tax calculations require separate
    verified specification and professional review.

### 7.16 Communication

-   **COM-001 \[P0\]** In-app notifications for configured events.
-   **COM-002 \[P1\]** Email/SMS provider adapters.
-   **COM-003 \[P1\]** Notices, circulars and targeted announcements.
-   **COM-004 \[P1\]** Target by class, section, role and guardian
    relationship.
-   **COM-005 \[P1\]** Track delivery status, retries and failure
    reasons where available.
-   **COM-006 \[P1\]** Maintain message history and sender identity.
-   **COM-007 \[P1\]** Manage approved templates.
-   **COM-008 \[P0\]** Restrict communication according to age and
    safeguarding policy.
-   **COM-009 \[P1\]** Controlled parent-teacher communication.
-   **COM-010 \[P0\]** Prevent unauthorized bulk messaging and recipient
    disclosure.
-   **COM-011 \[P1\]** Manage permitted notification preferences.
-   **COM-012 \[P1\]** Alert operators to critical notification
    failures.

### 7.17 Student Safety and Welfare

-   **SAFE-001 \[P0\]** Maintain emergency contacts and authorized
    pickup persons.
-   **SAFE-002 \[P0\]** Verify authorization at student handover.
-   **SAFE-003 \[P1\]** Store relevant medical
    alerts/allergies/emergency instructions with restricted access.
-   **SAFE-004 \[P1\]** Record medical room visits.
-   **SAFE-005 \[P1\]** Record medication administration only under
    approved school procedures.
-   **SAFE-006 \[P0\]** Incident reporting, classification, escalation,
    investigation and closure.
-   **SAFE-007 \[P0\]** Restrict safeguarding/counselling records to
    specifically authorized staff.
-   **SAFE-008 \[P1\]** Notify guardians under approved policy and
    incident severity.
-   **SAFE-009 \[P1\]** Maintain emergency response contacts/procedures.
-   **SAFE-010 \[P1\]** Track welfare referrals and follow-up.
-   **SAFE-011 \[P0\]** Audit access and changes to sensitive records.
-   **SAFE-012 \[P1\]** Apply approved retention and restricted
    archival.
-   **SAFE-013 \[P0\]** AI cannot make final medical, safeguarding or
    disciplinary decisions.

### 7.18 Inventory and Facilities

-   **INV-001 \[P1\]** Maintain inventory categories, items, units and
    locations.
-   **INV-002 \[P1\]** Record procurement, receipt, issue, return,
    transfer and disposal.
-   **INV-003 \[P1\]** Track stock, reorder thresholds and adjustments.
-   **INV-004 \[P1\]** Require approval for configured high-value
    procurement/disposal.
-   **INV-005 \[P1\]** Maintain supplier and purchase records.
-   **INV-006 \[P1\]** Conduct stock audits and discrepancy reports.
-   **FAC-001 \[P1\]** Maintain campus buildings, rooms, assets and
    facility categories.
-   **FAC-002 \[P1\]** Manage maintenance requests and assignments.
-   **FAC-003 \[P1\]** Track inspection schedules.
-   **FAC-004 \[P1\]** Record repairs, cost and downtime.
-   **FAC-005 \[P1\]** Manage room/class/lab availability.
-   **FAC-006 \[P1\]** Escalate safety-critical maintenance.
-   **FAC-007 \[P1\]** Provide asset and maintenance reports.

### 7.19 Reception and Visitors

-   **REC-001 \[P1\]** Register visitors, purpose, host, check-in and
    check-out.
-   **REC-002 \[P1\]** Support appointments and pre-registration.
-   **REC-003 \[P1\]** Record identity verification without unnecessary
    data collection.
-   **REC-004 \[P1\]** Support visitor badges and host notification.
-   **REC-005 \[P0\]** Visitors receive no student-record access by
    default.
-   **REC-006 \[P1\]** Retain visitor history under approved retention
    rules.
-   **REC-007 \[P1\]** Provide visitor/appointment reports.

### 7.20 Alumni

-   **ALUM-001 \[P2\]** Convert graduated students to alumni records.
-   **ALUM-002 \[P2\]** Maintain graduation year and approved contact
    preferences.
-   **ALUM-003 \[P2\]** Manage alumni events and announcements.
-   **ALUM-004 \[P2\]** Restrict alumni information and use
    consent-based communication.
-   **ALUM-005 \[P2\]** Provide engagement summaries.

### 7.21 Reports and Analytics

-   **RPT-001 \[P1\]** Provide role-scoped operational reports.
-   **RPT-002 \[P1\]** Filter by year, class, section, department and
    date as relevant.
-   **RPT-003 \[P1\]** Cover attendance, admission, academic, exam, fee,
    hostel, transport, library and HR.
-   **RPT-004 \[P1\]** Export CSV/PDF for authorized users.
-   **RPT-005 \[P0\]** Apply source-record permissions to reports and
    exports.
-   **RPT-006 \[P1\]** Audit sensitive exports.
-   **RPT-007 \[P1\]** Document metric definitions and calculations.
-   **RPT-008 \[P1\]** Distinguish live, delayed and historical data.
-   **RPT-009 \[P2\]** Trend analysis and configurable dashboards.

### 7.22 Optional AI Intelligence

AI is optional and must not define the product identity or be required
for core school operations. Possible uses: search/summarize authorized
documents, draft notices for review, help authorized staff find
information, summarize approved aggregate reports and explain documented
workflows.

-   **AI-001 \[P2\]** Admins can enable/disable features.
-   **AI-002 \[P0\]** AI inherits the requesting user's permissions.
-   **AI-003 \[P0\]** AI cannot retrieve records the user cannot access
    normally.
-   **AI-004 \[P0\]** Generated content is treated as a draft.
-   **AI-005 \[P0\]** Human approval precedes external messages and
    consequential changes.
-   **AI-006 \[P0\]** AI cannot approve admissions, alter marks/fees,
    issue refunds, decide discipline, diagnose/prescribe or resolve
    safeguarding cases.
-   **AI-007 \[P1\]** Log provider/model/feature/user/time and necessary
    metadata without retaining sensitive prompts unnecessarily.
-   **AI-008 \[P1\]** Configure provider, model, usage limits and cost
    monitoring.
-   **AI-009 \[P0\]** No student/sensitive data sent to providers
    without approved purpose, provider, contract, lawful basis and
    safeguards.
-   **AI-010 \[P1\]** Critical workflows have non-AI fallback.
-   **AI-011 \[P1\]** Answers from school documents should provide
    source references.
-   **AI-012 \[P1\]** Support retention, deletion and opt-out controls.

### 7.23 System Management

-   **SYS-001 \[P0\]** Manage accounts, invitations, roles and account
    state.
-   **SYS-002 \[P0\]** Provide permission matrix and role assignment.
-   **SYS-003 \[P0\]** Maintain protected/tamper-evident critical audit
    events.
-   **SYS-004 \[P1\]** Search events by actor, action, entity, date and
    outcome.
-   **SYS-005 \[P1\]** View login history and active sessions by
    authorized staff.
-   **SYS-006 \[P1\]** Terminate sessions.
-   **SYS-007 \[P1\]** Review lockouts and suspicious activity.
-   **SYS-008 \[P1\]** Controlled import/export with validation and
    history.
-   **SYS-009 \[P1\]** Monitor backups and restore-test status.
-   **SYS-010 \[P1\]** Monitor integrations and background jobs.
-   **SYS-011 \[P1\]** Provide health and error monitoring.
-   **SYS-012 \[P0\]** Sensitive actions require configured approval.
-   **SYS-013 \[P0\]** Ordinary administrators cannot silently
    alter/delete audit history.
-   **SYS-014 \[P1\]** Support export and account closure according to
    retention policy.

### 7.24 Settings

-   **SET-001 \[P0\]** School profile, address, contacts, academic year
    and time zone.
-   **SET-002 \[P1\]** Logo, brand colours, typography and themes.
-   **SET-003 \[P0\]** Levels, classes, sections, subjects, terms and
    working days.
-   **SET-004 \[P1\]** Admission status, eligibility, documents and
    fees.
-   **SET-005 \[P0\]** Fee heads, structures, due dates, payment terms,
    late fees and concessions.
-   **SET-006 \[P1\]** Hostel configuration, gender separation, room
    categories, capacity, leave, curfew and fees.
-   **SET-007 \[P1\]** Transport routes, stops, vehicles and fee bands.
-   **SET-008 \[P1\]** Notification providers, templates and triggers.
-   **SET-009 \[P1\]** Website content, navigation and publishing
    rights.
-   **SET-010 \[P2\]** AI providers, models, usage and retention.
-   **SET-011 \[P0\]** Password, session, login and privileged-access
    policy.
-   **SET-012 \[P0\]** Language, time zone, date/time, currency and
    theme.
-   **SET-013 \[P1\]** Student ID/admission number formats.
-   **SET-014 \[P1\]** Guardian verification and pickup authorization.
-   **SET-015 \[P1\]** Promotion, grading and result approval.
-   **SET-016 \[P1\]** Attendance correction and late rules.
-   **SET-017 \[P1\]** Scholarships, discounts, installments and
    refunds.
-   **SET-018 \[P1\]** Privacy, consent, retention and access review.
-   **SET-019 \[P1\]** Approval workflows and escalation.
-   **SET-020 \[P0\]** Validate and audit configuration changes.
-   **SET-021 \[P1\]** Version/effective-date policy-sensitive settings.
-   **SET-022 \[P0\]** Prevent unauthorized configuration changes.

------------------------------------------------------------------------

## 8. Core Workflows

### 8.1 Admission to enrolment

``` text
Public Enquiry
  → Admission Window Check
  → Application (only when enabled)
  → Documents and Verification
  → Eligibility / Assessment (if configured)
  → Authorized Decision
  → Offer and Guardian Acceptance
  → Fee Assessment / Payment
  → Student Record
  → Guardian Verification
  → Class/Section Allocation
  → Account Provisioning
```

When admission is closed, only the enquiry or informational flow is
available.

### 8.2 Academic year rollover

1.  Authorized administrator starts rollover.
2.  System validates outstanding tasks.
3.  Promotion/retention recommendations are reviewed.
4.  Authorized staff approve outcomes.
5.  New academic year/classes/sections/subjects are prepared.
6.  New student assignments are created.
7.  Timetables and teacher assignments are published.
8.  Prior-year history remains unchanged.
9.  Rollover summary and exceptions are archived.

### 8.3 Attendance

`Open Register → Select Date/Class → Record → Validate → Submit → Notify (if configured) → Correction Request → Approval → Audit`

### 8.4 Examination

`Create Exam → Schedule → Attendance → Marks Entry → Validation → Verification/Moderation → Approval → Publish → Parent/Student Access → Archive`

### 8.5 Fee collection

`Configure Fee → Generate Demand → Notify Guardian → Receive Payment → Reconcile → Issue Receipt → Update Balance → Report`

Refund/reversal is a separate approved workflow.

### 8.6 Hostel leave and return

`Leave Request → Policy Check → Guardian Approval (if required) → Warden Approval → Outpass → Exit Verification → Return Check-in → Close → Notify`

Emergency override requires a documented reason and post-event audit.

### 8.7 Student pickup

`Pickup Request/Authorization → Verify Person → Verify Student → Record Handover → Timestamp/Staff Identity → Notify Guardian (if configured)`

Unverified visitors must never receive a student.

### 8.8 Sensitive incident

`Report → Restricted Case → Triage → Authorized Assignment → Investigation/Support → Escalation → Resolution → Restricted Closure → Retention`

### 8.9 Website publishing

`Draft → Editorial Review → Approval → Schedule/Publish → Monitor → Revise/Unpublish`

------------------------------------------------------------------------

## 9. Data Requirements and Governance

### 9.1 Core domains

Institution/configuration; users/roles/permissions/sessions;
students/guardians; staff/employment; admissions/documents; academic
years/classes/subjects/timetables; attendance/leave;
exams/marks/results; fee demands/transactions/receipts/refunds/deposits;
hostel; transport; library; inventory/assets; safety/medical/welfare;
communications; CMS/media; audit/integrations/system operations.

### 9.2 Data quality

Validate required fields and formats; generate unique identifiers;
detect duplicates; preserve academic-year history; validate imports
before commit; use controlled financial/exam corrections; consistently
handle time zones. Bulk import must include preview, error report and
confirmation.

### 9.3 Classification

-   Public: approved website content.
-   Internal: routine operational information.
-   Confidential: student, guardian, staff and financial records.
-   Restricted: medical, counselling, safeguarding, authentication
    secrets and highly sensitive incidents.

Classification drives access, export, retention and logging.

### 9.4 Retention

Retention periods require school/legal review; do not invent statutory
periods. Support category-based schedules, legal holds, archival,
approved deletion/anonymization, deletion evidence and restrictions on
deleting financial, academic, audit or safeguarding records.

### 9.5 Documents and uploads

Validate type/size/content; reject unsafe files; store outside public
paths by default; authorize every download; scan where available; record
uploader/time/entity/category; support versions for important documents;
avoid private file URLs in public pages/logs.

------------------------------------------------------------------------

## 10. Non-Functional Requirements

### 10.1 Security

-   **NFR-SEC-001** HTTPS for production traffic.
-   **NFR-SEC-002** Modern password hashing; never plaintext or
    reversible password storage.
-   **NFR-SEC-003** Secrets in managed environment storage, never
    source/client bundles.
-   **NFR-SEC-004** Server-side authorization on every protected
    operation.
-   **NFR-SEC-005** Protect against injection, XSS, CSRF where
    applicable, SSRF, broken access control, IDOR and unsafe uploads.
-   **NFR-SEC-006** Rate limiting and abuse protection for login, public
    forms and sensitive endpoints.
-   **NFR-SEC-007** Secure cookie/session settings and appropriate
    rotation/revocation.
-   **NFR-SEC-008** Least privilege for database, hosting, integrations
    and staff.
-   **NFR-SEC-009** Security logs must not contain passwords, tokens or
    unnecessary sensitive data.
-   **NFR-SEC-010** Dependency and vulnerability checks in CI.
-   **NFR-SEC-011** Critical security findings block release unless
    formally risk-accepted.
-   **NFR-SEC-012** MFA for privileged roles where approved/supported.

### 10.2 Privacy and child protection

-   **NFR-PRV-001** Collect only necessary data for defined school
    purposes.
-   **NFR-PRV-002** Child-appropriate defaults and restricted student
    communication.
-   **NFR-PRV-003** Verify guardian relationships and permissions.
-   **NFR-PRV-004** Restrict medical, counselling and safeguarding data.
-   **NFR-PRV-005** Maintain consent/preferences where applicable.
-   **NFR-PRV-006** Reports, exports, notifications and AI inherit
    source-record access limits.
-   **NFR-PRV-007** Provide approved retention/deletion controls.
-   **NFR-PRV-008** No unrelated advertising or profiling using student
    data.
-   **NFR-PRV-009** Review third-party processors before sharing
    personal data.
-   **NFR-PRV-010** Privacy incidents must be traceable and escalatable.

### 10.3 Performance

Proposed targets, to be validated with an agreed workload: -
**NFR-PERF-001** Common authenticated page interactions: target ≤2.5
seconds at p95 under normal agreed load. - **NFR-PERF-002** Common read
APIs: target ≤1 second at p95, excluding complex reports/provider
latency. - **NFR-PERF-003** Long imports/exports/reports run
asynchronously with status. - **NFR-PERF-004** Large tables use
pagination or bounded retrieval. - **NFR-PERF-005** Optimize and
responsively serve images/media. - **NFR-PERF-006** Avoid unbounded
report queries; require useful filters/date limits. - **NFR-PERF-007**
Load targets are validated in technical design and performance testing.

These are targets, not measured guarantees.

### 10.4 Reliability and availability

-   **NFR-REL-001** Critical workflows fail safely and preserve
    integrity.
-   **NFR-REL-002** Provider failure cannot corrupt school records.
-   **NFR-REL-003** Notification failures are recorded and retried by
    policy.
-   **NFR-REL-004** Critical operations are idempotent or protected from
    duplicate submission.
-   **NFR-REL-005** Transactions protect financial, allocation and
    result operations.
-   **NFR-REL-006** Health checks and error monitoring are provided.
-   **NFR-REL-007** Backup and restore-test status are monitored.
-   **NFR-REL-008** RPO/RTO must be approved before production.

### 10.5 Scalability

-   **NFR-SCL-001** Support growth in students, guardians, staff, years,
    files and transactions without redesigning identity/record models.
-   **NFR-SCL-002** Use background processing for long-running work.
-   **NFR-SCL-003** Isolate integrations behind service boundaries.
-   **NFR-SCL-004** Measure access patterns before introducing
    caches/search infrastructure.
-   **NFR-SCL-005** Multi-school tenancy is not a first-release
    requirement.

### 10.6 Accessibility and usability

-   **NFR-UX-001** Target WCAG 2.2 AA, subject to validation.
-   **NFR-UX-002** Essential workflows are keyboard accessible.
-   **NFR-UX-003** Forms have labels, validation and understandable
    errors.
-   **NFR-UX-004** Colour is never the only status indicator.
-   **NFR-UX-005** Tables, dialogs, navigation and forms work on small
    screens.
-   **NFR-UX-006** Provide loading, empty, success, warning and error
    states.
-   **NFR-UX-007** Destructive/consequential actions require clear
    confirmation.
-   **NFR-UX-008** Language is clear for parents, students and staff.

### 10.7 Compatibility and localization

-   **NFR-COMP-001** Support current stable Chromium-based browsers,
    Firefox and Safari per test matrix.
-   **NFR-COMP-002** Support desktop, tablet and mobile web.
-   **NFR-COMP-003** Initial language `en-IN`.
-   **NFR-COMP-004** Allow future localization, including Tamil, without
    redesigning content storage.
-   **NFR-COMP-005** Default timezone Asia/Kolkata; formats
    configurable.
-   **NFR-COMP-006** INR baseline and Indian number formatting where
    appropriate.

### 10.8 Maintainability and observability

-   **NFR-MNT-001** Documented conventions, modular boundaries and
    automated quality checks.
-   **NFR-MNT-002** Separate business rules from presentation.
-   **NFR-MNT-003** Automated tests for critical workflows.
-   **NFR-MNT-004** Correlated error logs without secrets/unnecessary
    personal data.
-   **NFR-MNT-005** Observe health, jobs and integration status.
-   **NFR-MNT-006** Audit and, where appropriate, reverse configuration
    changes.
-   **NFR-MNT-007** Keep technical documentation aligned with behavior.

### 10.9 Backup and disaster recovery

-   **NFR-DR-001** Documented production backup schedule.
-   **NFR-DR-002** Encrypted, access-restricted backups.
-   **NFR-DR-003** Documented and periodically tested restore procedure.
-   **NFR-DR-004** Approved RPO/RTO.
-   **NFR-DR-005** Alert on backup failure.
-   **NFR-DR-006** Recovery tests cover database, documents and required
    configuration.

### 10.10 Auditability

-   **NFR-AUD-001** Critical events record actor, action, target, time
    and outcome.
-   **NFR-AUD-002** Sensitive changes record reason and approval.
-   **NFR-AUD-003** Protect audit history against ordinary user
    alteration.
-   **NFR-AUD-004** Audit access to restricted records where
    appropriate.
-   **NFR-AUD-005** Restrict audit search/export.

------------------------------------------------------------------------

## 11. UX and Visual Design Baseline

The product must look like a premium, established educational
institution---not a technology startup or AI product.

Brand direction: - Primary navy `#142747` - Deep navy `#0B1930` -
Burgundy `#8B3A45` - Soft burgundy `#F5EDEF` - Ivory `#F9F5EF` - White
`#FFFFFF` - Slate `#64748B` - Border `#E2E8F0` - Inter for UI/content; a
traditional serif may be used selectively for crest/wordmark.

Avoid neon, glow, circuit-board motifs and excessive gradients. Logo
direction: academic crest with traditional symbolism such as open book,
torch and laurel. Asset variants: primary, dark, burgundy-background,
monochrome and icon/favicon.

Public site: clear identity/navigation, approved imagery, accurate
facility descriptions, accessible forms and no fabricated
accreditation/testimonials. ERP: navy sidebar, white top bar/cards,
ivory page background, restrained burgundy active states. Consistent
tables, filters, forms, status badges, dialogs and responsive
navigation. Dense tables scroll within their own content region.

Design system deliverables: tokens, typography, semantic colours,
spacing/grid, forms, buttons, tables, filters, pagination, dialogs,
drawers, alerts, toasts, navigation, breadcrumbs, charts, cards,
breakpoints, accessibility states and interaction patterns.

## 12. Integrations

Potential categories: email, SMS, payment gateway, file/object storage,
error monitoring, backup storage, optional search, optional AI provider,
optional GPS/transport tracking, optional identity/MFA provider.

No vendor is selected by this PRD. Each integration requires
purpose/owner, data classification, authentication, secrets,
failure/retry, quotas, cost, data location/retention, privacy/contract
review, sandbox/testing and exit strategy.

## 13. Delivery Strategy

The complete scope is the product target; delivery is phased.

### Phase 0 --- Product and governance

Confirm scope, stakeholders, JSON/demo values, day/residential status,
hostel decision, roles, policy owners, compliance review and PRD
approval.

### Phase 1 --- Foundation

Repository/environments; authentication; RBAC; audit; school
configuration; academic-year foundation; design system; application
shell; error handling; logging; tests; CI.

### Phase 2 --- Core school operations

Students; verified guardians; staff; classes/sections/subjects;
admissions/enquiries; attendance; basic communications; public
website/CMS.

### Phase 3 --- Academic operations

Timetables; assignments; lesson plans; examinations/results; report
cards; promotion and year rollover.

### Phase 4 --- Finance and operations

Fee demands/payments/receipts/refunds; transport; library;
reception/visitors; inventory/facilities.

### Phase 5 --- Student care and residential operations

Safety/welfare; pickup authorization; hostel only after approval;
HR/payroll; alumni.

### Phase 6 --- Reporting and optional intelligence

Advanced reports; analytics; optional AI document search/drafting with
governance.

### Phase 7 --- Production readiness

QA/regression; security/privacy; performance/accessibility; backup/DR;
UAT; migration rehearsal; deployment and operational handover.

### MVP recommendation

Prioritize authentication/RBAC/audit; school settings/year;
student/guardian records; staff/classes; admissions/enquiries;
attendance; fee demands/payment recording/receipts; core website/CMS;
notifications; basic reports/backups. Guardian verification, student
safety and audit foundations are not optional and must not be postponed.

## 14. Acceptance Criteria

Production readiness requires: 1. Internal accounts provisioned by
authorized workflows; public self-signup disabled. 2. Server-side
authorization on all protected APIs/routes. 3. Parent access limited to
verified linked students and permitted data. 4. Student access
stage-aware and never administrative. 5. Public site exposes no private
ERP data. 6. Closed/disabled admissions reject submissions. 7. Student
lifecycle and history work. 8. Attendance corrections are approved and
audited. 9. Results cannot publish without configured approval. 10.
Financial records distinguish demands, transactions, receipts, refunds
and deposits. 11. Refunds and posted transaction corrections are
controlled and audited. 12. If hostel enabled, boys/girls access is
separated and bed allocation cannot double-book. 13. Pickup/leave
verifies authorized persons and approvals. 14. Sensitive
safety/medical/counselling records are restricted and audited. 15.
Authorized staff can manage public content via CMS. 16. Critical
notification delivery/failure is tracked where provider supports it. 17.
Reports/exports enforce source-record permissions. 18. Backups
configured and restore test completed. 19. Critical workflows have
automated tests and UAT evidence. 20. No unresolved critical security
issue at release. 21. Demo/unverified institutional claims are not
published as facts. 22. Operational owners, support and escalation are
documented.

## 15. Testing Requirements

QA must include unit, integration, API contract, end-to-end,
permission-negative, data-isolation, import/export, financial
reconciliation/refund, academic rollover, accessibility,
responsive/browser, performance/load, security/dependency, backup
restoration and role-based UAT testing.

End-to-end scenarios must include admission, guardian access,
attendance, examinations, fees, hostel leave (if enabled) and student
pickup. Use synthetic or anonymized test data. Production student
records must not be copied to development/test without approved
safeguards.

## 16. Risks and Mitigations

  -----------------------------------------------------------------------
  Risk                    Impact                  Mitigation
  ----------------------- ----------------------- -----------------------
  Demo data mistaken for  Public misinformation   Verification and
  verified facts                                  publication approval

  Hostel conflicts with   Wrong operational       Keep disabled until
  source day-school       assumptions             approved
  setting                                         

  Unverified age policy   Incorrect eligibility   Configurable engine and
                                                  competent-authority
                                                  verification

  Excessive permissions   Privacy/safety exposure Least privilege, record
                                                  scope, access reviews

  Incorrect guardian      Unauthorized access     School verification and
  linkage                                         audit

  Financial errors        Loss/disputes           Transaction lifecycle,
                                                  reconciliation,
                                                  approvals

  Post-publication marks  Academic integrity      Versioning, approval
  changes                                         and audit

  Provider outage         Workflow interruption   Retry, queue, fallback
                                                  and monitoring

  AI                      Harmful output          Optional, scoped,
  hallucination/privacy                           human-reviewed,
  exposure                                        minimized data

  Excessive scope         Delay/quality loss      Phased releases and
                                                  gates

  Weak backups            Data loss               Monitoring and restore
                                                  tests

  Policy changes          Outdated behavior       Effective-dated
                                                  settings and version
                                                  history
  -----------------------------------------------------------------------

## 17. Assumptions and Dependencies

1.  Initial deployment serves one school.
2.  English is the initial language.
3.  INR and Asia/Kolkata are defaults.
4.  Academic year 2027--2028 is initial baseline.
5.  JSON is a configuration source, not a full specification; values
    require verification.
6.  School appoints owners for admissions, academics, finance, HR,
    student safety, IT and public content.
7.  School approves fees, age eligibility, privacy/retention, hostel
    policies and financial controls.
8.  External vendors and credentials are selected separately.
9.  Hosting, data location, backup ownership and incident response are
    approved before production.
10. Core operations remain usable if optional AI/third-party services
    fail.

## 18. Open Decisions and Approval Register

  ----------------------------------------------------------------------------------
  ID                Decision                  Current state     Gate/owner
  ----------------- ------------------------- ----------------- --------------------
  OD-001            Day-only or residential   Source says Day   Management, before
                    school?                   School; hostel    hostel
                                              added to project  
                                              scope             

  OD-002            Are boys'/girls' hostels  Proposed          Management, before
                    operational and approved?                   activation/public
                                                                page

  OD-003            Are facilities, staffing  Proposed          Management/safety
                    and safety procedures                       
                    verified?                                   

  OD-004            Are hostel fees approved? Illustrative only Finance/management

  OD-005            Are contact and           Demo JSON         Management
                    leadership details                          
                    genuine/public?                             

  OD-006            Official                  IDs null,         Compliance owner
                    affiliation/recognition   NOT_ASSIGNED      
                    status?                                     

  OD-007            Final admission age       Configurable      School/competent
                    rules/cutoff?             engine proposed   authority

  OD-008            Final subjects, streams   Initial JSON      Academic leadership
                    and grading?              catalogue         

  OD-009            Approved fee schedules,   Demo values       Finance
                    discounts, late                             
                    fees/refunds?                               

  OD-010            Guardian/student          Controlled model  Safeguarding owner
                    communication policy?     proposed          

  OD-011            Privacy notices and       Undecided         Legal/privacy owner
                    retention periods?                          

  OD-012            Payment, email and SMS    Not selected      IT/finance
                    vendors?                                    

  OD-013            Production RPO/RTO and    Not approved      Management/IT
                    uptime target?                              

  OD-014            MFA policy?               Recommended for   IT/management
                                              privileged roles  

  OD-015            Statutory                 Basic HR/payroll  Finance/HR
                    accounting/payroll        scope             
                    required?                                   

  OD-016            GPS/live transport        Optional          Management/privacy
                    tracking?                                   

  OD-017            Which AI features are     Optional,         Management/privacy
                    approved?                 disabled by       
                                              default           

  OD-018            Tamil UI required in      English initially Management
                    first release?                              

  OD-019            Native mobile apps or     Responsive web    Product owner
                    responsive web?           baseline          

  OD-020            Production domain, logo   Assets/paths need Management/brand
                    and official media?       confirmation      owner
  ----------------------------------------------------------------------------------

Release-blocking decisions: verified institutional/compliance claims
before publication; approved age policy before automated eligibility;
approved fees before billing; guardian/pickup policy before handover;
privacy/retention before processing real student data; hostel approval
before activation; approved security/backup/recovery before production.

## 19. Derived Project Documentation

Maintain these linked artifacts: 1. `PRD.md` --- this document. 2.
`SRS.md` --- detailed requirements and use cases. 3.
`SYSTEM_ARCHITECTURE.md` --- boundaries and deployment. 4.
`TECHNICAL_DESIGN.md` --- engineering decisions/patterns. 5.
`DATABASE_DESIGN.md` --- entities, relationships, constraints and
indexes. 6. `ER_DIAGRAM.md` --- logical data model. 7.
`API_SPECIFICATION.md` --- contracts, payloads, errors and
authorization. 8. `RBAC_PERMISSION_MATRIX.md` ---
role/permission/record-scope matrix. 9. `USER_WORKFLOWS.md` --- actors,
states and transitions. 10. `DESIGN_SYSTEM.md` --- tokens and reusable
components. 11. `UI_UX_SPECIFICATION.md` --- screens and interaction
behavior. 12. `TEST_STRATEGY.md` --- test levels, coverage and release
gates. 13. `SECURITY_ARCHITECTURE.md` --- threat model and controls. 14.
`PRIVACY_AND_DATA_GOVERNANCE.md` --- classification, consent, retention
and processors. 15. `INTEGRATION_SPECIFICATION.md` --- external service
contracts. 16. `DEPLOYMENT_AND_OPERATIONS.md` --- environments,
monitoring, backup and incident response. 17.
`IMPLEMENTATION_ROADMAP.md` --- phases, dependencies and backlog. 18.
`DECISION_LOG.md` --- approved decisions, rationale, owner and date. 19.
`RISK_REGISTER.md` --- risks and owners. 20. `UAT_PLAN.md` ---
role-based acceptance scenarios.

Every downstream artifact must trace back to this PRD. Scope changes
require change control.

## 20. Change Control

The PRD owner maintains the canonical version. Every change request
identifies affected requirements, reason, impact, dependencies and
approver. Changes affecting privacy, student safety, fees, eligibility,
examination integrity or access require domain-owner review. Approved
changes update this PRD and affected downstream documents. No silent
reinterpretation; unresolved requirements remain open.

## 21. Definition of Product Completion

Production release requires approved requirements implemented or
formally deferred; release-blocking decisions resolved; functional
acceptance passed; security/privacy/accessibility/performance checks
completed; migration and recovery rehearsed; backup restore verified;
school-role UAT completed; training and operational ownership ready; and
no critical defect or unresolved critical security issue. Deployment
alone is not product completion.

## 22. PRD Approval

**Document:** ANVIL International School ERP --- Product Requirements
Document\
**Version:** 1.0\
**Status:** Baseline for stakeholder review and approval

  Approval role                           Name   Decision   Date
  --------------------------------------- ------ ---------- ------
  Product Owner                                  Pending    
  School Management Representative               Pending    
  Academic Representative                        Pending    
  Finance Representative                         Pending    
  Student Safety/Welfare Representative          Pending    
  Technical Lead                                 Pending    

Approval confirms this document as the agreed product baseline. It does
not convert demo data or proposed policies into verified institutional
facts.

## Appendix A --- Source JSON Inventory

The supplied JSON contains 16 top-level sections: `institution`,
`branding`, `contact`, `leadership`, `institutionalIdentity`,
`admissions`, `academics`, `facilities`, `clubs`, `feeStructure`,
`schoolSchedule`, `departments`, `userRoles`, `systemSettings`,
`compliance`, `metadata`.

The JSON is a configuration baseline, not a complete functional
specification.

Important differences: - Source: `schoolType = Day School`;
`hostelAvailable = false`. Project: hostel capability proposed,
activation conditional on approval. - Source accent: `#D9A52E`. Final
project branding direction: burgundy `#8B3A45`, navy and ivory. - Source
contact/leadership/fee values are demo; compliance IDs are unassigned.
Verify before publication/production.

## Appendix B --- Priority Summary

  Domain                           MVP                       Complete product
  -------------------------------- ------------------------- -------------------
  Authentication, RBAC, audit      P0                        P0
  Student and guardian records     P0                        P0
  Admissions/enquiries             P0/P1                     P1
  Academics                        P0                        P1
  Attendance                       P0                        P1
  Fees/receipts                    P0                        P1
  Examinations                     P1                        P1
  Public website/CMS               P0 foundation             P1
  Safety and pickup                P0 foundation             P1
  Hostel                           Disabled until approved   P1 after approval
  Transport/library                P1                        P1
  HR/payroll                       Limited foundation        P1
  Inventory/facilities/reception   P1                        P1
  Alumni                           P2                        P2
  Reports                          Basic P0/P1               P1/P2
  AI assistance                    Optional/disabled         P2, governed

------------------------------------------------------------------------

**End of PRD v1.0**
