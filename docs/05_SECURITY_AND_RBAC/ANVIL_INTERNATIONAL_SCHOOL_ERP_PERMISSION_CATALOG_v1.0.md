# ANVIL International School ERP
# Permission Catalog

**Version:** 1.0  
**Status:** Draft for review — not approved  
**Naming convention:** `domain.resource.action`

> Permission keys below are proposed stable identifiers. They must be reviewed against the final module list and API endpoint catalogue before implementation. A permission key alone never grants record access; a valid scope and policy decision are also required.

## 1. Permission key format

Recommended pattern:
`<domain>.<resource>.<action>`

Examples:
- `students.profile.read`
- `attendance.records.record`
- `finance.refunds.approve`
- `welfare.cases.read`

Rules:
- lowercase dot-separated keys;
- stable identifiers, independent of UI labels;
- no generic wildcard grants for sensitive modules;
- split request and approval permissions;
- split export from read;
- split configuration from day-to-day operation;
- permission removal or rename requires migration and audit.

## 2. Common platform and identity permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `platform.health.read` | Read safe system health | Low |
| `platform.configuration.read` | Read platform configuration | Medium |
| `platform.configuration.update` | Update platform configuration | High |
| `users.accounts.read` | Read account metadata | Medium |
| `users.accounts.provision` | Provision/invite accounts | High |
| `users.accounts.update` | Update permitted account metadata | Medium |
| `users.accounts.suspend` | Suspend account | High |
| `users.accounts.activate` | Activate account | High |
| `users.accounts.deactivate` | Deactivate account | High |
| `users.sessions.read` | Read session metadata | Medium |
| `users.sessions.revoke` | Revoke sessions | High |
| `users.roles.read` | Read role assignments | Medium |
| `users.roles.assign` | Assign approved roles/scopes | Critical |
| `users.roles.revoke` | Revoke role assignments | High |
| `roles.templates.read` | Read role templates | Low |
| `roles.templates.create` | Create custom role template | High |
| `roles.templates.update` | Update custom role template | High |
| `roles.permissions.manage` | Manage role-permission mapping | Critical |
| `permissions.catalog.read` | Read permission catalog | Low |
| `audit.events.read` | Read approved audit events | High |
| `audit.events.export` | Export approved audit events | Critical |
| `features.flags.read` | Read feature flags | Low |
| `features.flags.update` | Change feature flags | Critical |

## 3. Institution and public website permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `institution.profile.read` | Read institution profile | Low |
| `institution.profile.update` | Update institution profile | High |
| `institution.settings.read` | Read permitted settings | Medium |
| `institution.settings.update` | Update approved settings | High |
| `website.pages.read` | Read website content in CMS | Low |
| `website.pages.create` | Create draft page | Medium |
| `website.pages.update` | Update draft page | Medium |
| `website.pages.publish` | Publish public page | High |
| `website.news.manage` | Manage news items | Medium |
| `website.facilities.publish` | Publish approved facility claims | High |
| `website.admissions.configure` | Configure public admission state | High |
| `website.enquiries.read` | Read public enquiries | Medium |
| `website.enquiries.assign` | Assign enquiries | Medium |

## 4. Admissions permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `admissions.applications.read` | Read scoped applications | Medium |
| `admissions.applications.create` | Create application | Medium |
| `admissions.applications.update` | Update permitted application fields | Medium |
| `admissions.applications.submit` | Submit application | Medium |
| `admissions.documents.read` | Read application documents | High |
| `admissions.documents.manage` | Upload/verify/reject documents | High |
| `admissions.reviews.create` | Record application review | Medium |
| `admissions.decisions.approve` | Approve admission decision | High |
| `admissions.decisions.reject` | Reject admission decision | High |
| `admissions.offers.issue` | Issue admission offer | High |
| `admissions.conversions.execute` | Convert application to student | Critical |
| `admissions.configuration.manage` | Configure admission window/rules | Critical |
| `admissions.reports.read` | Read admission reports | Medium |
| `admissions.reports.export` | Export admission data | High |

## 5. Student permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `students.directory.read` | Read minimal student directory fields | Medium |
| `students.profile.read` | Read permitted student profile | High |
| `students.profile.create` | Create student through approved workflow | High |
| `students.profile.update` | Update permitted profile fields | High |
| `students.profile.archive` | Archive student record | Critical |
| `students.status.manage` | Change lifecycle status | High |
| `students.history.read` | Read lifecycle history | Medium |
| `students.documents.read` | Read student documents | High |
| `students.documents.manage` | Upload/verify student documents | High |
| `students.documents.export` | Export student documents | Critical |
| `students.emergency.read` | Read emergency contact details | High |
| `students.emergency.manage` | Manage emergency contact details | High |
| `students.reports.read` | Read scoped student reports | Medium |
| `students.reports.export` | Export scoped student reports | Critical |

## 6. Guardian permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `guardians.profiles.read` | Read guardian profile | Medium |
| `guardians.profiles.create` | Create guardian profile | Medium |
| `guardians.profiles.update` | Update permitted guardian fields | Medium |
| `guardians.relationships.read` | Read student-guardian relationship | High |
| `guardians.relationships.create` | Create proposed relationship | High |
| `guardians.relationships.update` | Update permitted relationship metadata | High |
| `guardians.relationships.verify` | Verify relationship | Critical |
| `guardians.relationships.revoke` | Revoke relationship | Critical |
| `guardians.relationships.dispute` | Record relationship dispute | High |
| `guardians.consents.read` | Read consent state/history | High |
| `guardians.consents.manage` | Record/revoke consent | High |
| `guardians.pickup.manage` | Manage pickup authorizations | Critical |
| `guardians.reports.export` | Export approved guardian data | Critical |

## 7. Academic permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `academics.years.read` | Read academic years | Low |
| `academics.years.manage` | Create/update academic years | High |
| `academics.grades.read` | Read grade levels | Low |
| `academics.grades.manage` | Manage grade levels | High |
| `academics.sections.read` | Read sections | Low |
| `academics.sections.manage` | Manage sections/capacity | High |
| `academics.subjects.read` | Read subjects | Low |
| `academics.subjects.manage` | Manage subjects and mappings | High |
| `academics.enrolments.read` | Read enrolments | High |
| `academics.enrolments.manage` | Create/update enrolments | Critical |
| `academics.promotions.execute` | Promote student/create next-year enrolment | Critical |
| `academics.assignments.read` | Read staff assignments | Medium |
| `academics.assignments.manage` | Manage class/subject assignments | High |
| `academics.calendar.read` | Read academic calendar | Low |
| `academics.calendar.manage` | Manage calendar | Medium |
| `academics.reports.read` | Read academic reports | Medium |
| `academics.reports.export` | Export academic reports | High |

## 8. Timetable permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `timetables.read` | Read scoped timetable | Low |
| `timetables.create` | Create timetable draft | Medium |
| `timetables.update` | Update timetable draft | Medium |
| `timetables.publish` | Publish timetable | High |
| `timetables.archive` | Archive prior timetable version | High |

## 9. Attendance permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `attendance.records.read` | Read scoped attendance | Medium |
| `attendance.records.record` | Record attendance | High |
| `attendance.records.bulk_record` | Record attendance in bulk | High |
| `attendance.corrections.request` | Request correction | Medium |
| `attendance.corrections.approve` | Approve correction | High |
| `attendance.corrections.reject` | Reject correction | Medium |
| `attendance.reports.read` | Read scoped attendance reports | Medium |
| `attendance.reports.export` | Export attendance | High |
| `staff_attendance.records.read` | Read staff attendance | High |
| `staff_attendance.records.record` | Record staff attendance | Medium |
| `staff_attendance.corrections.approve` | Approve staff attendance correction | High |

## 10. Examination and result permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `exams.configuration.read` | Read exam configuration | Low |
| `exams.configuration.manage` | Manage exam configuration | High |
| `exams.subjects.manage` | Configure exam subjects | High |
| `exams.components.manage` | Configure assessment components | High |
| `marks.records.read` | Read scoped marks | High |
| `marks.records.enter` | Enter marks | High |
| `marks.corrections.request` | Request mark correction | Medium |
| `marks.corrections.approve` | Approve mark correction | Critical |
| `results.approvals.request` | Submit results for approval | Medium |
| `results.approvals.approve` | Approve result set | Critical |
| `results.publication.publish` | Publish approved results | Critical |
| `results.publication.revoke` | Withdraw publication under policy | Critical |
| `results.reports.read` | Read scoped result reports | High |
| `results.reports.export` | Export results | Critical |

## 11. Finance permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `finance.configuration.read` | Read fee configuration | Medium |
| `finance.configuration.manage` | Create/update fee plans and components | Critical |
| `finance.configuration.approve` | Approve fee plan version | Critical |
| `finance.student.read` | Read student billing fields | High |
| `finance.student.manage` | Assign fee plan/concession | High |
| `finance.invoices.read` | Read invoices | High |
| `finance.invoices.create` | Create invoice draft | High |
| `finance.invoices.issue` | Issue/post invoice | Critical |
| `finance.invoices.adjust` | Create approved adjustment | Critical |
| `finance.payments.initiate` | Initiate payment | High |
| `finance.payments.read` | Read payment records | High |
| `finance.payments.reconcile` | Reconcile payment provider status | Critical |
| `finance.payments.allocate` | Allocate settled payment | High |
| `finance.receipts.read` | Read receipts | Medium |
| `finance.receipts.issue` | Issue receipt | High |
| `finance.refunds.request` | Request refund | High |
| `finance.refunds.approve` | Approve refund | Critical |
| `finance.refunds.process` | Process approved refund | Critical |
| `finance.deposits.read` | Read deposit balance/history | High |
| `finance.deposits.manage` | Record deposit transactions | Critical |
| `finance.reports.read` | Read finance reports | High |
| `finance.reports.export` | Export finance reports | Critical |

## 12. HR and payroll permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `hr.staff.read` | Read scoped staff profiles | High |
| `hr.staff.create` | Create staff profile | High |
| `hr.staff.update` | Update permitted staff fields | High |
| `hr.staff.archive` | Archive staff profile | Critical |
| `hr.departments.manage` | Manage departments | High |
| `hr.assignments.manage` | Manage employment/department assignments | High |
| `hr.documents.read` | Read staff documents | Critical |
| `hr.documents.manage` | Manage staff documents | Critical |
| `hr.leave.read` | Read scoped leave requests | Medium |
| `hr.leave.request` | Submit own leave request | Low |
| `hr.leave.approve` | Approve leave | High |
| `payroll.periods.read` | Read payroll periods | High |
| `payroll.runs.create` | Create payroll run | Critical |
| `payroll.runs.read` | Read payroll run | Critical |
| `payroll.runs.finalize` | Finalize payroll | Critical |
| `payroll.adjustments.manage` | Manage payroll adjustments | Critical |
| `payroll.reports.export` | Export payroll reports | Critical |

## 13. Transport permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `transport.routes.read` | Read routes | Medium |
| `transport.routes.manage` | Manage routes/stops | High |
| `transport.vehicles.read` | Read vehicles | Medium |
| `transport.vehicles.manage` | Manage vehicle records | High |
| `transport.drivers.read` | Read driver records | High |
| `transport.drivers.manage` | Manage driver records | High |
| `transport.assignments.read` | Read route/vehicle assignments | High |
| `transport.assignments.manage` | Manage route/vehicle/driver assignments | Critical |
| `transport.students.read` | Read scoped student transport details | High |
| `transport.students.manage` | Assign student transport | High |
| `transport.reports.export` | Export transport data | Critical |

## 14. Library permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `library.catalogue.read` | Read catalogue | Low |
| `library.catalogue.manage` | Manage titles | Medium |
| `library.copies.manage` | Manage physical copies | Medium |
| `library.loans.read` | Read loan records | Medium |
| `library.loans.issue` | Issue copy | Medium |
| `library.loans.return` | Record return | Medium |
| `library.reservations.manage` | Manage reservations | Medium |
| `library.reports.read` | Read library reports | Low |
| `library.reports.export` | Export library reports | Medium |

## 15. Communication permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `communications.announcements.read` | Read audience-visible announcements | Low |
| `communications.announcements.create` | Create draft announcement | Medium |
| `communications.announcements.update` | Update draft announcement | Medium |
| `communications.announcements.publish` | Publish announcement | High |
| `communications.templates.read` | Read templates | Medium |
| `communications.templates.manage` | Manage templates | High |
| `communications.preferences.read` | Read own preferences | Low |
| `communications.preferences.update` | Update own preferences | Low |
| `communications.delivery.read` | Read delivery status | Medium |
| `communications.test.send` | Send test notification | Medium |

## 16. Student welfare and medical permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `welfare.cases.read` | Read specifically assigned cases | Critical |
| `welfare.cases.create` | Open case | Critical |
| `welfare.cases.update` | Update assigned case metadata | Critical |
| `welfare.notes.read` | Read restricted case notes | Critical |
| `welfare.notes.create` | Add restricted case note | Critical |
| `welfare.actions.manage` | Manage assigned case actions | Critical |
| `welfare.exports.approve` | Approve restricted case export | Critical |
| `medical.records.read` | Read minimum necessary medical records | Critical |
| `medical.records.create` | Create medical support record | Critical |
| `medical.records.update` | Correct permitted medical record | Critical |
| `medical.records.export` | Export approved medical data | Critical |
| `emergency_contacts.read` | Read emergency contacts | High |
| `emergency_contacts.manage` | Manage emergency contacts | High |

## 17. Hostel permissions (conditional)

| Permission key | Meaning | Risk |
|---|---|---|
| `hostel.facilities.read` | Read assigned hostel facilities | High |
| `hostel.facilities.manage` | Manage hostel facilities | Critical |
| `hostel.rooms.manage` | Manage rooms | High |
| `hostel.beds.manage` | Manage beds | High |
| `hostel.allocations.read` | Read assigned facility allocations | High |
| `hostel.beds.allocate` | Allocate bed | Critical |
| `hostel.beds.release` | Release bed | High |
| `hostel.attendance.read` | Read hostel attendance | High |
| `hostel.attendance.record` | Record hostel attendance | High |
| `hostel.leave.read` | Read leave requests | High |
| `hostel.leave.approve` | Approve/reject leave | Critical |
| `hostel.outpass.issue` | Issue outpass | Critical |
| `hostel.outpass.checkinout` | Record check-out/check-in | Critical |
| `hostel.visitors.manage` | Manage hostel visitor records | High |
| `hostel.complaints.manage` | Manage complaints | High |
| `hostel.incidents.manage` | Manage incidents | Critical |
| `hostel.reports.export` | Export approved hostel data | Critical |

Every hostel permission also requires `HOSTEL_FACILITY` scope and feature-enabled status. Facility category segregation is enforced separately.

## 18. Operations permissions

| Permission key | Meaning | Risk |
|---|---|---|
| `visitors.records.read` | Read visitor records | Medium |
| `visitors.checkin` | Register visitor/check-in | Medium |
| `visitors.checkout` | Record visitor checkout | Medium |
| `inventory.items.read` | Read inventory | Low |
| `inventory.items.manage` | Manage inventory catalogue | Medium |
| `inventory.stock.manage` | Record stock movement | High |
| `inventory.reports.export` | Export inventory reports | Medium |
| `assets.records.read` | Read asset register | Medium |
| `assets.records.manage` | Manage asset register | High |
| `facilities.spaces.read` | Read facility spaces | Low |
| `facilities.spaces.manage` | Manage facility spaces | High |
| `facilities.maintenance.create` | Create maintenance request | Low |
| `facilities.maintenance.manage` | Manage maintenance workflow | Medium |

## 19. Files, reports, imports and exports

| Permission key | Meaning | Risk |
|---|---|---|
| `files.metadata.read` | Read permitted file metadata | Medium |
| `files.upload` | Upload into authorized domain | High |
| `files.download` | Download authorized file | High |
| `files.archive` | Archive file | High |
| `files.delete.approve` | Approve deletion under retention policy | Critical |
| `reports.catalog.read` | Read permitted report catalog | Low |
| `reports.run` | Run scoped report | Medium |
| `reports.export` | Export report | High |
| `imports.create` | Start approved import | High |
| `imports.read` | Read own/authorized import job | Medium |
| `imports.approve` | Approve import commit | Critical |
| `exports.create` | Start authorized export | High |
| `exports.read` | Read export job status | Medium |
| `exports.approve` | Approve restricted bulk export | Critical |

## 20. Permission governance

- Permission catalog changes require technical/security review.
- High-risk and critical permissions require explicit assignment approval.
- Custom roles can contain only active catalog permissions.
- Permission assignments must have effective dates and a scope.
- Role revocation invalidates subsequent authorization checks.
- Sensitive reads and all restricted exports are audited.
- Permissions must be covered by positive and negative automated tests.
- A role's permission bundle must be versioned or reviewable to identify changes over time.
