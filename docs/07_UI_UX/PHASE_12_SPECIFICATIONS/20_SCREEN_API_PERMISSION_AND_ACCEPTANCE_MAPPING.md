# Screen, API, Permission and Acceptance Mapping
**Version:** 1.0 | **Status:** Draft

## Purpose
Trace every screen to exact API operation, permission key, data scope and acceptance tests. This document intentionally does not invent endpoint paths or permission codes.

## Mapping schema
| Field | Meaning |
|---|---|
| Screen ID | Unique screen identifier |
| Route | Frontend route |
| Module | Owning module |
| Roles | Eligible role templates |
| Permission keys | Exact approved permission identifiers |
| Scope | Institution, department, class, assigned record, verified child, facility |
| API operation | Exact method/path from approved API catalogue |
| Data | Request/response schema reference |
| UI states | Loading, empty, error, success |
| Acceptance | Observable pass/fail conditions |
| Tests | Unit, integration, E2E and authorization tests |

## Representative mapping
| Screen | API dependency | Permission concept | Acceptance |
|---|---|---|---|
| AUTH-LOGIN-001 | Session/authentication | Public login with rate limit | Valid account authenticates; failure generic |
| DASH-PRIN-001 | Dashboard summaries | Principal read scopes | Only authorized school data |
| STU-DIR-001 | Student search/list | Student read + class scope | Out-of-scope student never returned |
| GUA-VERIFY-001 | Relationship review | Guardian verification approve/reject | Changes audited |
| APP-LIST-001 | Applicant list | Admission read | Disabled intake rejects submissions |
| ATT-TAKE-001 | Attendance mutation | Attendance record scope | Duplicate attendance prevented |
| EXM-PUBLISH-001 | Result publication | Result publish/approve | Only approved results publish |
| FEE-PAY-001 | Payment record/provider verification | Payment record permission | Idempotent payment processing |
| HOS-BED-001 | Bed allocation | Facility-scoped permission | Double allocation prevented; gate enforced |
| SYS-ROLES-001 | Role management | Privileged role management | Unauthorized assignment denied/audited |
| SET-ADMISSION-001 | Admission config | Admission configure | Change audited; application gate enforced |

## Authorization rules
Backend is authoritative; frontend guards are usability only. Deny by default. Check action and record scope on every request. Parent access requires verified relationship. Welfare/medical/payroll require dedicated permissions. Hostel is feature- and facility-gated. Export permission is separate from read. Never trust client-provided role/student/facility/workspace as proof.

## Acceptance template for every screen
1. Correct user can open route.
2. Unauthorized server request is denied.
3. Data is correctly scoped.
4. Valid action succeeds.
5. Invalid input receives actionable error.
6. Duplicate submissions prevented where applicable.
7. Loading/empty/error/success states exist.
8. Desktop/tablet/mobile match specification.
9. Keyboard/screen-reader basics pass.
10. Sensitive data not leaked in URL/log/export/notification.
11. High-impact actions create audit events.

## Test coverage
Unit validation/formatting; component states; API integration; role-based E2E; IDOR/privilege-escalation/session/rate-limit security; automated and manual accessibility; responsive widths 320, 360, 390, 768, 1024, 1280, 1440.

## Reconciliation required before implementation
Replace conceptual dependencies with exact API method/path and exact permission keys from approved documents. Confirm frontend routes and database schemas. Record mismatches as issues; do not silently alter source contracts.
