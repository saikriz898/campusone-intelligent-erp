# Library and Communication UI Specification
**Version:** 1.0 | **Status:** Draft

## 1. Purpose
Define the screen-level interface and interaction requirements for library and communication ui specification. This document supplements the master UI/UX specification and must remain consistent with approved business rules, API contracts and RBAC policy.

## 2. Screen specifications
### LIB-DASH-001 — Library Overview
- **Route:** `/erp/library`
- **Purpose:** Circulation and catalogue tasks.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### LIB-CAT-001 — Book Catalogue
- **Route:** `/erp/library/books`
- **Purpose:** Search/filter catalogue.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### LIB-BOOK-001 — Book Detail
- **Route:** `/erp/library/books/{id}`
- **Purpose:** Bibliographic details and copy availability.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### LIB-ISSUE-001 — Issue Book
- **Route:** `/erp/library/loans/new`
- **Purpose:** Issue to eligible borrower.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### LIB-RETURN-001 — Return Book
- **Route:** `/erp/library/loans/{id}/return`
- **Purpose:** Record return and condition.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### LIB-RESERVE-001 — Reservations
- **Route:** `/erp/library/reservations`
- **Purpose:** Manage holds.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### LIB-REPORT-001 — Library Reports
- **Route:** `/erp/library/reports`
- **Purpose:** Circulation/inventory reports.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### COM-DASH-001 — Communication Overview
- **Route:** `/erp/communication`
- **Purpose:** Message and announcement summary.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### COM-ANN-001 — Announcements
- **Route:** `/erp/communication/announcements`
- **Purpose:** Draft, review, publish and archive notices.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### COM-MSG-001 — Messages
- **Route:** `/erp/communication/messages`
- **Purpose:** Send scoped messages.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### COM-TPL-001 — Notification Templates
- **Route:** `/erp/communication/templates`
- **Purpose:** Manage approved templates.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### COM-LOG-001 — Delivery Logs
- **Route:** `/erp/communication/delivery-logs`
- **Purpose:** Inspect delivery state with restricted details.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

## 3. Business and access rules
- Library lending limits and overdue rules are configurable and need approval.
- Messages target authorized recipients only.
- Avoid sensitive details in notification previews.
- Delivery failure does not undo committed transactions; retry/outbox recommended.
- Published notices are auditable and have expiry/archive lifecycle.

## 4. API and data dependencies
Use exact operations from the approved API catalogue. Confirm method, path, request/response schema and error code before implementation. Never invent endpoint paths from this UI document. All reads/writes must be server-authorized and record-scoped.

## 5. Responsive acceptance
- Desktop, tablet and mobile layouts reviewed.
- Tables have a documented mobile strategy.
- Filters/actions remain reachable.
- No page-level horizontal overflow.
- Touch and keyboard interaction both work.

## 6. Open decisions
Confirm lending limits, fines, recipient groups, channels, templates, consent and retention.

## 7. Review status
Draft for product owner, school representative, UX and engineering review.
