# ANVIL International School ERP
# Accessibility Standards v1.0

**Status:** Draft for review  
**Version:** 1.0  
**Target:** WCAG 2.2 Level AA as the proposed product target

---

## 1. Purpose

Accessibility is required for families, students, teachers, administrators, and staff with different abilities, devices, and assistive technologies. This document defines practical design and testing standards.

The WCAG 2.2 AA target is a project recommendation and must be validated against applicable legal and institutional obligations.

## 2. Core requirements

- Use semantic HTML and meaningful document structure.
- Ensure all functionality is keyboard operable.
- Provide visible keyboard focus.
- Maintain sufficient text and non-text contrast.
- Associate form labels, instructions, and errors programmatically.
- Provide text alternatives for meaningful images.
- Do not rely on color, sound, or motion alone.
- Support zoom and reflow.
- Respect reduced-motion preferences.
- Use clear, predictable navigation and language.

## 3. Perceivable content

### 3.1 Text and contrast

- Normal text should meet a contrast ratio of at least 4.5:1.
- Large text should meet at least 3:1.
- Essential UI component boundaries and graphical information should meet applicable non-text contrast requirements.
- Validate actual token pairings; do not assume the brand palette automatically passes.
- Avoid placing important text over complex photography.

### 3.2 Images and media

- Provide meaningful alternative text for informative images.
- Use empty alternative text for purely decorative images.
- Provide captions or transcripts for relevant prerecorded audio/video.
- Do not use images of text when actual text can be used.
- Do not publish identifiable student imagery without required authorization and consent.

### 3.3 Color and status

- Never use color as the only way to communicate status, error, selection, or required fields.
- Pair color with text, iconography, patterns, or another clear cue.
- Ensure charts use distinguishable labels and provide a textual summary or data table.

## 4. Operable interface

### 4.1 Keyboard

- All interactive controls must be reachable and operable by keyboard.
- Focus order must follow the visual and logical reading order.
- Focus must be visible and not obscured by sticky headers, drawers, or dialogs.
- Avoid keyboard traps.
- Provide skip links for repeated navigation regions.
- Custom widgets must implement expected keyboard interaction patterns.

### 4.2 Pointer and touch

- Ensure interactive targets are sufficiently large and spaced.
- Do not require complex dragging when a simple alternative is possible.
- Do not rely on hover-only menus or tooltips.
- Ensure touch actions do not conflict with browser zoom or assistive technology gestures.

### 4.3 Motion and timing

- Respect `prefers-reduced-motion`.
- Avoid flashing content.
- Avoid unnecessary auto-advancing carousels.
- Give users adequate time to complete tasks.
- Warn before session expiry when feasible and allow safe extension where policy permits.
- Do not use animation as the only indication that a workflow completed.

## 5. Understandable interface

- Use clear, consistent labels and instructions.
- Keep navigation placement and terminology consistent.
- Identify errors in text and explain how to correct them.
- Do not clear a form after a correctable validation error.
- Use plain language for parent/student-facing workflows.
- Explain unfamiliar school or financial terms.
- Confirm high-impact actions such as payment, withdrawal, result publication, and account revocation.

## 6. Robust implementation

- Prefer native HTML controls.
- Use ARIA only when native semantics are insufficient.
- Ensure accessible names, roles, values, and states are exposed.
- Ensure dynamic updates are announced appropriately without excessive announcements.
- Test with current supported browsers and assistive technologies.
- Avoid custom controls that cannot be operated with screen readers and keyboard.

## 7. Forms and validation

- Every input has a programmatic label.
- Required state is communicated in text and programmatically.
- Instructions appear before the user needs them.
- Errors identify the field and explain the issue.
- Error summary links to invalid fields for long forms.
- Focus management moves appropriately after failed submission.
- Date, phone, and currency fields explain accepted formats.
- CAPTCHA or bot protection must provide an accessible alternative.

## 8. Tables, charts, and reports

- Use real table semantics for tabular data.
- Provide captions or accessible names for complex tables.
- Associate headers with data cells.
- Ensure sorting controls announce sort state.
- Provide chart descriptions and a data table or equivalent where information is important.
- Ensure reports remain understandable when color is unavailable.
- Preserve accessible reading order on mobile transformations.

## 9. Dialogs and dynamic content

- Dialogs have an accessible name.
- Focus enters the dialog and remains managed while modal.
- Escape behavior is predictable.
- Focus returns to the invoking control after close.
- Background content is not accidentally interactive while a modal dialog is open.
- Announce important asynchronous status updates to assistive technology.
- Avoid announcing every minor dashboard refresh.

## 10. Authentication and security usability

- Authentication controls must be keyboard accessible.
- Password requirements and errors must be explained clearly.
- Avoid memory or cognitive tests as the only authentication method.
- Password managers and paste should not be unnecessarily blocked.
- Session timeout warnings should be accessible.
- Security controls must not expose private student or staff data through announcements or notifications.

## 11. Role-specific accessibility

- Parent and student experiences should use plain language and clear next steps.
- Staff workflows should remain usable with keyboard-only operation.
- Sensitive workflows must preserve privacy while remaining accessible.
- Accessibility must not be bypassed by role-specific dashboards or custom widgets.

## 12. Testing approach

Use a combination of:
1. Automated checks (for example, axe-based scans).
2. Keyboard-only manual testing.
3. Screen-reader testing with supported combinations.
4. Zoom/reflow checks.
5. Contrast analysis.
6. Real user testing where feasible, including people with disabilities.

Automated tools do not prove accessibility. Manual testing is required.

### 12.1 Minimum test checklist

- [ ] Entire workflow completed using keyboard only.
- [ ] Focus visible and not obscured.
- [ ] Heading hierarchy and landmarks make sense.
- [ ] Screen reader announces labels, errors, and dynamic states.
- [ ] Text contrast meets target.
- [ ] Non-text contrast checked.
- [ ] Images have appropriate alternatives.
- [ ] Forms preserve values and explain errors.
- [ ] Dialogs manage focus correctly.
- [ ] Page reflows at 200% zoom.
- [ ] Reduced motion is respected.
- [ ] Tables and charts have accessible alternatives.

## 13. Definition of done

A screen or component is not considered complete until:
- Its accessibility requirements are documented.
- Automated accessibility checks have been run.
- Keyboard operation has been manually tested.
- Relevant screen-reader checks have been completed.
- Known issues are recorded and prioritized.
- Critical accessibility blockers are resolved before release.

## 14. Open decisions

1. Supported browser and assistive-technology matrix.
2. Accessibility test ownership and release sign-off.
3. Whether an external accessibility audit is required.
4. Applicable local legal and institutional accessibility obligations.
5. Final contrast-approved color token combinations.

## 15. Approval

| Reviewer | Decision | Date | Notes |
|---|---|---|---|
| Product owner | Pending | — | |
| UI/UX reviewer | Pending | — | |
| Accessibility reviewer | Pending | — | |
