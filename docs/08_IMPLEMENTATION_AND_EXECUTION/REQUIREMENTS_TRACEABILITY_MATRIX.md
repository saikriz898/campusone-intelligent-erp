# ANVIL — Requirements Traceability Matrix

**Version:** 1.0 | **Status:** Draft template reconstructed from available audit context

## 1. Purpose
Trace each requirement from its source document through design, implementation, test evidence and approval.

## 2. Traceability fields
| Field | Meaning |
|---|---|
| Requirement ID | Stable unique identifier |
| Source | PRD/SRS/business rule/API/RBAC/workflow |
| Requirement statement | Testable requirement |
| Priority | Must / Should / Could / Out of scope |
| Design reference | Stitch screen/component or architecture element |
| Implementation reference | PR/commit/file/module |
| Test reference | Unit/integration/E2E/security test |
| Evidence | Test run, screenshot, report or review |
| Status | Draft / Approved / Implemented / Verified / Blocked |
| Owner | Responsible role |
| Notes | Assumptions and unresolved decisions |

## 3. Starter traceability rows
| ID | Requirement area | Source to reconcile | Design | Implementation | Verification |
|---|---|---|---|---|---|
| ANV-REQ-001 | Secure staff login | SRS/Auth spec | Login screens | Auth module | Session and lockout tests |
| ANV-REQ-002 | No public staff signup | Auth/RBAC | Login/invite flows | Provisioning service | Signup denial test |
| ANV-REQ-003 | Parent-child relationship verification | SRS/RBAC | Guardian screens | Relationship service | IDOR/relationship tests |
| ANV-REQ-004 | Role and record-level authorization | RBAC policy | Role-specific UI | Authorization middleware | Cross-scope tests |
| ANV-REQ-005 | Admissions status enforcement | Admissions rules | Public admissions | Admissions service | State enforcement tests |
| ANV-REQ-006 | Fee invoice/payment allocation | Finance rules | Finance screens | Finance services | Reconciliation tests |
| ANV-REQ-007 | Hostel feature gate | Hostel rules | Conditional screens | Feature flag/policy | Disabled-state tests |
| ANV-REQ-008 | Student attendance | Attendance rules | Attendance screens | Attendance service | Duplicate/correction tests |
| ANV-REQ-009 | Audit trail for sensitive actions | Security spec | Audit views | Audit event service | Audit completeness tests |
| ANV-REQ-010 | Public data excludes private records | Privacy/security | Public pages | Public API boundary | Data-leak tests |

## 4. Governance
- Do not mark a requirement verified based only on code existence.
- A requirement is verified only when its acceptance test passes.
- Requirement changes must update affected design, API, data, security and test references.
- Any untraced implementation is a review finding.
