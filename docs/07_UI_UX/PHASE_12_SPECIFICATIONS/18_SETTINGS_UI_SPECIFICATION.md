# Settings UI Specification
**Version:** 1.0 | **Status:** Draft

## Screen inventory
| ID | Screen / route | Purpose |
|---|---|---|
| SET-GENERAL-001 | General `/erp/settings/general` | Locale, timezone and general config |
| SET-INSTITUTION-001 | Institution Profile `/erp/settings/institution` | Approved identity/contact data |
| SET-BRAND-001 | Branding `/erp/settings/branding` | Approved logos/colors/assets |
| SET-ACADEMIC-001 | Academic `/erp/settings/academics` | Year, grades, subjects and rules |
| SET-ADMISSION-001 | Admission `/erp/settings/admissions` | Status, application window and documents |
| SET-FEE-001 | Fee `/erp/settings/fees` | Fee heads, due dates, installments, refunds |
| SET-HOSTEL-001 | Hostel `/erp/settings/hostel` | Hostel rules; disabled until approved |
| SET-TRANSPORT-001 | Transport `/erp/settings/transport` | Routes, stops and approved fee rules |
| SET-COMM-001 | Communication `/erp/settings/communication` | Channels and notification preferences |
| SET-WEB-001 | Website `/erp/settings/website` | Public content and publishing workflow |
| SET-SECURITY-001 | Security `/erp/settings/security` | Approved session/password policies |
| SET-PREF-001 | Preferences `/erp/settings/preferences` | Date/time, locale, theme |
| SET-PRIVACY-001 | Privacy `/erp/settings/privacy` | Consent and retention rules |
| SET-WORKFLOW-001 | Approval Workflows `/erp/settings/workflows` | Approval stages and separation of duties |

## Interaction rules
Settings are permission-controlled and audited. High-impact changes show an impact preview, effective date and confirmation. Do not allow settings to override server security. Admissions disabled means submissions remain blocked in UI and API. Hostel remains disabled until documented approval and operational readiness. Preserve configuration versions/history.

## Responsive
Desktop uses grouped settings navigation and form panels; tablet collapses secondary navigation; mobile uses category list and single-column forms. Avoid dense modal forms; use full pages.

## Acceptance
Only authorized users can change settings; changes are audited; effective dates are visible; invalid configurations are rejected; mobile forms remain usable.

## Open decisions
School policy owners, legal requirements, approval authorities, effective-date rules and role-specific edit permissions.
