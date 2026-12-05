# ERP Dashboard and Navigation Specification
**Version:** 1.0 | **Status:** Draft

## Shell
Sidebar: school identity, permission-aware groups, active state, collapse control. Topbar: page context, breadcrumb, authorized search, notifications, help, profile/workspace menu. Main: title, description, primary action, filters and content. Environment indicator only for authorized admins.

## Navigation groups
Overview; Administration; Academics; Students & Guardians; Staff & HR; Admissions; Attendance; Examinations; Fees & Accounts; Hostel (feature-gated); Transport; Library; Communication; Reports; Welfare & Safety; Campus Operations; System Management; Settings.

## Dashboard screen inventory
| ID | Role | Widgets and tasks |
|---|---|---|
| DASH-SUPER-001 | Super Admin | System health, users, security, integrations, jobs |
| DASH-ADMIN-001 | School Admin | School operations, pending tasks, approved operational metrics |
| DASH-CORR-001 | Correspondent | Institutional summaries permitted by policy |
| DASH-PRIN-001 | Principal | Academic overview, attendance, result approvals, notices |
| DASH-VP-001 | Vice Principal | Daily attendance, timetable and academic operations |
| DASH-HOD-001 | HOD | Department classes, teacher/subject coverage, assessment |
| DASH-ACC-001 | Accountant | Collections, receivables, reconciliation and refunds |
| DASH-ADMISSION-001 | Admission Officer | Applicant queue and verification; closed state visible |
| DASH-TEACH-001 | Teacher | Assigned timetable, classes, attendance and marks where enabled |
| DASH-CLASS-001 | Class Teacher | Assigned class, attendance and guardian communication |
| DASH-LIB-001 | Librarian | Loans, returns and catalogue tasks |
| DASH-TRANS-001 | Transport Manager | Routes, vehicles and allocations |
| DASH-HOST-001 | Hostel Warden | Facility-scoped occupancy and tasks; feature-gated |
| DASH-PARENT-001 | Parent | Verified children, attendance, notices, fees and results by policy |
| DASH-STUDENT-001 | Student | Timetable, attendance, assignments/results/notices by age-stage policy |

Additional role templates should use configurable dashboard layouts rather than hard-coded job-title pages.

## Widget contract
Title, period/context, source timestamp, permission scope, loading/empty/error state and authorized drill-down. Distinguish zero from missing data. Never use fabricated metrics.

## Search and notifications
Search is server-filtered by permissions. Notifications disclose minimum necessary data. Profile menu offers only authorized workspace switching, preferences and logout.

## Acceptance
Correct role dashboard; no unauthorized widgets; navigation keyboard accessible; search/notifications scoped; empty/error states; responsive shell.
