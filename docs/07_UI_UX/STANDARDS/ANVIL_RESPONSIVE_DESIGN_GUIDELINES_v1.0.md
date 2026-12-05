# ANVIL International School ERP
# Responsive Design Guidelines v1.0

**Status:** Draft for review  
**Version:** 1.0

---

## 1. Purpose

Define how ANVIL's public website and ERP adapt across desktop, tablet, and mobile. Responsive behavior must preserve task completion, data clarity, and accessibility rather than simply shrink desktop layouts.

## 2. Responsive principles

- Design from content and task needs, not device names alone.
- Keep essential actions available at every supported width.
- Avoid horizontal page overflow.
- Allow intentional horizontal scrolling only for dense data regions when a better mobile presentation is not practical.
- Prioritize the most important content on narrow screens.
- Preserve context when navigation collapses.
- Test real content, long names, large numbers, and translated/expanded text.

## 3. Proposed viewport ranges

These are planning ranges, not immutable device categories. Final breakpoints should be validated during implementation.

| Range | Width | Typical layout |
|---|---:|---|
| Small mobile | 320–374 px | Single column, compact navigation |
| Mobile | 375–767 px | Single column, stacked content |
| Tablet | 768–1023 px | Flexible two-column layouts |
| Desktop | 1024–1439 px | Full navigation and workspace |
| Wide desktop | 1440 px and above | Bounded content width and expanded workspace |

Use CSS breakpoints based on where the layout needs to change. Do not assume every device fits a named category.

## 4. Public website behavior

### 4.1 Header and navigation

- Desktop: full navigation with clear primary action.
- Mobile: compact header and accessible menu/drawer.
- Keep logo readable without consuming excessive vertical space.
- Menu must support keyboard navigation and close behavior.

### 4.2 Hero and content sections

- Desktop: balanced text and image composition.
- Mobile: stack content in a logical reading order.
- Keep headline and main call to action visible without excessive scrolling.
- Avoid text over busy images unless contrast is guaranteed.
- Images must crop responsively without hiding essential subjects.

### 4.3 Public forms

- Use a single-column form on narrow screens.
- Inputs should use suitable mobile keyboard types.
- Keep labels visible.
- Break long forms into sections when appropriate.
- Preserve entered values after validation errors.
- Do not enable admissions submission while the configured admission status is CLOSED.

## 5. ERP application shell

### 5.1 Desktop

- Persistent sidebar navigation.
- Top bar for page context, alerts, and account controls.
- Main content area with a predictable maximum width where appropriate.
- Dashboard cards arranged by priority.

### 5.2 Tablet

- Sidebar may collapse to icon-plus-label or drawer form depending on available width.
- Preserve page title and primary action.
- Use flexible card grids.
- Keep key filters accessible.

### 5.3 Mobile

- Use a compact navigation drawer or another tested navigation pattern.
- Avoid a permanently expanded desktop sidebar.
- Keep the most important page action reachable.
- Stack dashboard cards and form groups.
- Use full-width controls where that improves touch usability.
- Avoid fixed bottom bars that cover content or keyboard input.
- Dialogs with complex forms should become full-screen or full-page workflows where necessary.

## 6. Tables on mobile

Dense ERP tables require an explicit strategy. Choose per screen:

1. **Priority columns:** show essential columns and provide a detail view for the rest.
2. **Record cards:** transform each row into a labeled card.
3. **Contained horizontal scroll:** use only when column comparison is essential; make the scroll region obvious and keyboard accessible.
4. **Responsive detail panel:** show summary first and reveal additional fields on demand.

Do not globally hide columns without documenting where the user can find the omitted information. Do not allow the entire page to scroll horizontally because of a table.

## 7. Forms and data entry

- One-column forms are preferred on narrow screens.
- Use two columns on wider screens only when fields are logically related.
- Place field errors near their inputs.
- Keep action buttons visible without covering content.
- Use appropriate input types and autocomplete.
- Prevent mobile keyboard overlays from hiding the active field or submit action.
- Confirm before discarding unsaved work.

## 8. Dashboards and analytics

- Prioritize critical tasks over decorative metrics.
- Stack cards in a meaningful order on mobile.
- Keep chart labels legible; use a table or summary when a chart becomes unreadable.
- Avoid squeezing multiple charts into narrow columns.
- Respect user permissions in both summary and drill-down views.

## 9. Touch and interaction

- Provide comfortable touch targets; aim for at least 44 × 44 CSS pixels where practical.
- Do not rely on hover for essential information.
- Provide visible pressed/focus feedback.
- Keep destructive actions away from frequently tapped controls.
- Support keyboard and assistive technology in addition to touch.

## 10. Responsive images and media

- Use responsive image sizing and appropriate crop positions.
- Avoid downloading oversized assets on mobile.
- Provide useful alternative text for informative images.
- Use empty or placeholder states when an image is unavailable.
- Do not use stock/generated images to misrepresent actual school facilities or people.

## 11. Responsive testing matrix

Test at minimum:

| Test width | Primary purpose |
|---:|---|
| 320 px | Very narrow mobile layout |
| 360 px | Common compact Android layout |
| 390 px | Common modern mobile layout |
| 768 px | Tablet portrait boundary |
| 1024 px | Small laptop/tablet landscape |
| 1280 px | Standard desktop |
| 1440 px | Wide desktop |

Also test:
- Browser zoom at 200%.
- Long names and long email addresses.
- Large financial values.
- Empty and error states.
- Keyboard-only navigation.
- Mobile virtual keyboard.
- Landscape orientation.
- Slow network and image loading.
- Reduced-motion preference.

## 12. Responsive acceptance checklist

- [ ] No unintended horizontal page overflow.
- [ ] Primary tasks can be completed on mobile.
- [ ] Navigation is usable by keyboard and touch.
- [ ] Tables have a documented narrow-screen strategy.
- [ ] Forms remain usable with virtual keyboard open.
- [ ] Dialogs fit the viewport and manage focus.
- [ ] Text remains readable at 200% zoom.
- [ ] Important actions are not hidden below overlays.
- [ ] Images crop and load appropriately.
- [ ] Public site and ERP have separately tested responsive behavior.

## 13. Open decisions

1. Final CSS breakpoint values.
2. ERP mobile navigation pattern.
3. Which tables become cards versus horizontal-scroll regions.
4. Whether selected staff workflows require a dedicated mobile-first view.
5. Browser/device support policy.

## 14. Approval

| Reviewer | Decision | Date | Notes |
|---|---|---|---|
| Product owner | Pending | — | |
| UI/UX reviewer | Pending | — | |
| QA reviewer | Pending | — | |
