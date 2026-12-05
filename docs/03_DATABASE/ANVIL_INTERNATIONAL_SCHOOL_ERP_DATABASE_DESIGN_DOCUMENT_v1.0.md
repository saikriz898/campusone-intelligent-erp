# ANVIL International School ERP
# Database Design Document (DDD)

**Version:** 1.0  
**Status:** Draft for technical review — not approved  
**Prepared:** 05 December 2026  
**Database baseline:** PostgreSQL; Neon is the proposed managed provider; Drizzle ORM/Kit is proposed  
**Scope:** Single-school initial deployment; future multi-school tenancy remains an explicit architecture decision

> **Document status notice:** This document translates the current PRD, SRS, System Architecture Document (SAD), and Technical Design Document (TDD) into a proposed relational data model. It is not evidence of institutional approval, legal compliance, final technology selection, or verified school operations. Items marked **PROPOSED**, **OPEN**, or **CONDITIONAL** require review.

---

## 1. Purpose

Define the logical and physical database design for ANVIL International School ERP, including domain boundaries, entities, relationships, integrity constraints, indexes, security controls, historical data handling, migrations, backup, retention, and acceptance criteria.

## 2. Source basis and interpretation

This design uses the project PRD v1.0, SRS v1.0, SAD v1.0, and TDD v1.0. The source documents describe a CBSE K–12 school baseline, admissions currently closed, hostel capability conditional/disabled, optional AI functions, parent/guardian verification, age-aware student access, finance controls, academic history, and auditability.

The design preserves the source distinction between:
- **Source-configured values:** values supplied in the initial institutional JSON and recorded in the PRD/SRS.
- **Proposed engineering design:** table structures, keys, constraints, indexes, and implementation patterns proposed here.
- **Open decisions:** policies, providers, legal requirements, or workflows not yet approved.

No legal age rule, CBSE affiliation status, school approval, fee schedule, or hostel operating policy is inferred by this database design.

## 3. Design objectives

1. Maintain referential integrity across all school domains.
2. Preserve student, guardian, staff, academic, attendance, examination, and financial history.
3. Enforce authorization in the application service layer and, where justified, PostgreSQL Row-Level Security (RLS).
4. Keep sensitive child, guardian, medical, safeguarding, payroll, and financial data access-controlled.
5. Support reliable transactions for admission conversion, fee collection, payment allocation, result publication, attendance correction, and hostel bed allocation.
6. Support safe schema evolution through reviewed, versioned migrations.
7. Avoid premature microservices and unnecessary database fragmentation.

## 4. Database architecture

### 4.1 Proposed platform

| Concern | Proposal | Status |
|---|---|---|
| Relational database | PostgreSQL | Proposed baseline |
| Managed hosting | Neon | Proposed provider |
| ORM and migrations | Drizzle ORM + Drizzle Kit | Proposed |
| Primary identifiers | UUID | Proposed |
| Time storage | `timestamptz` in UTC | Proposed |
| School timezone | `Asia/Kolkata` | Source-configured |
| Currency | INR, stored as integer minor units or exact decimal | INR is source-configured; storage representation proposed |
| File content | Private/public object storage; metadata in PostgreSQL | Proposed |
| Cache/job store | Redis/Upstash only if required | Optional proposal |

### 4.2 Deployment boundary

The initial product is documented as a single-school system. Do not add a `school_id` to every table by habit. Before implementation, decide whether multi-school tenancy is a committed requirement. If approved, introduce a consistent tenant key and tenant-scoped unique constraints across all tenant-owned records, not a partial mixture.

### 4.3 Logical domains

1. Institution and configuration
2. Identity and people
3. Roles and permissions
4. Admissions
5. Students and guardians
6. Academics and enrolment
7. Timetable
8. Attendance
9. Examinations and results
10. Fees and finance
11. Staff and HR
12. Transport
13. Library
14. Communication
15. Student safety and welfare
16. Hostel — conditional
17. Inventory, facilities and visitors
18. Files and documents
19. System operations, integrations and audit

## 5. Global conventions

### 5.1 Naming

- Use `snake_case` for schema, table, column, index, and constraint names.
- Use plural table names consistently.
- Primary key: `id`.
- Foreign key: `<referenced_entity>_id`.
- Timestamps: `created_at`, `updated_at`; use `deleted_at` only for approved soft-delete cases.
- Boolean columns: `is_...` or `has_...`.
- Enumerated workflow values should be stable machine-readable strings.
- Avoid reserved SQL words and unexplained abbreviations.

### 5.2 Common columns

Common columns are not mandatory on every table; apply them according to table purpose.

| Column | Type | Purpose |
|---|---|---|
| `id` | `uuid` | Internal primary key |
| `created_at` | `timestamptz` | Creation timestamp |
| `updated_at` | `timestamptz` | Last update timestamp |
| `created_by_user_id` | `uuid` nullable FK | Actor creating the record |
| `updated_by_user_id` | `uuid` nullable FK | Actor updating the record |
| `version` | `integer` | Optimistic concurrency where needed |
| `deleted_at` | `timestamptz` nullable | Soft deletion only where permitted |

Audit events must not depend solely on mutable `updated_by` fields.

### 5.3 Identifier strategy

- Use UUIDs for internal primary keys.
- Keep admission number, student number, employee number, receipt number, invoice number, and asset code as separate business identifiers.
- Business identifiers must be unique within the relevant policy scope and must not be used as foreign keys.
- Generate human-readable identifiers through a transactional sequence/counter service; never rely on `MAX(number) + 1`.

### 5.4 Types and precision

- Money: `numeric(12,2)` where decimal currency arithmetic is required, or integer paise with a documented conversion rule. Choose one consistent representation before migrations.
- Date of birth and school calendar dates: `date`.
- Event timestamps: `timestamptz`.
- Phone numbers: normalized text, not numeric.
- Email: normalized text with application validation; case-insensitive uniqueness only where account policy requires it.
- Long descriptions: `text`.
- Flexible settings: `jsonb` only for genuinely variable configuration, not as a replacement for relational entities.
- Never store passwords in plaintext; store only a strong password hash or use an approved identity provider.

## 6. Entity ownership and boundaries

Each domain owns its tables and exposes application-service operations to other domains. Cross-domain writes must use explicit transactions or durable asynchronous workflows. A module must not directly mutate another module's tables without an approved boundary.

| Domain | Owns | Examples |
|---|---|---|
| Identity | Login accounts, sessions, recovery and MFA | `users`, `user_sessions` |
| Access control | Roles, permissions, assignments | `roles`, `permissions` |
| Admissions | Enquiry and application lifecycle | `admission_applications` |
| Student records | Student identity and lifecycle | `students`, `student_status_history` |
| Guardian records | Guardian people, relationships, verification | `guardians`, `student_guardians` |
| Academics | Academic years, grades, sections, subjects, enrolments | `academic_years`, `student_enrolments` |
| Attendance | Attendance events and corrections | `student_attendance`, `attendance_corrections` |
| Exams | Assessments, marks, approvals and publication | `examinations`, `student_marks` |
| Finance | Fee configuration, invoices, payments, allocations, refunds, deposits | `invoices`, `payments` |
| HR | Staff and employment records | `staff`, `employment_records` |
| Operations | Transport, library, inventory, facilities, visitors | Domain-specific tables |
| Welfare | Restricted student support and incident records | `welfare_cases` |
| Hostel | Residential operations; disabled until approved | `hostel_beds`, `hostel_allocations` |
| Platform | Files, notifications, audit, jobs and integrations | `file_assets`, `audit_events` |

## 7. Core identity and access model

### 7.1 Person and account separation

A `user` is an authentication principal, not necessarily a student or staff record. A person may have one account linked to one or more permitted profiles according to account policy. Do not duplicate login credentials inside student, guardian, or staff tables.

Proposed tables:
- `users`
- `user_sessions`
- `user_recovery_tokens`
- `user_mfa_methods` (if MFA is enabled)
- `people`
- `staff`
- `guardians`
- `students`
- `user_person_links`

`people` stores shared person identity fields. Sensitive details should be minimized and access-scoped. A `user_person_links` row links an account to a person and records verification/status; enforce uniqueness rules approved by the identity policy.

### 7.2 Roles and permissions

Use role-permission mapping plus scoped assignments:
- `roles`
- `permissions`
- `role_permissions`
- `user_role_assignments`
- `permission_scopes` or structured scope columns on assignments
- `role_assignment_history`

A role name is not sufficient authorization. The authorization service must evaluate role, action, resource, record relationship, class/department scope, effective dates, and status. Do not grant a universal administrator permission bundle by default.

### 7.3 Guardian relationship model

A student and guardian relationship is many-to-many. `student_guardians` stores the current relationship and permissions; `guardian_verification_events` stores append-only verification history.

Required relationship attributes include:
- relationship type (parent, legal guardian, other approved relation)
- primary contact flag
- legal authority status where relevant
- communication preference
- consent status and evidence reference
- authorized pickup status
- effective start/end dates
- verification status, verifier and verification timestamp
- revocation status/reason and history

Do not auto-verify a relationship based only on matching phone number, address, surname, or uploaded document. The school verification process is authoritative.

## 8. Admissions and student lifecycle

### 8.1 Admission workflow

Proposed path:
`enquiry -> application -> document review -> assessment/interview (if used) -> decision -> offer -> acceptance -> fee/registration steps -> student creation -> enrolment`

The initial configuration states admissions are CLOSED and applications are disabled. The application layer must reject new submissions while closed; database state alone is not the public control.

### 8.2 Conversion integrity

- `admission_applications` must have a stable application number.
- An application may create at most one student record.
- Record conversion using `converted_student_id`, `converted_at`, and a unique constraint or separate conversion table.
- Preserve application and document history after conversion.
- Do not overwrite application data with later student profile edits.

### 8.3 Student lifecycle

Use a current status on `students` plus append-only `student_status_history`. Academic promotion is represented by a new `student_enrolments` row for the next academic year; do not overwrite the previous class/grade history.

## 9. Academic model

Core tables:
- `academic_years`
- `grade_levels`
- `sections`
- `class_groups` (if a grade/section combination is represented as a separate class cohort)
- `subjects`
- `grade_subjects`
- `student_enrolments`
- `staff_class_assignments`
- `staff_subject_assignments`
- `academic_calendar_events`
- `timetables`
- `timetable_slots`

A student must not have overlapping active enrolments for the same academic year unless an explicitly approved special case exists. Academic-year, grade and section references must be retained historically. Grade/section labels should not be hard-coded into application logic.

## 10. Attendance model

Proposed tables:
- `student_attendance`
- `staff_attendance`
- `attendance_sessions` (if attendance is period/session-based)
- `attendance_corrections`
- `attendance_statuses` or controlled status values

**OPEN DECISION:** The school must choose daily homeroom attendance, period-wise attendance, or both. This determines the natural uniqueness key. For daily attendance, enforce one record per student/date/attendance context. For period attendance, include timetable/session identity. Corrections must preserve original value, corrected value, reason, actor, approver, and timestamp.

## 11. Examination model

Proposed tables:
- `examinations`
- `exam_subjects`
- `exam_assessment_components`
- `student_marks`
- `mark_change_history`
- `result_approval_events`
- `result_publications`

Marks must be bounded by the configured maximum. Published results must be versioned or frozen; later corrections require an authorized correction workflow and audit trail. Do not make a published result silently change when source marks are edited.

## 12. Finance model

### 12.1 Required concepts

Separate fee configuration, student charges, invoices, payment events, payment allocation, refunds, and refundable deposits. The initial source fee schedule is configuration data requiring institutional verification before use as live billing.

Proposed tables:
- `fee_categories`
- `fee_components`
- `fee_plans`
- `fee_plan_versions`
- `fee_plan_items`
- `student_fee_assignments`
- `invoices`
- `invoice_lines`
- `payment_intents`
- `payments`
- `payment_allocations`
- `payment_receipts`
- `refunds`
- `student_deposits`
- `deposit_transactions`
- `scholarships`
- `student_concessions`
- `financial_adjustments`

### 12.2 Integrity rules

- Invoice totals must equal the sum of invoice lines plus/minus explicitly modelled adjustments.
- Payment allocation cannot exceed the unallocated settled payment amount.
- Payment allocation cannot exceed the invoice's outstanding balance.
- A payment is not considered settled solely because the browser reports success; verify provider callback/signature or approved reconciliation source.
- Use idempotency keys for payment initiation and provider event processing.
- Do not store card PAN, CVV, or banking credentials.
- Refunds must reference the original settled payment and be capped by refundable amount.
- Refundable deposits are liabilities, not earned fee revenue.
- Posted financial records must not be destructively edited. Use reversal/adjustment records.
- Fee plan versions must preserve the schedule used when a student was billed.

**OPEN DECISION:** Final accounting ledger depth, tax treatment, receipt numbering, refund approvals, installment rules and finance reconciliation policy require the school finance owner.

## 13. Staff and HR model

Proposed tables:
- `staff`
- `departments`
- `job_titles`
- `employment_records`
- `staff_assignments`
- `staff_documents`
- `leave_types`
- `staff_leave_requests`
- `payroll_periods`
- `payroll_runs`
- `payroll_items`
- `payroll_adjustments`

Payroll data is highly restricted. Payroll calculation, statutory deductions, tax treatment and retention require finance/HR and legal review before activation.

## 14. Transport model

Proposed tables:
- `transport_routes`
- `transport_stops`
- `vehicles`
- `drivers`
- `vehicle_attendants`
- `route_assignments`
- `student_transport_assignments`
- `transport_attendance_events`
- `vehicle_maintenance_records`

Vehicle capacity, driver authorization, route safety and student pickup/drop-off controls must be enforced in application workflows. Do not expose route or child movement data publicly.

## 15. Library model

Proposed tables:
- `library_items`
- `library_item_copies`
- `library_categories`
- `library_memberships`
- `library_loans`
- `library_reservations`
- `library_fines`
- `library_stock_events`

A title/catalogue item and a physical copy are different entities. Loan uniqueness and availability must be transactionally enforced.

## 16. Communication model

Proposed tables:
- `notification_templates`
- `notification_preferences`
- `notification_events`
- `notification_deliveries`
- `message_announcements`
- `message_recipients`
- `communication_consents`

Store delivery status and provider references, not unnecessary message secrets. Sensitive student content should not be placed in broad push/email previews.

## 17. Student safety and welfare

Proposed tables:
- `welfare_cases`
- `welfare_case_participants`
- `welfare_case_notes`
- `welfare_actions`
- `medical_support_records`
- `student_emergency_contacts`
- `pickup_authorizations`
- `authorized_pickup_events`

Restrict these records to designated authorized roles and explicitly scoped case access. Medical and safeguarding notes must not be exposed through general parent/student APIs. Access and exports must be audited. Retention and disclosure rules require school/legal approval.

## 18. Hostel — conditional domain

Hostel tables must exist only as a disabled/conditional capability until the institution approves the facility, staffing, safeguarding policy, operational readiness, fees and emergency procedures.

Proposed tables:
- `hostel_buildings`
- `hostel_rooms`
- `hostel_beds`
- `hostel_staff_assignments`
- `hostel_allocations`
- `hostel_attendance_events`
- `hostel_leave_requests`
- `hostel_outpasses`
- `hostel_visitors`
- `hostel_meal_plans`
- `hostel_complaints`
- `hostel_incidents`
- `hostel_fee_assignments`

Boys' and girls' records must be segregated by server-enforced scope. A warden must not automatically access the other hostel's records. Prevent overlapping active bed allocations using a transaction-safe database constraint strategy (for example, a PostgreSQL exclusion constraint over a `daterange`, where suitable) and an application transaction. Do not assume that an image or planned facility proves that a hostel is operational.

## 19. Inventory, facilities and visitors

Proposed tables:
- `inventory_categories`
- `inventory_items`
- `inventory_stock_movements`
- `purchase_orders`
- `suppliers`
- `asset_register`
- `facility_spaces`
- `facility_maintenance_requests`
- `facility_maintenance_events`
- `visitor_logs`
- `visitor_badges`
- `visitor_host_approvals`

Visitors and contractors must have purpose, host, check-in/out timestamps and approval evidence. Sensitive visitor identity data needs retention limits.

## 20. Files and documents

Proposed table: `file_assets`.

Store metadata only:
- object storage key (not a public URL)
- original filename (sanitized)
- MIME type and detected type
- byte size
- checksum
- storage provider/bucket
- visibility classification
- owner domain and owner record
- upload actor and timestamp
- malware scan status
- retention category
- deletion status

Private files must be downloaded through an authorization-checked service that issues short-lived access. Never store private object URLs as permanent public links. File bytes should not be stored in ordinary relational rows.

## 21. System configuration, jobs, integrations and audit

Proposed tables:
- `system_settings`
- `feature_flags`
- `integration_connections`
- `integration_events`
- `background_jobs` (only if job system needs DB persistence)
- `audit_events`
- `data_export_jobs`
- `import_jobs`
- `import_job_rows`
- `schema_migration_notes` (optional operational record)

`audit_events` should be append-only to application roles. Include actor, action, resource type/id, timestamp, request/correlation ID, outcome, reason where required, and carefully redacted before/after data. Do not log passwords, tokens, full payment secrets, or unnecessary child/medical data.

## 22. Primary keys, foreign keys and constraints

1. Every entity table has a UUID primary key unless a natural immutable key is justified.
2. Foreign keys are mandatory for required relationships.
3. Use `ON DELETE RESTRICT` for core academic, finance, identity and audit history.
4. Use `ON DELETE CASCADE` only for dependent, non-historical child rows where deletion is explicitly safe.
5. Prefer status changes/archival to physical deletion for institutional records.
6. Add `CHECK` constraints for positive amounts, valid date ranges, valid mark bounds and non-negative counts.
7. Add unique constraints for business identifiers within their defined scope.
8. Add partial unique indexes for active-only uniqueness where appropriate.
9. Use exclusion constraints for overlapping time/range allocations when supported and correctly modelled.
10. Never rely on frontend validation for integrity.

## 23. Indexing strategy

Create indexes based on actual query paths and explain plans. Initial candidates:

| Table | Candidate index | Reason |
|---|---|---|
| `users` | unique normalized login identifier | Login lookup |
| `user_sessions` | `(user_id, expires_at)` | Active session lookup |
| `student_guardians` | `(guardian_id, status)`, `(student_id, status)` | Relationship-scoped access |
| `admission_applications` | unique `application_number`; `(status, submitted_at)` | Admission workflow |
| `students` | unique `student_number`; `(status, created_at)` | Student lookup |
| `student_enrolments` | `(academic_year_id, section_id, status)` | Class rosters |
| `student_attendance` | unique context key; `(student_id, attendance_date)` | Attendance queries |
| `student_marks` | unique `(exam_subject_id, student_id, component_id)` | Result entry |
| `invoices` | `(student_id, status, due_date)` | Fee ledger |
| `payments` | unique provider transaction reference where non-null | Payment idempotency |
| `payment_allocations` | `(invoice_id)` and `(payment_id)` | Allocation reconciliation |
| `audit_events` | `(occurred_at)`, `(actor_user_id, occurred_at)`, `(resource_type, resource_id)` | Audit search |
| `file_assets` | `(owner_type, owner_id)`, `(scan_status, created_at)` | File retrieval/scanning |
| `hostel_allocations` | bed/date range index and active uniqueness | Allocation safety |

Do not add indexes to every column. Index write-heavy tables selectively and review index bloat.

## 24. Transactions and concurrency

Use database transactions for:
- admission application conversion to student
- enrolment and class placement
- attendance correction plus audit event
- examination result approval/publication
- invoice creation and line calculation
- payment settlement and allocation
- refund creation
- deposit receipt/refund
- library copy checkout/return
- hostel bed allocation and release
- inventory stock movement

Use idempotency keys for external callbacks and retried commands. Use optimistic concurrency (`version`) or row locks for workflows where two operators may update the same record. Retry serialization/deadlock failures safely with bounded retries.

## 25. Historical data and audit

- Academic-year history must be preserved.
- Student promotion creates a new enrolment; prior enrolment remains queryable.
- Fee plan changes create new versions; issued invoices retain the original line values.
- Attendance corrections append a correction record and retain the original event.
- Published result changes require a correction/republication record.
- Guardian verification and revocation events are retained.
- Employment changes retain effective dates.
- Posted finance entries are reversed/adjusted, not overwritten.
- Audit logs are append-only and access-controlled.

## 26. Data classification

| Classification | Examples | Minimum controls |
|---|---|---|
| Public | Approved website content, public events | Publication approval |
| Internal | Timetables, general operations | Authenticated access |
| Confidential | Student profile, guardian contact, fee balances | Role + record scope, audit |
| Restricted | Medical, safeguarding, identity documents, payroll | Narrow roles, purpose-limited access, enhanced audit, export controls |
| Secret | Password hashes, session tokens, integration secrets | Never expose; secret manager/hash-only storage |

## 27. Row-Level Security and application authorization

Application-level authorization is mandatory. PostgreSQL RLS is a defence-in-depth option, not a substitute for policy logic. Before enabling RLS:
- define the database connection role model;
- ensure pooled connections cannot leak session context;
- set and clear transaction-local user/scope context safely;
- test every query path and background job;
- ensure privileged migration roles are isolated;
- add negative tests for cross-student, cross-guardian, cross-class, boys/girls hostel and welfare-case access.

## 28. Retention, archival and deletion

Retention periods are **OPEN** and must be approved by school governance and qualified legal/privacy review. Build configurable retention categories and legal-hold capability where needed. Do not promise immediate deletion if statutory or safeguarding retention applies. Support:
- correction of inaccurate records;
- account deactivation;
- relationship revocation;
- archival;
- controlled export;
- approved deletion/anonymization;
- audit evidence of each action.

## 29. Import and migration

- Treat initial JSON as configuration input, not a production database dump.
- Validate all imported records against a versioned schema.
- Provide dry-run, error report, duplicate detection and approval.
- Preserve source references and import batch IDs.
- Never silently overwrite verified records.
- Use forward migrations; destructive migrations require backup, impact review and rollback/forward-fix plan.
- Test migrations on a production-like copy before release.

## 30. Backup and recovery

Proposed controls:
- provider-managed point-in-time recovery subject to plan capability;
- scheduled logical backups where required;
- encrypted backup storage;
- restricted backup access;
- periodic restore drills;
- documented RPO/RTO approved by the institution;
- verify restore consistency for database and object storage metadata/content.
Exact RPO/RTO and backup retention are **OPEN**.

## 31. Open decisions register

| ID | Decision | Why it matters | Required owner |
|---|---|---|---|
| DB-OD-01 | Single-school only or multi-school tenancy | Tenant keys, unique constraints, isolation | Product owner |
| DB-OD-02 | Final PostgreSQL host and plan | Availability, backups, connection pooling | Technical owner |
| DB-OD-03 | Daily vs period attendance | Attendance uniqueness and timetable linkage | Principal/academic owner |
| DB-OD-04 | Person identity and duplicate-resolution policy | Identity model | Administration |
| DB-OD-05 | Student/admission/employee numbering formats | Business identifiers | Administration |
| DB-OD-06 | Money representation (decimal or paise integer) | Financial precision | Finance + technical owner |
| DB-OD-07 | Accounting ledger depth and reconciliation | Finance schema | Finance owner |
| DB-OD-08 | Refund/deposit approval workflow | Financial controls | Finance owner |
| DB-OD-09 | HR/payroll legal and calculation requirements | Sensitive payroll schema | HR/finance |
| DB-OD-10 | Welfare and medical retention/access policy | Child protection | School leadership |
| DB-OD-11 | Data retention periods | Deletion/archival | Governance/legal |
| DB-OD-12 | RLS adoption and connection context design | Defence in depth | Security/technical owner |
| DB-OD-13 | File storage provider and scanning | Private document security | Technical owner |
| DB-OD-14 | Hostel operational approval and segregation policy | Conditional residential data | School leadership |
| DB-OD-15 | Hostel fee schedule and staffing model | Billing and access scope | School leadership/finance |
| DB-OD-16 | Age cutoff/legal eligibility rules | Admission eligibility | School leadership/legal |
| DB-OD-17 | Parent/guardian verification evidence and dispute process | Child record access | Administration |
| DB-OD-18 | Result grading, moderation and correction policy | Examination schema | Academic owner |
| DB-OD-19 | Multi-factor authentication policy | Account security | Security owner |
| DB-OD-20 | Backup RPO/RTO and restore testing cadence | Recovery design | Technical owner |

## 32. Database acceptance criteria

- All core entities have documented purpose, ownership, keys and relationships.
- All required foreign keys and uniqueness constraints are present.
- No student can be accessed by an unverified guardian relationship.
- No parent can access another student's records without a verified relationship and permission.
- Academic history is preserved across promotion.
- Attendance corrections preserve original values and audit evidence.
- Published results are versioned/frozen and corrections are traceable.
- Payment settlement, allocation, refund and deposit operations are transaction-safe and idempotent.
- Refundable deposits are not treated as earned revenue.
- Private documents are not publicly accessible.
- Welfare, medical, payroll and hostel records have restricted access.
- Hostel remains disabled until explicit operational approval.
- Admissions submission remains disabled while configured CLOSED.
- Migrations are repeatable and tested.
- Backup restoration is demonstrated.
- Query plans and indexes are reviewed against representative workloads.

## 33. Review and approval

| Role | Name | Decision | Date |
|---|---|---|---|
| Product owner | Pending | Pending | Pending |
| School administration representative | Pending | Pending | Pending |
| Academic representative | Pending | Pending | Pending |
| Finance representative | Pending | Pending | Pending |
| Technical lead | Pending | Pending | Pending |
| Security/privacy reviewer | Pending | Pending | Pending |

**Approval rule:** This document remains a draft until all material open decisions are resolved or explicitly deferred and the relevant stakeholders approve it.

## 34. Related documents

- `ANVIL_International_School_ERP_PRD_v1.0.md`
- `ANVIL_International_School_ERP_SRS_v1.0.md`
- `ANVIL_International_School_ERP_SYSTEM_ARCHITECTURE_v1.0.md`
- `ANVIL_International_School_ERP_TECHNICAL_DESIGN_DOCUMENT_v1.0.md`
- `ANVIL_International_School_ERP_ER_DIAGRAMS_v1.0.md`
- `ANVIL_International_School_ERP_DATABASE_DATA_DICTIONARY_v1.0.md`
