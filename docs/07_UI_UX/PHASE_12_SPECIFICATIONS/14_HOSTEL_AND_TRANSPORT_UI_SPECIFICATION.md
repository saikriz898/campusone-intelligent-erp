# Hostel and Transport UI Specification
**Version:** 1.0 | **Status:** Draft

## 1. Purpose
Define the screen-level interface and interaction requirements for hostel and transport ui specification. This document supplements the master UI/UX specification and must remain consistent with approved business rules, API contracts and RBAC policy.

## 2. Screen specifications
### HOS-DASH-001 — Hostel Overview
- **Route:** `/erp/hostel`
- **Purpose:** Facility occupancy and tasks; feature-gated.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-FAC-001 — Hostel Facilities
- **Route:** `/erp/hostel/facilities`
- **Purpose:** Manage approved buildings/facilities.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-ROOM-001 — Room Management
- **Route:** `/erp/hostel/rooms`
- **Purpose:** Manage room capacity and status.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-BED-001 — Bed Allocation
- **Route:** `/erp/hostel/allocations`
- **Purpose:** Allocate bed and prevent overlapping allocation.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-WARDEN-001 — Warden Management
- **Route:** `/erp/hostel/wardens`
- **Purpose:** Manage facility-scoped assignments.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-ATT-001 — Hostel Attendance
- **Route:** `/erp/hostel/attendance`
- **Purpose:** Record facility roll call.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-LEAVE-001 — Leave and Outpass
- **Route:** `/erp/hostel/leave`
- **Purpose:** Request/approve leave and check-out/check-in.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-VISITOR-001 — Hostel Visitor Log
- **Route:** `/erp/hostel/visitors`
- **Purpose:** Record approved visitors.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### HOS-COMPLAINT-001 — Hostel Complaints
- **Route:** `/erp/hostel/complaints`
- **Purpose:** Log and resolve complaints.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### TRN-DASH-001 — Transport Overview
- **Route:** `/erp/transport`
- **Purpose:** Routes, vehicles and allocation summary.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### TRN-ROUTE-001 — Routes and Stops
- **Route:** `/erp/transport/routes`
- **Purpose:** Configure routes and stops.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### TRN-VEHICLE-001 — Vehicles
- **Route:** `/erp/transport/vehicles`
- **Purpose:** Manage vehicle records/status.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### TRN-ALLOC-001 — Student Allocation
- **Route:** `/erp/transport/allocations`
- **Purpose:** Assign students to routes/stops.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### TRN-ATT-001 — Transport Attendance
- **Route:** `/erp/transport/attendance`
- **Purpose:** Record transport attendance/tracking if approved.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

## 3. Business and access rules
- Hostel currently unavailable; gate all hostel screens until school approval and operational readiness.
- Boys/girls facility data must be separately scoped.
- Prevent overlapping bed allocation.
- Leave follows approved guardian/pickup rules and records checkout/checkin.
- Visitor logs are restricted and retained per approved policy.
- Transport routes/fees must be approved.

## 4. API and data dependencies
Use exact operations from the approved API catalogue. Confirm method, path, request/response schema and error code before implementation. Never invent endpoint paths from this UI document. All reads/writes must be server-authorized and record-scoped.

## 5. Responsive acceptance
- Desktop, tablet and mobile layouts reviewed.
- Tables have a documented mobile strategy.
- Filters/actions remain reachable.
- No page-level horizontal overflow.
- Touch and keyboard interaction both work.

## 6. Open decisions
Confirm hostel activation, safeguarding, staffing, room capacity, curfew, visitor, emergency, fee and tracking policies.

## 7. Review status
Draft for product owner, school representative, UX and engineering review.
