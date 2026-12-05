# ANVIL International School ERP
# UI Component Standards v1.0

**Status:** Draft for review  
**Version:** 1.0  
**Depends on:** Design System v1.0

---

## 1. Purpose

This document defines reusable component behavior and presentation standards for the public website and ERP. It is a component contract, not a page-by-page screen specification.

## 2. Component design rules

- Components must have a clear single responsibility.
- Prefer shared components for repeated patterns.
- Keep business rules out of purely presentational components.
- Provide loading, empty, error, disabled, and success states where relevant.
- Make interactive elements keyboard accessible.
- Use semantic HTML before custom ARIA behavior.
- Do not communicate status using color alone.
- Components must support responsive layouts and long real-world content.

## 3. Buttons

### 3.1 Variants

| Variant | Purpose |
|---|---|
| Primary | Main action on a page or form |
| Secondary | Supporting action |
| Outline | Lower-emphasis action |
| Ghost | Low-emphasis navigation or contextual action |
| Destructive | Delete, revoke, cancel, or other destructive action |
| Link | Navigation to another location |

### 3.2 Behavior

- A page should normally have one visually dominant primary action.
- Button text should describe the outcome: “Save changes”, “Approve admission”.
- Show a busy state during submission and prevent accidental duplicate submission.
- Disabled controls must look disabled and expose their disabled state to assistive technology.
- Destructive actions require clear wording; high-impact actions should use a confirmation dialog.
- Do not use icon-only buttons without an accessible name and tooltip where appropriate.

## 4. Form components

### 4.1 Standard field structure

Each field should support:
1. Visible label.
2. Input/control.
3. Optional helper text.
4. Required/optional indication.
5. Inline validation message.
6. Disabled/read-only state where applicable.

### 4.2 Rules

- Labels must remain visible; do not rely only on placeholders.
- Mark required fields clearly and explain optional fields when useful.
- Validate on the server even if client validation exists.
- Preserve entered values when validation fails.
- Associate errors with their fields.
- Use appropriate input types and autocomplete attributes.
- Avoid asking for information the school already has.
- Group long forms into logical sections or steps.
- Warn before navigating away from unsaved changes when data loss is possible.

### 4.3 Sensitive fields

For identity, medical, welfare, payroll, and guardian data:
- Request only necessary data.
- Explain purpose where appropriate.
- Mask or restrict sensitive values in summaries.
- Avoid exposing sensitive data in URLs, logs, analytics, or notifications.

## 5. Tables and data grids

Use tables for structured records where users need scanning, sorting, filtering, or comparison.

Required capabilities as appropriate:
- Clear column headings.
- Sort indicators and keyboard-accessible sorting.
- Search and filters.
- Pagination or a documented alternative.
- Row-level actions with accessible names.
- Bulk actions only when permissions and selection scope are clear.
- Loading, empty, error, and no-results states.
- Responsive strategy for narrow screens.
- Clear date, currency, and status formatting.

Rules:
- Do not hide critical fields without a way to inspect them.
- Do not make the entire row clickable if it conflicts with nested controls.
- Keep destructive actions separated from routine actions.
- Server-side pagination/filtering should be used for large datasets.
- Explain the active filters and provide a clear reset action.
- Respect record-level authorization in every query and mutation; hiding a column or button is not security.

## 6. Cards and dashboard widgets

- Use cards to group related information, not as decoration.
- Each dashboard widget should have a clear title and meaningful time/context label.
- Avoid mixing incompatible units or time periods.
- Provide a path to the underlying records when the user has permission.
- Show “No data available” rather than inventing zero values.
- Distinguish a true zero from missing or unavailable data.
- Avoid exposing sensitive student or staff details on shared screens.

## 7. Navigation

### 7.1 Public website

- Use clear top-level navigation.
- Keep admissions status visible when relevant.
- Use a mobile navigation pattern with keyboard and screen-reader support.
- Do not show ERP-only navigation publicly.

### 7.2 ERP

- Use role-aware navigation, but enforce authorization on the server.
- Maintain a clear active navigation state.
- Support nested navigation without excessive depth.
- Keep page title and primary actions easy to find.
- Provide breadcrumbs for deep workflows where useful.
- Do not expose modules to a role merely because the UI hides or shows a link.

## 8. Dialogs, drawers, and confirmation

Use a dialog for focused decisions that require the user to remain in context. Use a drawer for contextual detail or short workflows where the underlying page remains useful.

Requirements:
- Accessible name and description.
- Focus moves into the dialog when opened.
- Focus remains contained while modal.
- Escape closes only when safe and expected.
- Focus returns to the triggering control.
- Destructive confirmation identifies the affected record/action.
- Long, complex forms should normally use a full page rather than a cramped modal.

## 9. Notifications and feedback

Use:
- Inline field errors for validation.
- Page-level alerts for important context.
- Toasts for brief non-blocking confirmations.
- Persistent notification center for items requiring later action.

Rules:
- Messages should say what happened and what the user can do next.
- Do not show success before the server confirms success.
- Do not expose private record details in push/email/SMS previews.
- Notification failure must not silently undo an already committed business transaction.
- Important workflow actions must be recorded in the audit trail.

## 10. Status badges

Status badges should:
- Use a consistent label and semantic style.
- Include text, not color alone.
- Use a controlled status vocabulary.
- Avoid presenting internal codes to end users unless necessary.
- Be consistent across lists, detail pages, and reports.

## 11. Date, time, currency, and numbers

- Use the institution's configured timezone: `Asia/Kolkata` in the current source baseline.
- Use the configured date format: `DD-MM-YYYY` in the current source baseline.
- Use INR formatting for school financial values.
- Clearly distinguish date-only values from timestamps.
- Display financial values with consistent decimal precision.
- Do not silently round balances or payment allocations.
- Confirm timezone and locale behavior for imports and exports.

## 12. File upload components

- State allowed file types and maximum size.
- Validate file type and size on the server.
- Show upload progress and failure recovery.
- Do not trust file extensions alone.
- Store private student, guardian, HR, medical, and finance documents in private storage.
- Use short-lived authorized access for private downloads.
- Scan uploaded files where supported by the selected infrastructure.
- Do not expose raw storage paths or public links for private files.

## 13. Charts and reports

- Use chart types appropriate to the question.
- Provide a text/table alternative for important data.
- Label axes, units, periods, and data sources.
- Do not use 3D charts or misleading truncated axes.
- Provide empty and loading states.
- Apply the same permission scope to chart aggregates as to underlying records.
- Mark estimated or incomplete data clearly.

## 14. Component state contract

Interactive components should define applicable states:

| State | Expected behavior |
|---|---|
| Default | Normal interaction |
| Hover | Pointer feedback; not sole cue |
| Focus | Clearly visible keyboard focus |
| Active/selected | Clear current selection |
| Disabled | Unavailable and non-interactive |
| Loading | Progress is communicated |
| Error | Actionable error is shown |
| Success | Confirmed completion is shown |
| Empty | Explains absence and next step |
| Read-only | Value is visible but cannot be edited |

## 15. Component acceptance checklist

- [ ] Semantic HTML used where possible.
- [ ] Keyboard operation supported.
- [ ] Visible focus state present.
- [ ] Accessible name and label provided.
- [ ] Validation and error states defined.
- [ ] Loading and empty states defined.
- [ ] Responsive behavior tested.
- [ ] Sensitive data handled safely.
- [ ] Authorization enforced independently of UI.
- [ ] Duplicate submissions prevented where relevant.

## 16. Open decisions

1. Final component library and exact versions.
2. Table/grid implementation choice.
3. Toast and dialog implementation choice.
4. File upload limits and malware scanning service.
5. Charting library, if needed.
6. Standardized status vocabulary for each business module.

## 17. Approval

| Reviewer | Decision | Date | Notes |
|---|---|---|---|
| Product owner | Pending | — | |
| UI/UX reviewer | Pending | — | |
| Accessibility reviewer | Pending | — | |
