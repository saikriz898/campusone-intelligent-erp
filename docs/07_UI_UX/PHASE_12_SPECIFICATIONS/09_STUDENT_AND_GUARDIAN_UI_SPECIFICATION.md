# Student and Guardian UI Specification
**Version:** 1.0 | **Status:** Draft

## 1. Purpose
Define the screen-level interface and interaction requirements for student and guardian ui specification. This document supplements the master UI/UX specification and must remain consistent with approved business rules, API contracts and RBAC policy.

## 2. Screen specifications
### STU-DASH-001 — Student Overview
- **Route:** `/erp/students`
- **Purpose:** Scoped student metrics and pending lifecycle tasks.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### STU-DIR-001 — Student Directory
- **Route:** `/erp/students`
- **Purpose:** Search and filter authorized student records.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### STU-CREATE-001 — Add Student
- **Route:** `/erp/students/new`
- **Purpose:** Create student through approved enrollment workflow.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### STU-PROFILE-001 — Student Profile
- **Route:** `/erp/students/{studentId}`
- **Purpose:** Overview, personal, guardian, academic, attendance, exams, fees, documents and history.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### STU-ENROLL-001 — Enrollment
- **Route:** `/erp/students/enrollment`
- **Purpose:** Enroll admitted student into year, grade and section.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### STU-PROMOTE-001 — Promotion
- **Route:** `/erp/students/promotion`
- **Purpose:** Review and approve promotion.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### STU-TRANSFER-001 — Transfer/Withdrawal
- **Route:** `/erp/students/transfers`
- **Purpose:** Record transfer/withdrawal with reason and approval.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### GUA-DIR-001 — Guardian Directory
- **Route:** `/erp/guardians`
- **Purpose:** Search guardians in authorized scope.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### GUA-PROFILE-001 — Guardian Profile
- **Route:** `/erp/guardians/{guardianId}`
- **Purpose:** Relationships, consent and communication preferences.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### GUA-VERIFY-001 — Guardian Verification
- **Route:** `/erp/guardians/verification`
- **Purpose:** Review evidence and approve/reject relationship access.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### GUA-PICKUP-001 — Pickup Authorizations
- **Route:** `/erp/guardians/pickup-authorizations`
- **Purpose:** Manage authorized pickup contacts and validity.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

## 3. Business and access rules
- Support many-to-many guardian/student relationships.
- Parent access requires school-verified relationship, not surname/address/phone match.
- Record relationship type, legal authority, consent, evidence, validity and revocation.
- Student access varies by configured age/stage policy; no admin privilege by default.
- Medical/welfare details require separate permission.

## 4. API and data dependencies
Use exact operations from the approved API catalogue. Confirm method, path, request/response schema and error code before implementation. Never invent endpoint paths from this UI document. All reads/writes must be server-authorized and record-scoped.

## 5. Responsive acceptance
- Desktop, tablet and mobile layouts reviewed.
- Tables have a documented mobile strategy.
- Filters/actions remain reachable.
- No page-level horizontal overflow.
- Touch and keyboard interaction both work.

## 6. Open decisions
Confirm student identifiers, guardian evidence, custody disputes, age-stage policy and transfer process.

## 7. Review status
Draft for product owner, school representative, UX and engineering review.
