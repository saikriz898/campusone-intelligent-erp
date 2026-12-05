# Fees and Accounts UI Specification
**Version:** 1.0 | **Status:** Draft

## 1. Purpose
Define the screen-level interface and interaction requirements for fees and accounts ui specification. This document supplements the master UI/UX specification and must remain consistent with approved business rules, API contracts and RBAC policy.

## 2. Screen specifications
### FEE-DASH-001 — Finance Overview
- **Route:** `/erp/finance`
- **Purpose:** Collections, receivables and reconciliation summary.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-STRUCT-001 — Fee Structures
- **Route:** `/erp/finance/fee-structures`
- **Purpose:** Configure fee heads and effective periods.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-PLAN-001 — Student Fee Plan
- **Route:** `/erp/finance/student-plans`
- **Purpose:** Assign approved plan.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-INVOICE-001 — Invoices
- **Route:** `/erp/finance/invoices`
- **Purpose:** List and inspect invoices.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-DETAIL-001 — Invoice Detail
- **Route:** `/erp/finance/invoices/{id}`
- **Purpose:** Line items, due dates and allocation status.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-PAY-001 — Record Payment
- **Route:** `/erp/finance/payments/new`
- **Purpose:** Record through approved payment method.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-RECEIPT-001 — Receipt Detail
- **Route:** `/erp/finance/receipts/{id}`
- **Purpose:** View/print confirmed receipt.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-ALLOC-001 — Payment Allocation
- **Route:** `/erp/finance/allocations`
- **Purpose:** Allocate payments to invoices.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-REFUND-001 — Refund Requests
- **Route:** `/erp/finance/refunds`
- **Purpose:** Request/review/approve refunds.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-RECON-001 — Reconciliation
- **Route:** `/erp/finance/reconciliation`
- **Purpose:** Reconcile provider/bank records.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

### FEE-REPORT-001 — Finance Reports
- **Route:** `/erp/finance/reports`
- **Purpose:** Permission-scoped reports.
- **Layout:** page title and context; primary action; search/filter area where applicable; main table/cards/form; contextual detail and action area.
- **Components:** semantic forms, responsive tables/cards, status labels, confirmation dialogs, pagination where needed.
- **Fields/actions:** define exact fields from approved SRS and database/API contracts; actions require matching permissions and server validation.
- **States:** loading skeleton; empty state with next step; no-results state; recoverable error/retry; success only after server confirmation; disabled/read-only state.
- **Responsive:** desktop full layout; tablet reduced columns/collapsible filters; mobile one-column forms and record cards or contained table scroll with detail page.
- **Accessibility:** visible labels, keyboard operation, focus management, status not color-only.
- **Acceptance:** correct role and record scope; validation works; no unintended page overflow; audit high-impact changes.

## 3. Business and access rules
- Use INR formatting and preserve exact amounts.
- Refundable caution deposits are liabilities, not revenue.
- Payment success requires trusted server/provider confirmation, not browser redirect alone.
- Separate payment, allocation, refund and reconciliation records.
- Use idempotency to prevent duplicate payment processing.
- Guardian sees only verified linked student accounts.

## 4. API and data dependencies
Use exact operations from the approved API catalogue. Confirm method, path, request/response schema and error code before implementation. Never invent endpoint paths from this UI document. All reads/writes must be server-authorized and record-scoped.

## 5. Responsive acceptance
- Desktop, tablet and mobile layouts reviewed.
- Tables have a documented mobile strategy.
- Filters/actions remain reachable.
- No page-level horizontal overflow.
- Touch and keyboard interaction both work.

## 6. Open decisions
Confirm approved fees/effective dates, taxes, payment gateway, installments, discounts, refunds and accounting treatment.

## 7. Review status
Draft for product owner, school representative, UX and engineering review.
