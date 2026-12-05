# Authentication Responsive Specification
**Version:** 1.0 | **Status:** Draft

| Viewport | Login layout |
|---|---|
| 320–374px | Full-page single column, compact branding |
| 375–767px | Full-page layout with comfortable spacing |
| 768–1023px | Centered card; optional brand panel |
| 1024px+ | Centered card or two-panel branded layout |

Mobile must scroll when keyboard opens; no fixed-height clipping. Submit remains reachable. Password toggle has accessible name. Workspace cards stack on mobile, use two columns only where readable. Reset and verification use full pages rather than cramped dialogs.

Test 320/360/390px, landscape, virtual keyboard, 200% zoom, autofill, password manager, slow network, expired token, keyboard-only and screen reader.

Acceptance: no clipped fields/actions; visible focus; errors announced; no horizontal overflow; recoverable errors preserve input.
