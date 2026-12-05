# ERP Dashboard Responsive Specification
**Version:** 1.0 | **Status:** Draft

| Component | Desktop | Tablet | Mobile |
|---|---|---|---|
| Sidebar | Persistent/collapsible | Collapsed rail or drawer | Off-canvas drawer |
| Topbar | Full controls | Compact controls | Minimal title/actions |
| Breadcrumb | Full where useful | Truncated | Current page/short path |
| Widgets | 3–4 columns | 2 columns | 1 column |
| Filters | Inline | Collapsible | Filter drawer |
| Notifications | Popover | Popover | Full-height panel |
| Tables | Full grid | Reduced density | Record cards/detail or contained scroll |
| Charts | Full chart | Simplified | Summary + accessible table |
| Forms | 2–3 columns where logical | 2 columns | 1 column |

Mobile prioritizes frequent tasks: timetable, attendance, notices, fee status and approvals where permitted. Complex bulk imports, payroll and reconciliation may be desktop-preferred but must be clearly identified.

Use 44×44 CSS px touch targets where practical. No hover-only controls. Dialogs must not cover active fields or submit actions. Test 320, 360, 390, 768, 1024, 1280, 1440px, 200% zoom, long names, large amounts, dense tables, empty/error states and keyboard/screen reader.

Acceptance: no page-level horizontal overflow; every table has an explicit mobile strategy; actions remain reachable; data scope is unchanged across breakpoints.
