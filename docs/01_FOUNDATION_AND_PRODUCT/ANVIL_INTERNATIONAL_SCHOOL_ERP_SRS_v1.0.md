# ANVIL International School ERP

# Software Requirements Specification (SRS)

**Document ID:** ANV-SRS-001\
**Version:** 1.0\
**Status:** Draft for review and stakeholder approval\
**Prepared:** 05 December 2026\
**Parent document:** ANVIL International School ERP --- PRD v1.0 (review
baseline; approval pending)\
**Institutional configuration source:** `json(1).json`\
**Academic-year baseline:** 2027--2028\
**Environment:** DEMO

------------------------------------------------------------------------

## Document Control

  -----------------------------------------------------------------------
  Field                               Value
  ----------------------------------- -----------------------------------
  Product                             ANVIL International School Digital
                                      Platform and ERP

  Institution                         ANVIL International School

  Institution type                    Private co-educational school

  Curriculum                          CBSE (configuration value; official
                                      affiliation must be verified)

  Education range                     Pre-KG through Grade 12

  Medium                              English

  Location                            Pollachi, Tamil Nadu, India

  Default timezone                    Asia/Kolkata

  Currency                            INR

  Language/locale                     en-IN

  SRS owner                           Product / Project Team

  Approval authority                  Authorized school management and
                                      project owner

  Current status                      Draft; not approved for
                                      implementation baseline
  -----------------------------------------------------------------------

### Revision History

  -----------------------------------------------------------------------
  Version           Date              Description       Status
  ----------------- ----------------- ----------------- -----------------
  1.0               05-12-2026        Initial           Draft for review
                                      consolidated      
                                      system            
                                      requirements      
                                      specification     

  -----------------------------------------------------------------------

### Requirement Language

-   **MUST**: mandatory requirement for the defined release or
    capability.
-   **SHOULD**: recommended requirement; deviations require a documented
    reason.
-   **MAY**: optional capability.
-   **P0**: essential for a safe and usable initial release.
-   **P1**: important capability for the planned product.
-   **P2**: later enhancement or optional capability.
-   **SOURCE**: directly represented in the supplied institutional
    configuration.
-   **PROPOSED**: product capability proposed for the ERP; not proof of
    a current school policy or facility.
-   **PENDING**: requires confirmation by authorized school management,
    a competent authority, or a later design decision.

A requirement marked SOURCE describes configured demo data, not
independently verified institutional fact. A requirement marked PROPOSED
describes expected software capability, not an approved operational
policy.

------------------------------------------------------------------------

# 1. Introduction

## 1.1 Purpose

This Software Requirements Specification defines the externally
observable behaviour, functional capabilities, data handling
expectations, interface requirements, constraints, and quality
requirements for the ANVIL International School ERP.

It is intended to provide a shared and testable baseline for: - Product
owner and school stakeholders. - Business and systems analysts. - UI/UX
designers. - Frontend and backend engineers. - Database and integration
engineers. - Quality assurance and security reviewers. - Deployment and
support teams.

The SRS expands product-level needs into system-level requirements. It
does not prescribe the final database schema, API route design, hosting
provider, or source-code structure. Those belong in subsequent
engineering documents.

## 1.2 Scope

The product consists of five connected areas:

1.  Public Website.
2.  Authentication and Account Access.
3.  School ERP.
4.  System Management.
5.  Application Settings.

The ERP is intended to support the school's administrative, academic,
financial, communication, operational, and student-support activities
across Pre-KG to Grade 12.

The initial institutional configuration describes a day school. Hostel
management is specified as a conditional capability and MUST remain
disabled unless school management verifies that the facilities,
staffing, safeguarding arrangements, operating policies, and fee
schedules are approved.

## 1.3 Product Objectives

The system is intended to: - Centralize school records and operational
workflows. - Reduce duplicate data entry and disconnected
spreadsheets. - Support controlled admissions and student lifecycle
management. - Provide reliable attendance, academic, examination, and
fee records. - Give parents and students appropriately limited access to
relevant information. - Improve staff coordination and communication. -
Provide traceable approvals and administrative actions. - Protect
student, guardian, employee, financial, and institutional information. -
Support configurable school operations without embedding unverified
policy assumptions.

## 1.4 Definitions

  -----------------------------------------------------------------------
  Term                                Meaning
  ----------------------------------- -----------------------------------
  Academic year                       A configured school-year period,
                                      such as 2027--2028

  Student                             A learner enrolled or applying for
                                      enrollment

  Guardian                            A person whose legal or
                                      school-verified relationship
                                      permits specified student-related
                                      access

  Authorized pickup person            A person explicitly approved to
                                      collect a student

  Tenant / institution                The school boundary within which
                                      records and configuration are
                                      managed

  RBAC                                Role-based access control

  Record scope                        The specific records a user may
                                      access, such as assigned classes or
                                      linked children

  PII                                 Personally identifiable information

  Sensitive student data              Student information requiring
                                      restricted access, including
                                      welfare, health, safeguarding, and
                                      disciplinary information

  Audit event                         A traceable record of a relevant
                                      user or system action

  Soft delete                         A reversible or controlled
                                      deactivation that preserves record
                                      history

  Approval workflow                   A process in which an authorized
                                      person reviews and accepts or
                                      rejects a requested action

  Demo data                           Illustrative data that has not been
                                      verified as actual school
                                      information
  -----------------------------------------------------------------------

## 1.5 References and Source Basis

1.  ANVIL institutional configuration supplied as `json(1).json`,
    containing 16 top-level sections: institution, branding, contact,
    leadership, institutionalIdentity, admissions, academics,
    facilities, clubs, feeStructure, schoolSchedule, departments,
    userRoles, systemSettings, compliance, and metadata.
2.  ANVIL International School ERP PRD v1.0, described in project
    planning as a review baseline. Formal PRD approval remains pending.
    The complete PRD file was not available for direct inspection while
    preparing this SRS; therefore, this SRS uses the established project
    scope and the inspectable institutional JSON and must be checked
    against the approved PRD before baseline approval.
3.  Later approved school policies, legal requirements, board
    requirements, and integration specifications, when obtained. These
    are not assumed by this draft.

## 1.6 Document Conventions

Every requirement has a unique ID. Requirement IDs MUST remain stable
across revisions; if a requirement is retired, its ID should not be
reused. A requirement can be decomposed into child requirements where
necessary.

------------------------------------------------------------------------

# 2. Overall System Description

## 2.1 Product Perspective

The product is a school-specific digital platform with a public-facing
information website and a protected ERP workspace.

``` text
Public Website
      |
      +---- Public content and contact
      |
Authentication and Account Access
      |
      +---- Staff workspace
      +---- Parent portal
      +---- Student portal
      |
School ERP
      |
      +---- Administration and academics
      +---- Student and guardian records
      +---- Attendance and examinations
      +---- Finance and operations
      +---- Communication and welfare
      |
System Management and Settings
      |
      +---- Users, permissions, audit, configuration
      |
Institutional Data and Approved Integrations
```

This is a logical view only. It does not prescribe a deployment
topology.

## 2.2 Product Boundaries

### In scope

-   Public school information and content management.
-   Controlled authentication and account lifecycle.
-   School administration and academic configuration.
-   Student, guardian, teacher, and staff records.
-   Admissions and enrollment workflows.
-   Attendance, examinations, and report cards.
-   Fee configuration, collection records, receipts, and refunds.
-   Transport, library, HR/payroll, communication, inventory, and
    facilities capabilities.
-   Student welfare and visitor workflows.
-   Conditional hostel capability.
-   Reporting, permissions, audit, configuration, and operational
    monitoring.

### Out of scope unless separately approved

-   Replacing a statutory accounting or payroll platform.
-   Government or board integrations not explicitly specified and
    approved.
-   A public student directory.
-   Public self-registration for staff ERP accounts.
-   Autonomous admission, promotion, disciplinary, or safeguarding
    decisions.
-   Unverified legal eligibility determinations.
-   A live payment gateway before merchant, reconciliation, refund, and
    security requirements are approved.
-   Production use of demo contact details, names, fee values, or
    compliance identifiers without verification.

## 2.3 User Classes

  -----------------------------------------------------------------------
  User class              Main purpose            Typical access scope
  ----------------------- ----------------------- -----------------------
  Super Admin             Platform-level          Institution/system
                          configuration and       scope as explicitly
                          support                 granted

  School Admin            School-wide             School records
                          administration          according to permission

  Correspondent /         Institutional oversight Approved management
  Management                                      dashboards and reports

  Principal               Academic and school     School-wide or
                          oversight               delegated academic
                                                  scope

  Vice Principal          Operational and         Delegated scope
                          academic coordination   

  Head of Department      Department oversight    Assigned department

  Accountant              Finance operations      Fee and finance records

  Admission Officer       Application processing  Admission records

  Teacher                 Teaching and class      Assigned classes,
                          operations              subjects, students

  Class Teacher           Class-level             Assigned class and
                          coordination            students

  Librarian               Library operations      Library catalogue and
                                                  circulation

  Transport Manager       Transport operations    Routes, vehicles,
                                                  assignments

  HR / Payroll Staff      Employee and payroll    Authorized HR/payroll
                          workflows               records

  Hostel Warden           Hostel operations, only Assigned hostel and
                          if enabled              approved scope

  Parent / Guardian       Child-related           Verified linked
                          information and         students only
                          requests                

  Student                 Own learning and school Own record and
                          information             age/grade-appropriate
                                                  functions

  Receptionist            Front-office and        Visitor and limited
                          visitor operations      directory data

  Auditor                 Read-only review        Explicitly approved
                                                  records and audit scope
  -----------------------------------------------------------------------

The supplied JSON defines 14 initial role codes: `SUPER_ADMIN`,
`SCHOOL_ADMIN`, `CORRESPONDENT`, `PRINCIPAL`, `VICE_PRINCIPAL`,
`HEAD_OF_DEPARTMENT`, `ACCOUNTANT`, `ADMISSION_OFFICER`, `TEACHER`,
`CLASS_TEACHER`, `LIBRARIAN`, `TRANSPORT_MANAGER`, `PARENT`, and
`STUDENT`. Additional role templates are proposed, not source-defined.

## 2.4 Operating Environment

The supplied configuration specifies: - Timezone: `Asia/Kolkata`. - Date
format: `DD-MM-YYYY`. - Time format: 12-hour. - Currency: INR. - Locale:
`en-IN`. - Default theme: light. - Supported themes: light and dark. -
Notification channels configured: email, SMS, and in-app. - Academic
year baseline: 2027--2028. - Academic session: June through April. -
Configured working days: Monday through Saturday. - Configured school
hours: 08:30--15:30. - Assembly: 08:30--08:45. - Lunch: 12:30--13:15.

These values MUST be editable through authorized configuration. The
system must not treat them as immutable legal or operational rules.

## 2.5 Constraints

-   The first configuration is DEMO data.
-   No public self-signup for internal ERP users.
-   A user must be authenticated and authorized for protected
    operations.
-   Record-level access must be enforced server-side.
-   The school is configured as a day school and hostel availability is
    false.
-   Admissions are configured as CLOSED and applications are disabled.
-   CBSE affiliation and recognition identifiers are unassigned in the
    supplied configuration.
-   The final technical stack and integration vendors are not fixed by
    this SRS.

## 2.6 Assumptions and Dependencies

-   School management will identify authorized approvers for admissions,
    fees, examinations, HR, student welfare, and configuration.
-   The school will verify actual staff, student, guardian, fee,
    facility, and compliance information before production use.
-   External services will be selected and configured in later design
    phases.
-   Applicable data protection, child safety, education, financial,
    employment, and record-retention obligations will be reviewed by
    qualified stakeholders before production approval.
-   The institution will provide approved policies for attendance,
    grading, promotion, fee concessions, refunds, student pickup,
    visitor access, transport, and any hostel operation.

------------------------------------------------------------------------

# 3. Functional Requirements

## 3.1 Public Website

### 3.1.1 Website Content and Navigation

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-WEB-001             P0                      The system MUST display
                                                  public school
                                                  information without
                                                  exposing protected ERP
                                                  records.

  ANV-WEB-002             P1                      The website MUST
                                                  provide navigation to
                                                  Home, About, Academics,
                                                  Admissions, Hostel,
                                                  Campus & Facilities,
                                                  Clubs & Activities,
                                                  Gallery, News & Events,
                                                  Leadership, Contact,
                                                  and Login.

  ANV-WEB-003             P1                      Authorized content
                                                  editors MUST be able to
                                                  create, edit, preview,
                                                  publish, unpublish, and
                                                  archive supported
                                                  website content.

  ANV-WEB-004             P1                      Published content MUST
                                                  display publication
                                                  status and applicable
                                                  publish/unpublish
                                                  schedule.

  ANV-WEB-005             P1                      The system MUST support
                                                  responsive layouts for
                                                  supported desktop,
                                                  tablet, and mobile
                                                  viewports.

  ANV-WEB-006             P1                      Public pages MUST
                                                  provide meaningful page
                                                  titles, descriptions,
                                                  accessible navigation
                                                  labels, and alternative
                                                  text for meaningful
                                                  images.

  ANV-WEB-007             P1                      The system MUST prevent
                                                  unpublished or draft
                                                  content from appearing
                                                  on public pages.

  ANV-WEB-008             P1                      Public content MUST be
                                                  editable without
                                                  requiring a software
                                                  deployment, subject to
                                                  the approved
                                                  content-management
                                                  design.
  -----------------------------------------------------------------------

### 3.1.2 Public Admissions Status

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-WEB-ADM-001         P0                      When admissions status
                                                  is CLOSED or
                                                  applications are
                                                  disabled, the public
                                                  admissions page MUST
                                                  display the approved
                                                  closed-state message.

  ANV-WEB-ADM-002         P0                      The public website MUST
                                                  NOT accept or persist
                                                  an admission
                                                  application while
                                                  applications are
                                                  disabled.

  ANV-WEB-ADM-003         P1                      The system SHOULD allow
                                                  authorized staff to
                                                  publish future opening
                                                  dates only after
                                                  approval.

  ANV-WEB-ADM-004         P1                      If an opening date is
                                                  marked PROPOSED, the
                                                  website MUST NOT
                                                  present it as a
                                                  confirmed date.

  ANV-WEB-ADM-005         P1                      When admissions are
                                                  enabled, the system
                                                  MUST validate the
                                                  current application
                                                  window and eligible
                                                  classes before
                                                  accepting a submission.
  -----------------------------------------------------------------------

### 3.1.3 Public Hostel Information

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-WEB-HOS-001         P0                      While hostel
                                                  availability is false
                                                  or hostel operations
                                                  are not approved, the
                                                  website MUST NOT
                                                  represent hostel
                                                  accommodation as an
                                                  available school
                                                  service.

  ANV-WEB-HOS-002         P1                      An authorized content
                                                  editor MAY publish a
                                                  clearly labelled
                                                  informational or
                                                  forthcoming page after
                                                  approval.

  ANV-WEB-HOS-003         P0                      Public hostel content
                                                  MUST NOT reveal
                                                  resident names, room
                                                  allocations, warden
                                                  contact details,
                                                  attendance, medical
                                                  records, or security
                                                  arrangements.
  -----------------------------------------------------------------------

### 3.1.4 Contact and Enquiry

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-WEB-CON-001         P1                      The contact page MUST
                                                  display only verified
                                                  and approved public
                                                  contact information.

  ANV-WEB-CON-002         P1                      If an enquiry form is
                                                  enabled, the system
                                                  MUST validate required
                                                  fields and protect
                                                  against automated
                                                  abuse.

  ANV-WEB-CON-003         P1                      Enquiry submissions
                                                  MUST be routed only to
                                                  authorized recipients
                                                  and stored with a
                                                  status and timestamp.

  ANV-WEB-CON-004         P1                      The system MUST NOT
                                                  expose internal
                                                  staff-only contact
                                                  details by default.
  -----------------------------------------------------------------------

## 3.2 Authentication and Account Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-AUTH-001            P0                      The system MUST
                                                  authenticate users
                                                  before granting access
                                                  to protected ERP
                                                  functions.

  ANV-AUTH-002            P0                      The system MUST NOT
                                                  provide public
                                                  self-registration for
                                                  staff or administrative
                                                  ERP accounts.

  ANV-AUTH-003            P0                      Authorized
                                                  administrators MUST be
                                                  able to provision,
                                                  invite, activate,
                                                  suspend, and deactivate
                                                  accounts according to
                                                  permissions.

  ANV-AUTH-004            P0                      The system MUST support
                                                  secure logout and
                                                  session invalidation.

  ANV-AUTH-005            P0                      The system MUST provide
                                                  a password-reset
                                                  process that does not
                                                  disclose whether an
                                                  account exists.

  ANV-AUTH-006            P0                      Password-reset tokens
                                                  MUST expire, be
                                                  single-use, and be
                                                  invalidated after
                                                  successful use.

  ANV-AUTH-007            P0                      The system MUST enforce
                                                  configurable
                                                  authentication and
                                                  password policies.
                                                  Exact policy values are
                                                  PENDING security
                                                  design.

  ANV-AUTH-008            P0                      The system MUST apply
                                                  configurable rate
                                                  limits and temporary
                                                  lockout or equivalent
                                                  abuse controls to
                                                  authentication
                                                  attempts.

  ANV-AUTH-009            P0                      The system MUST record
                                                  relevant authentication
                                                  events, including
                                                  successful login,
                                                  failed login, logout,
                                                  password reset, and
                                                  account state changes.

  ANV-AUTH-010            P0                      The system MUST support
                                                  session expiry and
                                                  revocation by an
                                                  authorized
                                                  administrator.

  ANV-AUTH-011            P1                      The system SHOULD
                                                  support multi-factor
                                                  authentication for
                                                  privileged accounts.

  ANV-AUTH-012            P1                      The system SHOULD
                                                  provide users with a
                                                  view of their active
                                                  sessions and a means to
                                                  revoke eligible
                                                  sessions.

  ANV-AUTH-013            P0                      The system MUST avoid
                                                  revealing sensitive
                                                  account or
                                                  authentication
                                                  information in error
                                                  messages.

  ANV-AUTH-014            P1                      Parent and student
                                                  accounts MUST be
                                                  created or activated
                                                  through a controlled,
                                                  school-approved
                                                  process.

  ANV-AUTH-015            P0                      A deactivated account
                                                  MUST lose access to
                                                  protected functions
                                                  without deleting
                                                  historical business
                                                  records.
  -----------------------------------------------------------------------

## 3.3 User, Role, and Permission Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-IAM-001             P0                      The system MUST support
                                                  role-based permissions
                                                  for protected
                                                  operations.

  ANV-IAM-002             P0                      Permissions MUST be
                                                  checked by the backend
                                                  for every protected
                                                  operation; hiding a UI
                                                  control alone MUST NOT
                                                  be treated as
                                                  authorization.

  ANV-IAM-003             P0                      The system MUST support
                                                  record-level
                                                  restrictions such as
                                                  assigned class,
                                                  department, linked
                                                  child, or assigned
                                                  hostel.

  ANV-IAM-004             P0                      The system MUST deny
                                                  access by default when
                                                  no explicit permission
                                                  or valid scope is
                                                  present.

  ANV-IAM-005             P1                      Authorized
                                                  administrators SHOULD
                                                  be able to create
                                                  custom roles from
                                                  approved permission
                                                  bundles.

  ANV-IAM-006             P0                      The system MUST
                                                  distinguish view,
                                                  create, update,
                                                  delete/deactivate,
                                                  approve, publish,
                                                  export, and
                                                  configuration
                                                  permissions where
                                                  applicable.

  ANV-IAM-007             P0                      The system MUST record
                                                  role and permission
                                                  changes in the audit
                                                  history.

  ANV-IAM-008             P0                      Privileged access MUST
                                                  be limited to the
                                                  minimum scope required
                                                  for the user's duties.

  ANV-IAM-009             P0                      A user MUST NOT grant
                                                  themselves permissions
                                                  unless a separately
                                                  approved and audited
                                                  break-glass process
                                                  explicitly permits it.

  ANV-IAM-010             P1                      The system SHOULD
                                                  support periodic
                                                  permission review and
                                                  reporting of privileged
                                                  accounts.
  -----------------------------------------------------------------------

## 3.4 Administration and Institutional Configuration

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-ADM-001             P0                      Authorized
                                                  administrators MUST be
                                                  able to view and
                                                  maintain institution
                                                  profile fields.

  ANV-ADM-002             P0                      The system MUST support
                                                  academic-year
                                                  configuration and
                                                  lifecycle status.

  ANV-ADM-003             P0                      The system MUST support
                                                  school levels, classes,
                                                  sections, departments,
                                                  and organizational
                                                  units.

  ANV-ADM-004             P1                      The system SHOULD
                                                  support configurable
                                                  school calendar dates,
                                                  working days, holidays,
                                                  and special working
                                                  days.

  ANV-ADM-005             P0                      Changes to
                                                  institutional
                                                  configuration MUST be
                                                  permission-checked and
                                                  audited.

  ANV-ADM-006             P0                      The system MUST
                                                  distinguish proposed,
                                                  draft, approved,
                                                  active, and archived
                                                  configuration where
                                                  applicable.

  ANV-ADM-007             P1                      The system SHOULD
                                                  support configuration
                                                  version history and
                                                  restoration of a prior
                                                  approved version.

  ANV-ADM-008             P0                      The system MUST prevent
                                                  deletion of
                                                  configuration
                                                  referenced by
                                                  historical transactions
                                                  unless a controlled
                                                  migration or archival
                                                  process is used.
  -----------------------------------------------------------------------

## 3.5 Admissions

### 3.5.1 Application Window and Eligibility

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-ADMS-001            P0                      The system MUST
                                                  maintain admission
                                                  status by academic year
                                                  and application window.

  ANV-ADMS-002            P0                      The system MUST reject
                                                  application creation
                                                  when applications are
                                                  disabled or the window
                                                  is closed.

  ANV-ADMS-003            P1                      Authorized staff MUST
                                                  be able to configure
                                                  application windows,
                                                  eligible classes, and
                                                  application modes.

  ANV-ADMS-004            P0                      The system MUST
                                                  distinguish confirmed
                                                  dates from proposed
                                                  dates.

  ANV-ADMS-005            P1                      The system SHOULD
                                                  calculate age on a
                                                  configured cutoff date
                                                  when an age eligibility
                                                  rule has been approved
                                                  and configured.

  ANV-ADMS-006            P0                      The system MUST NOT
                                                  autonomously reject an
                                                  applicant solely on an
                                                  unverified age rule.

  ANV-ADMS-007            P0                      Age eligibility rules
                                                  MUST support effective
                                                  dates, academic year,
                                                  class, cutoff date,
                                                  source/reference,
                                                  exceptions, and
                                                  authorized override
                                                  records.
  -----------------------------------------------------------------------

### 3.5.2 Application Processing

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-ADMS-010            P1                      When enabled, the
                                                  system MUST allow an
                                                  applicant or authorized
                                                  staff member to create
                                                  an application using
                                                  the approved
                                                  application channel.

  ANV-ADMS-011            P1                      The system MUST assign
                                                  a unique application
                                                  reference.

  ANV-ADMS-012            P1                      The system MUST capture
                                                  applicant details,
                                                  requested class,
                                                  guardian details,
                                                  contact information,
                                                  and required
                                                  declarations.

  ANV-ADMS-013            P1                      The system MUST support
                                                  upload and review of
                                                  configured documents,
                                                  including birth
                                                  certificate, transfer
                                                  certificate, academic
                                                  records, photographs,
                                                  guardian details, and
                                                  address proof.

  ANV-ADMS-014            P1                      The system MUST record
                                                  document status as
                                                  pending, accepted,
                                                  rejected, or requiring
                                                  resubmission.

  ANV-ADMS-015            P1                      The system MUST support
                                                  application status
                                                  transitions defined by
                                                  the approved admission
                                                  workflow.

  ANV-ADMS-016            P1                      The system MUST record
                                                  the staff member,
                                                  timestamp, and reason
                                                  for review decisions.

  ANV-ADMS-017            P1                      The system SHOULD
                                                  notify applicants or
                                                  guardians of configured
                                                  status changes.

  ANV-ADMS-018            P1                      The system MUST prevent
                                                  duplicate active
                                                  applications for the
                                                  same applicant and
                                                  academic year according
                                                  to an approved
                                                  duplicate-matching
                                                  policy.

  ANV-ADMS-019            P1                      Authorized staff MUST
                                                  be able to approve,
                                                  reject, waitlist, or
                                                  request information
                                                  only where the assigned
                                                  permission and workflow
                                                  permit.

  ANV-ADMS-020            P1                      An accepted application
                                                  MUST be convertible
                                                  into a student
                                                  enrollment record
                                                  without re-entering
                                                  already verified data.
  -----------------------------------------------------------------------

### 3.5.3 Admission Fees

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-ADMS-030            P1                      The system MUST support
                                                  configured application,
                                                  registration, and
                                                  admission charges when
                                                  admissions are enabled.

  ANV-ADMS-031            P1                      The system MUST record
                                                  payment status
                                                  separately from
                                                  application decision
                                                  status.

  ANV-ADMS-032            P1                      A fee payment MUST be
                                                  linked to the relevant
                                                  applicant/application
                                                  and produce a traceable
                                                  receipt record.

  ANV-ADMS-033            P1                      Waivers and refunds
                                                  MUST require
                                                  appropriate permission
                                                  and an audit reason.
  -----------------------------------------------------------------------

## 3.6 Student Information Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-STU-001             P0                      Authorized staff MUST
                                                  be able to create and
                                                  maintain a student
                                                  profile.

  ANV-STU-002             P0                      Each student MUST have
                                                  a unique institutional
                                                  student identifier.

  ANV-STU-003             P0                      The student record MUST
                                                  support legal name,
                                                  preferred/display name
                                                  where applicable, date
                                                  of birth, contact and
                                                  address details,
                                                  admission details,
                                                  academic placement, and
                                                  status.

  ANV-STU-004             P0                      The system MUST
                                                  validate required
                                                  fields and configured
                                                  formats before saving a
                                                  student record.

  ANV-STU-005             P0                      The system MUST detect
                                                  likely duplicate
                                                  student records and
                                                  require authorized
                                                  resolution rather than
                                                  silently merging
                                                  records.

  ANV-STU-006             P0                      The system MUST support
                                                  student lifecycle
                                                  states such as
                                                  applicant, admitted,
                                                  active, transferred,
                                                  withdrawn, graduated,
                                                  and archived, subject
                                                  to approved
                                                  transitions.

  ANV-STU-007             P0                      The system MUST
                                                  preserve historical
                                                  enrollment, class,
                                                  section, and
                                                  academic-year
                                                  information.

  ANV-STU-008             P0                      Authorized staff MUST
                                                  be able to view a
                                                  student's academic and
                                                  administrative history
                                                  within their permission
                                                  scope.

  ANV-STU-009             P0                      Sensitive student
                                                  information MUST be
                                                  separately permissioned
                                                  from ordinary profile
                                                  information.

  ANV-STU-010             P1                      The system SHOULD
                                                  support student profile
                                                  photographs and
                                                  approved supporting
                                                  documents.

  ANV-STU-011             P0                      The system MUST support
                                                  controlled transfer,
                                                  withdrawal, and
                                                  graduation workflows
                                                  with reason and
                                                  effective date.

  ANV-STU-012             P0                      Student records MUST
                                                  NOT be physically
                                                  deleted as an ordinary
                                                  user action when they
                                                  are referenced by
                                                  attendance, fees,
                                                  exams, or other
                                                  historical records.
  -----------------------------------------------------------------------

## 3.7 Parent and Guardian Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-GRD-001             P0                      The system MUST support
                                                  multiple verified
                                                  parents or guardians
                                                  linked to one student.

  ANV-GRD-002             P0                      The system MUST support
                                                  one verified guardian
                                                  linked to multiple
                                                  students.

  ANV-GRD-003             P0                      A guardian relationship
                                                  MUST be verified
                                                  through a
                                                  school-approved process
                                                  before portal access is
                                                  granted.

  ANV-GRD-004             P0                      Matching phone number,
                                                  surname, or address
                                                  alone MUST NOT be
                                                  sufficient to establish
                                                  a guardian
                                                  relationship.

  ANV-GRD-005             P0                      The relationship record
                                                  MUST support
                                                  relationship type,
                                                  primary/secondary
                                                  designation, legal
                                                  guardian status where
                                                  relevant, verification
                                                  status, effective
                                                  dates, and access
                                                  status.

  ANV-GRD-006             P0                      The system MUST support
                                                  authorized pickup
                                                  persons separately from
                                                  general guardianship.

  ANV-GRD-007             P0                      Pickup authorization
                                                  MUST support validity
                                                  dates, restrictions,
                                                  verification evidence,
                                                  and revocation.

  ANV-GRD-008             P0                      Authorized staff MUST
                                                  be able to suspend or
                                                  revoke a guardian's
                                                  access when an approved
                                                  reason exists.

  ANV-GRD-009             P0                      A guardian MUST see
                                                  only the students and
                                                  fields permitted by
                                                  verified relationship
                                                  and policy.

  ANV-GRD-010             P1                      The system SHOULD
                                                  support guardian
                                                  communication
                                                  preferences and consent
                                                  records.

  ANV-GRD-011             P0                      Disputed or unclear
                                                  guardianship MUST be
                                                  flagged for authorized
                                                  manual review rather
                                                  than resolved
                                                  automatically.
  -----------------------------------------------------------------------

## 3.8 Student and Guardian Portal

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-PORT-001            P0                      A parent/guardian
                                                  portal MUST display
                                                  only verified
                                                  linked-student
                                                  information permitted
                                                  by policy.

  ANV-PORT-002            P1                      The portal SHOULD
                                                  display attendance,
                                                  timetable,
                                                  announcements,
                                                  examination results,
                                                  fee status, and
                                                  approved school
                                                  communications.

  ANV-PORT-003            P1                      The portal SHOULD allow
                                                  guardians to submit
                                                  configured requests
                                                  such as leave or
                                                  profile corrections.

  ANV-PORT-004            P0                      Requests submitted by a
                                                  guardian MUST enter the
                                                  relevant
                                                  review/approval
                                                  workflow and MUST NOT
                                                  directly modify
                                                  protected school
                                                  records.

  ANV-PORT-005            P0                      A student portal MUST
                                                  expose only the
                                                  student's own records
                                                  and
                                                  age/grade-appropriate
                                                  functions.

  ANV-PORT-006            P0                      The system MUST support
                                                  configurable access
                                                  profiles by school
                                                  stage or grade.

  ANV-PORT-007            P0                      Pre-KG students MUST
                                                  NOT receive independent
                                                  accounts by default
                                                  unless school
                                                  management explicitly
                                                  approves a supervised
                                                  arrangement.

  ANV-PORT-008            P1                      LKG/UKG access SHOULD
                                                  be limited and
                                                  supervised.

  ANV-PORT-009            P1                      Grades 1--5 SHOULD use
                                                  guided access with
                                                  substantial guardian
                                                  involvement.

  ANV-PORT-010            P1                      Grades 6--8 MAY receive
                                                  broader learning and
                                                  timetable access while
                                                  retaining required
                                                  guardian controls.

  ANV-PORT-011            P1                      Grades 9--10 and 11--12
                                                  MAY receive
                                                  progressively broader
                                                  academic access
                                                  according to approved
                                                  school policy.

  ANV-PORT-012            P0                      Student accounts MUST
                                                  NOT receive
                                                  administrative
                                                  privileges by virtue of
                                                  age or grade.
  -----------------------------------------------------------------------

## 3.9 Academic Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-ACAD-001            P0                      Authorized users MUST
                                                  be able to configure
                                                  academic years, school
                                                  levels, classes, and
                                                  sections.

  ANV-ACAD-002            P0                      The system MUST support
                                                  the configured Pre-KG,
                                                  LKG, UKG, and Grades
                                                  1--12 structure.

  ANV-ACAD-003            P0                      The system MUST support
                                                  subject configuration
                                                  by class, grade, and
                                                  applicable stream.

  ANV-ACAD-004            P1                      The system SHOULD
                                                  support
                                                  Science-Mathematics,
                                                  Science-Biology, and
                                                  Commerce stream
                                                  configuration for
                                                  Grades 11--12.

  ANV-ACAD-005            P0                      The system MUST support
                                                  class-section
                                                  assignment of students
                                                  for an academic year.

  ANV-ACAD-006            P0                      The system MUST
                                                  maintain historical
                                                  class and section
                                                  assignments.

  ANV-ACAD-007            P1                      Authorized staff SHOULD
                                                  be able to assign
                                                  teachers to subjects,
                                                  classes, and sections.

  ANV-ACAD-008            P1                      The system SHOULD
                                                  support timetable
                                                  creation and conflict
                                                  validation.

  ANV-ACAD-009            P1                      Timetable validation
                                                  SHOULD identify
                                                  teacher, room, class,
                                                  and time-slot
                                                  conflicts.

  ANV-ACAD-010            P0                      Academic configuration
                                                  changes MUST be audited
                                                  and MUST NOT silently
                                                  rewrite historical
                                                  academic records.

  ANV-ACAD-011            P1                      The system SHOULD
                                                  support configured
                                                  curriculum subject
                                                  lists while allowing
                                                  authorized changes with
                                                  effective dates.
  -----------------------------------------------------------------------

## 3.10 Attendance Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-ATT-001             P0                      Authorized teachers or
                                                  staff MUST be able to
                                                  record attendance for
                                                  assigned students,
                                                  class, date, and
                                                  configured session.

  ANV-ATT-002             P0                      The system MUST prevent
                                                  duplicate attendance
                                                  entries for the same
                                                  student, date, class,
                                                  and attendance session.

  ANV-ATT-003             P0                      Attendance status
                                                  values MUST be
                                                  configurable and
                                                  documented before
                                                  production use.

  ANV-ATT-004             P0                      The system MUST record
                                                  who submitted
                                                  attendance and when it
                                                  was submitted.

  ANV-ATT-005             P0                      Changes to submitted
                                                  attendance MUST
                                                  preserve the original
                                                  value, changed value,
                                                  actor, timestamp, and
                                                  reason.

  ANV-ATT-006             P0                      Attendance correction
                                                  MUST follow an approved
                                                  permission or approval
                                                  workflow.

  ANV-ATT-007             P1                      The system SHOULD
                                                  support late arrival,
                                                  early departure, and
                                                  partial-session
                                                  attendance if approved.

  ANV-ATT-008             P1                      The system SHOULD
                                                  calculate attendance
                                                  summaries for
                                                  configured periods.

  ANV-ATT-009             P1                      The system SHOULD
                                                  notify guardians of
                                                  configured attendance
                                                  events.

  ANV-ATT-010             P0                      Attendance reports MUST
                                                  be scoped to authorized
                                                  classes, students, and
                                                  roles.

  ANV-ATT-011             P1                      Staff attendance MAY be
                                                  supported through a
                                                  separate staff
                                                  attendance workflow.
  -----------------------------------------------------------------------

## 3.11 Examination and Result Management

  ------------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- ------------------------
  ANV-EXM-001             P0                      Authorized examination
                                                  staff MUST be able to
                                                  configure examination
                                                  events and applicable
                                                  classes/subjects.

  ANV-EXM-002             P0                      The system MUST support
                                                  maximum marks,
                                                  assessment components,
                                                  grading configuration,
                                                  and applicable academic
                                                  year.

  ANV-EXM-003             P0                      The system MUST validate
                                                  entered marks against
                                                  configured maximums and
                                                  permitted values.

  ANV-EXM-004             P0                      The system MUST
                                                  distinguish draft,
                                                  submitted, approved,
                                                  published, and amended
                                                  result states.

  ANV-EXM-005             P0                      Teachers MUST only enter
                                                  or edit marks for
                                                  assigned
                                                  subjects/classes within
                                                  the configured entry
                                                  window.

  ANV-EXM-006             P0                      Result approval MUST be
                                                  restricted to authorized
                                                  roles.

  ANV-EXM-007             P0                      Published results MUST
                                                  NOT be silently
                                                  modified; amendments
                                                  MUST be traceable and
                                                  permission-controlled.

  ANV-EXM-008             P1                      The system SHOULD
                                                  generate student report
                                                  cards from approved
                                                  result data.

  ANV-EXM-009             P1                      The system SHOULD
                                                  support class-level and
                                                  student-level result
                                                  summaries.

  ANV-EXM-010             P0                      Guardians and students
                                                  MUST see results only
                                                  after publication and
                                                  only within their access
                                                  scope.

  ANV-EXM-011             P1                      The system SHOULD
                                                  support configurable
                                                  promotion
                                                  recommendations and
                                                  approval workflows.

  ANV-EXM-012             P0                      Student promotion MUST
                                                  NOT be based on an
                                                  unapproved hard-coded
                                                  rule.
  ------------------------------------------------------------------------

## 3.12 Fees and Finance

### 3.12.1 Fee Configuration and Billing

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-FEE-001             P0                      Authorized finance
                                                  users MUST be able to
                                                  configure fee heads,
                                                  amounts, frequency,
                                                  applicability, and
                                                  effective academic
                                                  year.

  ANV-FEE-002             P0                      The system MUST support
                                                  class-specific annual
                                                  tuition amounts.

  ANV-FEE-003             P0                      The system MUST support
                                                  one-time, annual,
                                                  monthly, term-wise, and
                                                  other approved fee
                                                  frequencies.

  ANV-FEE-004             P0                      The system MUST support
                                                  configured term
                                                  schedules and
                                                  percentage allocations.

  ANV-FEE-005             P0                      The system MUST support
                                                  transport charges by
                                                  approved distance slab
                                                  or configured transport
                                                  plan.

  ANV-FEE-006             P0                      The system MUST
                                                  preserve historical fee
                                                  schedules used to
                                                  create prior invoices.

  ANV-FEE-007             P0                      The system MUST
                                                  calculate billed
                                                  amounts using the
                                                  applicable approved fee
                                                  configuration and
                                                  student assignment.

  ANV-FEE-008             P0                      The system MUST support
                                                  scholarships,
                                                  concessions, waivers,
                                                  and installment plans
                                                  only through authorized
                                                  configuration and
                                                  approval.

  ANV-FEE-009             P0                      The system MUST show
                                                  the fee breakdown, due
                                                  date, billed amount,
                                                  adjustments, payments,
                                                  and outstanding
                                                  balance.
  -----------------------------------------------------------------------

### 3.12.2 Payments, Receipts, and Refunds

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-FEE-020             P0                      Authorized finance
                                                  users MUST be able to
                                                  record payments against
                                                  the correct student and
                                                  fee account.

  ANV-FEE-021             P0                      Each successful payment
                                                  record MUST have a
                                                  unique transaction
                                                  reference.

  ANV-FEE-022             P0                      The system MUST prevent
                                                  duplicate payment
                                                  posting for the same
                                                  confirmed transaction
                                                  reference.

  ANV-FEE-023             P0                      The system MUST
                                                  generate a receipt
                                                  containing institution
                                                  details, receipt
                                                  number, payer/student
                                                  reference, amount,
                                                  date, payment method,
                                                  and fee allocation.

  ANV-FEE-024             P0                      The system MUST support
                                                  partial payments when
                                                  permitted by the fee
                                                  policy.

  ANV-FEE-025             P0                      The system MUST
                                                  maintain payment status
                                                  separately from invoice
                                                  status.

  ANV-FEE-026             P0                      Refunds and reversals
                                                  MUST require
                                                  authorization, reason,
                                                  and traceable reference
                                                  to the original
                                                  payment.

  ANV-FEE-027             P0                      The system MUST NOT
                                                  erase a posted payment
                                                  to correct an error; it
                                                  MUST use a controlled
                                                  reversal or adjustment
                                                  process.

  ANV-FEE-028             P1                      The system SHOULD
                                                  support payment gateway
                                                  integration after
                                                  provider,
                                                  reconciliation,
                                                  security, and refund
                                                  requirements are
                                                  approved.

  ANV-FEE-029             P1                      The system SHOULD
                                                  support cash, bank
                                                  transfer, cheque, and
                                                  digital payment
                                                  recording where
                                                  approved.

  ANV-FEE-030             P0                      Finance reports MUST
                                                  reconcile billed,
                                                  collected, refunded,
                                                  adjusted, and
                                                  outstanding amounts.
  -----------------------------------------------------------------------

### 3.12.3 Deposits and Financial Controls

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-FEE-040             P0                      Refundable deposits
                                                  MUST be identified
                                                  separately from
                                                  ordinary fee revenue.

  ANV-FEE-041             P0                      Deposit collection,
                                                  adjustment, and refund
                                                  MUST be traceable to
                                                  the relevant
                                                  student/account.

  ANV-FEE-042             P0                      Fee changes MUST not
                                                  retroactively change
                                                  already-issued invoices
                                                  unless an authorized
                                                  adjustment is recorded.

  ANV-FEE-043             P0                      Sensitive financial
                                                  actions MUST be
                                                  permission-controlled
                                                  and audited.

  ANV-FEE-044             P1                      The system SHOULD
                                                  support financial
                                                  exports and period-wise
                                                  collection reports.
  -----------------------------------------------------------------------

**Source configuration note:** The supplied JSON contains annual tuition
values for Pre-KG through Grade 12, one-time and annual additional
charges, transport monthly slabs, and four 25% tuition terms in June,
September, December, and March. These are demo values and MUST be
verified before production billing.

## 3.13 Transport Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-TRN-001             P1                      Authorized transport
                                                  staff MUST be able to
                                                  maintain vehicle,
                                                  driver, route, stop,
                                                  and capacity records.

  ANV-TRN-002             P1                      The system MUST support
                                                  assignment of students
                                                  to an approved route
                                                  and stop.

  ANV-TRN-003             P1                      The system MUST prevent
                                                  assignment beyond
                                                  configured vehicle
                                                  capacity.

  ANV-TRN-004             P1                      The system SHOULD
                                                  maintain driver and
                                                  vehicle
                                                  document/validity
                                                  information where
                                                  required by school
                                                  policy.

  ANV-TRN-005             P1                      The system SHOULD
                                                  support route-wise
                                                  student lists and
                                                  transport fee
                                                  assignment.

  ANV-TRN-006             P1                      Route or vehicle
                                                  changes MUST be
                                                  recorded with effective
                                                  date and authorized
                                                  actor.

  ANV-TRN-007             P1                      The system SHOULD
                                                  support
                                                  transport-related
                                                  guardian notifications.

  ANV-TRN-008             P0                      Student transport lists
                                                  MUST be accessible only
                                                  to authorized transport
                                                  and school staff.
  -----------------------------------------------------------------------

## 3.14 Library Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-LIB-001             P1                      Authorized librarians
                                                  MUST be able to create
                                                  and maintain catalogue
                                                  records.

  ANV-LIB-002             P1                      The system MUST track
                                                  copy availability and
                                                  circulation status.

  ANV-LIB-003             P1                      The system MUST record
                                                  issue, renewal, return,
                                                  due date, and borrower.

  ANV-LIB-004             P1                      The system SHOULD
                                                  calculate overdue
                                                  status using configured
                                                  calendar rules.

  ANV-LIB-005             P1                      The system SHOULD
                                                  support configurable
                                                  borrowing limits and
                                                  overdue policies.

  ANV-LIB-006             P1                      The system MUST
                                                  preserve circulation
                                                  history.

  ANV-LIB-007             P1                      Library reports MUST be
                                                  limited to authorized
                                                  users.
  -----------------------------------------------------------------------

## 3.15 Human Resources and Payroll

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-HR-001              P1                      Authorized HR users
                                                  MUST be able to
                                                  maintain employee
                                                  profiles and employment
                                                  status.

  ANV-HR-002              P1                      The system SHOULD
                                                  support department,
                                                  designation, joining
                                                  date, employment type,
                                                  and approved employment
                                                  documents.

  ANV-HR-003              P1                      The system SHOULD
                                                  support staff leave
                                                  requests, approval,
                                                  balance, and history
                                                  according to configured
                                                  policy.

  ANV-HR-004              P1                      The system MAY support
                                                  payroll calculation and
                                                  payslip generation
                                                  after payroll policy
                                                  and statutory
                                                  requirements are
                                                  approved.

  ANV-HR-005              P0                      Payroll and
                                                  employee-sensitive data
                                                  MUST be restricted to
                                                  explicitly authorized
                                                  roles.

  ANV-HR-006              P0                      Changes to salary, bank
                                                  details, employment
                                                  status, and payroll
                                                  results MUST be
                                                  audited.

  ANV-HR-007              P1                      The system SHOULD
                                                  support staff
                                                  attendance integration
                                                  if staff attendance is
                                                  enabled.

  ANV-HR-008              P0                      The system MUST NOT
                                                  infer statutory payroll
                                                  rules; those must be
                                                  configured and reviewed
                                                  by qualified personnel.
  -----------------------------------------------------------------------

## 3.16 Communication and Notifications

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-COM-001             P1                      Authorized users MUST
                                                  be able to create
                                                  announcements for
                                                  permitted audiences.

  ANV-COM-002             P1                      The system MUST support
                                                  audience targeting by
                                                  role, class, section,
                                                  department, or verified
                                                  guardian relationship
                                                  as applicable.

  ANV-COM-003             P0                      The system MUST prevent
                                                  recipients from
                                                  accessing messages or
                                                  attachments outside
                                                  their authorized
                                                  audience.

  ANV-COM-004             P1                      The system SHOULD
                                                  support in-app, email,
                                                  and SMS notification
                                                  channels where
                                                  configured.

  ANV-COM-005             P1                      The system SHOULD track
                                                  delivery status when
                                                  the external provider
                                                  exposes it.

  ANV-COM-006             P1                      Users SHOULD be able to
                                                  manage permitted
                                                  notification
                                                  preferences.

  ANV-COM-007             P0                      Critical operational
                                                  notices MUST retain an
                                                  auditable record of
                                                  creation, target
                                                  audience, and dispatch
                                                  status.

  ANV-COM-008             P0                      The system MUST avoid
                                                  placing sensitive
                                                  student information in
                                                  notification previews
                                                  unless explicitly
                                                  approved and protected.
  -----------------------------------------------------------------------

## 3.17 Student Safety and Welfare

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-SAFE-001            P0                      The system MUST
                                                  restrict sensitive
                                                  welfare, health,
                                                  counselling, and
                                                  safeguarding records to
                                                  specifically authorized
                                                  roles.

  ANV-SAFE-002            P0                      The system MUST support
                                                  recording a concern or
                                                  incident with date,
                                                  category, reporter,
                                                  responsible reviewer,
                                                  status, and restricted
                                                  notes.

  ANV-SAFE-003            P0                      The system MUST support
                                                  controlled assignment,
                                                  review, escalation, and
                                                  closure of welfare
                                                  cases.

  ANV-SAFE-004            P0                      The system MUST record
                                                  access to and changes
                                                  in sensitive welfare
                                                  records.

  ANV-SAFE-005            P0                      The system MUST NOT
                                                  expose sensitive case
                                                  details through
                                                  ordinary class, parent,
                                                  student, or general
                                                  administrative views.

  ANV-SAFE-006            P1                      The system SHOULD
                                                  support medical-room
                                                  visit records and
                                                  approved guardian
                                                  communication.

  ANV-SAFE-007            P0                      Emergency contacts and
                                                  approved pickup
                                                  information MUST be
                                                  accessible only to
                                                  staff with a legitimate
                                                  operational need.

  ANV-SAFE-008            P0                      The system MUST NOT
                                                  make automated
                                                  disciplinary or
                                                  safeguarding decisions.
  -----------------------------------------------------------------------

## 3.18 Reception and Visitor Management

  -----------------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------------
  ANV-VIS-001             P1                      Authorized reception staff
                                                  MUST be able to record
                                                  visitor name, purpose, visit
                                                  time, host, and applicable
                                                  identification/verification
                                                  status.

  ANV-VIS-002             P1                      The system SHOULD record
                                                  visitor check-in and
                                                  check-out.

  ANV-VIS-003             P1                      The system SHOULD support
                                                  visitor approval by the
                                                  receiving staff member or
                                                  authorized office.

  ANV-VIS-004             P0                      Visitor records MUST NOT
                                                  expose student details beyond
                                                  the minimum information
                                                  needed for the visit.

  ANV-VIS-005             P0                      The system MUST support
                                                  restricted visitor flags or
                                                  access instructions only
                                                  where approved policy
                                                  permits.
  -----------------------------------------------------------------------------

## 3.19 Inventory and Asset Management

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-INV-001             P1                      Authorized users MUST
                                                  be able to maintain
                                                  inventory item and
                                                  asset records.

  ANV-INV-002             P1                      The system SHOULD
                                                  record category,
                                                  quantity, location,
                                                  custodian, condition,
                                                  and acquisition details
                                                  where applicable.

  ANV-INV-003             P1                      The system SHOULD
                                                  support stock receipt,
                                                  issue, transfer,
                                                  adjustment, and
                                                  retirement workflows.

  ANV-INV-004             P0                      Inventory adjustments
                                                  MUST record actor,
                                                  timestamp, reason, and
                                                  before/after
                                                  quantities.

  ANV-INV-005             P1                      The system SHOULD
                                                  provide low-stock and
                                                  asset-condition
                                                  reports.
  -----------------------------------------------------------------------

## 3.20 Campus and Facility Management

  ------------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- ------------------------
  ANV-FAC-001             P1                      Authorized staff MUST be
                                                  able to maintain
                                                  facility and room
                                                  records.

  ANV-FAC-002             P1                      The system SHOULD
                                                  support facility
                                                  category, location,
                                                  capacity, availability,
                                                  and operational status.

  ANV-FAC-003             P1                      The system SHOULD
                                                  support maintenance
                                                  requests, assignment,
                                                  status, and closure
                                                  notes.

  ANV-FAC-004             P1                      The system SHOULD
                                                  support facility booking
                                                  where approved.

  ANV-FAC-005             P0                      Restricted rooms and
                                                  sensitive facility
                                                  information MUST be
                                                  permission-controlled.
  ------------------------------------------------------------------------

## 3.21 Conditional Hostel Management

**Activation condition:** The supplied institutional configuration
states `hostelAvailable: false`. All operational hostel functions MUST
remain disabled until authorized management verifies and approves the
facilities, staffing, safeguarding procedures, gender-specific access
arrangements, emergency procedures, parent communication, and fee
policies.

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-HOS-001             P0                      Hostel functionality
                                                  MUST default to
                                                  disabled.

  ANV-HOS-002             P0                      Only an authorized
                                                  configuration approver
                                                  may enable hostel
                                                  functionality after
                                                  required approvals are
                                                  recorded.

  ANV-HOS-003             P1                      If enabled, the system
                                                  SHOULD support
                                                  separately configured
                                                  boys' and girls' hostel
                                                  units where applicable.

  ANV-HOS-004             P1                      The system SHOULD
                                                  support building,
                                                  floor, room, bed,
                                                  capacity, and occupancy
                                                  records.

  ANV-HOS-005             P0                      The system MUST prevent
                                                  double allocation of a
                                                  bed for overlapping
                                                  occupancy periods.

  ANV-HOS-006             P0                      Hostel access MUST be
                                                  restricted by assigned
                                                  hostel, duty, and
                                                  approved record scope.

  ANV-HOS-007             P0                      Boys' hostel staff MUST
                                                  NOT automatically
                                                  receive access to
                                                  girls' hostel resident
                                                  records, and vice
                                                  versa.

  ANV-HOS-008             P1                      The system SHOULD
                                                  support warden and
                                                  supervisor assignment.

  ANV-HOS-009             P1                      The system SHOULD
                                                  support resident
                                                  attendance and approved
                                                  roll-call sessions.

  ANV-HOS-010             P1                      The system SHOULD
                                                  support day, overnight,
                                                  weekend, and emergency
                                                  leave request
                                                  categories if approved.

  ANV-HOS-011             P0                      Leave/outpass workflows
                                                  MUST record request,
                                                  approval, guardian
                                                  approval where
                                                  required, check-out,
                                                  expected return, and
                                                  check-in.

  ANV-HOS-012             P0                      The system MUST
                                                  validate pickup person
                                                  authorization before
                                                  recording student
                                                  release.

  ANV-HOS-013             P1                      The system SHOULD
                                                  support visitor
                                                  registration and visit
                                                  logs for hostel areas.

  ANV-HOS-014             P1                      The system SHOULD
                                                  support complaints,
                                                  maintenance requests,
                                                  and escalation.

  ANV-HOS-015             P0                      Medical and emergency
                                                  records MUST be
                                                  restricted to
                                                  authorized hostel and
                                                  school personnel.

  ANV-HOS-016             P1                      The system SHOULD
                                                  support mess/meal plans
                                                  and hostel fee
                                                  configuration after
                                                  approval.

  ANV-HOS-017             P0                      Hostel fees MUST NOT be
                                                  activated using
                                                  illustrative values
                                                  without management
                                                  approval.

  ANV-HOS-018             P0                      Hostel operations MUST
                                                  support emergency
                                                  contact and escalation
                                                  procedures approved by
                                                  the school.

  ANV-HOS-019             P0                      Hostel resident records
                                                  MUST be hidden from
                                                  public website and
                                                  unauthorized
                                                  parent/student
                                                  accounts.

  ANV-HOS-020             P0                      Hostel enablement,
                                                  disablement,
                                                  allocation, release,
                                                  leave approval, and
                                                  access changes MUST be
                                                  audited.
  -----------------------------------------------------------------------

## 3.22 Reports and Analytics

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-RPT-001             P1                      The system SHOULD
                                                  provide dashboards and
                                                  reports appropriate to
                                                  the user's role and
                                                  record scope.

  ANV-RPT-002             P1                      The system SHOULD
                                                  support filters by
                                                  academic year, date
                                                  range, class, section,
                                                  department, and status
                                                  where relevant.

  ANV-RPT-003             P1                      The system SHOULD
                                                  support export of
                                                  authorized reports in
                                                  approved formats.

  ANV-RPT-004             P0                      Export permissions MUST
                                                  be checked separately
                                                  from view permissions
                                                  for sensitive reports.

  ANV-RPT-005             P0                      Reports MUST clearly
                                                  identify the reporting
                                                  period and applied
                                                  filters.

  ANV-RPT-006             P0                      Financial and academic
                                                  reports MUST use
                                                  consistent source
                                                  records and approved
                                                  calculation rules.

  ANV-RPT-007             P1                      The system SHOULD
                                                  support operational
                                                  summaries for
                                                  admissions, attendance,
                                                  fees, examinations,
                                                  transport, library, and
                                                  HR where those modules
                                                  are enabled.

  ANV-RPT-008             P0                      The system MUST NOT
                                                  expose aggregate
                                                  results that reveal
                                                  restricted individual
                                                  records to unauthorized
                                                  users.
  -----------------------------------------------------------------------

## 3.23 System Management and Settings

  -----------------------------------------------------------------------
  ID                      Priority                Requirement
  ----------------------- ----------------------- -----------------------
  ANV-SYS-001             P0                      Authorized system
                                                  administrators MUST be
                                                  able to manage user
                                                  accounts and access
                                                  state.

  ANV-SYS-002             P0                      The system MUST provide
                                                  searchable audit
                                                  records to authorized
                                                  reviewers.

  ANV-SYS-003             P0                      The system MUST record
                                                  significant create,
                                                  update, deactivate,
                                                  approve, reject,
                                                  publish, export, and
                                                  permission-change
                                                  events.

  ANV-SYS-004             P1                      The system SHOULD
                                                  provide login history
                                                  and active-session
                                                  management.

  ANV-SYS-005             P1                      The system SHOULD
                                                  expose application
                                                  health and integration
                                                  status to authorized
                                                  operators.

  ANV-SYS-006             P1                      The system SHOULD track
                                                  background job status,
                                                  failures, and retry
                                                  state where background
                                                  jobs exist.

  ANV-SYS-007             P0                      The system MUST support
                                                  controlled data import
                                                  with validation,
                                                  preview, error
                                                  reporting, and
                                                  authorization.

  ANV-SYS-008             P0                      The system MUST support
                                                  controlled data export
                                                  with permission checks
                                                  and audit events.

  ANV-SYS-009             P0                      The system MUST support
                                                  backup and restore
                                                  procedures defined in
                                                  the infrastructure and
                                                  operations design.

  ANV-SYS-010             P0                      The system MUST support
                                                  configurable timezone,
                                                  date, time, currency,
                                                  locale, and theme
                                                  preferences.

  ANV-SYS-011             P0                      Settings changes MUST
                                                  be permission-checked,
                                                  validated, and audited.

  ANV-SYS-012             P1                      The system SHOULD
                                                  support configuration
                                                  categories for general,
                                                  branding, academic,
                                                  admissions, fees,
                                                  hostel, transport,
                                                  communication, website,
                                                  security, and system
                                                  preferences.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 4. Core Use Cases

Use cases below define the expected interaction at a business level.
Detailed screen behaviour and API contracts are deferred to later
specifications.

## 4.1 UC-01 --- Staff Login

**Primary actor:** Staff user\
**Preconditions:** Account exists, is active, and has an assigned role.\
**Main flow:** 1. User opens the login page. 2. User submits
credentials. 3. System validates the credentials and account state. 4.
System applies authentication controls. 5. System creates an
authenticated session. 6. System loads the user's authorized workspace.
7. System records the authentication event.

**Alternative flows:** - Invalid credentials: show a generic error and
record the failed attempt. - Suspended/deactivated account: deny access
without exposing unnecessary account details. - Rate limit or lockout:
deny or delay further attempts according to configured policy. -
Required additional authentication: request the configured second
factor.

**Postconditions:** User is authenticated, or access is denied and the
attempt is recorded.

## 4.2 UC-02 --- Provision a Staff Account

**Primary actor:** Authorized administrator\
**Preconditions:** Administrator has account-provisioning permission.\
**Main flow:** 1. Administrator opens user management. 2. Administrator
enters approved staff identity and contact information. 3. Administrator
assigns a role and record scope. 4. System validates uniqueness and
permission constraints. 5. System creates an invited or pending account.
6. System sends an invitation through a configured channel. 7. User
completes verification and account activation.

**Alternative flows:** Duplicate identity, invalid role assignment,
invitation delivery failure, or invitation expiry must be reported and
handled without granting unauthorized access.

**Postconditions:** A controlled account exists with the approved role
and scope.

## 4.3 UC-03 --- Process an Admission Application

**Primary actor:** Admission Officer\
**Preconditions:** Admission window is enabled; officer is authorized.\
**Main flow:** 1. Applicant record/application is created through an
approved channel. 2. System assigns an application reference. 3.
Required applicant and guardian information is captured. 4. Required
documents are uploaded. 5. Officer reviews application and documents. 6.
Officer records a decision or requests additional information. 7. System
records the decision, actor, timestamp, and reason. 8. If accepted,
authorized staff may convert the application to an enrolled student
record.

**Alternative flows:** Admissions closed, unsupported class, missing
documents, duplicate application, failed upload, rejected application,
waitlisted application, or payment issue.

**Postconditions:** Application status and history are updated. A
student record is created only after the approved conversion step.

## 4.4 UC-04 --- Verify a Guardian Relationship

**Primary actor:** School Admin or authorized student-affairs staff\
**Preconditions:** Student and guardian records exist or are being
created.\
**Main flow:** 1. Staff opens the student relationship record. 2. Staff
reviews submitted relationship information and evidence. 3. Staff
selects relationship type and permitted access scope. 4. Staff marks the
relationship verified, rejected, or pending. 5. System records reviewer,
date, and decision. 6. If verified, the guardian account may be
activated or linked.

**Alternative flows:** Conflicting claims, missing evidence, legal
dispute, or revoked authorization are escalated for manual review.

**Postconditions:** Guardian access reflects the verified relationship
and approved scope.

## 4.5 UC-05 --- Record Class Attendance

**Primary actor:** Assigned teacher\
**Preconditions:** Teacher is assigned to the class; class roster
exists; attendance session is open.\
**Main flow:** 1. Teacher selects date, class, section, and session. 2.
System displays the authorized roster. 3. Teacher records configured
attendance statuses. 4. System validates completeness and duplicate
constraints. 5. Teacher submits attendance. 6. System records submission
actor and timestamp. 7. Configured notifications or summaries may be
generated.

**Alternative flows:** Existing attendance, closed attendance window,
unauthorized class, incomplete roster, or connectivity failure.

**Postconditions:** One valid attendance record exists per applicable
student/session, subject to correction workflow.

## 4.6 UC-06 --- Correct Attendance

**Primary actor:** Authorized teacher or administrator\
**Preconditions:** Attendance exists; actor has correction/request
permission.\
**Main flow:** 1. Actor selects the attendance record. 2. Actor provides
proposed correction and reason. 3. System validates the request. 4. If
approval is required, system routes it to an approver. 5. Approver
accepts or rejects. 6. If accepted, system updates the current value and
preserves the previous value. 7. System records the full audit trail.

**Postconditions:** Correction is traceable and approved, or remains
unchanged if rejected.

## 4.7 UC-07 --- Publish Examination Results

**Primary actor:** Examination Controller or authorized approver\
**Preconditions:** Marks are entered and submitted; approval permission
exists.\
**Main flow:** 1. Approver opens the examination result batch. 2. System
displays validation and completion status. 3. Approver reviews results.
4. Approver approves the batch. 5. System changes status to approved. 6.
Authorized user publishes results. 7. System makes results visible to
eligible students and guardians.

**Alternative flows:** Invalid marks, incomplete entries, rejected
batch, unauthorized publisher, or correction after publication.

**Postconditions:** Results are published with versioned and auditable
status.

## 4.8 UC-08 --- Collect a Fee Payment

**Primary actor:** Accountant\
**Preconditions:** Student account and applicable invoice exist;
accountant is authorized.\
**Main flow:** 1. Accountant locates the student fee account. 2. System
displays outstanding items. 3. Accountant records payment details or
receives a confirmed gateway transaction. 4. System validates amount and
transaction reference. 5. System posts the payment. 6. System updates
balances. 7. System generates a receipt. 8. System records the
transaction event.

**Alternative flows:** Duplicate reference, overpayment, partial
payment, failed payment, reversal, or refund request.

**Postconditions:** Payment and receipt are recorded and linked to the
student account.

## 4.9 UC-09 --- Submit a Parent Leave Request

**Primary actor:** Verified parent/guardian\
**Preconditions:** Guardian relationship is verified; student is linked;
leave feature is enabled.\
**Main flow:** 1. Guardian selects the linked student. 2. Guardian
submits leave dates, reason, and supporting information if required. 3.
System validates the request. 4. System routes it to the configured
approver. 5. Approver accepts, rejects, or requests clarification. 6.
System notifies the guardian of the outcome.

**Postconditions:** Request status and approval history are recorded.
Student attendance or hostel outpass data is updated only through the
relevant authorized workflow.

## 4.10 UC-10 --- Allocate a Hostel Bed (Conditional)

**Primary actor:** Authorized hostel staff\
**Preconditions:** Hostel is enabled and approved; resident is eligible;
room/bed is active.\
**Main flow:** 1. Staff selects the approved hostel unit. 2. Staff
searches available rooms and beds. 3. System checks capacity and
overlapping allocation. 4. Staff assigns a bed and effective dates. 5.
System records allocation and actor. 6. System updates occupancy.

**Alternative flows:** Hostel disabled, bed occupied, resident
ineligible, access denied, or room unavailable.

**Postconditions:** Exactly one valid allocation exists for the relevant
occupancy period.

------------------------------------------------------------------------

# 5. Business Rules and Validation

  -----------------------------------------------------------------------
  ID                                  Rule
  ----------------------------------- -----------------------------------
  ANV-BR-001                          Every operational record MUST
                                      belong to the correct institution
                                      and applicable academic year where
                                      relevant.

  ANV-BR-002                          Academic-year changes MUST NOT
                                      rewrite historical records.

  ANV-BR-003                          A student identifier MUST be unique
                                      within the institution.

  ANV-BR-004                          Guardian access requires a verified
                                      relationship and permitted scope.

  ANV-BR-005                          Authorized pickup status is
                                      separate from guardian status.

  ANV-BR-006                          Student age MUST be calculated from
                                      date of birth and the configured
                                      reference date; it MUST NOT be
                                      hard-coded.

  ANV-BR-007                          Age eligibility decisions require
                                      an approved, versioned policy
                                      source and authorized exception
                                      process.

  ANV-BR-008                          The age ranges in the supplied JSON
                                      are descriptive configuration and
                                      MUST NOT be treated as legally
                                      binding admission cutoffs without
                                      verification.

  ANV-BR-009                          Admissions status CLOSED or
                                      applicationsEnabled=false blocks
                                      new applications.

  ANV-BR-010                          Proposed dates MUST be labelled
                                      proposed until approved.

  ANV-BR-011                          Hostel operations remain disabled
                                      while hostelAvailable=false or
                                      approval conditions are unmet.

  ANV-BR-012                          Fee schedules are versioned by
                                      effective date/academic year.

  ANV-BR-013                          Posted payments are corrected
                                      through reversal/adjustment, not
                                      silent deletion.

  ANV-BR-014                          Refundable deposits are tracked
                                      separately from ordinary fee
                                      revenue.

  ANV-BR-015                          Attendance corrections preserve
                                      prior values and reasons.

  ANV-BR-016                          Published examination results
                                      require an auditable amendment
                                      workflow.

  ANV-BR-017                          Sensitive student records are
                                      restricted by explicit permission
                                      and legitimate record scope.

  ANV-BR-018                          All approvals record approver,
                                      timestamp, outcome, and reason
                                      where required.

  ANV-BR-019                          Deactivation of a user or record
                                      does not remove historical
                                      transaction integrity.

  ANV-BR-020                          Import operations validate data
                                      before committing records and
                                      report row-level errors.

  ANV-BR-021                          A user cannot access a record
                                      merely by guessing or supplying its
                                      identifier.

  ANV-BR-022                          Configured school hours, working
                                      days, dates, and fees are editable
                                      values, not hard-coded business
                                      logic.
  -----------------------------------------------------------------------

## 5.1 Source-Configured Academic Structure

The supplied configuration lists: - Pre-Primary: Pre-KG, descriptive age
group 3--4. - Kindergarten: LKG and UKG, descriptive age group 4--6. -
Primary: Grades 1--5, descriptive age group 6--11. - Middle: Grades
6--8, descriptive age group 11--14. - Secondary: Grades 9--10,
descriptive age group 14--16. - Higher Secondary: Grades 11--12,
descriptive age group 16--18.

These are source configuration values. The school must confirm official
class structure and applicable admission-age policy.

## 5.2 Source-Configured Fee Data

The supplied JSON includes the following annual tuition values (INR):

  Class        Annual tuition
  ---------- ----------------
  Pre-KG               24,000
  LKG                  26,000
  UKG                  28,000
  Grade 1              32,000
  Grade 2              33,000
  Grade 3              34,000
  Grade 4              35,000
  Grade 5              36,000
  Grade 6              38,000
  Grade 7              39,000
  Grade 8              40,000
  Grade 9              44,000
  Grade 10             46,000
  Grade 11             52,000
  Grade 12             55,000

Additional source-configured fees: - Application: ₹500, one-time. -
Admission: ₹5,000, one-time. - Registration: ₹1,000, one-time. - Caution
deposit: ₹3,000, one-time and refundable. - Smart classroom: ₹2,000,
annual. - Library: ₹1,000, annual. - Laboratory: ₹2,500, annual,
applicable from Grade 6. - Examination: ₹1,500, annual. - Activity:
₹1,500, annual. - Transport: ₹1,200/month within 5 km; ₹1,600/month for
5--10 km; ₹2,000/month for 10--15 km; ₹2,500/month above 15 km. -
Tuition payment schedule: four terms of 25% each, configured for June,
September, December, and March.

**Control:** These are DEMO configuration values. Finance and school
management must verify amounts, applicability, due dates, taxes if
applicable, refund policy, concessions, and payment channels before
production use.

------------------------------------------------------------------------

# 6. Workflow State Requirements

The exact state names may be refined during workflow design, but the
system MUST enforce valid transitions and record transition history.

## 6.1 Admission Application

``` text
DRAFT
  |
SUBMITTED
  |
UNDER_REVIEW
  |------> NEEDS_INFORMATION ------> RESUBMITTED
  |                                      |
  +--------------------------------------+
  |
  +----> WAITLISTED
  |
  +----> ACCEPTED ------> ENROLLMENT_CREATED
  |
  +----> REJECTED
  |
  +----> WITHDRAWN
```

A transition matrix, role mapping, reopening rules, and payment
dependencies must be approved before implementation.

## 6.2 Student Lifecycle

``` text
APPLICANT -> ADMITTED -> ACTIVE
                         |
             +-----------+-----------+
             |           |           |
          TRANSFERRED  WITHDRAWN  GRADUATED
                         |
                      ARCHIVED
```

The school must approve exact transition rules and whether re-enrollment
is supported.

## 6.3 Attendance

``` text
NOT_RECORDED -> DRAFT -> SUBMITTED -> LOCKED
                              |
                        CORRECTION_REQUEST
                              |
                    APPROVED / REJECTED
```

The system must preserve the original submission and all approved
corrections.

## 6.4 Examination Results

``` text
DRAFT -> MARKS_SUBMITTED -> UNDER_REVIEW -> APPROVED -> PUBLISHED
                                  |                       |
                               REJECTED              AMENDMENT_REQUEST
                                                          |
                                                   APPROVED / REJECTED
```

Published results must remain historically traceable.

## 6.5 Fee and Payment

``` text
FEE_PLAN -> INVOICE_ISSUED -> PARTIALLY_PAID -> PAID
                   |               |
                   +------------> OVERDUE

PAYMENT: INITIATED -> PENDING_CONFIRMATION -> SUCCESS
                                      |----> FAILED
                                      |----> EXPIRED

REFUND: REQUESTED -> UNDER_REVIEW -> APPROVED -> PROCESSED
                                  |----> REJECTED
```

Actual gateway states depend on the selected provider and must be mapped
in the integration specification.

## 6.6 Guardian Relationship

``` text
PENDING_VERIFICATION -> VERIFIED -> ACTIVE_ACCESS
          |                |
       REJECTED         SUSPENDED
                           |
                        REVOKED
```

## 6.7 Hostel Leave / Outpass (Conditional)

``` text
DRAFT -> SUBMITTED -> WARDEN_REVIEW
                         |
                  PARENT_APPROVAL
                         |
                 APPROVED / REJECTED
                         |
                    CHECKED_OUT
                         |
                     CHECKED_IN
```

Emergency procedures and cases where prior guardian approval is not
possible require explicit school policy and must not be invented by the
software team.

------------------------------------------------------------------------

# 7. Data Requirements

This section defines logical data needs only. It is not a database
schema.

## 7.1 Core Data Domains

  ---------------------------------------------------------------------------------------
  Domain                              Required information groups
  ----------------------------------- ---------------------------------------------------
  Institution                         Identity, contact, branding, academic
                                      configuration, compliance status

  Academic                            Academic years, levels, classes, sections,
                                      subjects, streams, timetables

  Identity                            User account, role, permission, session,
                                      invitation, verification

  Student                             Identity, DOB, enrollment, academic placement,
                                      lifecycle, documents

  Guardian                            Guardian identity, relationship, verification,
                                      consent, pickup authorization

  Staff                               Employee identity, department, designation,
                                      employment status

  Admission                           Application, applicant, documents, review,
                                      decision, conversion

  Attendance                          Student/session/date/status/submission/correction

  Examination                         Assessment, subject, marks, grading, approval,
                                      publication

  Finance                             Fee plan, invoice, line item, payment, receipt,
                                      adjustment, refund, deposit

  Transport                           Vehicle, driver, route, stop, assignment, fee plan

  Library                             Catalogue, copy, borrower, issue, renewal, return

  HR                                  Employee, leave, payroll records where enabled

  Communication                       Announcement, audience, message, delivery,
                                      preference

  Welfare                             Restricted case, incident, medical visit, review,
                                      escalation

  Visitor                             Visitor, purpose, host, check-in/out

  Inventory                           Item, asset, movement, location, custodian

  Facility                            Building, room, facility, maintenance request

  Hostel                              Hostel unit, room, bed, resident allocation, roll
                                      call, leave, outpass

  Audit                               Actor, action, target, timestamp, outcome, reason,
                                      correlation reference
  ---------------------------------------------------------------------------------------

## 7.2 Common Data Controls

-   Each record MUST have a stable identifier.
-   Records MUST include appropriate creation and update timestamps.
-   Records that require traceability MUST identify the actor or system
    process responsible.
-   Date/time values MUST be interpreted using the configured
    institutional timezone and stored consistently by the eventual
    technical design.
-   Money values MUST use explicit currency and precise decimal handling
    in the implementation.
-   Sensitive fields MUST have access controls and appropriate retention
    rules.
-   Historical academic and financial records MUST remain interpretable
    after configuration changes.
-   File metadata MUST include owner/context, type, size, upload time,
    review status, and access policy.
-   Duplicate detection MUST be implemented for high-risk entities such
    as students, guardians, staff, applications, and payment references.
-   Data import MUST provide validation preview and error reporting
    before commit.

## 7.3 Data Retention and Deletion

Retention periods are PENDING legal and school-policy review. The system
MUST support configurable retention and controlled archival/deletion
workflows. It MUST NOT assume that a user-requested delete can override
legal, safeguarding, accounting, or educational record-retention
requirements.

------------------------------------------------------------------------

# 8. External Interface Requirements

## 8.1 User Interface

-   The application MUST provide role-appropriate navigation.
-   The interface MUST communicate loading, empty, success, validation,
    permission-denied, and failure states.
-   Destructive or irreversible operations MUST require confirmation
    and, where appropriate, a reason.
-   Forms MUST identify required fields and validation errors clearly.
-   Tables and reports MUST support usable filtering and pagination
    where data volume requires it.
-   Mobile layouts MUST preserve essential workflows and prevent
    controls from being obscured.
-   Keyboard navigation and accessible labels SHOULD be supported
    throughout.
-   The approved visual system is expected to use the institutional
    navy, burgundy, ivory, white, and slate palette, with Inter as the
    primary typeface. Final tokens are maintained in the Design System
    document.

## 8.2 Email and SMS

-   The system MAY integrate with approved email and SMS providers.
-   Provider credentials MUST be stored securely outside source control.
-   Delivery failures MUST be recorded where provider responses permit.
-   Retry behaviour MUST avoid sending duplicate critical messages.
-   Sensitive student information SHOULD be excluded from message bodies
    unless the school explicitly approves the content and channel.

## 8.3 Payment Interface

Payment gateway integration is conditional on provider selection and
approval. The integration design MUST define: - Transaction initiation
and confirmation. - Signature/webhook validation. - Idempotency and
duplicate prevention. - Payment status reconciliation. - Refund and
reversal flow. - Failure and timeout handling. - Receipt generation. -
Settlement and finance reconciliation.

## 8.4 File Uploads

-   Uploads MUST enforce configured size and file-type limits.
-   Uploaded files MUST be associated with an authorized record and
    owner/context.
-   The system MUST prevent public access to private student, guardian,
    staff, finance, and welfare documents.
-   The implementation MUST include malware scanning or an approved
    compensating control before production.
-   File access MUST be authorized at retrieval time, not only at upload
    time.

## 8.5 Import and Export

-   Import templates and supported formats will be defined in the
    implementation specification.
-   Import preview MUST show accepted, rejected, and warning rows.
-   Import MUST be transactional or provide a safe partial-commit model
    with explicit reporting.
-   Exports MUST enforce record scope and export permissions.
-   Export events SHOULD be auditable, especially for sensitive or bulk
    data.

------------------------------------------------------------------------

# 9. Non-Functional Requirements

The following are proposed baseline acceptance targets. They require
confirmation against expected user counts, infrastructure, traffic, and
budget during architecture planning.

## 9.1 Performance

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-PERF-001                    Under the agreed normal-load test
                                      profile, 95% of standard
                                      authenticated read requests SHOULD
                                      complete within 2 seconds,
                                      excluding external provider
                                      latency.

  ANV-NFR-PERF-002                    Under the agreed normal-load test
                                      profile, 95% of standard write
                                      requests SHOULD complete within 3
                                      seconds, excluding external
                                      provider latency.

  ANV-NFR-PERF-003                    Initial meaningful page rendering
                                      SHOULD complete within 3 seconds on
                                      the agreed reference device/network
                                      profile.

  ANV-NFR-PERF-004                    Large lists MUST use server-side
                                      pagination or an equivalent bounded
                                      retrieval strategy.

  ANV-NFR-PERF-005                    Report generation and bulk imports
                                      MUST not block unrelated
                                      interactive requests beyond agreed
                                      resource limits.
  -----------------------------------------------------------------------

## 9.2 Security

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-SEC-001                     All production traffic MUST use
                                      encrypted transport.

  ANV-NFR-SEC-002                     Passwords MUST be stored using an
                                      approved modern password-hashing
                                      approach; plaintext storage is
                                      prohibited.

  ANV-NFR-SEC-003                     Authorization MUST be enforced
                                      server-side on every protected
                                      resource and action.

  ANV-NFR-SEC-004                     The system MUST protect against
                                      common web application risks,
                                      including injection, cross-site
                                      scripting, cross-site request
                                      forgery where applicable, insecure
                                      direct object references, and
                                      unsafe file uploads.

  ANV-NFR-SEC-005                     Secrets and credentials MUST NOT be
                                      committed to source control or
                                      exposed in client bundles.

  ANV-NFR-SEC-006                     Privileged actions MUST be logged
                                      and subject to least-privilege
                                      controls.

  ANV-NFR-SEC-007                     Production errors MUST NOT expose
                                      stack traces, secrets, tokens, or
                                      sensitive record contents to end
                                      users.

  ANV-NFR-SEC-008                     Security testing MUST include
                                      authorization bypass and
                                      cross-user/cross-role access tests.

  ANV-NFR-SEC-009                     Sensitive data exports MUST be
                                      permission-controlled and
                                      auditable.

  ANV-NFR-SEC-010                     The system SHOULD support
                                      multi-factor authentication for
                                      privileged accounts.
  -----------------------------------------------------------------------

## 9.3 Privacy and Child Protection

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-PRIV-001                    Student information MUST be
                                      accessible only for an authorized
                                      school purpose and within approved
                                      scope.

  ANV-NFR-PRIV-002                    Parent access MUST depend on a
                                      verified relationship and current
                                      authorization.

  ANV-NFR-PRIV-003                    Sensitive health, welfare,
                                      counselling, and safeguarding data
                                      MUST have narrower access than
                                      ordinary student records.

  ANV-NFR-PRIV-004                    Public pages MUST NOT disclose
                                      non-public student or guardian
                                      information.

  ANV-NFR-PRIV-005                    The system MUST support consent and
                                      communication preference records
                                      where required by approved policy.

  ANV-NFR-PRIV-006                    The system MUST support controlled
                                      correction, access revocation,
                                      retention, and deletion workflows.

  ANV-NFR-PRIV-007                    The product MUST undergo legal and
                                      school-policy review before
                                      production processing of real
                                      student data.
  -----------------------------------------------------------------------

## 9.4 Reliability and Availability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-REL-001                     The system MUST preserve
                                      transaction integrity for fees,
                                      admissions, attendance, and
                                      examination records.

  ANV-NFR-REL-002                     The system MUST handle transient
                                      integration failures without
                                      silently losing confirmed business
                                      transactions.

  ANV-NFR-REL-003                     Critical workflows MUST provide a
                                      clear success or failure result.

  ANV-NFR-REL-004                     Backup and restore MUST be tested
                                      before production approval.

  ANV-NFR-REL-005                     Availability target and maintenance
                                      windows are PENDING infrastructure
                                      and stakeholder approval.
  -----------------------------------------------------------------------

## 9.5 Scalability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-SCALE-001                   The application SHOULD support
                                      growth in students, guardians,
                                      staff, academic years, attachments,
                                      and transactions without
                                      redesigning core identity and
                                      record boundaries.

  ANV-NFR-SCALE-002                   Bulk operations MUST be bounded and
                                      observable.

  ANV-NFR-SCALE-003                   Reports SHOULD use efficient query
                                      and aggregation strategies
                                      appropriate to the eventual data
                                      volume.

  ANV-NFR-SCALE-004                   Capacity targets MUST be finalized
                                      after expected concurrent users and
                                      data volumes are supplied.
  -----------------------------------------------------------------------

## 9.6 Accessibility and Usability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-UX-001                      The interface SHOULD target WCAG
                                      2.2 AA where applicable.

  ANV-NFR-UX-002                      Core workflows MUST be usable on
                                      supported desktop and mobile screen
                                      sizes.

  ANV-NFR-UX-003                      Forms MUST provide clear labels,
                                      validation feedback, and
                                      keyboard-operable controls.

  ANV-NFR-UX-004                      Status MUST not be communicated by
                                      colour alone.

  ANV-NFR-UX-005                      Dates, times, and currency MUST
                                      follow configured locale settings.

  ANV-NFR-UX-006                      The system SHOULD provide
                                      consistent navigation and
                                      terminology across modules.
  -----------------------------------------------------------------------

## 9.7 Maintainability and Observability

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-MNT-001                     The implementation MUST use
                                      documented coding, review, testing,
                                      and release conventions defined in
                                      Technical Design.

  ANV-NFR-MNT-002                     Errors MUST be logged with
                                      correlation identifiers while
                                      avoiding unnecessary sensitive
                                      data.

  ANV-NFR-MNT-003                     The system SHOULD provide health
                                      checks and monitoring for critical
                                      services.

  ANV-NFR-MNT-004                     Critical background jobs and
                                      integrations MUST expose
                                      success/failure status.

  ANV-NFR-MNT-005                     Configuration changes MUST be
                                      traceable and separated from code
                                      changes where practical.
  -----------------------------------------------------------------------

## 9.8 Backup and Disaster Recovery

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-NFR-DR-001                      Production data MUST be backed up
                                      according to an approved schedule.

  ANV-NFR-DR-002                      Backups MUST be protected against
                                      unauthorized access.

  ANV-NFR-DR-003                      Restore procedures MUST be
                                      documented and periodically tested.

  ANV-NFR-DR-004                      Recovery Point Objective (RPO) and
                                      Recovery Time Objective (RTO) are
                                      PENDING stakeholder and
                                      infrastructure approval.

  ANV-NFR-DR-005                      Backup success and failure MUST be
                                      monitored.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 10. Error Handling and Audit Requirements

## 10.1 Error Handling

  -----------------------------------------------------------------------
  ID                                  Requirement
  ----------------------------------- -----------------------------------
  ANV-ERR-001                         Validation errors MUST identify the
                                      affected field or action and
                                      explain how to correct it.

  ANV-ERR-002                         Permission failures MUST deny the
                                      operation without disclosing
                                      protected record contents.

  ANV-ERR-003                         System errors MUST return a safe
                                      user-facing message and a traceable
                                      internal reference.

  ANV-ERR-004                         External service failures MUST be
                                      distinguishable from successful
                                      business completion.

  ANV-ERR-005                         The system MUST prevent duplicate
                                      submission where retries could
                                      create duplicate business records.

  ANV-ERR-006                         Long-running operations MUST
                                      communicate progress or final
                                      status where practical.

  ANV-ERR-007                         Failed imports MUST provide
                                      actionable row-level or field-level
                                      error information.
  -----------------------------------------------------------------------

## 10.2 Audit Events

The audit system SHOULD capture: - Actor identity or system process. -
Action performed. - Target record type and identifier. - Timestamp. -
Outcome. - Reason or approval comment where applicable. - Relevant
before/after values for sensitive changes, subject to data
minimization. - Request/correlation identifier. - Source context where
appropriate.

Audit records MUST be protected from ordinary user modification. Access
to audit data itself MUST be permission-controlled.

------------------------------------------------------------------------

# 11. Acceptance Criteria

The product is not accepted merely because screens exist. Each
requirement must be tested against observable behaviour.

## 11.1 Cross-Module Acceptance

  -----------------------------------------------------------------------
  ID                                  Acceptance criterion
  ----------------------------------- -----------------------------------
  ANV-AC-001                          An unauthenticated user cannot
                                      access protected ERP records or
                                      operations.

  ANV-AC-002                          A user cannot access a record
                                      outside their assigned scope by
                                      changing a URL, identifier, request
                                      payload, or client-side state.

  ANV-AC-003                          A parent can access only verified
                                      linked students and permitted
                                      fields.

  ANV-AC-004                          A student can access only their own
                                      permitted information.

  ANV-AC-005                          An unauthorized role cannot
                                      approve, publish, export, or modify
                                      restricted records.

  ANV-AC-006                          Admissions closed state prevents
                                      both UI and backend application
                                      creation.

  ANV-AC-007                          Hostel functions remain unavailable
                                      while hostel is disabled.

  ANV-AC-008                          Attendance duplicates are rejected
                                      and corrections are auditable.

  ANV-AC-009                          Fee payments cannot be posted twice
                                      for the same confirmed transaction
                                      reference.

  ANV-AC-010                          Published examination results
                                      cannot be silently altered.

  ANV-AC-011                          Sensitive welfare records are
                                      inaccessible to ordinary roles
                                      without explicit permission.

  ANV-AC-012                          Imports validate data and report
                                      errors before or during a
                                      controlled commit.

  ANV-AC-013                          Important administrative and
                                      financial actions produce audit
                                      records.

  ANV-AC-014                          Public website pages do not expose
                                      private ERP data.

  ANV-AC-015                          Backup restoration is demonstrated
                                      in a non-production test before
                                      production launch.
  -----------------------------------------------------------------------

## 11.2 Module Acceptance

Each module MUST have: - Positive functional tests. - Negative
validation tests. - Permission and record-scope tests. - Failure and
retry tests where applicable. - Audit-history tests for sensitive
operations. - Responsive and accessibility checks for user-facing
workflows. - Data-integrity tests for linked records.

Detailed test cases and test data will be created in the Testing
Strategy and Test Plan.

------------------------------------------------------------------------

# 12. Requirement Traceability

The following mapping connects major product capabilities to SRS
requirement groups. Exact PRD requirement IDs must be added when the
approved PRD is available for direct comparison.

  Product capability               SRS requirement groups
  -------------------------------- ------------------------------------------------
  Public website                   ANV-WEB, ANV-WEB-ADM, ANV-WEB-HOS, ANV-WEB-CON
  Authentication                   ANV-AUTH
  User and permissions             ANV-IAM
  Administration                   ANV-ADM
  Admissions                       ANV-ADMS
  Students                         ANV-STU
  Parents and guardians            ANV-GRD
  Student/guardian portal          ANV-PORT
  Academics                        ANV-ACAD
  Attendance                       ANV-ATT
  Examinations                     ANV-EXM
  Fees and finance                 ANV-FEE
  Transport                        ANV-TRN
  Library                          ANV-LIB
  HR and payroll                   ANV-HR
  Communication                    ANV-COM
  Student welfare                  ANV-SAFE
  Reception and visitors           ANV-VIS
  Inventory                        ANV-INV
  Campus facilities                ANV-FAC
  Hostel                           ANV-HOS
  Reports                          ANV-RPT
  System management and settings   ANV-SYS
  Cross-cutting quality            ANV-NFR, ANV-ERR, ANV-AC

**Traceability limitation:** This draft maps requirements to product
capability groups. A formal one-to-one PRD-to-SRS traceability matrix is
PENDING direct access to the approved PRD and its requirement
identifiers.

------------------------------------------------------------------------

# 13. Open Decisions Register

The following decisions MUST be resolved before the relevant capability
is treated as implementation-ready.

  -----------------------------------------------------------------------
  ID                Decision required Owner / approver  Impact
  ----------------- ----------------- ----------------- -----------------
  ODR-001           Confirm official  School management Website and
                    school identity,                    institution setup
                    address,                            
                    leadership, and                     
                    public contacts                     

  ODR-002           Confirm CBSE      School management Public claims and
                    affiliation and   / competent       compliance
                    school            authority         
                    recognition                         
                    details                             

  ODR-003           Approve academic  Principal /       Timetable and
                    calendar, working management        attendance
                    days, holidays,                     
                    and school                          
                    timings                             

  ODR-004           Approve           Academic          Academic
                    class/section     leadership        configuration
                    structure and                       
                    subject                             
                    allocation                          

  ODR-005           Approve admission Admissions        Admissions
                    windows, eligible leadership        
                    classes,                            
                    documents, and                      
                    review workflow                     

  ODR-006           Approve age       School management Admission
                    eligibility       / competent       validation
                    rules, cutoff     authority         
                    dates, evidence,                    
                    and exception                       
                    authority                           

  ODR-007           Approve guardian  School management Parent access
                    verification                        
                    evidence and                        
                    dispute procedure                   

  ODR-008           Approve student   School management Student portal
                    access policy by                    
                    grade/age                           

  ODR-009           Approve           Principal         Attendance
                    attendance                          
                    statuses, late                      
                    rules, correction                   
                    windows, and                        
                    approvers                           

  ODR-010           Approve grading   Academic          Examinations
                    scale, assessment leadership        
                    model, result                       
                    approval, and                       
                    promotion rules                     

  ODR-011           Verify every fee  Finance /         Billing
                    amount, fee head, management        
                    due date,                           
                    concession,                         
                    refund, and                         
                    deposit rule                        

  ODR-012           Select payment    Finance /         Payments
                    methods and       management        
                    gateway provider;                   
                    approve                             
                    reconciliation                      
                    process                             

  ODR-013           Verify transport  Transport         Transport
                    routes, vehicles, management        
                    drivers,                            
                    capacity, and                       
                    safety processes                    

  ODR-014           Approve HR,       HR / finance      HR and payroll
                    leave, payroll,                     
                    and statutory                       
                    calculation scope                   

  ODR-015           Confirm actual    School management Hostel activation
                    hostel                              
                    availability and                    
                    approve                             
                    safeguarding,                       
                    staffing, gender                    
                    access, leave,                      
                    visitor,                            
                    emergency, and                      
                    fee policies                        

  ODR-016           Approve student   School management Student safety
                    welfare, medical,                   
                    counselling, and                    
                    incident access                     
                    rules                               

  ODR-017           Approve           School management Data governance
                    retention,        / qualified       
                    archival,         reviewer          
                    consent, and                        
                    privacy policies                    

  ODR-018           Select email,     Project owner     Integrations
                    SMS, file                           
                    storage, and                        
                    other service                       
                    providers                           

  ODR-019           Confirm expected  Project owner /   Architecture
                    users, peak       technical lead    
                    concurrency,                        
                    availability                        
                    target, RPO, and                    
                    RTO                                 

  ODR-020           Confirm final     Project owner /   Technical design
                    frontend,         technical lead    
                    backend,                            
                    database,                           
                    hosting, and                        
                    deployment stack                    

  ODR-021           Confirm reporting Department owners Reports
                    and export                          
                    formats and                         
                    approval                            
                    requirements                        

  ODR-022           Confirm whether   Project owner /   Scope and roadmap
                    alumni,           management        
                    inventory,                          
                    facility booking,                   
                    and AI-assisted                     
                    features belong                     
                    in the first                        
                    production                          
                    release                             
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 14. Risks and Mitigations

  -----------------------------------------------------------------------
  Risk                    Potential impact        Required mitigation
  ----------------------- ----------------------- -----------------------
  Demo data treated as    Incorrect public        Data verification and
  verified school data    claims, billing, or     approval before
                          operations              production

  Unverified age rules    Unfair or incorrect     Versioned policy source
                          admission decisions     and human review

  Incorrect guardian      Unauthorized access to  Verified relationship
  linkage                 child information       and dispute workflow

  Excessive staff         Privacy and security    Least privilege, scoped
  permissions             exposure                access, periodic review

  Fee configuration       Incorrect billing and   Finance approval,
  errors                  reconciliation          versioning, test
                                                  invoices

  Duplicate payment       Financial inconsistency Idempotency,
  posting                                         transaction references,
                                                  reconciliation

  Silent                  Loss of trust and       Approval and immutable
  attendance/result edits auditability            history

  Hostel enabled          Student safety and      Disabled-by-default and
  prematurely             operational risk        formal activation gate

  Sensitive file exposure Privacy breach          Private storage, access
                                                  checks, file scanning

  Incomplete backups      Data loss               Restore testing and
                                                  approved RPO/RTO

  Scope expansion         Delays and rework       Release prioritization
                                                  and change control

  Missing policy          Inconsistent            Open decision register
  decisions               implementation          and stakeholder
                                                  sign-off
  -----------------------------------------------------------------------

------------------------------------------------------------------------

# 15. Release Prioritization

The priorities below are a proposed delivery grouping, not a final
project schedule.

## P0 --- Foundational and safety-critical

-   Authentication and account lifecycle.
-   Server-side authorization and record-level access.
-   Institution and academic configuration.
-   Student and guardian records.
-   Controlled admissions state.
-   Core academic structure.
-   Attendance integrity.
-   Fee transaction integrity.
-   Examination approval and publication controls.
-   Audit logging.
-   Sensitive student data protection.
-   Backup and recovery foundations.

## P1 --- Core operational capabilities

-   Public content management.
-   Admission application processing when enabled.
-   Parent/student portals.
-   Timetable management.
-   Transport.
-   Library.
-   Communication.
-   HR and leave.
-   Reception and visitor management.
-   Inventory and facility management.
-   Reports and exports.

## P2 --- Conditional and later capabilities

-   Hostel operations after approval.
-   Advanced analytics.
-   Optional AI-assisted capabilities.
-   Advanced integrations and automation.
-   Further workflow and reporting enhancements.

A P0 label does not mean a feature may be activated without required
school policy approval. For example, hostel remains disabled even though
its safety controls are P0 requirements.

------------------------------------------------------------------------

# 16. SRS Review and Approval

## 16.1 Review Checklist

-   [ ] Scope matches the approved product direction.
-   [ ] All five product areas are represented.
-   [ ] All planned ERP modules are covered.
-   [ ] Every functional requirement has a unique ID.
-   [ ] Requirements are testable and sufficiently unambiguous.
-   [ ] User roles and record-level access are addressed.
-   [ ] Guardian verification and multiple-guardian relationships are
    addressed.
-   [ ] Age eligibility is configurable and policy-backed.
-   [ ] Admissions closed-state behaviour is enforced.
-   [ ] Hostel remains disabled until formal approval.
-   [ ] Finance and academic workflows preserve transaction/history
    integrity.
-   [ ] Non-functional requirements have measurable targets or explicit
    pending decisions.
-   [ ] Open decisions have owners and approval paths.
-   [ ] Traceability is reconciled against the approved PRD.

## 16.2 Approval Record

  Role                               Name      Decision   Date      Notes
  ---------------------------------- --------- ---------- --------- -------
  Project Owner                      Pending   Pending    Pending   
  School Management Representative   Pending   Pending    Pending   
  Academic Representative            Pending   Pending    Pending   
  Finance Representative             Pending   Pending    Pending   
  Technical Lead                     Pending   Pending    Pending   

**Approval status:** NOT APPROVED. This document is a draft requirements
baseline. Implementation must not treat unresolved policies, demo data,
proposed fees, or conditional hostel functions as approved production
rules.

------------------------------------------------------------------------

# 17. Next Engineering Documents

After SRS review and approval, prepare the following in sequence:

1.  **System Architecture Document (SAD):** logical components,
    boundaries, trust zones, deployment view, integration architecture,
    and major architectural decisions.
2.  **Technical Design Document (TDD):** selected stack, repository
    structure, conventions, validation, authentication approach,
    logging, caching, testing, and environments.
3.  **Database Design and ERD:** entities, relationships, constraints,
    indexes, history, transaction boundaries, and migration strategy.
4.  **API Specification:** endpoints, request/response contracts,
    authorization, errors, pagination, and idempotency.
5.  **RBAC Permission Matrix:** roles, actions, record scopes, approval
    permissions, and sensitive-data access.
6.  **Workflow Specification:** detailed state machines, transitions,
    approvers, exceptions, and notifications.
7.  **UI/UX Specification:** screen inventory, layouts, states,
    components, responsive behaviour, and accessibility.
8.  **Testing and Security Strategy:** test layers, test data, security
    checks, performance tests, and release gates.
9.  **Implementation Roadmap:** phased delivery, dependencies,
    milestones, and acceptance gates.

Development begins only after the required design and readiness reviews
are completed.

------------------------------------------------------------------------

# Appendix A --- Source Configuration Summary

The supplied JSON contains these 16 top-level sections:

1.  `institution`
2.  `branding`
3.  `contact`
4.  `leadership`
5.  `institutionalIdentity`
6.  `admissions`
7.  `academics`
8.  `facilities`
9.  `clubs`
10. `feeStructure`
11. `schoolSchedule`
12. `departments`
13. `userRoles`
14. `systemSettings`
15. `compliance`
16. `metadata`

Key source values: - Institution ID: `ANVIL-001`. - Name: ANVIL
International School. - Tagline: "Shaping Minds. Building Futures." -
Type: Private Co-Educational School. - Board/curriculum: CBSE. -
Education range: K--12. - Medium: English. - School type: Day School. -
Academic year: 2027--2028. - Environment: DEMO. - Hostel availability:
false. - Admissions status: CLOSED. - Applications enabled: false. -
Affiliation and recognition statuses: NOT_ASSIGNED.

All contact details, named leadership, institutional claims, fees,
facilities, and compliance information must be verified before
production or public use.

# Appendix B --- Requirement ID Prefixes

  Prefix   Domain
  -------- ------------------------------
  WEB      Public website
  AUTH     Authentication
  IAM      Identity, roles, permissions
  ADM      Administration
  ADMS     Admissions
  STU      Student management
  GRD      Guardian management
  PORT     Parent/student portal
  ACAD     Academics
  ATT      Attendance
  EXM      Examinations
  FEE      Fees and finance
  TRN      Transport
  LIB      Library
  HR       Human resources/payroll
  COM      Communication
  SAFE     Student safety and welfare
  VIS      Visitor management
  INV      Inventory
  FAC      Facilities
  HOS      Hostel
  RPT      Reports
  SYS      System management
  BR       Business rules
  NFR      Non-functional requirements
  ERR      Error handling
  AC       Acceptance criteria

------------------------------------------------------------------------

**End of SRS v1.0 --- Draft for Review**
