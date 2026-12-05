# Public Website UI Specification
**Version:** 1.0 | **Status:** Draft

## Shared shell
Header: approved logo, navigation, configured admissions notice and ERP Login. Footer: school identity, quick links, academics, contact, approved social links, privacy, terms and accessibility. Mobile navigation is an accessible drawer. All public content must be published/approved before display.

## Screen inventory
| ID | Page / route | Layout and required content | Actions / states |
|---|---|---|---|
| PUB-HOME-001 | Home `/` | Header; campus hero/video; mission, vision, values; overview; academic levels; facilities; clubs; published news/events; admission status; contact; footer | Explore, play video, navigate; video poster/captions; admissions CTA respects status |
| PUB-ABOUT-001 | About `/about` | Introduction, approved school story, educational approach, campus overview, values | Read sections, navigate; no invented founding history |
| PUB-VISION-001 | Vision & Mission `/about/vision-mission` | Vision, mission commitments, core values and descriptions | Accessible content cards; source text pending school approval |
| PUB-LEADERSHIP-001 | Leadership `/about/leadership` | Approved portraits, names, designations, verified qualifications and bios | Profile links; hide unpublished profiles; consent required |
| PUB-ACADEMICS-001 | Academics `/academics` | Curriculum overview, teaching approach, academic levels and assessment information | Explore levels; claims require approval |
| PUB-LEVELS-001 | Academic Levels `/academics/levels` | Pre-KG, LKG, UKG, Grades 1–5, 6–8, 9–10, 11–12 | Level detail links; age bands informational only |
| PUB-CURRICULUM-001 | Curriculum `/academics/curriculum` | Subjects by level and Grade 11–12 streams | Expand groups; subjects/streams require confirmation |
| PUB-ADMISSIONS-001 | Admissions `/admissions` | Academic year, status, eligibility, documents, enquiry route | If disabled, show CLOSED notice; no application submit |
| PUB-PROCESS-001 | Admission Process `/admissions/process` | Enquiry, application when enabled, document verification, decision, payment and enrollment | Steps marked proposed where unapproved |
| PUB-CAMPUS-001 | Campus & Facilities `/campus-facilities` | Smart classrooms, labs, library, auditorium, sports, cafeteria, transport, medical room and other verified facilities | Facility details; publish only verified operational facilities |
| PUB-HOSTEL-001 | Hostel `/hostel` | Informational page only if school approves | Current configuration says unavailable; hide or show unavailable notice |
| PUB-CLUBS-001 | Clubs `/life-at-anvil/clubs` | Robotics, coding, AI, science, mathematics, literary, eco, innovation, sports, arts/culture | View club details; schedules require approval |
| PUB-SPORTS-001 | Sports `/life-at-anvil/sports` | Approved sports facilities, activities and imagery | View gallery; no invented awards |
| PUB-GALLERY-001 | Gallery `/gallery` | Albums, responsive grid, captions and accessible viewer | Filter/open image; consent and publication status required |
| PUB-NEWS-001 | News & Events `/news-events` | Published announcements and event detail pages | Filter, paginate; drafts never public |
| PUB-CONTACT-001 | Contact `/contact` | Approved address, phone, email, map, office hours and enquiry form | Submit enquiry; validation, spam protection and consent |
| PUB-PRIVACY-001 | Privacy `/privacy` | School-approved privacy notice | Read; legal review required |
| PUB-TERMS-001 | Terms `/terms` | Approved website terms | Read; legal review required |
| PUB-ACCESS-001 | Accessibility `/accessibility` | Accessibility support statement and contact | Read/contact |
| PUB-404-001 | Not Found `/404` | Clear not-found message and home link | Navigate home |

## Home page section order
1. Header and optional announcement strip.
2. Hero with school introduction video, poster, title and CTAs.
3. Mission, vision and core values.
4. School overview with verified facts only.
5. Academic levels preview.
6. Facilities preview.
7. Clubs/activities preview.
8. Published news/events.
9. Admission status panel.
10. Contact/location panel.
11. Footer.

## Video requirements
No autoplay with sound. Provide visible controls, poster, captions/transcript for meaningful speech, keyboard operation, reduced-motion fallback and mobile poster-first behavior.

## Enquiry form
Suggested fields: guardian name, email or phone, enquiry category, grade of interest (optional), message and consent where required. Collect minimum necessary information; do not request sensitive child data at enquiry stage.

## API/CMS dependencies
Public read operations for institution profile, pages, academics, facilities, admissions status, gallery, news/events and contact. Contact submission only. Exact endpoints must match approved API catalogue.

## Acceptance
No invented statistics or accreditation claims; admissions status accurate; hostel gate respected; media accessible; no horizontal overflow; mobile menu keyboard accessible; only approved assets and copy published.
