# Shared Components and Interaction Specification
**Version:** 1.0 | **Status:** Draft

## Component catalogue
| Component | Variants/behavior | Required states |
|---|---|---|
| Button | Primary, secondary, outline, ghost, destructive, link | Default, focus, disabled, loading |
| Input | Text, email, number, password, search, phone | Default, focus, error, disabled, read-only |
| Select/Combobox | Single/multi, searchable | Loading, empty, error, selected |
| Checkbox/Radio/Switch | Labeled and grouped | Checked, unchecked, disabled |
| Date/Time picker | Locale-aware, keyboard operable | Invalid, selected, disabled |
| Form field | Label, helper, required, error | All validation states |
| Card | Summary, action, content | Loading, empty, unavailable |
| Data table | Sort, filter, pagination, row actions | Loading, empty, error, no results |
| Status badge | Controlled text + semantic style | Approved vocabulary |
| Dialog | Confirmation/focused form | Focus, busy, close |
| Drawer | Navigation/filter/detail | Open/close, focus |
| Tabs/Accordion | Accessible selection | Active/expanded |
| Toast/Alert | Success/info/warning/error | Dismissible as appropriate |
| Breadcrumb | Hierarchy | Current page |
| File upload | Single/multiple, progress | Validation/upload/failure |
| Chart | Labeled + data alternative | Loading/empty/error |
| Empty state | Explanation + next step | No data/no results |
| Media player | Controls/captions/transcript | Loading/unavailable/playing |

## Buttons
Use action-oriented labels. One dominant primary action per context. Prevent duplicate submits. Destructive actions identify target record and require confirmation.

## Forms
Visible labels; required/optional indication; server-side validation; errors linked to fields; preserve values after recoverable failure; appropriate input types/autocomplete; warn about unsaved changes.

## Tables
Semantic markup; server-side pagination/filtering for large datasets; detail route for hidden mobile columns; contained horizontal scroll only when necessary; bulk actions require explicit selection scope and permission.

## Dialogs/drawers
Accessible name/description; focus enters and returns correctly; Escape behavior predictable; complex workflows use full page rather than cramped modal.

## Notifications
Show success only after server confirmation. Do not include sensitive student/medical/payroll/finance data in previews. Delivery failure must not undo committed transactions.

## Dates and money
Current baseline: Asia/Kolkata, DD-MM-YYYY, INR. Distinguish date-only values from timestamps; do not silently round financial values.

## Uploads
Server validates file type/size; extension alone is not trusted. Private documents use private storage and short-lived authorized download links.

## Accessibility
Keyboard operation, visible focus, sufficient contrast, accessible names, status not color-only, reduced motion, 200% zoom/reflow, screen-reader testing.

## Acceptance
Each component has applicable default/focus/disabled/loading/error/empty/success states, responsive behavior, semantic markup, keyboard support and tests.
