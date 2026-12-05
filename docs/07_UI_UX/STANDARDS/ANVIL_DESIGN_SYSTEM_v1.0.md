# ANVIL International School ERP
# Design System v1.0

**Status:** Draft for review  
**Version:** 1.0  
**Scope:** Public school website and authenticated ERP  
**Product identity:** ANVIL International School Digital Platform and ERP

---

## 1. Purpose

This document defines the visual foundations and design language for ANVIL. It establishes shared brand tokens while allowing the public website and internal ERP to use different interaction patterns.

The design should communicate trust, academic quality, stability, clarity, and care. It must feel like a premium educational institution rather than a technology startup.

## 2. Design principles

1. **Institution-first:** School identity and information should be clear and credible.
2. **Clarity over decoration:** Visual hierarchy must help visitors, parents, students, and staff complete tasks.
3. **Consistency:** Shared tokens and component rules should behave consistently across the product.
4. **Accessible by default:** Contrast, keyboard use, readable type, and clear states are baseline requirements.
5. **Responsive:** Public pages and essential ERP workflows must work on desktop, tablet, and mobile.
6. **Data-aware:** Dense ERP information must remain scannable without hiding important context.
7. **Restrained visual language:** Avoid neon, glow effects, circuit motifs, and excessive gradients.

## 3. Brand foundation

### 3.1 Brand personality

- Trustworthy
- Traditional yet current
- Academic
- Welcoming
- Organized
- Professional

### 3.2 Logo and identity use

- Use the approved school crest/wordmark asset when available.
- Do not recreate or distort the official logo in CSS.
- Preserve aspect ratio and clear space.
- Use a text fallback only where the logo asset is unavailable.
- A traditional serif may be used selectively in the crest or wordmark; product UI remains sans-serif.
- Do not place the logo over visually noisy backgrounds.

**Open decision:** Final approved logo files, minimum clear space, and exact logo variants must be supplied by the school.

## 4. Color tokens

The following palette is the current project design baseline. It should be reviewed against the final logo and checked for WCAG contrast before production.

| Token | Hex | Intended use |
|---|---|---|
| `brand.navy` | `#142747` | Primary brand, primary buttons, headings, public hero |
| `brand.navyDeep` | `#0B1930` | ERP sidebar, dark navigation surfaces |
| `brand.burgundy` | `#8B3A45` | Accent, selected states, secondary emphasis |
| `brand.burgundySoft` | `#F5EDEF` | Soft accent backgrounds |
| `surface.ivory` | `#F9F5EF` | Page background and warm content surfaces |
| `surface.white` | `#FFFFFF` | Cards, forms, top bars |
| `text.primary` | `#142747` | Primary text |
| `text.secondary` | `#64748B` | Supporting text |
| `border.default` | `#E2E8F0` | Dividers, outlines, table borders |

### 4.1 Semantic color roles

Semantic colors are required for status and feedback. The exact shades below are proposed defaults and must be contrast-tested in their actual foreground/background combinations.

| Semantic token | Proposed use |
|---|---|
| `status.success` | Completed, approved, paid, active |
| `status.warning` | Pending, needs attention, nearing due date |
| `status.danger` | Rejected, overdue, failed, destructive action |
| `status.info` | Informational notices and neutral updates |
| `status.neutral` | Draft, inactive, not applicable |

Do not rely on color alone. Pair status colors with text, icons, or labels.

### 4.2 Color usage rules

- Navy is the main identity color.
- Burgundy is an accent, not a second dominant background.
- Ivory is a subtle warm canvas, not a replacement for white form surfaces.
- Use slate for secondary text only when contrast is sufficient.
- Use semantic colors only for meaning, not decoration.
- Do not use color as the only indicator of validation, selection, or status.

## 5. Typography

### 5.1 Typeface

- Primary UI typeface: **Inter**.
- Optional display typeface: a restrained traditional serif for approved brand/crest contexts only.
- Avoid using multiple typefaces throughout ERP screens.

### 5.2 Type scale

| Token | Suggested size | Weight | Typical use |
|---|---:|---:|---|
| `display` | 40–48 px | 600–700 | Public landing hero only |
| `h1` | 32 px | 600 | Page title |
| `h2` | 24 px | 600 | Major section |
| `h3` | 20 px | 600 | Card/section heading |
| `h4` | 16–18 px | 600 | Subsection |
| `body.large` | 16 px | 400 | Introductory content |
| `body` | 14–16 px | 400 | Main UI text |
| `body.small` | 13 px | 400 | Supporting text |
| `label` | 12–14 px | 500–600 | Form labels |
| `caption` | 12 px | 400 | Metadata and helper text |

Use relative units in implementation where practical. Do not reduce critical information below a comfortable readable size.

### 5.3 Typography rules

- Use sentence case for labels and headings.
- Avoid long passages in all caps.
- Use tabular numerals for aligned financial values where supported.
- Use clear line-height: generally 1.4–1.6 for body text.
- Keep line length comfortable for reading.

## 6. Layout and spacing

Use a consistent spacing scale:

`4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 80`

- Prefer 8 px rhythm for major layout spacing.
- Use consistent page gutters at each breakpoint.
- Keep form fields aligned and grouped by task.
- Avoid unnecessarily dense dashboards.
- Use a clear grid and predictable alignment.

### 6.1 Shape and elevation

Proposed defaults:
- Small control radius: 6–8 px.
- Card radius: 10–12 px.
- Modal radius: 12–16 px.
- Borders: subtle, normally `#E2E8F0`.
- Shadows: soft and limited to elevation changes such as menus, dialogs, and floating panels.

Avoid heavy glassmorphism, strong blur, glowing borders, and layered shadows.

## 7. Public website visual direction

The public website serves prospective families and the wider community.

- White header with clear navigation.
- Navy hero area with strong school identity.
- Burgundy primary call to action.
- Ivory section backgrounds to create rhythm.
- Large, authentic campus and activity photography.
- Clear admissions status and contact information.
- Strong mobile navigation and readable content widths.

Do not publish unverified claims, fabricated testimonials, unapproved staff biographies, or unverified affiliation details.

## 8. ERP visual direction

The ERP serves staff, administrators, parents, and students.

- Deep navy sidebar for primary navigation.
- White top bar for page context, notifications, and account controls.
- Ivory main workspace background.
- White cards and form surfaces.
- Restrained burgundy for active navigation or important secondary emphasis.
- Consistent page title, breadcrumb, action area, and content region.
- Tables should prioritize legibility and usable row actions.

The ERP must not imitate the public website's marketing layout. It is an operational application.

## 9. Iconography and imagery

- Use one consistent icon family throughout the product.
- Icons must have accessible labels when they convey meaning.
- Decorative imagery must not interfere with text contrast.
- Use authentic school-approved photography only.
- Do not use generated imagery to imply real facilities, staff, students, or accreditation.
- Obtain appropriate consent and rights before publishing identifiable student imagery.

## 10. Motion

- Motion should clarify state changes and navigation.
- Use short, restrained transitions.
- Respect `prefers-reduced-motion`.
- Avoid autoplay motion that distracts from school information or ERP tasks.
- Never use animation as the only way to communicate an important state.

## 11. Design token implementation

Maintain tokens centrally rather than repeating raw values across components. Suggested token groups:

- Color
- Typography
- Spacing
- Radius
- Border
- Shadow
- Breakpoints
- Motion
- Z-index

The exact token file format and naming convention should be confirmed during frontend foundation setup. Tailwind CSS v4 is the current proposed styling baseline in the Technical Design Document.

## 12. Design quality checklist

- [ ] Brand palette matches approved school identity.
- [ ] Logo asset is official and used without distortion.
- [ ] Text and interactive controls meet contrast requirements.
- [ ] Public and ERP experiences have distinct information architecture.
- [ ] Typography hierarchy is consistent.
- [ ] Spacing and component radii are consistent.
- [ ] Status is never communicated by color alone.
- [ ] Responsive behavior is defined.
- [ ] Reduced-motion preference is respected.
- [ ] All public claims and imagery are approved.

## 13. Open decisions

1. Final official logo and approved variants.
2. Final semantic status color values after contrast testing.
3. Final display typeface, if any.
4. Approved photography and image-use permissions.
5. Exact breakpoint and token implementation values.
6. Whether the school requires a formal brand guideline document.

## 14. Approval

| Reviewer | Decision | Date | Notes |
|---|---|---|---|
| School representative | Pending | — | |
| Product owner | Pending | — | |
| UI/UX reviewer | Pending | — | |
