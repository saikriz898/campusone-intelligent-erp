# Public Website Responsive Specification
**Version:** 1.0 | **Status:** Draft

## Responsive ranges
320–374px small mobile; 375–767px mobile; 768–1023px tablet; 1024–1439px desktop; 1440px+ wide desktop. Final breakpoints follow component needs.

## Page behavior matrix
| Page | Desktop | Tablet | Mobile |
|---|---|---|---|
| Home | Large hero/video, multi-column sections | Reduced hero, 2-column cards | Stacked hero/poster, one-column sections |
| About | Image/text split | Flexible split or stack | Image then text |
| Vision/Mission | Side-by-side | Two columns if readable | Stacked panels |
| Leadership | 3–4 card grid | 2 columns | 1 column |
| Academics/Levels | Multi-column cards | 2 columns | Vertical cards/list |
| Curriculum | Tabs/sections/tables | Collapsible groups | Accordion groups |
| Admissions | Status banner and process | Stacked sections | Status first, details below |
| Admission Process | Horizontal stepper | Vertical stepper | Vertical stepper |
| Campus/Facilities | Image card grid | 2–3 columns | 1–2 columns |
| Hostel | Informational panels | Stacked panels | Single column; feature/status gate |
| Clubs/Sports | Card grid/gallery | 2 columns | 1 column |
| Gallery | Multi-column grid | 2–3 columns | 2 columns or single for large media |
| News | List with optional sidebar | Stacked | Single column |
| Contact | Details/map/form columns | Stacked or two columns | Details, map, form in sequence |
| Privacy/Terms | Bounded text width | Same | Full-width readable text |
| Accessibility/404 | Centered/content panel | Same | Compact stacked panel |

## Shared shell
Desktop full nav; tablet compact menu; mobile hamburger and accessible drawer with Escape, focus handling and active route. Footer columns collapse to stacked/accordion. Essential contact and legal links remain available.

## Forms
Mobile single column, visible labels, suitable keyboard types, inline errors and preserved values. Submit controls must remain reachable when the virtual keyboard opens.

## Images/video
Responsive sources, reserved aspect ratio, lazy loading below fold, approved crop. Mobile video uses poster and explicit play; never autoplay with sound. Captions/transcript required for meaningful speech.

## Test widths
320, 360, 390, 768, 1024, 1280, 1440px; 200% zoom; landscape; long text; missing images; slow network; keyboard-only; screen reader; reduced motion.

## Acceptance
No unintended page-level horizontal scroll; logical reading order; all controls usable by touch and keyboard; no critical content hidden; media controls accessible; contact/admission status remains clear.
