# ANVIL International School ERP
# Authorization Policy

**Version:** 1.0  
**Status:** Draft for review — not approved  
**Policy model:** RBAC + relationship-based + attribute-based + contextual authorization

## 1. Purpose

Define how the backend decides whether an authenticated user may perform an action on a specific ANVIL resource. This policy complements the RBAC Permission Matrix, Role Definitions, Permission Catalog, API Specification and database design.

## 2. Authorization decision model

A request is allowed only when all required conditions pass:

```text
ALLOW =
  valid_authenticated_session
  AND active_account
  AND required_permission
  AND effective_role_assignment
  AND valid_record_scope
  AND valid_relationship_or_assignment
  AND field_policy_allows
  AND workflow_state_allows
  AND feature_is_enabled
```

If any required condition fails, deny by default.

### 2.1 RBAC
Maps role templates to approved permission keys.

### 2.2 Relationship-based checks (ReBAC)
Checks relationships such as:
- verified guardian ↔ student;
- teacher ↔ assigned class/subject;
- staff ↔ department;
- warden ↔ assigned hostel facility;
- counsellor/nurse ↔ assigned case or care duty.

### 2.3 Attribute-based checks (ABAC)
Checks attributes such as:
- account status;
- assignment effective dates;
- academic year;
- record classification;
- student grade/stage;
- facility category;
- approval status;
- data sensitivity;
- requested action and purpose.

### 2.4 Contextual checks
Checks request-specific context such as:
- current workflow state;
- feature flag;
- emergency access state;
- time-limited delegation;
- request purpose;
- approved export window.

## 3. Trusted authorization inputs

Trusted inputs must be loaded or verified server-side:
- authenticated `user_id`;
- active role assignments;
- permission catalog and role-permission mappings;
- assignment scope;
- verified person/account links;
- student-guardian relationship and status;
- class/subject assignments;
- department membership;
- hostel facility assignment and category;
- record classification and owner;
- feature flag;
- workflow state.

Never trust the client to assert that it is a parent, teacher, warden, administrator or auditor. Never trust a client-provided `scopeId` without verifying that the actor is assigned to that scope.

## 4. Standard request evaluation sequence

1. Validate session and account status.
2. Resolve actor identity and linked person profiles.
3. Resolve active role assignments at the current time.
4. Resolve required permission for the operation.
5. Load target resource using a scope-safe query where possible.
6. Evaluate record relationship and assignment.
7. Evaluate field-level visibility/update allowlist.
8. Evaluate workflow and feature state.
9. Apply separation-of-duties checks for approvals.
10. Execute transaction.
11. Write required audit event.
12. Return a response projection containing only permitted fields.

For read operations, scope filtering must happen before returning collection results and before computing totals/aggregates.

## 5. Deny-by-default and response behavior

- No role or no permission: deny.
- Expired/revoked assignment: deny.
- Missing or unverified guardian relationship: deny.
- Wrong class/department/facility/case: deny.
- Disabled feature: deny with controlled feature-unavailable response.
- Invalid workflow state: deny with a state conflict.
- Sensitive field not allowed: omit or return a safe redacted representation according to the API contract.
- Use `404` instead of `403` where revealing the existence of a protected resource could disclose information.

## 6. Parent and guardian policy

### 6.1 Relationship requirement

Parent/guardian access requires:
- a valid account-to-person link;
- a guardian profile linked to that person;
- an active `student_guardians` relationship for the requested student;
- school verification status accepted by policy;
- no revocation or active dispute that suspends access;
- permission for the specific requested resource/action.

Matching phone, address, surname or document upload alone does not establish the relationship.

### 6.2 Multiple relationships

- One student may have multiple guardians.
- One guardian may have multiple linked students.
- Primary contact, legal guardian, emergency contact, communication preference and pickup authorization are distinct attributes.
- A guardian's access to one child does not grant access to another child in the same family unless a separate verified relationship exists.

### 6.3 Field and action limits

Parent access is limited to school-approved child-facing fields and functions. Examples may include attendance, published results, permitted timetable, fee balance/payment, transport information and requests. Internal notes, staff-only records, other guardian's private data, welfare/medical notes and unpublished marks are not automatically disclosed.

### 6.4 Revocation and dispute

Relationship revocation or dispute must affect subsequent authorization decisions. Session caching or client-side state must not preserve access after revocation. Define the school notification and appeal process separately.

## 7. Student policy

- Students access their own record only.
- Student identity is resolved from the authenticated account-person link, not a client-supplied student ID.
- Access to features is configured by grade/stage and school policy.
- Age is derived dynamically from date of birth and approved academic-year cutoff configuration.
- Student access does not imply admin or staff permissions.
- Medical, welfare and safeguarding access remains policy-dependent and is not automatically granted.

## 8. Teacher and academic staff policy

- Teachers access assigned sections, subjects and academic years only.
- A class teacher receives additional permissions for the explicitly assigned section.
- HOD scope is limited to assigned department and relevant grades/subjects.
- A teacher's student profile view is a limited projection for educational duties.
- Teacher access to finance, HR/payroll, medical and welfare is denied unless separately authorized for a specific legitimate duty.
- Class/subject assignment changes must affect subsequent requests.

## 9. Leadership and administration policy

- Leadership roles receive only approved oversight and operational permissions.
- School-wide reporting may use aggregate data where detailed records are unnecessary.
- Administrative account management is separate from sensitive record access.
- `SUPER_ADMIN` is a platform role, not a universal business-data role.
- Any temporary access to restricted records requires explicit purpose, scope, duration and audit.

## 10. Finance policy

- Separate permissions for fee configuration, invoice issue, payment initiation, payment reconciliation, allocation, refund request and refund approval.
- Payment initiation does not imply reconciliation authority.
- Refund requestor and approver should be different actors for high-risk refunds.
- Financial reads expose only the fields needed for the actor's role.
- Posted financial records are not silently overwritten; correction uses reversal/adjustment workflow.
- Deposits are separately classified from earned fee revenue.
- Student welfare/medical and unrelated HR data are denied.

## 11. HR and payroll policy

- HR manager receives authorized employment and personnel records.
- Payroll officer receives payroll-specific records only.
- Staff self-service is limited to own profile, leave and approved payslip information.
- Payroll data is restricted and audited.
- School-wide administrative role does not automatically imply payroll access.

## 12. Welfare and medical policy

- Welfare cases use `WELFARE_CASE` scope and explicit case assignment.
- Medical records use designated clinical/support role permissions and minimum-necessary fields.
- General student list/detail endpoints must not embed welfare or medical content.
- Access, update, export and disclosure must be audited.
- Parent/student disclosure is controlled by approved school policy and qualified legal review.
- Emergency access, if approved, must be time-limited, reason-coded, reviewed and audited.

## 13. Hostel policy (conditional)

- Hostel authorization is evaluated only if the hostel feature flag is enabled and operational approval is recorded.
- Warden/supervisor assignments are facility-specific.
- Boys' and girls' hostel facilities are separate scopes.
- A user assigned to one facility cannot query the other facility through direct ID manipulation, bulk endpoints, exports or reports.
- Resident records are limited to assigned facility and legitimate duties.
- Emergency medical information is minimum-necessary and policy-controlled.
- Bed allocation, leave, outpass and visitor workflows require valid state transitions and approvals.
- Hostel access is immediately disabled when the feature is turned off, subject to safe operational shutdown procedures.

## 14. Reception, transport, library and operations

- Receptionists see minimum visitor and directory information needed for reception duties.
- Transport managers see route, vehicle, driver and assigned student transport data only.
- Librarians see minimum member identity and library circulation information.
- Inventory/facility managers access assets, stock and maintenance records within assigned operational scope.
- None of these permissions imply access to student welfare, medical or finance details.

## 15. Reports and exports

- A report is authorized using the same underlying record scope as interactive access.
- Aggregation must not reveal restricted records through small group counts or filters.
- Export requires a separate permission from read.
- Sensitive bulk exports may require a second approver.
- Export jobs are time-limited, private and audited.
- Export download authorization is rechecked at download time.
- Report filters, date ranges, page sizes and row counts are bounded.

## 16. File authorization

- File metadata and bytes are separate authorization decisions.
- Download requires authorization against the owning domain record.
- Private files are not exposed through permanent public URLs.
- Short-lived signed URL or streaming access must be issued only after authorization.
- File access is re-evaluated when relationship or role access changes.
- File upload requires domain-specific create/manage permission and malware scan completion before use.

## 17. Delegation and temporary access

Delegation must include:
- delegator and delegate;
- permission subset;
- resource scope;
- start and expiry;
- reason;
- approval where required;
- revocation capability;
- audit history.

Delegation cannot exceed the delegator's authority. No open-ended or self-approved delegation for critical permissions.

## 18. Emergency / break-glass access

Break-glass access is not enabled by default. If approved:
- restrict to defined emergency roles;
- require reason and incident/reference ID;
- grant the minimum resource scope;
- use short expiry;
- alert designated reviewers;
- log every read and write;
- review promptly after use;
- revoke automatically at expiry.
It must not become a routine workaround for missing permissions.

## 19. Database and RLS defence in depth

Application authorization is mandatory. PostgreSQL Row-Level Security (RLS) may be adopted as an additional layer after:
- selecting runtime and migration database roles;
- defining safe per-request context for pooled connections;
- setting/clearing transaction-local context;
- ensuring background jobs set their own trusted actor/system context;
- testing every query path and connection reuse;
- confirming privileged migration access is isolated.

RLS must not be introduced partially in a way that creates a false sense of security. It does not replace domain-level policy checks.

## 20. Caching and revocation

- Do not place private student/guardian data in shared public caches.
- Authorization-sensitive responses should use private/no-store cache policy unless a reviewed design proves otherwise.
- Cache keys must include actor and scope where caching is approved.
- Role, relationship, feature and assignment changes must invalidate relevant authorization caches.
- Sensitive access must not rely on stale client-side permissions.

## 21. Audit requirements

Audit at minimum:
- account provisioning/suspension/deactivation;
- role/permission assignment and revocation;
- custom role and permission bundle changes;
- guardian verification/dispute/revocation;
- sensitive student record reads where policy requires;
- welfare/medical access and disclosure;
- finance issue, payment reconciliation, allocation, refund and deposit actions;
- mark changes and result publication;
- attendance corrections;
- hostel allocation, leave, outpass and cross-facility denial;
- restricted exports and file downloads;
- break-glass access;
- feature activation/deactivation.

Audit events are append-only for application roles. Never log passwords, tokens, full payment secrets or unnecessary sensitive content.

## 22. Testing policy

Required negative tests:
- parent A requests student B without verified relationship;
- guardian relationship is revoked during active session;
- teacher requests unassigned section;
- HOD requests another department;
- accountant requests welfare note;
- school admin requests payroll detail without explicit permission;
- warden requests unassigned or opposite-category facility;
- user supplies forged `scopeId`;
- user attempts self-role escalation;
- export request attempts broader scope than interactive read;
- private file ID from another student is requested;
- disabled hostel endpoint is called directly;
- expired delegated assignment is used;
- report aggregate attempts to infer a restricted case.

Required positive tests cover each approved role/action/scope combination. Authorization tests must run at API/service level, not only UI tests.

## 23. Operational review

Review role assignments:
- when staff join, change duties or leave;
- when a student/guardian relationship changes;
- when a hostel/department/class assignment changes;
- periodically according to an approved school cadence;
- after security incidents or inappropriate access;
- before and after temporary delegation.

## 24. Open decisions

- Final role assignment approvals.
- Parent/student portal visibility by grade/stage.
- Guardian verification evidence and dispute procedure.
- Welfare/medical authorized roles and disclosure policy.
- Finance separation-of-duties thresholds.
- Hostel facility approval and staff assignments.
- Emergency access approvers and review process.
- Audit retention and sensitive-read audit policy.
- RLS adoption and connection context implementation.

## 25. Approval

| Reviewer | Name | Decision | Date |
|---|---|---|---|
| Product owner | Pending | Pending | Pending |
| School leadership | Pending | Pending | Pending |
| Security/technical lead | Pending | Pending | Pending |
| Academic representative | Pending | Pending | Pending |
| Finance/HR representative | Pending | Pending | Pending |

**Status remains Draft until reviewed and approved.**
