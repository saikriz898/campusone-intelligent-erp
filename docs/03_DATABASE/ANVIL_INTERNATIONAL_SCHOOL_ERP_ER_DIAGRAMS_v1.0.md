# ANVIL International School ERP
# Entity Relationship Diagrams (ERD)

**Version:** 1.0  
**Status:** Draft for review — not approved  
**Notation:** Mermaid `erDiagram`  
**Database proposal:** PostgreSQL  
**Scope:** Single-school initial deployment; hostel is conditional/disabled

> These diagrams are logical design proposals derived from the current project requirements. They are not migration-ready SQL. Exact columns, enum values, constraints and tenancy strategy must be approved in the Database Design Document.

## 1. How to read these diagrams

- `||--o{` means one-to-many.
- `||--||` means one-to-one.
- `}o--o{` means many-to-many (normally resolved through a junction table).
- `PK` is primary key; `FK` is foreign key; `UK` is unique key.
- Most entities use UUID primary keys.
- Audit columns are omitted from diagrams for readability.
- `users` represents login accounts; `people` represents person identity. A person does not automatically receive a login account.
- Names and labels are illustrative schema identifiers, not official school policy.

## 2. Institution, people and identity

```mermaid
erDiagram
    INSTITUTION ||--o{ SYSTEM_SETTINGS : configures
    PEOPLE ||--o| USERS : may_have_account
    USERS ||--o{ USER_SESSIONS : owns
    PEOPLE ||--o| STUDENTS : student_profile
    PEOPLE ||--o| GUARDIANS : guardian_profile
    PEOPLE ||--o| STAFF : staff_profile
    USERS ||--o{ USER_PERSON_LINKS : links
    PEOPLE ||--o{ USER_PERSON_LINKS : linked_person

    INSTITUTION {
      uuid id PK
      string institution_code UK
      string name
      string timezone
      string currency
      string academic_year_label
    }
    PEOPLE {
      uuid id PK
      string legal_name
      date date_of_birth
      string phone
      string email
      string status
    }
    USERS {
      uuid id PK
      string login_identifier UK
      string password_hash
      string account_status
      timestamptz last_login_at
    }
    USER_SESSIONS {
      uuid id PK
      uuid user_id FK
      string session_hash
      timestamptz expires_at
      timestamptz revoked_at
    }
    USER_PERSON_LINKS {
      uuid id PK
      uuid user_id FK
      uuid person_id FK
      string link_type
      string verification_status
    }
    STUDENTS {
      uuid id PK
      uuid person_id FK
      string student_number UK
      string lifecycle_status
    }
    GUARDIANS {
      uuid id PK
      uuid person_id FK
      string guardian_status
    }
    STAFF {
      uuid id PK
      uuid person_id FK
      string employee_number UK
      string employment_status
    }
    INSTITUTION {
      uuid id PK
      string institution_code UK
      string name
      string timezone
      string currency
      string academic_year_label
    }
    SYSTEM_SETTINGS {
      uuid id PK
      string setting_key UK
      jsonb setting_value
      boolean is_sensitive
    }
```

## 3. Roles, permissions and scoped assignments

```mermaid
erDiagram
    USERS ||--o{ USER_ROLE_ASSIGNMENTS : receives
    ROLES ||--o{ USER_ROLE_ASSIGNMENTS : assigned
    ROLES ||--o{ ROLE_PERMISSIONS : grants
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : included
    USER_ROLE_ASSIGNMENTS ||--o{ ROLE_ASSIGNMENT_HISTORY : history

    USERS { uuid id PK }
    ROLES {
      uuid id PK
      string role_key UK
      string display_name
      boolean is_system_role
    }
    PERMISSIONS {
      uuid id PK
      string permission_key UK
      string resource
      string action
    }
    ROLE_PERMISSIONS {
      uuid id PK
      uuid role_id FK
      uuid permission_id FK
    }
    USER_ROLE_ASSIGNMENTS {
      uuid id PK
      uuid user_id FK
      uuid role_id FK
      string scope_type
      uuid scope_id
      date effective_from
      date effective_to
      string status
    }
    ROLE_ASSIGNMENT_HISTORY {
      uuid id PK
      uuid assignment_id FK
      string event_type
      uuid actor_user_id FK
      timestamptz occurred_at
    }
```

## 4. Admissions and student conversion

```mermaid
erDiagram
    ADMISSION_APPLICATIONS ||--o{ ADMISSION_DOCUMENTS : has
    ADMISSION_APPLICATIONS ||--o{ ADMISSION_REVIEW_EVENTS : reviewed_by
    ADMISSION_APPLICATIONS ||--o| ADMISSION_CONVERSIONS : converts
    STUDENTS ||--o| ADMISSION_CONVERSIONS : created_from
    ACADEMIC_YEARS ||--o{ ADMISSION_APPLICATIONS : applies_for
    GRADE_LEVELS ||--o{ ADMISSION_APPLICATIONS : requested_grade
    FILE_ASSETS ||--o{ ADMISSION_DOCUMENTS : stores

    ADMISSION_APPLICATIONS {
      uuid id PK
      string application_number UK
      uuid academic_year_id FK
      uuid requested_grade_id FK
      string applicant_name
      string status
      timestamptz submitted_at
      uuid converted_student_id FK
    }
    ADMISSION_DOCUMENTS {
      uuid id PK
      uuid application_id FK
      uuid file_asset_id FK
      string document_type
      string verification_status
    }
    ADMISSION_REVIEW_EVENTS {
      uuid id PK
      uuid application_id FK
      uuid actor_user_id FK
      string event_type
      text notes
      timestamptz occurred_at
    }
    ADMISSION_CONVERSIONS {
      uuid id PK
      uuid application_id FK
      uuid student_id FK
      timestamptz converted_at
    }
    STUDENTS {
      uuid id PK
      string student_number UK
      string lifecycle_status
    }
    ACADEMIC_YEARS {
      uuid id PK
      string year_code UK
      date starts_on
      date ends_on
    }
    GRADE_LEVELS {
      uuid id PK
      string grade_code UK
      string display_name
    }
    FILE_ASSETS {
      uuid id PK
      string object_key UK
      string classification
      string scan_status
    }
```

## 5. Student, guardian and verification

```mermaid
erDiagram
    STUDENTS ||--o{ STUDENT_GUARDIANS : linked_to
    GUARDIANS ||--o{ STUDENT_GUARDIANS : linked_to
    STUDENT_GUARDIANS ||--o{ GUARDIAN_VERIFICATION_EVENTS : verification_history
    STUDENT_GUARDIANS ||--o{ GUARDIAN_CONSENTS : consent_history
    STUDENT_GUARDIANS ||--o{ PICKUP_AUTHORIZATIONS : pickup_rights
    PEOPLE ||--o| STUDENTS : profile
    PEOPLE ||--o| GUARDIANS : profile

    STUDENT_GUARDIANS {
      uuid id PK
      uuid student_id FK
      uuid guardian_id FK
      string relationship_type
      boolean is_primary_contact
      boolean is_legal_guardian
      boolean pickup_authorized
      string verification_status
      date effective_from
      date effective_to
      timestamptz revoked_at
    }
    GUARDIAN_VERIFICATION_EVENTS {
      uuid id PK
      uuid student_guardian_id FK
      uuid verifier_user_id FK
      string event_type
      string evidence_reference
      timestamptz occurred_at
    }
    GUARDIAN_CONSENTS {
      uuid id PK
      uuid student_guardian_id FK
      string consent_type
      string consent_status
      timestamptz effective_at
      timestamptz revoked_at
    }
    PICKUP_AUTHORIZATIONS {
      uuid id PK
      uuid student_guardian_id FK
      string authorized_person_name
      string identity_reference
      date valid_from
      date valid_to
      string status
    }
    STUDENTS {
      uuid id PK
      uuid person_id FK
      string student_number UK
    }
    GUARDIANS {
      uuid id PK
      uuid person_id FK
    }
    PEOPLE {
      uuid id PK
      string legal_name
    }
```

## 6. Academics and enrolment history

```mermaid
erDiagram
    ACADEMIC_YEARS ||--o{ STUDENT_ENROLMENTS : contains
    GRADE_LEVELS ||--o{ STUDENT_ENROLMENTS : grade
    SECTIONS ||--o{ STUDENT_ENROLMENTS : section
    STUDENTS ||--o{ STUDENT_ENROLMENTS : enrolled
    GRADE_LEVELS ||--o{ SECTIONS : has
    ACADEMIC_YEARS ||--o{ SECTIONS : schedules
    GRADE_LEVELS ||--o{ GRADE_SUBJECTS : offers
    SUBJECTS ||--o{ GRADE_SUBJECTS : mapped
    STAFF ||--o{ STAFF_CLASS_ASSIGNMENTS : assigned
    SECTIONS ||--o{ STAFF_CLASS_ASSIGNMENTS : taught

    ACADEMIC_YEARS {
      uuid id PK
      string year_code UK
      date starts_on
      date ends_on
      string status
    }
    GRADE_LEVELS {
      uuid id PK
      string grade_code UK
      string display_name
      integer display_order
    }
    SECTIONS {
      uuid id PK
      uuid grade_level_id FK
      uuid academic_year_id FK
      string section_name
      integer capacity
    }
    STUDENT_ENROLMENTS {
      uuid id PK
      uuid student_id FK
      uuid academic_year_id FK
      uuid grade_level_id FK
      uuid section_id FK
      date effective_from
      date effective_to
      string status
    }
    SUBJECTS {
      uuid id PK
      string subject_code UK
      string subject_name
    }
    GRADE_SUBJECTS {
      uuid id PK
      uuid grade_level_id FK
      uuid subject_id FK
      boolean is_mandatory
    }
    STAFF_CLASS_ASSIGNMENTS {
      uuid id PK
      uuid staff_id FK
      uuid section_id FK
      string assignment_type
      date effective_from
      date effective_to
    }
    STAFF {
      uuid id PK
      uuid person_id FK
      string employee_number UK
    }
```

## 7. Timetable and attendance

```mermaid
erDiagram
    ACADEMIC_YEARS ||--o{ TIMETABLES : owns
    SECTIONS ||--o{ TIMETABLES : for_section
    TIMETABLES ||--o{ TIMETABLE_SLOTS : contains
    SUBJECTS ||--o{ TIMETABLE_SLOTS : subject
    STAFF ||--o{ TIMETABLE_SLOTS : teacher
    STUDENTS ||--o{ STUDENT_ATTENDANCE : recorded
    ACADEMIC_YEARS ||--o{ STUDENT_ATTENDANCE : academic_context
    SECTIONS ||--o{ STUDENT_ATTENDANCE : class_context
    STUDENT_ATTENDANCE ||--o{ ATTENDANCE_CORRECTIONS : corrected_by
    USERS ||--o{ ATTENDANCE_CORRECTIONS : approves

    TIMETABLES {
      uuid id PK
      uuid academic_year_id FK
      uuid section_id FK
      string version_label
      string status
    }
    TIMETABLE_SLOTS {
      uuid id PK
      uuid timetable_id FK
      uuid subject_id FK
      uuid staff_id FK
      integer weekday
      time starts_at
      time ends_at
    }
    STUDENT_ATTENDANCE {
      uuid id PK
      uuid student_id FK
      uuid academic_year_id FK
      uuid section_id FK
      date attendance_date
      uuid timetable_slot_id FK
      string status
      uuid recorded_by_user_id FK
    }
    ATTENDANCE_CORRECTIONS {
      uuid id PK
      uuid attendance_id FK
      string original_status
      string corrected_status
      text reason
      uuid requested_by_user_id FK
      uuid approved_by_user_id FK
      timestamptz approved_at
    }
    STUDENTS { uuid id PK }
    ACADEMIC_YEARS { uuid id PK }
    SECTIONS { uuid id PK }
    SUBJECTS { uuid id PK }
    STAFF { uuid id PK }
    USERS { uuid id PK }
```

**Open modelling choice:** daily attendance, period attendance, or both. If both are supported, define separate attendance contexts or a `session_type` and carefully designed unique constraints.

## 8. Examinations and results

```mermaid
erDiagram
    ACADEMIC_YEARS ||--o{ EXAMINATIONS : schedules
    EXAMINATIONS ||--o{ EXAM_SUBJECTS : includes
    SUBJECTS ||--o{ EXAM_SUBJECTS : assessed
    EXAM_SUBJECTS ||--o{ EXAM_ASSESSMENT_COMPONENTS : contains
    STUDENTS ||--o{ STUDENT_MARKS : receives
    EXAM_ASSESSMENT_COMPONENTS ||--o{ STUDENT_MARKS : records
    STUDENT_MARKS ||--o{ MARK_CHANGE_HISTORY : history
    EXAMINATIONS ||--o{ RESULT_PUBLICATIONS : publishes

    EXAMINATIONS {
      uuid id PK
      uuid academic_year_id FK
      string exam_code UK
      string name
      date starts_on
      date ends_on
      string status
    }
    EXAM_SUBJECTS {
      uuid id PK
      uuid examination_id FK
      uuid subject_id FK
      numeric maximum_marks
      numeric pass_marks
    }
    EXAM_ASSESSMENT_COMPONENTS {
      uuid id PK
      uuid exam_subject_id FK
      string component_name
      numeric maximum_marks
      numeric weight
    }
    STUDENT_MARKS {
      uuid id PK
      uuid student_id FK
      uuid component_id FK
      numeric marks_obtained
      string status
    }
    MARK_CHANGE_HISTORY {
      uuid id PK
      uuid student_mark_id FK
      numeric old_marks
      numeric new_marks
      text reason
      uuid changed_by_user_id FK
      timestamptz changed_at
    }
    RESULT_PUBLICATIONS {
      uuid id PK
      uuid examination_id FK
      integer publication_version
      uuid approved_by_user_id FK
      timestamptz published_at
      string status
    }
    STUDENTS { uuid id PK }
    SUBJECTS { uuid id PK }
    ACADEMIC_YEARS { uuid id PK }
```

## 9. Fees and finance

```mermaid
erDiagram
    STUDENTS ||--o{ STUDENT_FEE_ASSIGNMENTS : assigned
    FEE_PLANS ||--o{ FEE_PLAN_VERSIONS : versioned
    FEE_PLAN_VERSIONS ||--o{ FEE_PLAN_ITEMS : defines
    FEE_COMPONENTS ||--o{ FEE_PLAN_ITEMS : included
    STUDENTS ||--o{ INVOICES : billed
    INVOICES ||--o{ INVOICE_LINES : contains
    PAYMENTS ||--o{ PAYMENT_ALLOCATIONS : allocated
    INVOICES ||--o{ PAYMENT_ALLOCATIONS : paid_by
    PAYMENTS ||--o{ REFUNDS : refunded
    STUDENTS ||--o{ STUDENT_DEPOSITS : holds
    STUDENT_DEPOSITS ||--o{ DEPOSIT_TRANSACTIONS : ledger

    FEE_PLANS {
      uuid id PK
      string plan_code UK
      string name
    }
    FEE_PLAN_VERSIONS {
      uuid id PK
      uuid fee_plan_id FK
      integer version_number
      date effective_from
      date effective_to
      string status
    }
    FEE_PLAN_ITEMS {
      uuid id PK
      uuid fee_plan_version_id FK
      uuid fee_component_id FK
      numeric amount
      string billing_frequency
    }
    FEE_COMPONENTS {
      uuid id PK
      string component_code UK
      string name
      boolean refundable
    }
    STUDENT_FEE_ASSIGNMENTS {
      uuid id PK
      uuid student_id FK
      uuid fee_plan_version_id FK
      date effective_from
      string status
    }
    INVOICES {
      uuid id PK
      uuid student_id FK
      string invoice_number UK
      date issue_date
      date due_date
      numeric total_amount
      string status
    }
    INVOICE_LINES {
      uuid id PK
      uuid invoice_id FK
      string description_snapshot
      numeric quantity
      numeric unit_amount
      numeric line_total
    }
    PAYMENTS {
      uuid id PK
      uuid student_id FK
      string provider_reference
      numeric amount
      string currency
      string status
    }
    PAYMENT_ALLOCATIONS {
      uuid id PK
      uuid payment_id FK
      uuid invoice_id FK
      numeric allocated_amount
    }
    REFUNDS {
      uuid id PK
      uuid payment_id FK
      numeric amount
      string status
      string reason
    }
    STUDENT_DEPOSITS {
      uuid id PK
      uuid student_id FK
      string deposit_type
      numeric principal_amount
      string status
    }
    DEPOSIT_TRANSACTIONS {
      uuid id PK
      uuid deposit_id FK
      string transaction_type
      numeric amount
      timestamptz occurred_at
    }
    STUDENTS { uuid id PK }
```

**Financial rule:** refundable deposits are represented separately from earned fee revenue. The final accounting ledger, tax treatment and reconciliation policy remain open.

## 10. Staff and HR

```mermaid
erDiagram
    PEOPLE ||--o| STAFF : profile
    DEPARTMENTS ||--o{ STAFF_ASSIGNMENTS : assigns
    STAFF ||--o{ STAFF_ASSIGNMENTS : works
    STAFF ||--o{ EMPLOYMENT_RECORDS : employment_history
    STAFF ||--o{ STAFF_LEAVE_REQUESTS : requests
    PAYROLL_PERIODS ||--o{ PAYROLL_RUNS : contains
    PAYROLL_RUNS ||--o{ PAYROLL_ITEMS : includes
    STAFF ||--o{ PAYROLL_ITEMS : paid_to

    STAFF {
      uuid id PK
      uuid person_id FK
      string employee_number UK
      string employment_status
    }
    DEPARTMENTS {
      uuid id PK
      string department_code UK
      string name
    }
    STAFF_ASSIGNMENTS {
      uuid id PK
      uuid staff_id FK
      uuid department_id FK
      string job_title
      date effective_from
      date effective_to
    }
    EMPLOYMENT_RECORDS {
      uuid id PK
      uuid staff_id FK
      date start_date
      date end_date
      string employment_type
    }
    STAFF_LEAVE_REQUESTS {
      uuid id PK
      uuid staff_id FK
      string leave_type
      date starts_on
      date ends_on
      string status
    }
    PAYROLL_PERIODS {
      uuid id PK
      date starts_on
      date ends_on
      string status
    }
    PAYROLL_RUNS {
      uuid id PK
      uuid payroll_period_id FK
      string run_status
      timestamptz finalized_at
    }
    PAYROLL_ITEMS {
      uuid id PK
      uuid payroll_run_id FK
      uuid staff_id FK
      numeric gross_amount
      numeric net_amount
    }
    PEOPLE { uuid id PK }
```

## 11. Transport

```mermaid
erDiagram
    TRANSPORT_ROUTES ||--o{ TRANSPORT_STOPS : contains
    VEHICLES ||--o{ ROUTE_ASSIGNMENTS : assigned
    TRANSPORT_ROUTES ||--o{ ROUTE_ASSIGNMENTS : operates
    STUDENTS ||--o{ STUDENT_TRANSPORT_ASSIGNMENTS : uses
    ROUTE_ASSIGNMENTS ||--o{ STUDENT_TRANSPORT_ASSIGNMENTS : allocated
    DRIVERS ||--o{ ROUTE_ASSIGNMENTS : drives

    TRANSPORT_ROUTES {
      uuid id PK
      string route_code UK
      string route_name
      string status
    }
    TRANSPORT_STOPS {
      uuid id PK
      uuid route_id FK
      string stop_name
      integer sequence_number
    }
    VEHICLES {
      uuid id PK
      string registration_number UK
      integer capacity
      string status
    }
    DRIVERS {
      uuid id PK
      uuid person_id FK
      string licence_reference
      string status
    }
    ROUTE_ASSIGNMENTS {
      uuid id PK
      uuid route_id FK
      uuid vehicle_id FK
      uuid driver_id FK
      date effective_from
      date effective_to
    }
    STUDENT_TRANSPORT_ASSIGNMENTS {
      uuid id PK
      uuid student_id FK
      uuid route_assignment_id FK
      uuid pickup_stop_id FK
      uuid dropoff_stop_id FK
      string status
    }
    STUDENTS { uuid id PK }
```

## 12. Library

```mermaid
erDiagram
    LIBRARY_ITEMS ||--o{ LIBRARY_ITEM_COPIES : has_copies
    LIBRARY_CATEGORIES ||--o{ LIBRARY_ITEMS : classifies
    LIBRARY_ITEM_COPIES ||--o{ LIBRARY_LOANS : loan_history
    STUDENTS ||--o{ LIBRARY_LOANS : borrows

    LIBRARY_ITEMS {
      uuid id PK
      string catalogue_code UK
      string title
      uuid category_id FK
    }
    LIBRARY_CATEGORIES {
      uuid id PK
      string category_name UK
    }
    LIBRARY_ITEM_COPIES {
      uuid id PK
      uuid item_id FK
      string accession_number UK
      string copy_status
    }
    LIBRARY_LOANS {
      uuid id PK
      uuid copy_id FK
      uuid student_id FK
      date issued_on
      date due_on
      date returned_on
      string status
    }
    STUDENTS { uuid id PK }
```

## 13. Student welfare and medical support (restricted)

```mermaid
erDiagram
    STUDENTS ||--o{ WELFARE_CASES : subject
    WELFARE_CASES ||--o{ WELFARE_CASE_NOTES : contains
    WELFARE_CASES ||--o{ WELFARE_ACTIONS : tracks
    STUDENTS ||--o{ MEDICAL_SUPPORT_RECORDS : has
    STUDENTS ||--o{ STUDENT_EMERGENCY_CONTACTS : contacts

    WELFARE_CASES {
      uuid id PK
      uuid student_id FK
      string case_type
      string sensitivity_level
      string status
      timestamptz opened_at
      timestamptz closed_at
    }
    WELFARE_CASE_NOTES {
      uuid id PK
      uuid case_id FK
      uuid author_user_id FK
      text encrypted_or_restricted_content
      timestamptz created_at
    }
    WELFARE_ACTIONS {
      uuid id PK
      uuid case_id FK
      string action_type
      string status
      uuid assigned_user_id FK
    }
    MEDICAL_SUPPORT_RECORDS {
      uuid id PK
      uuid student_id FK
      string record_type
      text restricted_summary
      uuid recorded_by_user_id FK
    }
    STUDENT_EMERGENCY_CONTACTS {
      uuid id PK
      uuid student_id FK
      string contact_name
      string relationship
      string phone
    }
    STUDENTS { uuid id PK }
```

## 14. Hostel (conditional; feature disabled until approval)

```mermaid
erDiagram
    HOSTEL_BUILDINGS ||--o{ HOSTEL_ROOMS : contains
    HOSTEL_ROOMS ||--o{ HOSTEL_BEDS : contains
    HOSTEL_BEDS ||--o{ HOSTEL_ALLOCATIONS : allocated_over_time
    STUDENTS ||--o{ HOSTEL_ALLOCATIONS : assigned
    HOSTEL_ALLOCATIONS ||--o{ HOSTEL_LEAVE_REQUESTS : requests
    HOSTEL_LEAVE_REQUESTS ||--o{ HOSTEL_OUTPASSES : authorizes
    HOSTEL_BUILDINGS ||--o{ HOSTEL_STAFF_ASSIGNMENTS : staffed
    STAFF ||--o{ HOSTEL_STAFF_ASSIGNMENTS : assigned

    HOSTEL_BUILDINGS {
      uuid id PK
      string building_name
      string hostel_category
      string status
    }
    HOSTEL_ROOMS {
      uuid id PK
      uuid building_id FK
      string room_number
      integer capacity
    }
    HOSTEL_BEDS {
      uuid id PK
      uuid room_id FK
      string bed_code
      string status
    }
    HOSTEL_ALLOCATIONS {
      uuid id PK
      uuid bed_id FK
      uuid student_id FK
      date starts_on
      date ends_on
      string status
    }
    HOSTEL_LEAVE_REQUESTS {
      uuid id PK
      uuid allocation_id FK
      string leave_type
      timestamptz requested_departure
      timestamptz expected_return
      string approval_status
    }
    HOSTEL_OUTPASSES {
      uuid id PK
      uuid leave_request_id FK
      timestamptz checked_out_at
      timestamptz checked_in_at
      uuid verified_by_user_id FK
    }
    HOSTEL_STAFF_ASSIGNMENTS {
      uuid id PK
      uuid building_id FK
      uuid staff_id FK
      string duty_scope
      date effective_from
      date effective_to
    }
    STUDENTS { uuid id PK }
    STAFF { uuid id PK }
```

**Critical safeguards:** Boys' and girls' hostel access must be separately scoped and server-enforced. A warden must not inherit access to the other facility. Bed allocation must prevent overlapping active date ranges. Hostel remains disabled until operational approval.

## 15. Inventory, facilities and visitors

```mermaid
erDiagram
    INVENTORY_CATEGORIES ||--o{ INVENTORY_ITEMS : classifies
    INVENTORY_ITEMS ||--o{ INVENTORY_STOCK_MOVEMENTS : movement
    FACILITY_SPACES ||--o{ FACILITY_MAINTENANCE_REQUESTS : issues
    FACILITY_MAINTENANCE_REQUESTS ||--o{ FACILITY_MAINTENANCE_EVENTS : history
    VISITOR_LOGS ||--o| VISITOR_BADGES : badge

    INVENTORY_CATEGORIES {
      uuid id PK
      string category_name UK
    }
    INVENTORY_ITEMS {
      uuid id PK
      uuid category_id FK
      string item_code UK
      string item_name
      numeric quantity_on_hand
    }
    INVENTORY_STOCK_MOVEMENTS {
      uuid id PK
      uuid inventory_item_id FK
      string movement_type
      numeric quantity
      timestamptz occurred_at
    }
    FACILITY_SPACES {
      uuid id PK
      string space_code UK
      string space_name
      string status
    }
    FACILITY_MAINTENANCE_REQUESTS {
      uuid id PK
      uuid facility_space_id FK
      string priority
      string status
    }
    FACILITY_MAINTENANCE_EVENTS {
      uuid id PK
      uuid request_id FK
      string event_type
      timestamptz occurred_at
    }
    VISITOR_LOGS {
      uuid id PK
      string visitor_name
      string purpose
      string host_name
      timestamptz checked_in_at
      timestamptz checked_out_at
    }
    VISITOR_BADGES {
      uuid id PK
      uuid visitor_log_id FK
      string badge_code UK
      string status
    }
```

## 16. Files, notifications, integrations and audit

```mermaid
erDiagram
    USERS ||--o{ AUDIT_EVENTS : acts
    USERS ||--o{ NOTIFICATION_DELIVERIES : receives
    NOTIFICATION_EVENTS ||--o{ NOTIFICATION_DELIVERIES : dispatches
    NOTIFICATION_TEMPLATES ||--o{ NOTIFICATION_EVENTS : renders
    USERS ||--o{ FILE_ASSETS : uploads
    INTEGRATION_CONNECTIONS ||--o{ INTEGRATION_EVENTS : records

    FILE_ASSETS {
      uuid id PK
      uuid uploaded_by_user_id FK
      string object_key UK
      string classification
      string mime_type
      bigint byte_size
      string scan_status
    }
    NOTIFICATION_TEMPLATES {
      uuid id PK
      string template_key UK
      string channel
      string status
    }
    NOTIFICATION_EVENTS {
      uuid id PK
      uuid template_id FK
      string event_type
      string status
    }
    NOTIFICATION_DELIVERIES {
      uuid id PK
      uuid event_id FK
      uuid recipient_user_id FK
      string provider_reference
      string delivery_status
    }
    INTEGRATION_CONNECTIONS {
      uuid id PK
      string provider_key
      string status
    }
    INTEGRATION_EVENTS {
      uuid id PK
      uuid integration_id FK
      string event_key
      string processing_status
    }
    AUDIT_EVENTS {
      uuid id PK
      uuid actor_user_id FK
      string action
      string resource_type
      uuid resource_id
      timestamptz occurred_at
      string outcome
    }
    USERS { uuid id PK }
```

## 17. Complete domain overview

```mermaid
flowchart TB
    IAM[Identity, People, Users] --> ACCESS[Roles, Permissions, Scopes]
    IAM --> ADMISSION[Admissions]
    IAM --> PEOPLE[Students, Guardians, Staff]
    ADMISSION --> STUDENTS[Student Records]
    PEOPLE --> ACADEMIC[Academics, Enrolment, Timetable]
    ACADEMIC --> ATTENDANCE[Attendance]
    ACADEMIC --> EXAMS[Examinations and Results]
    STUDENTS --> GUARDIANS[Guardian Relationships]
    STUDENTS --> FINANCE[Fees and Finance]
    STUDENTS --> TRANSPORT[Transport]
    STUDENTS --> LIBRARY[Library]
    STUDENTS --> WELFARE[Student Welfare - Restricted]
    STUDENTS --> HOSTEL[Hostel - Conditional]
    STAFF[Staff and HR] --> ACADEMIC
    STAFF --> HR[HR and Payroll - Restricted]
    OPS[Inventory, Facilities, Visitors] --> OPSDB[(Operations Data)]
    FILES[File Metadata and Object Storage] -. supports .-> ADMISSION
    FILES -. supports .-> PEOPLE
    PLATFORM[Audit, Notifications, Settings, Integrations] -. cross-cutting .-> IAM
    PLATFORM -. cross-cutting .-> FINANCE
    PLATFORM -. cross-cutting .-> WELFARE
```

## 18. Relationship and constraint checklist

| Area | Required rule |
|---|---|
| Account/person | Login account is separate from person/student/guardian/staff profile |
| Guardian | Student–guardian is many-to-many through verified relationship record |
| Guardian access | Unverified/revoked relationship grants no child record access |
| Admission | One application converts to at most one student |
| Student history | Enrolment is year-scoped and historical |
| Attendance | Unique key depends on approved daily/period model |
| Marks | Marks cannot exceed configured maximum |
| Results | Publication is versioned and approval-controlled |
| Finance | Settled payment allocations cannot exceed payment or invoice balance |
| Deposits | Refundable deposits are separate from earned fees |
| Files | Private files require authorization and short-lived access |
| Welfare | Restricted record access and audited reads/exports |
| Hostel | Feature disabled until approval; bed allocations cannot overlap |
| Hostel segregation | Boys/girls access scopes are independently enforced |
| Audit | Append-only events; secrets and sensitive content redacted |

## 19. Decisions required before SQL migrations

1. Single-school versus multi-school tenancy.
2. Attendance grain: daily, period-wise, or both.
3. Canonical person identity and duplicate resolution.
4. Student, admission, employee, receipt and invoice number formats.
5. Money storage representation and rounding policy.
6. Finance ledger depth and reconciliation model.
7. Guardian verification evidence and dispute workflow.
8. Result grading, moderation and correction workflow.
9. Welfare/medical data retention and authorized roles.
10. Hostel approval, facility scope, staff scope and operational rules.
11. File storage provider and malware scanning.
12. RLS decision and connection-pooling strategy.

## 20. Review status

All diagrams are logical drafts. Validate every relationship against the approved SRS, the approved Database Design Document, and stakeholder decisions before generating Drizzle schema or SQL migrations.
