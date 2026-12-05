# System Management UI Specification
**Version:** 1.0 | **Status:** Draft

## Screen inventory
| ID | Screen / route | Purpose |
|---|---|---|
| SYS-USERS-001 | User Directory `/erp/system/users` | Search/manage provisioned accounts |
| SYS-USER-DETAIL-001 | User Detail `/erp/system/users/{id}` | Account status, roles and permitted profile data |
| SYS-INVITE-001 | Provision User `/erp/system/users/invite` | Authorized invite/create workflow |
| SYS-ROLES-001 | Role Management `/erp/system/roles` | Manage role definitions/templates |
| SYS-PERM-001 | Permission Catalogue `/erp/system/permissions` | Inspect permission keys |
| SYS-ASSIGN-001 | Role Assignment `/erp/system/assignments` | Assign/revoke roles with scope and audit |
| SYS-AUDIT-001 | Audit Logs `/erp/system/audit-logs` | Search audit events |
| SYS-SESSION-001 | Active Sessions `/erp/system/sessions` | Review/revoke sessions |
| SYS-SECURITY-001 | Security Events `/erp/system/security` | Review alerts |
| SYS-IMPORT-001 | Import Management `/erp/system/imports` | Upload, validate, preview, process |
| SYS-EXPORT-001 | Export Management `/erp/system/exports` | Create authorized exports |
| SYS-BACKUP-001 | Backup Management `/erp/system/backups` | Backup status and restore readiness |
| SYS-INTEGRATION-001 | Integration Monitoring `/erp/system/integrations` | External service health |
| SYS-JOBS-001 | Background Jobs `/erp/system/jobs` | Inspect jobs/retry permitted failures |
| SYS-HEALTH-001 | System Health `/erp/system/health` | App/database/service health |

## Standard screen contract
Each screen has a title, purpose, authorized actions, searchable/list/detail layout, field validation, loading/empty/error/success states and responsive behavior. Sensitive actions require confirmation and audit trail. Exact API methods and permission keys must be mapped from approved documents.

## Security rules
- Deny by default; no wildcard permissions.
- Privileged role assignment requires explicit authority and audit.
- Separate preparation/approval duties for high-impact operations.
- Exports require explicit export permission, scope, expiry and audit.
- Audit logs are not editable through ordinary UI.
- Never show secrets, tokens or passwords.
- Mobile uses stacked records or contained tables; complex bulk operations may be desktop-preferred.

## Acceptance
Unauthorized server requests denied; account/role changes audited; exports scoped; session revocation effective; imports validate before commit; responsive and accessible states implemented.

## Open decisions
Break-glass access, audit retention, backup provider, export policy, incident escalation and privileged approval model.
