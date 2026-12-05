# ANVIL International School ERP
# Database Data Dictionary

**Version:** 1.0  
**Status:** Draft for review — not approved  
**Database proposal:** PostgreSQL  
**Scope:** Initial single-school model; hostel conditional

> This is a logical data dictionary, not executable DDL. UUID types, nullability, exact enum values, column lengths, indexes and retention periods must be finalized during schema review. Common audit columns are omitted from individual tables unless notable.

## 1. Conventions

- `UUID`: internal identifier.
- `TEXT`: variable-length text.
- `VARCHAR(n)`: bounded text where a business limit is known.
- `DATE`: calendar date.
- `TIME`: local wall-clock time.
- `TIMESTAMPTZ`: timestamp with timezone; store event instants in UTC.
- `BOOLEAN`: true/false.
- `INTEGER` / `BIGINT`: whole number.
- `NUMERIC(p,s)`: exact decimal; monetary representation is still an open decision.
- `JSONB`: structured variable configuration only.
- `FK`: foreign key.
- `UK`: unique constraint.
- `CHECK`: domain/range constraint.
- Unless noted, entity tables use `id UUID PRIMARY KEY`, `created_at`, and `updated_at`.

## 2. Institution and configuration

### `institutions`
Purpose: institutional identity and core locale configuration.
- `id UUID PK`
- `institution_code VARCHAR(40) UK` — e.g. source baseline code; confirm before production.
- `name TEXT`
- `short_name VARCHAR(80)`
- `tagline TEXT NULL`
- `institution_type VARCHAR(40)`
- `curriculum VARCHAR(40)`
- `timezone VARCHAR(80)` — source baseline `Asia/Kolkata`.
- `currency CHAR(3)` — source baseline `INR`.
- `locale VARCHAR(20)`
- `academic_year_label VARCHAR(30)`
- `environment VARCHAR(20)` — demo/test/production.
- `status VARCHAR(30)`

### `system_settings`
Purpose: typed institution/system configuration.
- `id UUID PK`
- `setting_key VARCHAR(160) UK`
- `setting_value JSONB`
- `value_type VARCHAR(30)`
- `is_sensitive BOOLEAN`
- `updated_by_user_id UUID FK -> users.id NULL`

### `feature_flags`
Purpose: controlled activation of conditional modules.
- `id UUID PK`
- `feature_key VARCHAR(100) UK`
- `enabled BOOLEAN`
- `effective_from TIMESTAMPTZ NULL`
- `effective_to TIMESTAMPTZ NULL`
- `reason TEXT NULL`
- `changed_by_user_id UUID FK -> users.id`

**Rule:** Hostel and optional AI capabilities remain disabled unless explicitly approved and enabled.

## 3. People, accounts and sessions

### `people`
Purpose: canonical human identity record shared by student, guardian and staff profiles.
- `id UUID PK`
- `legal_name TEXT`
- `preferred_name TEXT NULL`
- `date_of_birth DATE NULL`
- `phone VARCHAR(30) NULL`
- `alternate_phone VARCHAR(30) NULL`
- `email VARCHAR(254) NULL`
- `address_id UUID FK -> addresses.id NULL`
- `identity_status VARCHAR(30)`
- `sensitive_profile_flag BOOLEAN`

### `addresses`
Purpose: normalized postal address.
- `id UUID PK`
- `address_line_1 TEXT`
- `address_line_2 TEXT NULL`
- `locality TEXT`
- `city TEXT`
- `district TEXT NULL`
- `state TEXT`
- `postal_code VARCHAR(20)`
- `country_code CHAR(2)`

### `users`
Purpose: authentication principal; not a student/guardian/staff profile.
- `id UUID PK`
- `login_identifier VARCHAR(254) UK`
- `password_hash TEXT NULL` — null when external identity provider is used.
- `account_status VARCHAR(30)`
- `email_verified_at TIMESTAMPTZ NULL`
- `phone_verified_at TIMESTAMPTZ NULL`
- `last_login_at TIMESTAMPTZ NULL`
- `failed_login_count INTEGER`
- `locked_until TIMESTAMPTZ NULL`
- `password_changed_at TIMESTAMPTZ NULL`

### `user_person_links`
Purpose: connect login account to one or more person records.
- `id UUID PK`
- `user_id UUID FK -> users.id`
- `person_id UUID FK -> people.id`
- `link_type VARCHAR(30)`
- `verification_status VARCHAR(30)`
- `verified_by_user_id UUID FK -> users.id NULL`
- `verified_at TIMESTAMPTZ NULL`
- `UNIQUE(user_id, person_id, link_type)` (proposed)

### `user_sessions`
Purpose: server-managed session lifecycle.
- `id UUID PK`
- `user_id UUID FK -> users.id`
- `session_token_hash TEXT UK`
- `created_at TIMESTAMPTZ`
- `expires_at TIMESTAMPTZ`
- `last_seen_at TIMESTAMPTZ`
- `revoked_at TIMESTAMPTZ NULL`
- `ip_metadata JSONB NULL` — minimize/retain only as policy allows.
- `device_label TEXT NULL`

### `user_recovery_tokens`
Purpose: password/account recovery.
- `id UUID PK`
- `user_id UUID FK -> users.id`
- `token_hash TEXT UK`
- `expires_at TIMESTAMPTZ`
- `used_at TIMESTAMPTZ NULL`

### `user_mfa_methods`
Purpose: optional MFA enrollment.
- `id UUID PK`
- `user_id UUID FK -> users.id`
- `method_type VARCHAR(30)`
- `secret_reference TEXT NULL` — reference secret manager; do not expose secret.
- `verified_at TIMESTAMPTZ NULL`
- `disabled_at TIMESTAMPTZ NULL`

## 4. Roles and permissions

### `roles`
- `id UUID PK`
- `role_key VARCHAR(80) UK`
- `display_name VARCHAR(120)`
- `description TEXT NULL`
- `is_system_role BOOLEAN`
- `status VARCHAR(20)`

### `permissions`
- `id UUID PK`
- `permission_key VARCHAR(160) UK`
- `resource VARCHAR(100)`
- `action VARCHAR(60)`
- `description TEXT NULL`

### `role_permissions`
- `id UUID PK`
- `role_id UUID FK -> roles.id`
- `permission_id UUID FK -> permissions.id`
- `UNIQUE(role_id, permission_id)`

### `user_role_assignments`
- `id UUID PK`
- `user_id UUID FK -> users.id`
- `role_id UUID FK -> roles.id`
- `scope_type VARCHAR(40)` — institution, department, class, section, hostel facility, case, etc.
- `scope_id UUID NULL`
- `effective_from DATE`
- `effective_to DATE NULL`
- `status VARCHAR(20)`
- `assigned_by_user_id UUID FK -> users.id`
- `CHECK(effective_to IS NULL OR effective_to >= effective_from)`

### `role_assignment_history`
- `id UUID PK`
- `assignment_id UUID FK -> user_role_assignments.id`
- `event_type VARCHAR(40)`
- `actor_user_id UUID FK -> users.id`
- `reason TEXT NULL`
- `occurred_at TIMESTAMPTZ`

## 5. Admissions

### `admission_applications`
- `id UUID PK`
- `application_number VARCHAR(50) UK`
- `academic_year_id UUID FK -> academic_years.id`
- `requested_grade_id UUID FK -> grade_levels.id`
- `applicant_name TEXT`
- `applicant_date_of_birth DATE NULL`
- `guardian_name TEXT`
- `guardian_phone VARCHAR(30)`
- `guardian_email VARCHAR(254) NULL`
- `status VARCHAR(40)`
- `submitted_at TIMESTAMPTZ NULL`
- `decision_at TIMESTAMPTZ NULL`
- `converted_student_id UUID FK -> students.id NULL`
- `converted_at TIMESTAMPTZ NULL`
- `source_channel VARCHAR(40) NULL`

### `admission_documents`
- `id UUID PK`
- `application_id UUID FK -> admission_applications.id`
- `file_asset_id UUID FK -> file_assets.id`
- `document_type VARCHAR(60)`
- `verification_status VARCHAR(30)`
- `verified_by_user_id UUID FK -> users.id NULL`
- `verified_at TIMESTAMPTZ NULL`
- `rejection_reason TEXT NULL`

### `admission_review_events`
- `id UUID PK`
- `application_id UUID FK -> admission_applications.id`
- `actor_user_id UUID FK -> users.id`
- `event_type VARCHAR(40)`
- `notes TEXT NULL`
- `occurred_at TIMESTAMPTZ`

### `admission_conversions`
- `id UUID PK`
- `application_id UUID FK -> admission_applications.id UK`
- `student_id UUID FK -> students.id UK`
- `converted_by_user_id UUID FK -> users.id`
- `converted_at TIMESTAMPTZ`

**Rule:** An application can be converted to at most one student. Admissions are currently configured CLOSED; enforce this in the application service and public API.

## 6. Students and guardians

### `students`
- `id UUID PK`
- `person_id UUID FK -> people.id UK`
- `student_number VARCHAR(50) UK`
- `admission_date DATE NULL`
- `admission_application_id UUID FK -> admission_applications.id NULL`
- `lifecycle_status VARCHAR(30)`
- `current_enrolment_id UUID FK -> student_enrolments.id NULL` — optional denormalized pointer; keep consistent transactionally.
- `profile_visibility_status VARCHAR(20)`

### `student_status_history`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `old_status VARCHAR(30) NULL`
- `new_status VARCHAR(30)`
- `reason TEXT NULL`
- `changed_by_user_id UUID FK -> users.id`
- `effective_at TIMESTAMPTZ`

### `guardians`
- `id UUID PK`
- `person_id UUID FK -> people.id UK`
- `guardian_status VARCHAR(30)`

### `student_guardians`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `guardian_id UUID FK -> guardians.id`
- `relationship_type VARCHAR(40)`
- `is_primary_contact BOOLEAN`
- `is_legal_guardian BOOLEAN`
- `pickup_authorized BOOLEAN`
- `communication_preference VARCHAR(30)`
- `verification_status VARCHAR(30)`
- `effective_from DATE`
- `effective_to DATE NULL`
- `revoked_at TIMESTAMPTZ NULL`
- `revocation_reason TEXT NULL`
- `UNIQUE(student_id, guardian_id, effective_from)` (proposed; refine for reinstatement policy)

### `guardian_verification_events`
- `id UUID PK`
- `student_guardian_id UUID FK -> student_guardians.id`
- `event_type VARCHAR(40)` — submitted, verified, rejected, revoked, disputed, reverified.
- `evidence_reference TEXT NULL`
- `verifier_user_id UUID FK -> users.id NULL`
- `notes TEXT NULL`
- `occurred_at TIMESTAMPTZ`

### `guardian_consents`
- `id UUID PK`
- `student_guardian_id UUID FK -> student_guardians.id`
- `consent_type VARCHAR(60)`
- `consent_status VARCHAR(30)`
- `evidence_file_id UUID FK -> file_assets.id NULL`
- `effective_at TIMESTAMPTZ`
- `revoked_at TIMESTAMPTZ NULL`

### `pickup_authorizations`
- `id UUID PK`
- `student_guardian_id UUID FK -> student_guardians.id`
- `authorized_person_name TEXT`
- `relationship TEXT NULL`
- `identity_reference TEXT NULL`
- `valid_from DATE`
- `valid_to DATE NULL`
- `status VARCHAR(30)`

## 7. Academic structure and enrolment

### `academic_years`
- `id UUID PK`
- `year_code VARCHAR(20) UK`
- `starts_on DATE`
- `ends_on DATE`
- `status VARCHAR(20)`
- `CHECK(ends_on > starts_on)`

### `grade_levels`
- `id UUID PK`
- `grade_code VARCHAR(30) UK`
- `display_name VARCHAR(80)`
- `stage VARCHAR(40)`
- `display_order INTEGER`
- `is_active BOOLEAN`

### `sections`
- `id UUID PK`
- `academic_year_id UUID FK -> academic_years.id`
- `grade_level_id UUID FK -> grade_levels.id`
- `section_name VARCHAR(30)`
- `capacity INTEGER NULL`
- `status VARCHAR(20)`
- `UNIQUE(academic_year_id, grade_level_id, section_name)`

### `subjects`
- `id UUID PK`
- `subject_code VARCHAR(40) UK`
- `subject_name VARCHAR(120)`
- `subject_category VARCHAR(40)`
- `status VARCHAR(20)`

### `grade_subjects`
- `id UUID PK`
- `grade_level_id UUID FK -> grade_levels.id`
- `subject_id UUID FK -> subjects.id`
- `is_mandatory BOOLEAN`
- `effective_from DATE`
- `effective_to DATE NULL`
- `UNIQUE(grade_level_id, subject_id, effective_from)`

### `student_enrolments`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `academic_year_id UUID FK -> academic_years.id`
- `grade_level_id UUID FK -> grade_levels.id`
- `section_id UUID FK -> sections.id`
- `roll_number VARCHAR(30) NULL`
- `effective_from DATE`
- `effective_to DATE NULL`
- `status VARCHAR(30)`
- `UNIQUE(student_id, academic_year_id)` for the normal one-enrolment-per-year rule; exceptions require explicit design.
- `CHECK(effective_to IS NULL OR effective_to >= effective_from)`

### `departments`
- `id UUID PK`
- `department_code VARCHAR(40) UK`
- `name VARCHAR(120)`
- `status VARCHAR(20)`

### `staff_class_assignments`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `section_id UUID FK -> sections.id`
- `assignment_type VARCHAR(40)`
- `effective_from DATE`
- `effective_to DATE NULL`

### `staff_subject_assignments`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `section_id UUID FK -> sections.id`
- `subject_id UUID FK -> subjects.id`
- `effective_from DATE`
- `effective_to DATE NULL`

### `academic_calendar_events`
- `id UUID PK`
- `academic_year_id UUID FK -> academic_years.id`
- `event_name VARCHAR(160)`
- `event_type VARCHAR(40)`
- `starts_at TIMESTAMPTZ`
- `ends_at TIMESTAMPTZ`
- `visibility VARCHAR(30)`

## 8. Timetable and attendance

### `timetables`
- `id UUID PK`
- `academic_year_id UUID FK -> academic_years.id`
- `section_id UUID FK -> sections.id`
- `version_label VARCHAR(40)`
- `effective_from DATE`
- `effective_to DATE NULL`
- `status VARCHAR(20)`

### `timetable_slots`
- `id UUID PK`
- `timetable_id UUID FK -> timetables.id`
- `subject_id UUID FK -> subjects.id`
- `staff_id UUID FK -> staff.id`
- `weekday SMALLINT`
- `starts_at TIME`
- `ends_at TIME`
- `room_label VARCHAR(80) NULL`
- `CHECK(weekday BETWEEN 1 AND 7)`
- `CHECK(ends_at > starts_at)`

### `student_attendance`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `academic_year_id UUID FK -> academic_years.id`
- `section_id UUID FK -> sections.id`
- `attendance_date DATE`
- `attendance_context VARCHAR(30)` — daily or period; final model open.
- `timetable_slot_id UUID FK -> timetable_slots.id NULL`
- `status VARCHAR(30)`
- `recorded_by_user_id UUID FK -> users.id`
- `recorded_at TIMESTAMPTZ`
- Unique constraint depends on daily/period attendance decision.

### `staff_attendance`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `attendance_date DATE`
- `check_in_at TIMESTAMPTZ NULL`
- `check_out_at TIMESTAMPTZ NULL`
- `status VARCHAR(30)`

### `attendance_corrections`
- `id UUID PK`
- `attendance_id UUID FK -> student_attendance.id`
- `original_status VARCHAR(30)`
- `corrected_status VARCHAR(30)`
- `reason TEXT`
- `requested_by_user_id UUID FK -> users.id`
- `approved_by_user_id UUID FK -> users.id NULL`
- `approved_at TIMESTAMPTZ NULL`

## 9. Examinations and results

### `examinations`
- `id UUID PK`
- `academic_year_id UUID FK -> academic_years.id`
- `exam_code VARCHAR(40) UK`
- `name VARCHAR(160)`
- `starts_on DATE`
- `ends_on DATE`
- `status VARCHAR(30)`

### `exam_subjects`
- `id UUID PK`
- `examination_id UUID FK -> examinations.id`
- `subject_id UUID FK -> subjects.id`
- `maximum_marks NUMERIC(8,2)`
- `pass_marks NUMERIC(8,2) NULL`
- `UNIQUE(examination_id, subject_id)`

### `exam_assessment_components`
- `id UUID PK`
- `exam_subject_id UUID FK -> exam_subjects.id`
- `component_name VARCHAR(100)`
- `maximum_marks NUMERIC(8,2)`
- `weight NUMERIC(8,4) NULL`

### `student_marks`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `component_id UUID FK -> exam_assessment_components.id`
- `marks_obtained NUMERIC(8,2) NULL`
- `status VARCHAR(30)`
- `entered_by_user_id UUID FK -> users.id`
- `UNIQUE(student_id, component_id)`
- Validate marks are between zero and the component maximum.

### `mark_change_history`
- `id UUID PK`
- `student_mark_id UUID FK -> student_marks.id`
- `old_marks NUMERIC(8,2) NULL`
- `new_marks NUMERIC(8,2) NULL`
- `reason TEXT`
- `changed_by_user_id UUID FK -> users.id`
- `changed_at TIMESTAMPTZ`

### `result_publications`
- `id UUID PK`
- `examination_id UUID FK -> examinations.id`
- `publication_version INTEGER`
- `approved_by_user_id UUID FK -> users.id`
- `published_at TIMESTAMPTZ`
- `status VARCHAR(30)`
- `UNIQUE(examination_id, publication_version)`

## 10. Fees and finance

### `fee_categories`
- `id UUID PK`
- `category_code VARCHAR(40) UK`
- `name VARCHAR(120)`
- `status VARCHAR(20)`

### `fee_components`
- `id UUID PK`
- `component_code VARCHAR(50) UK`
- `name VARCHAR(120)`
- `billing_frequency VARCHAR(30)`
- `is_refundable BOOLEAN`
- `status VARCHAR(20)`

### `fee_plans`
- `id UUID PK`
- `plan_code VARCHAR(50) UK`
- `name VARCHAR(120)`
- `grade_level_id UUID FK -> grade_levels.id NULL`
- `status VARCHAR(20)`

### `fee_plan_versions`
- `id UUID PK`
- `fee_plan_id UUID FK -> fee_plans.id`
- `version_number INTEGER`
- `effective_from DATE`
- `effective_to DATE NULL`
- `approval_status VARCHAR(30)`
- `UNIQUE(fee_plan_id, version_number)`

### `fee_plan_items`
- `id UUID PK`
- `fee_plan_version_id UUID FK -> fee_plan_versions.id`
- `fee_component_id UUID FK -> fee_components.id`
- `amount NUMERIC(12,2)`
- `billing_frequency VARCHAR(30)`
- `due_month SMALLINT NULL`
- `UNIQUE(fee_plan_version_id, fee_component_id, billing_frequency)`

### `student_fee_assignments`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `fee_plan_version_id UUID FK -> fee_plan_versions.id`
- `effective_from DATE`
- `effective_to DATE NULL`
- `status VARCHAR(20)`

### `invoices`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `invoice_number VARCHAR(60) UK`
- `issue_date DATE`
- `due_date DATE`
- `subtotal NUMERIC(12,2)`
- `discount_total NUMERIC(12,2)`
- `tax_total NUMERIC(12,2)`
- `grand_total NUMERIC(12,2)`
- `status VARCHAR(30)`
- `posted_at TIMESTAMPTZ NULL`
- `CHECK(grand_total >= 0)`

### `invoice_lines`
- `id UUID PK`
- `invoice_id UUID FK -> invoices.id`
- `fee_component_id UUID FK -> fee_components.id NULL`
- `description_snapshot TEXT`
- `quantity NUMERIC(10,2)`
- `unit_amount NUMERIC(12,2)`
- `line_total NUMERIC(12,2)`
- Preserve description and price snapshot even if fee configuration changes later.

### `payment_intents`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `idempotency_key VARCHAR(120) UK`
- `provider_key VARCHAR(60)`
- `amount NUMERIC(12,2)`
- `status VARCHAR(30)`
- `expires_at TIMESTAMPTZ NULL`

### `payments`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `payment_intent_id UUID FK -> payment_intents.id NULL`
- `provider_key VARCHAR(60) NULL`
- `provider_reference VARCHAR(160) NULL`
- `amount NUMERIC(12,2)`
- `currency CHAR(3)`
- `status VARCHAR(30)`
- `settled_at TIMESTAMPTZ NULL`
- `UNIQUE(provider_key, provider_reference)` where provider reference is present.

### `payment_allocations`
- `id UUID PK`
- `payment_id UUID FK -> payments.id`
- `invoice_id UUID FK -> invoices.id`
- `allocated_amount NUMERIC(12,2)`
- `allocated_at TIMESTAMPTZ`
- `UNIQUE(payment_id, invoice_id)` unless partial allocation history is intentionally modelled separately.

### `payment_receipts`
- `id UUID PK`
- `payment_id UUID FK -> payments.id UK`
- `receipt_number VARCHAR(60) UK`
- `issued_at TIMESTAMPTZ`
- `issued_by_user_id UUID FK -> users.id`

### `refunds`
- `id UUID PK`
- `payment_id UUID FK -> payments.id`
- `refund_reference VARCHAR(160) NULL`
- `amount NUMERIC(12,2)`
- `reason TEXT`
- `status VARCHAR(30)`
- `approved_by_user_id UUID FK -> users.id NULL`
- `processed_at TIMESTAMPTZ NULL`

### `student_deposits`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `deposit_type VARCHAR(50)`
- `principal_amount NUMERIC(12,2)`
- `currency CHAR(3)`
- `status VARCHAR(30)`

### `deposit_transactions`
- `id UUID PK`
- `deposit_id UUID FK -> student_deposits.id`
- `transaction_type VARCHAR(30)` — received, adjusted, refunded, forfeited (policy-controlled).
- `amount NUMERIC(12,2)`
- `reference TEXT NULL`
- `occurred_at TIMESTAMPTZ`
- Deposits must not be conflated with earned fee revenue.

## 11. Staff and HR

### `staff`
- `id UUID PK`
- `person_id UUID FK -> people.id UK`
- `employee_number VARCHAR(50) UK`
- `employment_status VARCHAR(30)`
- `joined_on DATE NULL`
- `left_on DATE NULL`

### `job_titles`
- `id UUID PK`
- `title_code VARCHAR(50) UK`
- `title_name VARCHAR(120)`

### `staff_assignments`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `department_id UUID FK -> departments.id`
- `job_title_id UUID FK -> job_titles.id`
- `effective_from DATE`
- `effective_to DATE NULL`

### `employment_records`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `employment_type VARCHAR(40)`
- `start_date DATE`
- `end_date DATE NULL`
- `contract_reference TEXT NULL`
- `status VARCHAR(30)`

### `staff_documents`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `file_asset_id UUID FK -> file_assets.id`
- `document_type VARCHAR(60)`
- `verification_status VARCHAR(30)`

### `staff_leave_requests`
- `id UUID PK`
- `staff_id UUID FK -> staff.id`
- `leave_type_id UUID FK -> leave_types.id`
- `starts_on DATE`
- `ends_on DATE`
- `status VARCHAR(30)`
- `approved_by_user_id UUID FK -> users.id NULL`

### `leave_types`
- `id UUID PK`
- `leave_code VARCHAR(40) UK`
- `name VARCHAR(100)`
- `is_paid BOOLEAN`

### `payroll_periods`
- `id UUID PK`
- `starts_on DATE`
- `ends_on DATE`
- `status VARCHAR(30)`

### `payroll_runs`
- `id UUID PK`
- `payroll_period_id UUID FK -> payroll_periods.id`
- `run_number INTEGER`
- `status VARCHAR(30)`
- `finalized_at TIMESTAMPTZ NULL`

### `payroll_items`
- `id UUID PK`
- `payroll_run_id UUID FK -> payroll_runs.id`
- `staff_id UUID FK -> staff.id`
- `gross_amount NUMERIC(12,2)`
- `deduction_total NUMERIC(12,2)`
- `net_amount NUMERIC(12,2)`
- Payroll access is restricted; statutory calculations are not defined by this dictionary.

## 12. Transport

### `transport_routes`
- `id UUID PK`
- `route_code VARCHAR(40) UK`
- `route_name VARCHAR(120)`
- `status VARCHAR(20)`

### `transport_stops`
- `id UUID PK`
- `route_id UUID FK -> transport_routes.id`
- `stop_name VARCHAR(160)`
- `sequence_number INTEGER`
- `latitude NUMERIC(9,6) NULL`
- `longitude NUMERIC(9,6) NULL`

### `vehicles`
- `id UUID PK`
- `registration_number VARCHAR(30) UK`
- `vehicle_type VARCHAR(40)`
- `capacity INTEGER`
- `status VARCHAR(30)`

### `drivers`
- `id UUID PK`
- `person_id UUID FK -> people.id UK`
- `licence_reference TEXT`
- `licence_expiry DATE NULL`
- `status VARCHAR(30)`

### `route_assignments`
- `id UUID PK`
- `route_id UUID FK -> transport_routes.id`
- `vehicle_id UUID FK -> vehicles.id`
- `driver_id UUID FK -> drivers.id`
- `effective_from DATE`
- `effective_to DATE NULL`

### `student_transport_assignments`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `route_assignment_id UUID FK -> route_assignments.id`
- `pickup_stop_id UUID FK -> transport_stops.id`
- `dropoff_stop_id UUID FK -> transport_stops.id`
- `effective_from DATE`
- `effective_to DATE NULL`
- `status VARCHAR(30)`

## 13. Library

### `library_categories`
- `id UUID PK`
- `category_name VARCHAR(100) UK`

### `library_items`
- `id UUID PK`
- `catalogue_code VARCHAR(60) UK`
- `title TEXT`
- `author TEXT NULL`
- `publisher TEXT NULL`
- `category_id UUID FK -> library_categories.id NULL`
- `isbn VARCHAR(20) NULL`

### `library_item_copies`
- `id UUID PK`
- `item_id UUID FK -> library_items.id`
- `accession_number VARCHAR(60) UK`
- `copy_status VARCHAR(30)`
- `condition VARCHAR(30)`

### `library_loans`
- `id UUID PK`
- `copy_id UUID FK -> library_item_copies.id`
- `student_id UUID FK -> students.id`
- `issued_at TIMESTAMPTZ`
- `due_at TIMESTAMPTZ`
- `returned_at TIMESTAMPTZ NULL`
- `status VARCHAR(30)`

## 14. Communication

### `notification_templates`
- `id UUID PK`
- `template_key VARCHAR(100) UK`
- `channel VARCHAR(30)`
- `subject_template TEXT NULL`
- `body_template TEXT`
- `status VARCHAR(20)`

### `notification_preferences`
- `id UUID PK`
- `user_id UUID FK -> users.id`
- `channel VARCHAR(30)`
- `event_category VARCHAR(60)`
- `enabled BOOLEAN`
- `UNIQUE(user_id, channel, event_category)`

### `notification_events`
- `id UUID PK`
- `template_id UUID FK -> notification_templates.id`
- `event_type VARCHAR(80)`
- `payload JSONB`
- `status VARCHAR(30)`
- `created_at TIMESTAMPTZ`

### `notification_deliveries`
- `id UUID PK`
- `event_id UUID FK -> notification_events.id`
- `recipient_user_id UUID FK -> users.id`
- `provider_reference TEXT NULL`
- `delivery_status VARCHAR(30)`
- `attempt_count INTEGER`
- `delivered_at TIMESTAMPTZ NULL`

### `message_announcements`
- `id UUID PK`
- `title VARCHAR(200)`
- `body TEXT`
- `audience_scope JSONB`
- `published_by_user_id UUID FK -> users.id`
- `published_at TIMESTAMPTZ NULL`
- `status VARCHAR(30)`

## 15. Welfare and safeguarding (restricted)

### `welfare_cases`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `case_type VARCHAR(60)`
- `sensitivity_level VARCHAR(30)`
- `status VARCHAR(30)`
- `opened_at TIMESTAMPTZ`
- `closed_at TIMESTAMPTZ NULL`
- Access limited to specifically authorized roles and case scopes.

### `welfare_case_notes`
- `id UUID PK`
- `case_id UUID FK -> welfare_cases.id`
- `author_user_id UUID FK -> users.id`
- `content TEXT` — protect through application authorization and approved encryption strategy.
- `created_at TIMESTAMPTZ`

### `welfare_actions`
- `id UUID PK`
- `case_id UUID FK -> welfare_cases.id`
- `action_type VARCHAR(60)`
- `assigned_user_id UUID FK -> users.id`
- `status VARCHAR(30)`
- `due_at TIMESTAMPTZ NULL`
- `completed_at TIMESTAMPTZ NULL`

### `medical_support_records`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `record_type VARCHAR(60)`
- `restricted_summary TEXT`
- `recorded_by_user_id UUID FK -> users.id`
- `occurred_at TIMESTAMPTZ`

### `student_emergency_contacts`
- `id UUID PK`
- `student_id UUID FK -> students.id`
- `contact_name TEXT`
- `relationship VARCHAR(60)`
- `phone VARCHAR(30)`
- `priority_order SMALLINT`

## 16. Hostel (conditional)

### `hostel_buildings`
- `id UUID PK`
- `building_name VARCHAR(120)`
- `hostel_category VARCHAR(20)` — boys/girls; controlled vocabulary.
- `status VARCHAR(30)`
- `feature_enabled BOOLEAN`

### `hostel_rooms`
- `id UUID PK`
- `building_id UUID FK -> hostel_buildings.id`
- `room_number VARCHAR(30)`
- `capacity INTEGER`
- `UNIQUE(building_id, room_number)`

### `hostel_beds`
- `id UUID PK`
- `room_id UUID FK -> hostel_rooms.id`
- `bed_code VARCHAR(30)`
- `status VARCHAR(30)`
- `UNIQUE(room_id, bed_code)`

### `hostel_allocations`
- `id UUID PK`
- `bed_id UUID FK -> hostel_beds.id`
- `student_id UUID FK -> students.id`
- `starts_on DATE`
- `ends_on DATE NULL`
- `status VARCHAR(30)`
- Prevent overlapping active allocations for the same bed using a transaction-safe database strategy.

### `hostel_staff_assignments`
- `id UUID PK`
- `building_id UUID FK -> hostel_buildings.id`
- `staff_id UUID FK -> staff.id`
- `duty_scope VARCHAR(40)`
- `effective_from DATE`
- `effective_to DATE NULL`

### `hostel_leave_requests`
- `id UUID PK`
- `allocation_id UUID FK -> hostel_allocations.id`
- `leave_type VARCHAR(30)`
- `requested_departure TIMESTAMPTZ`
- `expected_return TIMESTAMPTZ`
- `parent_approval_status VARCHAR(30)`
- `school_approval_status VARCHAR(30)`

### `hostel_outpasses`
- `id UUID PK`
- `leave_request_id UUID FK -> hostel_leave_requests.id`
- `checked_out_at TIMESTAMPTZ NULL`
- `checked_in_at TIMESTAMPTZ NULL`
- `verified_by_user_id UUID FK -> users.id`

**Activation gate:** Do not enable hostel records/workflows until school leadership confirms facility availability, staffing, gender-specific access, safeguarding, leave/visitor/medical procedures and approved fee schedule.

## 17. Operations: inventory, facilities and visitors

### `inventory_categories`
- `id UUID PK`
- `category_name VARCHAR(100) UK`

### `inventory_items`
- `id UUID PK`
- `category_id UUID FK -> inventory_categories.id`
- `item_code VARCHAR(60) UK`
- `item_name VARCHAR(160)`
- `unit_of_measure VARCHAR(30)`
- `quantity_on_hand NUMERIC(12,3)`
- `reorder_level NUMERIC(12,3) NULL`

### `inventory_stock_movements`
- `id UUID PK`
- `inventory_item_id UUID FK -> inventory_items.id`
- `movement_type VARCHAR(30)`
- `quantity NUMERIC(12,3)`
- `reference TEXT NULL`
- `occurred_at TIMESTAMPTZ`
- `actor_user_id UUID FK -> users.id`

### `asset_register`
- `id UUID PK`
- `asset_code VARCHAR(60) UK`
- `asset_name VARCHAR(160)`
- `purchase_date DATE NULL`
- `purchase_cost NUMERIC(12,2) NULL`
- `asset_status VARCHAR(30)`
- `location_id UUID FK -> facility_spaces.id NULL`

### `facility_spaces`
- `id UUID PK`
- `space_code VARCHAR(60) UK`
- `space_name VARCHAR(160)`
- `space_type VARCHAR(60)`
- `status VARCHAR(30)`

### `facility_maintenance_requests`
- `id UUID PK`
- `facility_space_id UUID FK -> facility_spaces.id`
- `reported_by_user_id UUID FK -> users.id`
- `description TEXT`
- `priority VARCHAR(20)`
- `status VARCHAR(30)`

### `visitor_logs`
- `id UUID PK`
- `visitor_name TEXT`
- `organization TEXT NULL`
- `phone VARCHAR(30) NULL`
- `purpose TEXT`
- `host_staff_id UUID FK -> staff.id NULL`
- `checked_in_at TIMESTAMPTZ`
- `checked_out_at TIMESTAMPTZ NULL`
- `approval_status VARCHAR(30)`

### `visitor_badges`
- `id UUID PK`
- `visitor_log_id UUID FK -> visitor_logs.id`
- `badge_code VARCHAR(40) UK`
- `status VARCHAR(20)`

## 18. File metadata

### `file_assets`
- `id UUID PK`
- `object_key TEXT UK`
- `storage_provider VARCHAR(40)`
- `bucket_name VARCHAR(120)`
- `original_filename TEXT`
- `detected_mime_type VARCHAR(120)`
- `byte_size BIGINT`
- `checksum_sha256 CHAR(64)`
- `classification VARCHAR(30)`
- `owner_type VARCHAR(80)`
- `owner_id UUID`
- `uploaded_by_user_id UUID FK -> users.id`
- `scan_status VARCHAR(30)`
- `retention_category VARCHAR(60)`
- `deleted_at TIMESTAMPTZ NULL`

Store file bytes outside PostgreSQL. Private downloads require authorization and short-lived access. Validate file type by content, not extension alone.

## 19. Audit, integrations and import/export

### `audit_events`
- `id UUID PK`
- `actor_user_id UUID FK -> users.id NULL` — null for system actor.
- `action VARCHAR(100)`
- `resource_type VARCHAR(100)`
- `resource_id UUID NULL`
- `outcome VARCHAR(30)`
- `reason TEXT NULL`
- `request_id VARCHAR(100) NULL`
- `ip_metadata JSONB NULL`
- `before_snapshot JSONB NULL` — redact restricted fields.
- `after_snapshot JSONB NULL` — redact restricted fields.
- `occurred_at TIMESTAMPTZ`
- Append-only for application roles.

### `integration_connections`
- `id UUID PK`
- `provider_key VARCHAR(80)`
- `integration_type VARCHAR(60)`
- `status VARCHAR(30)`
- `secret_reference TEXT NULL` — pointer only, not secret value.
- `last_success_at TIMESTAMPTZ NULL`

### `integration_events`
- `id UUID PK`
- `integration_connection_id UUID FK -> integration_connections.id`
- `event_key VARCHAR(160)`
- `processing_status VARCHAR(30)`
- `attempt_count INTEGER`
- `received_at TIMESTAMPTZ`
- `processed_at TIMESTAMPTZ NULL`
- `error_code VARCHAR(80) NULL`

### `import_jobs`
- `id UUID PK`
- `source_name VARCHAR(160)`
- `entity_type VARCHAR(80)`
- `status VARCHAR(30)`
- `created_by_user_id UUID FK -> users.id`
- `started_at TIMESTAMPTZ NULL`
- `completed_at TIMESTAMPTZ NULL`

### `import_job_rows`
- `id UUID PK`
- `import_job_id UUID FK -> import_jobs.id`
- `source_row_number INTEGER`
- `row_status VARCHAR(30)`
- `error_details JSONB NULL`
- `target_record_id UUID NULL`

### `data_export_jobs`
- `id UUID PK`
- `requested_by_user_id UUID FK -> users.id`
- `export_type VARCHAR(80)`
- `scope JSONB`
- `status VARCHAR(30)`
- `file_asset_id UUID FK -> file_assets.id NULL`
- `expires_at TIMESTAMPTZ NULL`

## 20. Global constraints and implementation notes

1. Use foreign keys for all stable relationships.
2. Use `RESTRICT` for deletion of referenced institutional history.
3. Use `CHECK` constraints for valid amounts, ranges and date order.
4. Use partial unique indexes for active-only uniqueness where required.
5. Use transactions and idempotency for payment callbacks, admission conversion, result publication and allocation workflows.
6. Use append-only event/history tables for audit-sensitive changes.
7. Define exact retention periods with school governance/legal review; this dictionary does not invent them.
8. Do not expose restricted data via generic list endpoints or broad reporting views.
9. Evaluate PostgreSQL RLS as defence in depth after defining safe pooled-connection context.
10. Generate executable Drizzle schemas only after this logical model and open decisions are approved.

## 21. Open decisions

- Single-school versus multi-school tenancy.
- Canonical person identity and duplicate resolution.
- Daily/period attendance model.
- Student and staff number generation.
- Money representation and rounding.
- Finance ledger/reconciliation policy.
- Guardian evidence and dispute workflow.
- Age cutoff/legal eligibility configuration.
- Result grading and moderation.
- Welfare/medical access and retention.
- Hostel approval, scope and staffing.
- File storage provider and malware scanning.
- RLS and connection-pooling design.
- Backup RPO/RTO and retention.
