# CampusOne — ANVIL International School
# Public Website UI/UX Floorplan

**Document ID:** C1-ANVIL-PUBLIC-FLOORPLAN-001  
**Version:** 1.0  
**Date:** 05 December 2026  
**Status:** Design planning reference — pending stakeholder review  
**Product:** CampusOne — Intelligent School ERP  
**Demonstration institution:** ANVIL International School

---

## 1. Purpose

This document defines the public-facing website structure for ANVIL International School. It is a page-by-page UI/UX floorplan intended to guide:

- Sitemap and navigation design.
- Page composition from navbar to footer.
- Content hierarchy and section ordering.
- Image placement and visual treatment.
- Desktop, tablet and mobile behaviour.
- Interactions, form states and accessibility.
- High-fidelity screen creation in Google Stitch.
- Later implementation by the frontend team.

This is a design reference, not a claim that all school information, facilities, policies or contact details have been verified.

## 2. Source and scope rules

### 2.1 Source-defined public pages

The PRD identifies these public website pages:

1. Home
2. About Us
3. Academics
4. Admissions
5. Hostel
6. Campus & Facilities
7. Clubs & Activities
8. Gallery
9. News & Events
10. Leadership
11. Contact Us
12. Login

The Hostel page must remain hidden or show only an approved informational state until hostel availability is verified.

### 2.2 Supporting pages and components proposed by this floorplan

The following are supporting UX routes or components, not additional source-defined top-level pages:

- News/Event detail page.
- Gallery album/lightbox view.
- Facility detail view, if the content volume justifies it.
- Club detail view, if the content volume justifies it.
- Privacy Policy.
- Terms.
- Accessibility information.
- Not Found (404) and general error states.
- Shared FAQs, enquiry confirmation and form feedback states.

These may be implemented as CMS-driven pages, modal/drawer states or dedicated routes after approval.

### 2.3 Non-negotiable content safeguards

- Treat all supplied institutional details as demo/configuration data until verified.
- Do not invent school achievements, rankings, awards, testimonials, affiliations, approvals, facilities, fee amounts, contact details, staff biographies or operational claims.
- Do not claim verified CBSE affiliation/recognition unless the school supplies and approves the evidence.
- Use only approved school photographs and approved image assets.
- Obtain appropriate consent and follow the school's safeguarding policy before publishing identifiable student photographs.
- Never expose private ERP records, student records, guardian details, staff-private information or internal operational data through public pages or public APIs.
- Do not show a public student directory.
- Public website forms must use accessible labels, validation, consent notices and spam protection.
- Content publication must follow draft → review → approval → publish, with unpublish and revision history supported by the CMS.

## 3. Global information architecture

### 3.1 Primary navigation

```text
ANVIL LOGO
│
├── Home
├── About Us
├── Academics
├── Admissions
├── Campus & Facilities
├── More ▾
│   ├── Clubs & Activities
│   ├── Gallery
│   ├── News & Events
│   └── Leadership
├── Contact Us
└── Login
```

**Conditional item:** Hostel is not displayed in the active navigation until availability and public content are approved. If management later approves the page, add it under "More" or as a primary navigation item based on the final information architecture.

### 3.2 Header / navbar floorplan

**Desktop**
- White header with a subtle bottom border or restrained shadow.
- Official school logo on the left. Use the supplied logo asset unchanged; do not redraw, recolour, crop or distort it.
- School name beside or below the logo only if the approved lockup requires it.
- Primary navigation aligned to the right.
- Active page indicated by a restrained burgundy underline or text treatment.
- Login presented as a clear but visually secondary action.
- Sticky behaviour may be used after validating that it does not obscure page content.
- Dropdown menus must support keyboard focus, hover and click.

**Mobile**
- Logo/wordmark at left.
- Accessible menu button at right with visible open/close state.
- Navigation opens as a full-height drawer or clear dropdown panel.
- Keep Login visible and easy to reach.
- Prevent background scrolling while the drawer is open.
- Close the menu after navigation and support Escape key.

**Header interaction states**
- Default.
- Scrolled/sticky.
- Dropdown open.
- Mobile menu open.
- Keyboard focused.
- Active route.

### 3.3 Global footer floorplan

Use a deep navy footer with white text and restrained burgundy accents.

```text
┌──────────────────────────────────────────────────────────────────┐
│ School identity                 Quick Links       Explore        │
│ Official logo                   Home               Academics      │
│ School name                     About Us           Admissions     │
│ Approved tagline                Campus             Clubs          │
│ Short approved description      Contact            Gallery        │
│                                                                  │
│ Contact information             Important Links                   │
│ Approved address                Privacy Policy                    │
│ Approved phone                  Terms                             │
│ Approved email                  Accessibility                     │
│ Approved office hours            Login                             │
│                                                                  │
│ Approved social links (if any)                                    │
├──────────────────────────────────────────────────────────────────┤
│ Copyright year · ANVIL International School · Legal links        │
└──────────────────────────────────────────────────────────────────┘
```

Footer rules:
- Include only verified contact details.
- Include social links only when official accounts are confirmed.
- Do not show empty social icons or placeholder links.
- Legal and accessibility routes must contain approved content before publication.
- On mobile, stack footer groups vertically with clear headings and spacing.

## 4. Visual design foundation

### 4.1 Brand direction

The public website should feel like a premium, established educational institution: confident, welcoming, calm, trustworthy and student-centred. Avoid a generic technology-startup aesthetic.

| Token | Value | Intended use |
|---|---|---|
| Primary Navy | `#142747` | Main headings, navigation, primary actions |
| Deep Navy | `#0B1930` | Hero/footer backgrounds |
| Burgundy | `#8B3A45` | Active states, selected accents, secondary emphasis |
| Soft Burgundy | `#F5EDEF` | Soft accent surfaces |
| Ivory | `#F9F5EF` | Warm section backgrounds |
| White | `#FFFFFF` | Header, cards and clean surfaces |
| Slate | `#64748B` | Supporting text |
| Light Border | `#E2E8F0` | Dividers and card/input borders |

Typography:
- Inter for headings, body copy, navigation, forms and UI.
- Weights: 400, 500, 600 and 700.
- Use a traditional serif only selectively if approved for a specific wordmark/crest treatment; do not introduce an unrelated type system.

Avoid:
- Neon colours.
- Glow effects.
- Circuit-board or AI motifs.
- Excessive gradients.
- Overuse of glassmorphism.
- Decorative animation that harms readability or performance.

### 4.2 Layout and spacing guidance

These are design recommendations to validate in Stitch, not fixed source requirements.

- Use a consistent centred content container.
- Suggested desktop maximum content width: approximately 1200–1280 px.
- Use generous vertical spacing between major sections.
- Use a consistent spacing scale (for example 8, 12, 16, 24, 32, 48, 64, 80 px).
- Keep paragraph line lengths comfortable for reading.
- Use consistent card radius, border, image ratio and button heights.
- Keep section backgrounds alternating subtly between white and ivory.
- Use burgundy sparingly so it remains meaningful.
- Use real approved photography rather than decorative stock imagery wherever possible.

### 4.3 Responsive breakpoints

Create and review at minimum:
- Desktop: 1440 px reference.
- Laptop: 1280 px reference.
- Tablet: 768 px reference.
- Mobile: 390 px reference.
- Narrow mobile: 360 px reference.

The layout must reflow; do not simply scale down the desktop canvas.

## 5. Sitemap and proposed route conventions

Routes below are proposed conventions for design and implementation. Confirm them before coding.

| Page | Proposed route | Source status |
|---|---|---|
| Home | `/` | PRD-defined |
| About Us | `/about` | PRD-defined |
| Academics | `/academics` | PRD-defined |
| Admissions | `/admissions` | PRD-defined |
| Hostel | `/hostel` | PRD-defined; conditional |
| Campus & Facilities | `/campus-facilities` | PRD-defined |
| Clubs & Activities | `/clubs-activities` | PRD-defined |
| Gallery | `/gallery` | PRD-defined |
| News & Events | `/news-events` | PRD-defined |
| Leadership | `/leadership` | PRD-defined |
| Contact Us | `/contact` | PRD-defined |
| Login | `/login` | PRD-defined |
| News/Event detail | `/news-events/[slug]` | Proposed supporting route |
| Gallery album | `/gallery/[album]` | Proposed supporting route |
| Privacy Policy | `/privacy-policy` | Supporting legal route |
| Terms | `/terms` | Supporting legal route |
| Accessibility | `/accessibility` | Supporting information route |
| Not Found | framework/application 404 | Required UX state |

## 6. Page-by-page UI/UX floorplan

Each page follows the shared header and footer unless a page-specific exception is stated.

---

## 6.1 Home page

**Purpose:** Introduce the school, communicate its educational identity and direct visitors to the most useful next step.

**Primary visitor actions:** Explore academics, understand the campus, check admission status, view updates, contact the school.

### Section order

1. **Global navbar**
   - Official logo and navigation.
   - Login action.
   - Sticky behaviour after scroll, if used.

2. **Hero section**
   - Large approved campus/building or school-life photograph.
   - Deep navy overlay only if needed for text contrast.
   - Short headline about learning and student development.
   - One concise supporting sentence.
   - Primary CTA: "Explore Our School".
   - Secondary CTA: "Contact Us" or "Admissions Information".
   - Do not use an unsupported ranking, award or affiliation claim.

3. **Welcome / school introduction**
   - Short approved introduction.
   - One supporting image or restrained visual.
   - Link to About Us.

4. **About / educational identity**
   - Vision, mission or values summary only after content approval.
   - Use a clear text-and-image split layout.
   - Link to About Us.

5. **Academic journey**
   - Visual progression: Pre-Primary → Kindergarten → Primary → Middle → Secondary → Higher Secondary.
   - Keep each stage concise and link to Academics.
   - Do not invent age/grade eligibility beyond approved academic configuration.

6. **Campus & facilities preview**
   - Use a small set of verified facility photographs.
   - Each card has a clear title and short factual description.
   - Link to Campus & Facilities.
   - Hide unverified facilities.

7. **Clubs & activities preview**
   - Show only clubs confirmed as active/available.
   - Use a balanced grid of approved activity photographs.
   - Link to Clubs & Activities.

8. **Gallery preview**
   - Editorial image grid with consistent crop ratios.
   - Link to Gallery.
   - Ensure photo consent and safeguarding review.

9. **News & events preview**
   - One featured item plus a small list/grid of recent approved posts.
   - Show publication date and category.
   - Link to News & Events.
   - Do not fabricate announcements or event dates.

10. **Admissions information panel**
    - Read the current admissions state from configuration/CMS.
    - Current supplied configuration: `CLOSED`; applications disabled.
    - Display a clear "Admissions currently closed" informational state.
    - Do not display an active application form or misleading "Apply Now" action.
    - Provide an enquiry/contact route only if that enquiry flow is enabled and approved.

11. **Contact / campus visit CTA**
    - Short invitation to contact the school.
    - Link to Contact Us.
    - Campus visit request only when the appointment workflow is enabled.

12. **Global footer**

### Layout guidance
- Hero: wide landscape image, text aligned left or in a clearly legible content panel.
- Welcome/about: two-column layout on desktop; stacked on mobile.
- Academic stages: horizontal progression or balanced cards.
- Facilities/clubs: three or four cards per row depending on viewport.
- Gallery: varied but disciplined editorial grid.
- News: consistent card pattern.
- CTA: full-width navy band with burgundy action.

### Interaction and states
- Navigation links and CTAs have visible hover/focus states.
- Cards are keyboard reachable when clickable.
- Image galleries have meaningful alt text.
- If a CMS section has no published content, hide the section or show an approved empty state; never create fake content.
- Loading, error and empty states must preserve layout stability.

---

## 6.2 About Us page

**Purpose:** Explain the school's identity, educational approach and values.

### Section order

1. Global navbar.
2. Page hero with approved campus or school-life image and title "About Us".
3. School introduction: concise factual overview.
4. School story/history: include only verified milestones and dates.
5. Vision and mission: use approved institutional wording.
6. Core values: use approved values and short explanations.
7. Educational philosophy: describe the approved teaching/learning approach.
8. Learning environment: approved information about student development and school life.
9. Related links/CTA: Academics, Campus & Facilities, Contact Us.
10. Global footer.

### Layout guidance
- Keep the hero calmer than the Home hero.
- Use a readable editorial layout with text blocks and occasional image breaks.
- Present values as simple cards or a structured grid.
- Avoid long walls of text and unsupported claims.

### Required content checks
- Confirm school history and founding details.
- Confirm vision, mission and value wording.
- Confirm any claims about outcomes, achievements or recognition.

---

## 6.3 Academics page

**Purpose:** Help families understand the school's academic stages and curriculum structure.

### Section order

1. Global navbar.
2. Hero with approved classroom/learning image and page introduction.
3. Academic philosophy: approved learning principles.
4. Academic structure overview.
5. Pre-Primary: Pre-KG.
6. Kindergarten: LKG and UKG.
7. Primary: Grades 1–5.
8. Middle: Grades 6–8.
9. Secondary: Grades 9–10.
10. Higher Secondary: Grades 11–12.
11. Higher Secondary streams: Science–Mathematics, Science–Biology and Commerce, subject to current academic confirmation.
12. Learning and development: approved information about learning support, activities or assessment practices.
13. Related links/CTA: Campus & Facilities, Clubs & Activities, Contact Us.
14. Global footer.

### Layout guidance
- Begin with a simple academic journey diagram.
- Use one consistent card/section pattern for each stage.
- Keep grade ranges visible and easy to scan.
- Use a distinct but restrained layout for Grades 11–12 streams.
- Do not invent subject combinations, examination policies, results or teaching methods.

### Required content checks
- Confirm active grades and sections.
- Confirm current subjects and stream availability.
- Confirm curriculum/board wording and any official affiliation claim before publication.

---

## 6.4 Admissions page

**Purpose:** Explain the admissions process and show the current admission state accurately.

### Section order

1. Global navbar.
2. Hero with approved school image and "Admissions" title.
3. Admission status banner.
4. General admissions overview.
5. Classes/grades for which admissions information is approved.
6. Admission process overview, clearly labelled informational if applications are closed.
7. Required documents, only after school confirmation.
8. Frequently asked questions, only approved answers.
9. Contact admissions/enquiry section, only if enquiry capture is enabled.
10. Global footer.

### Current configuration behaviour

- Supplied configuration states admissions are `CLOSED`.
- `applicationsEnabled=false`.
- Show a clear closed state.
- Do not render an application submission form.
- Do not show an active "Apply Now" button.
- A contact/enquiry CTA may be shown only if the enquiry workflow is enabled and approved.
- When admissions reopen, the state must be driven by configuration rather than hard-coded design text.

### Layout guidance
- Put the status banner near the top, directly after the hero.
- Use a numbered process/timeline for the informational process.
- Use accordions for FAQs if keyboard and screen-reader behaviour is correct.
- Make disabled/closed state visually clear without looking like an error.

---

## 6.5 Hostel page — conditional

**Purpose:** Provide hostel information only if the institution confirms that the facility is available and approves the content.

### Current state

The supplied configuration identifies the institution as a Day School and sets `hostelAvailable=false`. Therefore:

- Keep the Hostel page out of active navigation.
- Do not advertise boys' or girls' hostel availability.
- Do not publish hostel room images, fees, warden details, policies or facilities as current facts.
- If a route is retained, show only an approved informational state or redirect/hide it according to the final product decision.

### If hostel is later approved

The page may be designed with these sections after verification:
1. Hero and availability statement.
2. Hostel overview.
3. Separate boys' and girls' accommodation information, if applicable.
4. Rooms and common facilities.
5. Dining and hygiene information.
6. Warden/care team information.
7. Safety, supervision and visitor policies.
8. Rules, leave and contact information.
9. Approved enquiry CTA.
10. Footer.

All sections require school approval and safeguarding review before publication.

---

## 6.6 Campus & Facilities page

**Purpose:** Present the school's physical learning environment using accurate, approved facility information.

### Section order

1. Global navbar.
2. Hero with a verified campus/building photograph.
3. Campus introduction: factual and concise.
4. Main school building / campus overview.
5. Smart classrooms.
6. Science laboratory.
7. Computer laboratory.
8. Library.
9. Auditorium.
10. Sports ground.
11. Indoor sports facilities.
12. Cafeteria.
13. Medical room.
14. Reception and administrative areas, if approved for public display.
15. School transportation information, if approved and appropriate.
16. Contact/campus visit CTA, only if enabled.
17. Global footer.

### Layout guidance
- Use separate image-and-description blocks for major facilities.
- Do not combine unrelated facilities into one confusing collage.
- Alternate image/text alignment on desktop to create rhythm.
- Stack image before text on mobile.
- Use consistent image ratios and descriptive captions.
- Do not display staff-only or restricted areas without explicit approval.

### Content safeguards
The PRD lists facilities as configured source data, not independent proof that each facility is currently operational. Publish only facilities verified by school management. Do not invent equipment, capacity, schedules or services.

---

## 6.7 Clubs & Activities page

**Purpose:** Show approved co-curricular opportunities and student participation.

### Section order

1. Global navbar.
2. Hero with approved student activity photograph.
3. Introduction to co-curricular participation.
4. Technology and innovation clubs: Robotics, Coding and Artificial Intelligence, only if active and approved.
5. Science and mathematics activities.
6. Literary activities.
7. Eco and innovation activities.
8. Sports and Sports Academy.
9. Arts and culture.
10. Student participation / activity highlights, only with approved evidence and consent.
11. Related gallery preview.
12. Contact CTA.
13. Global footer.

### Layout guidance
- Use category sections with consistent cards.
- Each club card should show: approved name, concise description, optional approved image.
- Do not imply that every configured club currently runs.
- Avoid invented schedules, mentors, awards or participation counts.

---

## 6.8 Gallery page

**Purpose:** Let visitors browse approved photographs of the campus and school activities.

### Section order

1. Global navbar.
2. Hero/title and short introduction.
3. Category filter controls.
4. Responsive image grid.
5. Image lightbox/modal.
6. Optional album grouping if enough approved content exists.
7. Global footer.

### Suggested categories
- Campus.
- Classrooms.
- Laboratories.
- Library.
- Sports.
- Cultural activities.
- Events.
- Student activities.

Only show categories with approved published media.

### Interaction requirements
- Filters must work with mouse, touch and keyboard.
- Lightbox must have close, previous and next controls.
- Escape closes the lightbox.
- Focus is managed correctly when the lightbox opens/closes.
- Provide alt text and captions where appropriate.
- Do not autoplay audio/video.
- Respect reduced-motion preferences.

### Safeguarding
- Obtain required consent before publishing identifiable student images.
- Do not show student names, class/section details or sensitive contextual information unless explicitly approved.
- Remove location metadata from published media where appropriate.
- Provide a content takedown process for authorized staff.

---

## 6.9 News & Events page

**Purpose:** Publish approved school announcements, news and event information.

### Section order

1. Global navbar.
2. Hero/title and introduction.
3. Featured news or announcement.
4. Latest news grid/list.
5. Upcoming events.
6. Past events/archive.
7. Pagination or "Load more" interaction.
8. Global footer.

### News/event card fields
- Approved title.
- Publication date.
- Category.
- Approved thumbnail.
- Short excerpt.
- "Read more" link.

### Detail page (proposed supporting route)
1. Breadcrumb.
2. Article title.
3. Publication date and category.
4. Featured image, if approved.
5. Article body.
6. Related updates.
7. Back to News & Events.
8. Footer.

### Content safeguards
- Only published CMS content appears publicly.
- Draft, review and scheduled items must not leak to public pages.
- Event dates and venue details must be confirmed.
- Provide a clear empty state when no upcoming events are published.

---

## 6.10 Leadership page

**Purpose:** Introduce the school's approved leadership team.

### Section order

1. Global navbar.
2. Hero/title and short introduction.
3. Correspondent.
4. Principal.
5. Vice Principal.
6. Secretary.
7. Headmistress – Primary.
8. Optional approved message from leadership.
9. Global footer.

### Leadership card structure
- Approved portrait.
- Full approved name.
- Official designation.
- Short approved biography/message, if provided.
- Consistent portrait crop and card dimensions.

### Content safeguards
- Verify each person's name, title, role and current status.
- Obtain permission to publish portraits and biographies.
- Do not invent qualifications, years of experience, awards or personal history.
- If a record is not verified, do not publish it.

---

## 6.11 Contact Us page

**Purpose:** Give visitors a clear, accessible way to contact the school.

### Section order

1. Global navbar.
2. Hero/title and short invitation.
3. Contact information panel:
   - Approved address.
   - Approved phone number(s).
   - Approved email address(es).
   - Approved office hours.
4. Enquiry form.
5. Map/location panel, only after address and map pin are verified.
6. Campus visit request, only if appointment workflow is enabled.
7. Contact FAQs, only approved answers.
8. Global footer.

### Enquiry form fields
- Full name.
- Email address.
- Phone number.
- Subject or enquiry category.
- Message.
- Required privacy/consent acknowledgement.
- Submit button.

### Form behaviour
- Use visible labels; do not rely on placeholder-only labels.
- Validate required fields and field formats.
- Show clear inline error messages.
- Protect against spam and abuse.
- On successful submission, show a confirmation and reference ID.
- Do not expose internal assignment notes or private ERP data.
- Provide a clear retry state if submission fails.
- Store and process submissions according to the approved privacy and retention policy.

### Contact data safeguard
All supplied contact details are demo data and must be verified before public use. Do not use placeholder contact details as if they were live.

---

## 6.12 Login page

**Purpose:** Provide a secure entry point for provisioned school ERP users.

### Page structure

1. Minimal public header or approved logo area.
2. Login panel:
   - Email/username field according to authentication design.
   - Password field.
   - Show/hide password control.
   - Sign-in button.
   - Forgot password link.
3. Security/support note approved by the school.
4. Footer with essential legal links only.

### UX states
- Default.
- Field validation error.
- Invalid credentials.
- Account locked/suspended.
- Loading/submitting.
- Network/server error.
- Password reset requested.
- Session expired.

### Security rules
- Public self-signup for internal ERP accounts is not allowed.
- Accounts are provisioned through authorized workflows.
- Do not reveal whether an arbitrary account exists in a way that enables account enumeration.
- Apply server-side authentication, rate limiting and session controls.
- Never store or expose passwords in the UI or browser logs.

---

## 7. Shared components

Create these reusable components before designing every page independently:

| Component | Purpose | Key states |
|---|---|---|
| Header / Navbar | Site-wide navigation | Default, sticky, dropdown, mobile open, focus |
| Footer | Site-wide navigation and approved contact details | Desktop, mobile |
| Primary button | Main action | Default, hover, focus, active, disabled, loading |
| Secondary button | Supporting action | Default, hover, focus, disabled |
| Breadcrumb | Context on detail pages | Default, current page |
| Page hero | Page title and image | Image, solid background, mobile |
| Section heading | Consistent content hierarchy | Title, subtitle |
| Facility card | Facility preview | Default, hover, focus |
| Club card | Activity preview | Default, hover, focus |
| News card | News/event preview | Default, hover, focus |
| Gallery tile | Media browsing | Default, hover, focus |
| Filter control | Gallery/news filtering | Default, selected, disabled |
| Accordion | FAQs and expandable content | Closed, open, focus |
| Status banner | Admission or service state | Open, closed, informational |
| Enquiry form field | Accessible data entry | Default, focus, error, disabled |
| Form feedback | Submission outcome | Success, error, loading |
| Modal/lightbox | Gallery media viewing | Open, closed, keyboard focus |
| Empty state | No published content | Empty, retry if applicable |

## 8. Accessibility and usability requirements

- Use semantic page landmarks: header, nav, main, section and footer.
- Maintain a logical heading hierarchy.
- All interactive elements must be keyboard accessible.
- Provide visible focus indicators.
- Ensure text/background contrast is sufficient.
- Provide meaningful alt text for informative images; use empty alt text for purely decorative images.
- Use labels and helpful instructions for all form controls.
- Do not communicate status by colour alone.
- Respect reduced-motion settings.
- Make touch targets comfortably usable on mobile.
- Ensure dropdowns, drawers, accordions and lightboxes work with keyboard and assistive technology.
- Test zoom and reflow at narrow viewport widths.

## 9. Content and CMS behaviour

The public website should be backed by an approval-based CMS workflow.

```text
Author creates/edits content
          ↓
       Draft
          ↓
    Review requested
          ↓
   Authorized approval
          ↓
 Publish now / schedule
          ↓
 Public website displays
          ↓
 Revise / unpublish / archive
```

CMS content types required by the PRD include:
- Pages.
- Banners.
- Notices.
- News.
- Events.
- FAQs.
- Gallery/media.
- Downloads.

CMS capabilities:
- Draft, review and approval.
- Scheduled publication.
- Unpublish.
- Revision history.
- SEO metadata.
- Social metadata.
- Sitemap support.
- Media validation and alt text.
- Publication dates and audience controls for circulars/notices.

## 10. Functional and privacy requirements to preserve

| Requirement | Design consequence |
|---|---|
| WEB-001 | Show only approved identity, branding, contact details and navigation |
| WEB-002 | Responsive layouts for approved public sections |
| WEB-003 | Admission status comes from configuration; closed admissions cannot accept applications |
| WEB-004 | Enquiry form needs spam protection, consent, reference ID and follow-up workflow |
| WEB-005 | Campus visit requests only when appointment workflow is enabled |
| WEB-006 | CMS supports pages, banners, notices, news, events, FAQs, gallery and downloads |
| WEB-007 | Draft/review/approval/scheduling/unpublish/revision history |
| WEB-008 | SEO metadata, social metadata and sitemap |
| WEB-009 | Media library validation and alt text |
| WEB-010 | Public APIs must never expose private ERP records |
| WEB-011 | Privacy policy, terms and accessible forms |
| WEB-012 | Circulars/notices support audience and publication dates |
| WEB-013 | Testimonials/social links are moderated and optional |

## 11. Google Stitch design workflow

Design in controlled batches. Do not ask Stitch to generate every page in one unreviewed output.

### Batch 1 — Design foundation
1. Create desktop and mobile navbar.
2. Create desktop and mobile footer.
3. Define colours, typography, spacing, buttons, cards and form fields.
4. Create reusable page hero and section-heading patterns.
5. Review logo placement and brand consistency.

### Batch 2 — Core public pages
1. Home.
2. About Us.
3. Academics.
4. Admissions.

Review the page hierarchy, content density, CTA placement and responsive behaviour before continuing.

### Batch 3 — Campus and engagement pages
1. Campus & Facilities.
2. Clubs & Activities.
3. Gallery.
4. News & Events.

Review image treatment, media grid, cards, filters and empty states.

### Batch 4 — Information and access pages
1. Leadership.
2. Contact Us.
3. Login.
4. Conditional Hostel state.
5. Supporting legal/error states as approved.

### Batch 5 — Prototype and QA
1. Connect navbar links to the correct screens.
2. Connect all page CTAs to their destinations.
3. Prototype dropdown, mobile drawer, gallery lightbox and FAQ accordion.
4. Prototype the closed admissions state.
5. Prototype enquiry form validation and confirmation.
6. Review desktop, tablet and mobile.
7. Check keyboard focus and contrast.
8. Check that no unverified facts or images have been introduced.
9. Obtain stakeholder approval before implementation.

## 12. Recommended screen production order

| Order | Screen | Priority |
|---:|---|---|
| 1 | Shared navbar | Foundation |
| 2 | Shared footer | Foundation |
| 3 | Home — desktop | P0 |
| 4 | Home — mobile | P0 |
| 5 | About Us | P0 |
| 6 | Academics | P0 |
| 7 | Admissions — closed state | P0 |
| 8 | Campus & Facilities | P0 |
| 9 | Contact Us | P0 |
| 10 | Clubs & Activities | P1 |
| 11 | Gallery | P1 |
| 12 | News & Events | P1 |
| 13 | Leadership | P1 |
| 14 | Login | P0 access entry |
| 15 | Hostel — hidden/informational state | Conditional |
| 16 | Supporting detail/legal/error states | As approved |

## 13. Review checklist before approving the public website design

### Information architecture
- [ ] All PRD-defined public pages are represented.
- [ ] Navigation labels and order are approved.
- [ ] Hostel is hidden or informational until verified.
- [ ] Every link and CTA has a defined destination.
- [ ] Supporting routes are clearly distinguished from top-level pages.

### Visual design
- [ ] Official logo asset is used unchanged.
- [ ] Navy, burgundy, ivory and white palette is consistent.
- [ ] Typography and spacing are consistent.
- [ ] Pages feel like one coherent institutional website.
- [ ] Layout is responsive at desktop, tablet and mobile sizes.

### Content accuracy
- [ ] Contact details are verified.
- [ ] Leadership identities and portraits are approved.
- [ ] Facilities are verified before publication.
- [ ] Clubs are confirmed active before publication.
- [ ] Admission state is accurate and configuration-driven.
- [ ] No unsupported affiliation, recognition, ranking or achievement claim appears.
- [ ] Student imagery has appropriate consent and safeguarding review.

### Interaction and accessibility
- [ ] Mobile menu works.
- [ ] Dropdowns work with keyboard and touch.
- [ ] Forms have labels, validation and clear feedback.
- [ ] Gallery lightbox is keyboard accessible.
- [ ] Empty, loading and error states are designed.
- [ ] Focus indicators and contrast are adequate.
- [ ] Reduced-motion preferences are respected.

### Privacy and security
- [ ] Public pages expose no private ERP data.
- [ ] Enquiry form includes consent and spam protection.
- [ ] Internal ERP accounts cannot self-register publicly.
- [ ] CMS approval workflow is enforced.
- [ ] Media metadata and student privacy are reviewed.

## 14. Approval and implementation boundary

This floorplan is a design planning baseline. It does not authorize frontend implementation by itself.

Before development:
1. Review this floorplan against the PRD and SRS.
2. Confirm the public navigation and route conventions.
3. Verify institutional content and assets.
4. Approve the visual system and representative desktop/mobile screens.
5. Approve the final prototype and page states.
6. Convert the approved designs into implementation tickets and acceptance criteria.

**Important:** The PRD is the product planning baseline. The SRS remains a draft pending stakeholder approval. Any conflict or scope change must be raised for review rather than silently resolved in the design.
