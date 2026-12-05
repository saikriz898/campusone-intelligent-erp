# ANVIL International School ERP
# API Endpoint Catalogue

**Version:** 1.0  
**Status:** Draft for review — proposed endpoint inventory  
**Base path:** `/api/v1`

> This is an endpoint inventory, not a permission approval. Permission keys are illustrative and must be reconciled with the final RBAC matrix. Routes marked conditional must remain disabled until the corresponding feature is approved.

## Conventions

- `Public`: no login; still rate-limited and restricted to public data.
- `Auth`: authenticated session required.
- `Permission`: authenticated plus named permission and record-level scope.
- `{id}`: UUID path parameter.
- `?`: query filters are allowlisted and bounded.
- Standard success/error envelopes are defined in `ANVIL_API_SPECIFICATION_v1.0.md`.

## 1. Public website and institution

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/public/site` | Public site configuration and approved branding | Public |
| GET | `/public/pages` | List published pages | Public |
| GET | `/public/pages/{slug}` | Read published page | Public |
| GET | `/public/news` | Published news | Public |
| GET | `/public/events` | Published public events | Public |
| GET | `/public/facilities` | Approved public facility information | Public |
| GET | `/public/admissions/status` | Current admission window/status | Public |
| POST | `/public/enquiries` | Submit public enquiry | Public, rate-limited |
| GET | `/institution/profile` | Safe institution profile | Auth |
| PATCH | `/institution/profile` | Update institution profile | `institution.profile.update` |
| GET | `/institution/settings` | Read permitted settings | `institution.settings.read` |
| PATCH | `/institution/settings/{key}` | Update permitted setting | `institution.settings.update` |

**Guardrail:** public endpoints return approved content only. Public admission status must show CLOSED while configured closed. Public content must not claim unverified affiliations or facilities.

## 2. Authentication and account lifecycle

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/auth/sessions` | Login | Public, rate-limited |
| DELETE | `/auth/sessions/current` | Logout | Auth |
| GET | `/auth/sessions/current` | Current session | Auth |
| GET | `/auth/sessions` | List own sessions | Auth |
| DELETE | `/auth/sessions/{sessionId}` | Revoke session | Auth + ownership/admin permission |
| POST | `/auth/password-reset-requests` | Request password reset | Public, rate-limited |
| POST | `/auth/password-resets` | Complete password reset | Reset token |
| POST | `/auth/account-verification-requests` | Request account verification | Context-dependent |
| POST | `/auth/account-verifications` | Complete verification | Verification token |
| GET | `/auth/me` | Current user summary | Auth |
| POST | `/auth/mfa/challenges` | Start MFA challenge | Auth |
| POST | `/auth/mfa/challenges/verify` | Verify MFA | Auth |

No public staff/admin self-registration endpoint.

## 3. Users, roles and permissions

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/users` | Search/list accounts | `users.read` |
| POST | `/users/invitations` | Invite/provision account | `users.provision` |
| GET | `/users/{id}` | Read account | `users.read` + scope |
| PATCH | `/users/{id}` | Update permitted account fields | `users.update` |
| POST | `/users/{id}/suspend` | Suspend account | `users.suspend` |
| POST | `/users/{id}/activate` | Activate account | `users.activate` |
| POST | `/users/{id}/deactivate` | Deactivate account | `users.deactivate` |
| GET | `/roles` | List roles | `roles.read` |
| POST | `/roles` | Create custom role | `roles.create` |
| GET | `/roles/{id}` | Read role | `roles.read` |
| PATCH | `/roles/{id}` | Update role | `roles.update` |
| PUT | `/roles/{id}/permissions` | Replace role permission set | `roles.permissions.manage` |
| GET | `/permissions` | List permission catalog | `permissions.read` |
| POST | `/users/{id}/role-assignments` | Assign role and scope | `roles.assign` |
| DELETE | `/users/{id}/role-assignments/{assignmentId}` | Revoke assignment | `roles.assign` |
| GET | `/users/{id}/role-assignments` | List assignments | `roles.read` |

## 4. Admissions

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/admission-windows/current` | Read active admission state | Public-safe |
| GET | `/admission-applications` | Search applications | `admissions.read` |
| POST | `/admission-applications` | Submit application | Public only while enabled/open |
| GET | `/admission-applications/{id}` | Read application | `admissions.read` + scope |
| PATCH | `/admission-applications/{id}` | Update permitted draft fields | Owner before submission or `admissions.update` |
| POST | `/admission-applications/{id}/documents` | Attach application document | Applicant/`admissions.documents.manage` |
| POST | `/admission-applications/{id}/submit` | Submit draft | Applicant while window open |
| POST | `/admission-applications/{id}/reviews` | Record review event | `admissions.review` |
| POST | `/admission-applications/{id}/decision` | Record decision | `admissions.decide` |
| POST | `/admission-applications/{id}/offer` | Issue offer | `admissions.offer` |
| POST | `/admission-applications/{id}/acceptance` | Record acceptance | Applicant/authorized staff |
| POST | `/admission-applications/{id}/convert-to-student` | Atomic conversion | `admissions.convert` |
| GET | `/admission-applications/{id}/history` | Workflow history | `admissions.read` + scope |
| PATCH | `/admission-windows/{id}` | Configure window/status | `admissions.configure` |

**Current state:** submissions must be rejected while admissions are CLOSED and applications are disabled.

## 5. Students

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/students` | Search students | `students.read` + scope |
| POST | `/students` | Create through approved workflow | `students.create` |
| GET | `/students/{id}` | Read student profile | `students.read` + record scope |
| PATCH | `/students/{id}` | Update permitted profile fields | `students.update` + scope |
| POST | `/students/{id}/status-transitions` | Change lifecycle status | `students.status.manage` |
| GET | `/students/{id}/history` | Read lifecycle/enrolment history | `students.history.read` |
| GET | `/students/{id}/documents` | List permitted documents | `students.documents.read` |
| POST | `/students/{id}/documents` | Upload document | `students.documents.manage` |
| GET | `/students/{id}/enrolments` | List academic enrolments | `academics.enrolments.read` |
| POST | `/students/{id}/enrolments` | Create enrolment | `academics.enrolments.manage` |
| GET | `/students/{id}/guardians` | Read linked guardians | `guardians.relationships.read` + scope |

## 6. Parents and guardians

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/guardians` | Search guardian records | `guardians.read` |
| POST | `/guardians` | Create guardian profile | `guardians.create` |
| GET | `/guardians/{id}` | Read guardian profile | `guardians.read` + scope |
| PATCH | `/guardians/{id}` | Update permitted fields | `guardians.update` |
| GET | `/guardians/{id}/students` | List linked students | Verified guardian or `guardians.relationships.read` |
| POST | `/students/{studentId}/guardian-relationships` | Propose/create relationship | `guardians.relationships.manage` |
| GET | `/guardian-relationships/{id}` | Read relationship | Relationship parties/authorized staff |
| POST | `/guardian-relationships/{id}/verification` | Verify/reject relationship | `guardians.verify` |
| POST | `/guardian-relationships/{id}/revocation` | Revoke relationship/access | `guardians.revoke` |
| GET | `/guardian-relationships/{id}/verification-history` | Read verification events | `guardians.verify.read` |
| POST | `/guardian-relationships/{id}/consents` | Record consent | Authorized guardian/staff |
| GET | `/guardian-relationships/{id}/consents` | Read consent history | Scoped |
| POST | `/students/{studentId}/pickup-authorizations` | Add pickup authorization | Guardian/staff under policy |
| DELETE | `/pickup-authorizations/{id}` | Revoke pickup authorization | Authorized guardian/staff |

## 7. Academics

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/academic-years` | List academic years | `academics.read` |
| POST | `/academic-years` | Create academic year | `academics.configure` |
| GET | `/academic-years/{id}` | Read year | `academics.read` |
| PATCH | `/academic-years/{id}` | Update year configuration | `academics.configure` |
| GET | `/grade-levels` | List grades | `academics.read` |
| POST | `/grade-levels` | Create grade | `academics.configure` |
| PATCH | `/grade-levels/{id}` | Update grade | `academics.configure` |
| GET | `/sections` | List sections | `academics.sections.read` |
| POST | `/sections` | Create section | `academics.sections.manage` |
| PATCH | `/sections/{id}` | Update section | `academics.sections.manage` |
| GET | `/subjects` | List subjects | `academics.read` |
| POST | `/subjects` | Create subject | `academics.configure` |
| PUT | `/grade-levels/{gradeId}/subjects` | Configure grade-subject mapping | `academics.configure` |
| GET | `/sections/{id}/students` | Class roster | Assigned teacher/`academics.roster.read` |
| POST | `/students/{studentId}/promotions` | Promote student/create next enrolment | `academics.promotions.manage` |
| GET | `/timetables` | Search timetables | `timetables.read` + scope |
| POST | `/timetables` | Create timetable draft | `timetables.manage` |
| PATCH | `/timetables/{id}` | Update timetable draft | `timetables.manage` |
| POST | `/timetables/{id}/publish` | Publish timetable | `timetables.publish` |
| GET | `/academic-calendar/events` | List calendar events | `academics.calendar.read` |
| POST | `/academic-calendar/events` | Create event | `academics.calendar.manage` |

## 8. Attendance

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/attendance/student` | Search student attendance | `attendance.read` + scope |
| POST | `/attendance/student/bulk` | Record attendance batch | `attendance.record` + assigned scope |
| GET | `/attendance/student/{id}` | Read student attendance history | `attendance.read` + scope |
| GET | `/attendance/staff` | Search staff attendance | `staff.attendance.read` |
| POST | `/attendance/staff` | Record staff attendance | `staff.attendance.record` |
| POST | `/attendance/{id}/correction-requests` | Request correction | `attendance.correct.request` |
| POST | `/attendance/correction-requests/{id}/approval` | Approve/reject correction | `attendance.correct.approve` |
| GET | `/attendance/correction-requests` | Search corrections | `attendance.correct.read` |
| GET | `/attendance/summaries` | Attendance summaries | `attendance.reports.read` |

**Open contract decision:** daily, period-wise or both. Unique request shape and timetable slot requirements depend on this decision.

## 9. Examinations and results

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/examinations` | List exams | `exams.read` |
| POST | `/examinations` | Create exam | `exams.manage` |
| GET | `/examinations/{id}` | Read exam | `exams.read` |
| PATCH | `/examinations/{id}` | Update exam draft | `exams.manage` |
| POST | `/examinations/{id}/subjects` | Add exam subject | `exams.manage` |
| POST | `/exam-subjects/{id}/components` | Configure assessment component | `exams.manage` |
| GET | `/exam-subjects/{id}/marks` | Read marks | `marks.read` + scope |
| PUT | `/exam-subjects/{id}/marks/bulk` | Enter/update marks | `marks.enter` + scope |
| POST | `/student-marks/{id}/corrections` | Request mark correction | `marks.correct.request` |
| POST | `/mark-corrections/{id}/approval` | Approve/reject correction | `marks.correct.approve` |
| POST | `/examinations/{id}/result-approvals` | Submit result for approval | `results.approve.request` |
| POST | `/examinations/{id}/publication` | Publish result version | `results.publish` |
| GET | `/examinations/{id}/results` | Read published/authorized results | `results.read` + scope |
| GET | `/students/{id}/results` | Student result history | Student/verified guardian/staff scope |

## 10. Fees and finance

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/fee-categories` | List categories | `finance.configuration.read` |
| POST | `/fee-categories` | Create category | `finance.configuration.manage` |
| GET | `/fee-components` | List components | `finance.configuration.read` |
| POST | `/fee-components` | Create component | `finance.configuration.manage` |
| GET | `/fee-plans` | List fee plans | `finance.configuration.read` |
| POST | `/fee-plans` | Create plan | `finance.configuration.manage` |
| POST | `/fee-plans/{id}/versions` | Create plan version | `finance.configuration.manage` |
| POST | `/fee-plans/{id}/versions/{versionId}/approval` | Approve version | `finance.configuration.approve` |
| GET | `/students/{studentId}/fee-assignments` | Read fee assignment | `finance.student.read` |
| POST | `/students/{studentId}/fee-assignments` | Assign fee plan | `finance.student.manage` |
| GET | `/fee-invoices` | Search invoices | `finance.invoices.read` |
| POST | `/fee-invoices` | Create invoice | `finance.invoices.create` |
| GET | `/fee-invoices/{id}` | Read invoice | `finance.invoices.read` + scope |
| POST | `/fee-invoices/{id}/issue` | Issue/post invoice | `finance.invoices.issue` |
| POST | `/payment-intents` | Initiate payment | Student/guardian/`finance.payments.initiate` |
| GET | `/payments` | Search payments | `finance.payments.read` |
| GET | `/payments/{id}` | Read payment | `finance.payments.read` + scope |
| POST | `/payments/{id}/reconciliation` | Reconcile payment | `finance.payments.reconcile` |
| POST | `/payments/{id}/allocations` | Allocate settled payment | `finance.payments.allocate` |
| POST | `/payments/{id}/refund-requests` | Request refund | `finance.refunds.request` |
| POST | `/refund-requests/{id}/approval` | Approve/reject refund | `finance.refunds.approve` |
| GET | `/receipts/{id}` | Read receipt | `finance.receipts.read` + scope |
| GET | `/students/{studentId}/deposits` | Read deposits | `finance.deposits.read` |
| POST | `/students/{studentId}/deposits` | Record deposit | `finance.deposits.manage` |
| POST | `/deposits/{id}/transactions` | Record approved deposit transaction | `finance.deposits.manage` |
| GET | `/finance/reports/collection-summary` | Collection summary | `finance.reports.read` |

## 11. Staff and HR

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/staff` | Search staff | `staff.read` |
| POST | `/staff` | Create staff profile | `staff.create` |
| GET | `/staff/{id}` | Read staff profile | `staff.read` + scope |
| PATCH | `/staff/{id}` | Update permitted staff fields | `staff.update` |
| GET | `/departments` | List departments | `hr.departments.read` |
| POST | `/departments` | Create department | `hr.departments.manage` |
| POST | `/staff/{id}/assignments` | Create staff assignment | `hr.assignments.manage` |
| GET | `/staff/{id}/employment-history` | Read employment history | `hr.employment.read` |
| POST | `/staff/{id}/leave-requests` | Submit leave request | Staff self-service/`hr.leave.manage` |
| GET | `/staff-leave-requests` | Search leave requests | `hr.leave.read` |
| POST | `/staff-leave-requests/{id}/decision` | Approve/reject leave | `hr.leave.approve` |
| GET | `/payroll/periods` | List payroll periods | `payroll.read` |
| POST | `/payroll/runs` | Create payroll run | `payroll.manage` |
| POST | `/payroll/runs/{id}/finalize` | Finalize payroll | `payroll.finalize` |
| GET | `/payroll/runs/{id}` | Read payroll run | `payroll.read` |

## 12. Transport

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/transport/routes` | List routes | `transport.routes.read` |
| POST | `/transport/routes` | Create route | `transport.routes.manage` |
| PATCH | `/transport/routes/{id}` | Update route | `transport.routes.manage` |
| POST | `/transport/routes/{id}/stops` | Add stop | `transport.routes.manage` |
| GET | `/transport/vehicles` | List vehicles | `transport.vehicles.read` |
| POST | `/transport/vehicles` | Register vehicle | `transport.vehicles.manage` |
| GET | `/transport/drivers` | List drivers | `transport.drivers.read` |
| POST | `/transport/drivers` | Register driver | `transport.drivers.manage` |
| POST | `/transport/route-assignments` | Assign route/vehicle/driver | `transport.assignments.manage` |
| POST | `/students/{studentId}/transport-assignments` | Assign student transport | `transport.students.manage` |
| GET | `/students/{studentId}/transport` | Read own/authorized transport details | Student/guardian/staff scope |

## 13. Library

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/library/items` | Search catalogue | `library.items.read` |
| POST | `/library/items` | Create catalogue item | `library.items.manage` |
| GET | `/library/items/{id}` | Read item | `library.items.read` |
| POST | `/library/items/{id}/copies` | Add physical copy | `library.stock.manage` |
| GET | `/library/loans` | Search loans | `library.loans.read` |
| POST | `/library/loans` | Issue copy | `library.loans.issue` |
| POST | `/library/loans/{id}/return` | Return copy | `library.loans.return` |
| POST | `/library/reservations` | Reserve item | Student/guardian/staff policy |
| GET | `/library/members/{id}/loans` | Member loan history | `library.loans.read` + scope |

## 14. Communication and notifications

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/announcements` | List visible announcements | Auth + audience scope |
| POST | `/announcements` | Create announcement | `communications.announcements.create` |
| POST | `/announcements/{id}/publish` | Publish announcement | `communications.announcements.publish` |
| GET | `/notifications` | List own notifications | Auth |
| PATCH | `/notifications/{id}/read` | Mark own notification read | Auth + ownership |
| PATCH | `/notification-preferences` | Update own preferences | Auth |
| GET | `/notification-templates` | List templates | `communications.templates.read` |
| POST | `/notification-templates` | Create template | `communications.templates.manage` |
| POST | `/notifications/test-delivery` | Send test notification | `communications.test` |

## 15. Student safety and welfare (restricted)

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/welfare-cases` | Search assigned/authorized cases | `welfare.cases.read` + case scope |
| POST | `/welfare-cases` | Open case | `welfare.cases.create` |
| GET | `/welfare-cases/{id}` | Read case | Case-level scope |
| POST | `/welfare-cases/{id}/notes` | Add restricted note | `welfare.notes.create` |
| POST | `/welfare-cases/{id}/actions` | Add action | `welfare.actions.manage` |
| GET | `/students/{id}/medical-support-records` | Read medical support records | `medical.records.read` + scope |
| POST | `/students/{id}/medical-support-records` | Record medical support | `medical.records.create` |
| GET | `/students/{id}/emergency-contacts` | Read emergency contacts | `students.emergency.read` + scope |
| POST | `/students/{id}/emergency-contacts` | Manage emergency contacts | `students.emergency.manage` |

No generic student profile endpoint should include these restricted records.

## 16. Hostel (conditional and disabled by default)

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/hostel/buildings` | List approved buildings | `hostel.facilities.read` |
| POST | `/hostel/buildings` | Register building | `hostel.facilities.manage` |
| GET | `/hostel/rooms` | Search rooms | Facility-scoped |
| POST | `/hostel/rooms` | Create room | `hostel.rooms.manage` |
| POST | `/hostel/rooms/{id}/beds` | Create bed | `hostel.beds.manage` |
| GET | `/hostel/allocations` | Search allocations | Facility-scoped |
| POST | `/hostel/allocations` | Allocate bed | `hostel.beds.allocate` |
| POST | `/hostel/allocations/{id}/release` | Release bed | `hostel.beds.release` |
| POST | `/hostel/leave-requests` | Submit leave request | Student/guardian/warden policy |
| POST | `/hostel/leave-requests/{id}/decision` | Approve/reject leave | Facility-scoped |
| POST | `/hostel/leave-requests/{id}/outpass` | Issue outpass | `hostel.outpass.issue` |
| POST | `/hostel/outpasses/{id}/checkout` | Record checkout | `hostel.outpass.checkinout` |
| POST | `/hostel/outpasses/{id}/checkin` | Record check-in | `hostel.outpass.checkinout` |
| GET | `/hostel/attendance` | Hostel attendance | Facility-scoped |
| POST | `/hostel/attendance` | Record hostel attendance | Facility-scoped |
| GET | `/hostel/visitors` | Search hostel visitors | Facility-scoped |
| POST | `/hostel/visitors` | Register visitor | Facility-scoped |

**Feature gate:** all routes return a controlled unavailable response while hostel is disabled. Boys/girls facility authorization must be independently enforced.

## 17. Reception, inventory and facilities

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/visitors` | Search visitor log | `visitors.read` |
| POST | `/visitors/check-ins` | Register visitor/check-in | `visitors.checkin` |
| POST | `/visitors/{id}/check-out` | Record checkout | `visitors.checkout` |
| GET | `/inventory/items` | Search inventory | `inventory.read` |
| POST | `/inventory/items` | Create item | `inventory.manage` |
| POST | `/inventory/items/{id}/stock-movements` | Record stock movement | `inventory.stock.manage` |
| GET | `/assets` | Search asset register | `assets.read` |
| POST | `/assets` | Register asset | `assets.manage` |
| GET | `/facilities/spaces` | List spaces | `facilities.read` |
| POST | `/facilities/maintenance-requests` | Create maintenance request | `facilities.maintenance.create` |
| POST | `/facilities/maintenance-requests/{id}/events` | Update maintenance workflow | `facilities.maintenance.manage` |

## 18. Files and documents

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/files` | Upload file to quarantine/private storage | Auth + domain permission |
| GET | `/files/{id}` | Read safe file metadata | Owner/domain scope |
| GET | `/files/{id}/download` | Authorized download | Owner/domain scope |
| DELETE | `/files/{id}` | Request deletion/archive | `files.delete` + retention policy |
| GET | `/files/{id}/scan-status` | Read scan status | Owner/domain scope |

## 19. Reports and analytics

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/reports/catalog` | List permitted reports | `reports.catalog.read` |
| POST | `/reports/{reportKey}/runs` | Run report | `reports.run` + scope |
| GET | `/report-runs/{id}` | Read report job status | Owner/`reports.read` |
| GET | `/report-runs/{id}/download` | Download report | Owner/`reports.export` |
| GET | `/dashboards/summary` | Role-scoped dashboard summary | Auth + dashboard scope |
| GET | `/dashboards/attendance` | Attendance metrics | `reports.attendance.read` |
| GET | `/dashboards/finance` | Finance metrics | `reports.finance.read` |
| GET | `/dashboards/admissions` | Admission metrics | `reports.admissions.read` |

## 20. System management, audit and integrations

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | `/system/health` | Safe service health summary | Restricted/ops |
| GET | `/system/feature-flags` | List feature flags | `system.features.read` |
| PATCH | `/system/feature-flags/{key}` | Enable/disable approved feature | `system.features.manage` |
| GET | `/system/audit-events` | Search audit events | `system.audit.read` |
| GET | `/system/integrations` | List integration status | `system.integrations.read` |
| POST | `/system/integrations/{id}/test` | Test integration | `system.integrations.test` |
| GET | `/system/jobs` | Search background jobs | `system.jobs.read` |
| POST | `/system/jobs/{id}/retry` | Retry eligible job | `system.jobs.retry` |
| POST | `/system/import-jobs` | Start approved import | `system.imports.run` |
| GET | `/system/import-jobs/{id}` | Read import status/errors | Owner/`system.imports.read` |
| POST | `/system/export-jobs` | Start authorized export | `system.exports.run` |
| GET | `/system/export-jobs/{id}` | Read export status | Owner/`system.exports.read` |

## 21. Webhooks

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| POST | `/webhooks/payments/{provider}` | Payment provider callback | Provider signature verification |
| POST | `/webhooks/messaging/{provider}` | Delivery callback | Provider signature verification |

Webhook routes are not browser-session endpoints. Verify signatures, replay windows and provider event IDs.

## 22. Endpoint readiness status

Before implementation, each endpoint must be assigned:
- final permission key;
- request/response schema;
- validation rules;
- state transition rules;
- audit requirements;
- idempotency/concurrency behavior;
- pagination/filter contract;
- rate-limit class;
- test cases;
- OpenAPI operation ID.

Endpoints for hostel, optional AI and other unapproved capabilities must not be implemented as active routes merely because they appear in this catalogue.
