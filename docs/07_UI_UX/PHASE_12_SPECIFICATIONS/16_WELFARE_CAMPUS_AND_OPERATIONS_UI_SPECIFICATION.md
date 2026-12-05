# Welfare, Campus and Operations UI Specification
**Version:** 1.0 | **Status:** Draft

## 1. Purpose
Define the screen-level interface and interaction requirements for welfare, campus and operations ui specification. This document supplements the master UI/UX specification and must remain consistent with approved business rules, API contracts and RBAC policy.

## 2. Screen specifications
### WEL-DASH-001 — Welfare Overview
- **Route:** `/erp/welfare`
- **Purpose:** Restricted case summary and follow-up tasks.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### WEL-CASE-001 — Welfare Case Detail
- **Route:** `/erp/welfare/cases/{id}`
- **Purpose:** Restricted notes, actions and audit history.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### WEL-MED-001 — Medical Assistance
- **Route:** `/erp/welfare/medical`
- **Purpose:** Restricted medical assistance records.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### WEL-COUNS-001 — Counselling Records
- **Route:** `/erp/welfare/counselling`
- **Purpose:** Highly restricted counselling records/referrals.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-INV-001 — Inventory Overview
- **Route:** `/erp/operations/inventory`
- **Purpose:** Stock/asset summary.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-STOCK-001 — Stock Items
- **Route:** `/erp/operations/inventory/items`
- **Purpose:** Manage catalogue and balances.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-PUR-001 — Purchase Requests
- **Route:** `/erp/operations/purchases`
- **Purpose:** Request, approve and receive purchases.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-ASSET-001 — Asset Register
- **Route:** `/erp/operations/assets`
- **Purpose:** Track assets and assignments.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-FAC-001 — Campus Facilities
- **Route:** `/erp/operations/facilities`
- **Purpose:** Manage facility records/status.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-MAINT-001 — Maintenance Requests
- **Route:** `/erp/operations/maintenance`
- **Purpose:** Report, assign and close work.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-VIS-001 — Reception/Visitor Management
- **Route:** `/erp/operations/visitors`
- **Purpose:** Register visitor, host, purpose and entry/exit.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### OPS-ALUM-001 — Alumni Directory
- **Route:** `/erp/alumni`
- **Purpose:** Manage alumni and engagement preferences.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### AI-TOOLS-001 — Optional Intelligence
- **Route:** `/erp/intelligence`
- **Purpose:** Optional permission-scoped assistance tools.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

## 3. Business and access rules
- Welfare/medical/counselling records require least privilege and audit.
- Do not expose sensitive details in general dashboard/search/notifications.
- Visitor records contain personal data; define retention.
- Inventory adjustments require traceability and approval as configured.
- AI is optional and must not make autonomous high-impact student/staff decisions.

## 4. API and data dependencies
Use exact operations from the approved API catalogue. Confirm method, path, request/response schema and error code before implementation. Never invent endpoint paths from this UI document. All reads/writes must be server-authorized and record-scoped.

## 5. Responsive acceptance
- Desktop, tablet and mobile layouts reviewed.
- Tables have a documented mobile strategy.
- Filters/actions remain reachable.
- No page-level horizontal overflow.
- Touch and keyboard interaction both work.

## 6. Open decisions
Confirm safeguarding escalation, medical/counselling confidentiality, retention, inventory accounting, visitor process and permitted AI use.

## 7. Review status
Draft for product owner, school representative, UX and engineering review.
