# ANVIL International School ERP --- Configuration Baseline

**Version:** 2.0.0\
**Academic year:** 2027--2028\
**Environment:** DEMO\
**Configuration status:** Baseline for review; not yet a
production-approved tariff or verified school profile.

## 1. Source and change policy

The original 16 configuration sections were retained from the supplied
JSON. The original file contained a JSON object wrapped in Markdown code
fences; the wrapper was removed when producing the strict JSON file.

The following are proposed additions or changes, not facts verified by
the original file: - Revised brand palette and logo usage rules. - Day
and Residential School classification. - Boys and Girls hostel
configuration. - Hostel fee amounts and billing assumptions. - Expanded
ERP modules, roles and departments. - AI capabilities and guardrails. -
Technical baseline and phased governance.

All demo contact details, leadership names, admissions dates, fee values
and school claims must be verified by the school before public use.

## 2. Final brand identity

**Direction:** Premium Institutional\
**Logo concept:** Academic crest, open book and torch; classic serif
wordmark; no neon, glow, circuit-board motifs or AI-startup styling.

  -----------------------------------------------------------------------
  Token                   HEX                     Intended use
  ----------------------- ----------------------- -----------------------
  Primary Navy            `#142747`               Main logo, navigation,
                                                  headings, primary
                                                  buttons

  Deep Navy               `#0B1930`               Footer, dark surfaces,
                                                  dark logo background

  Burgundy                `#8B3A45`               Logo detail, selected
                                                  highlights, secondary
                                                  CTA

  Soft Burgundy           `#F5EDEF`               Subtle accent
                                                  backgrounds

  Ivory                   `#F9F5EF`               Warm page background

  White                   `#FFFFFF`               Cards, clean surfaces,
                                                  reversed logo

  Slate                   `#64748B`               Secondary text

  Light Border            `#E2E8F0`               Dividers, input
                                                  borders, card outlines
  -----------------------------------------------------------------------

### Logo variants

1.  Primary: navy crest and wordmark with restrained burgundy details on
    white/ivory.
2.  Dark: white crest and wordmark with burgundy details on deep navy.
3.  Burgundy: white crest and wordmark on burgundy, for limited special
    use.
4.  Monochrome: single-color navy for print and constrained
    reproduction.
5.  Icon: simplified crest for favicon and compact app surfaces.

Logo paths in the JSON are expected asset paths, not proof that the
files already exist. Replace them with the final exported assets.

### Website color application

-   Header: white background, navy text, burgundy active indicator.
-   Hero: navy background, white text, burgundy CTA.
-   Content sections: ivory page background with white cards.
-   Admissions CTA: navy section with burgundy action button.
-   Footer: deep navy with white text and restrained burgundy details.

### ERP color application

-   Sidebar: navy; text white; active item burgundy.
-   Top bar: white.
-   Page background: ivory.
-   Cards and forms: white.
-   Primary buttons: navy.
-   Accent buttons and selected states: burgundy.
-   Tables: pale neutral header, navy text, light borders.
-   Module accent colors are used only for small icons/charts/labels;
    they must not replace the core brand palette.

### Status colors

Success `#16A36A`; warning `#E5A323`; error `#DC4545`; information
`#3478D4`; pending `#E58A32`; disabled `#94A3B8`.

### Typography

Inter for headings, body, tables and forms. Weights: 400, 500, 600 and
700.

## 3. Institution profile

-   Name: ANVIL International School
-   Short name: ANVIL
-   ID: ANVIL-001
-   Tagline: Shaping Minds. Building Futures.
-   Institution: Private Co-Educational School
-   Board/curriculum: CBSE
-   Education system: K-12
-   Medium: English
-   Location: Pollachi, Tamil Nadu, India
-   Academic year: 2027--2028
-   Timezone: Asia/Kolkata
-   Currency: INR
-   Environment: DEMO

The original JSON says `Day School`. The revised configuration proposes
`Day and Residential School`; this classification requires owner
approval.

## 4. Contact and leadership data

The supplied JSON contact address is: 12/3, Periyar Street,
Subbegoundenpudur, Pollachi, Tamil Nadu - 642002, India.

Phone numbers and email addresses are preserved in the JSON exactly as
supplied. They are demo data and must be verified before publication.

Leadership records retained from the source: - Correspondent: Thiru. R.
Muthusamy --- B.Com., MBA - Principal: Dr. S. Kalaivani --- M.Sc.,
M.Ed., Ph.D. - Vice Principal: Tmt. K. Meenakshi --- M.A., B.Ed. -
Secretary: Thiru. M. Senthil Kumar --- B.E. - Headmistress - Primary:
Tmt. P. Revathi --- M.A., M.Ed.

## 5. Institutional identity

The supplied vision, seven mission statements and seven core values are
retained in the JSON without rewriting.

## 6. Admissions

-   Academic year: 2027--2028
-   Status: CLOSED
-   Applications enabled: false
-   Modes: ONLINE and OFFLINE
-   Proposed commencement: May 2027
-   Expected reopening: June 2027
-   Application fee: ₹500
-   Admission fee: ₹5,000
-   Registration fee: ₹1,000

Eligible classes are Pre-KG, LKG, UKG and Grades 1--12. Required
documents are Birth Certificate, Previous School Transfer Certificate,
Previous Academic Records, Passport-size Photographs, Parent or Guardian
Details and Address Proof.

## 7. Academics

The original Pre-Primary, Kindergarten, Primary, Middle, Secondary and
Higher Secondary levels, age groups, streams and subject lists are
retained in the JSON. Higher Secondary streams are Science -
Mathematics, Science - Biology and Commerce.

## 8. Campus facilities and clubs

The original 13 facilities and 10 clubs are retained. Hostel facilities
are separately defined in the new `hostelManagement` section.

## 9. School fees from the original JSON

### Annual tuition fees

  Class        Annual fee
  ---------- ------------
  Pre-KG          ₹24,000
  LKG             ₹26,000
  UKG             ₹28,000
  Grade 1         ₹32,000
  Grade 2         ₹33,000
  Grade 3         ₹34,000
  Grade 4         ₹35,000
  Grade 5         ₹36,000
  Grade 6         ₹38,000
  Grade 7         ₹39,000
  Grade 8         ₹40,000
  Grade 9         ₹44,000
  Grade 10        ₹46,000
  Grade 11        ₹52,000
  Grade 12        ₹55,000

### Additional school fees

Application ₹500 one-time; Admission ₹5,000 one-time; Registration
₹1,000 one-time; Caution Deposit ₹3,000 one-time refundable; Smart
Classroom ₹2,000 annual; Library ₹1,000 annual; Laboratory ₹2,500 annual
from Grade 6; Examination ₹1,500 annual; Activity ₹1,500 annual.

### Transport fees

Within 5 KM ₹1,200/month; 5--10 KM ₹1,600/month; 10--15 KM ₹2,000/month;
above 15 KM ₹2,500/month.

### Tuition payment schedule

Four equal terms: June 25%, September 25%, December 25%, March 25%.

## 10. Hostel configuration --- proposed

Two separate facilities are configured: - ANVIL Boys Hostel --- male
residents; role `BOYS_HOSTEL_WARDEN`. - ANVIL Girls Hostel --- female
residents; role `GIRLS_HOSTEL_WARDEN`.

Proposed facilities include dormitory rooms, individual beds, warden
office, common room, study room, dining hall, kitchen, separate
washrooms, drinking water, laundry area, CCTV security, visitor area,
medical assistance and emergency exit.

Proposed operational modules include hostel dashboard, building/room/bed
management, student allocation, warden management, attendance, leave,
visitor, food/mess, complaints, medical assistance, fee management and
parent communication.

Access must be segregated: a boys hostel warden must not automatically
access girls hostel records and vice versa. Bed allocation must prevent
double booking. Leave and visitor events require authorized approval and
audit records.

## 11. Hostel fees --- proposed demo pricing

These values were not in the original JSON. They are proposed demo
values and require explicit approval.

  Fee                                Proposed amount Frequency
  -------------------------------- ----------------- -----------
  Hostel admission                            ₹3,000 One-time
  Refundable caution deposit                  ₹5,000 One-time
  Shared dormitory accommodation             ₹48,000 Annual
  Standard shared room                       ₹60,000 Annual
  Premium shared room                        ₹72,000 Annual
  Breakfast                                     ₹800 Monthly
  Lunch                                       ₹1,000 Monthly
  Evening snacks                                ₹500 Monthly
  Dinner                                      ₹1,200 Monthly
  Food/mess total                             ₹3,500 Monthly
  Maintenance                                 ₹6,000 Annual
  Laundry                                       ₹500 Monthly

### Example first-year calculation

Assumption: shared dormitory, ten billing months for food and laundry.

-   Accommodation: ₹48,000
-   Food/mess: ₹3,500 × 10 = ₹35,000
-   Maintenance: ₹6,000
-   Laundry: ₹500 × 10 = ₹5,000
-   Recurring total: ₹94,000
-   Hostel admission: ₹3,000
-   Refundable caution deposit: ₹5,000
-   First-year cash collection: ₹1,02,000

The refundable deposit is a liability, not earned fee revenue. The
example excludes tuition and transport. Boys and girls hostel base
prices are configured equally. Food and laundry must support monthly
billing even if accommodation is paid term-wise. Billing months,
discounts, refunds and late fees must be configurable.

## 12. School schedule

-   Academic session: June--April
-   Working days: Monday--Saturday
-   Holiday: Sunday
-   School: 08:30--15:30
-   Assembly: 08:30--08:45
-   Lunch: 12:30--13:15

Hostel daily timings remain to be configured by the school.

## 13. Departments and roles

Original departments and roles are retained. Proposed hostel departments
and roles are appended in the JSON, including Hostel Administration,
Boys Hostel Department, Girls Hostel Department, `HOSTEL_ADMIN`,
`BOYS_HOSTEL_WARDEN`, `GIRLS_HOSTEL_WARDEN` and `HOSTEL_STAFF`.
Additional proposed roles include HR Manager, Examination Controller,
Transport Staff and Receptionist.

Role names alone do not implement authorization. Detailed permission
matrices must be designed in the architecture and security phase.

## 14. AI capabilities --- proposed

Proposed features: School Assistant, Academic Assistant, Student
Assistant, Attendance Intelligence, Performance Analytics, Fee
Intelligence, Admission Assistant, Report Generator, Hostel Assistant
and Communication Assistant.

Guardrails: enforce role permissions; prohibit autonomous decisions on
admission, fees, leave, discipline or student risk; require human
approval before external messages or official record changes; minimize
personal data sent to external AI providers; keep audit logs.

## 15. ERP modules

The JSON includes a proposed module register covering authentication,
dashboards, students, parents, staff, admissions, academics,
classes/sections, attendance, timetable, examinations, fees/accounts,
hostel, transport, library, inventory, payroll, communication,
reports/analytics, AI, school website, documents, notifications and
audit/security.

## 16. Technical baseline --- proposed, not implemented

-   Frontend: Next.js, React, TypeScript, Tailwind CSS v4
-   Backend: Node.js, Express, TypeScript
-   Database: PostgreSQL hosted on Neon
-   ORM: Drizzle ORM
-   Authentication: role-based authentication and authorization
-   File storage options: Cloudinary or ImageKit
-   Cache: Redis
-   Hosting: Vercel frontend, Render backend
-   AI: LLM API integration

## 17. System settings and compliance

Timezone Asia/Kolkata; date format DD-MM-YYYY; 12-hour time; language
en-IN; default light theme; light and dark themes supported; email, SMS
and in-app notifications enabled.

CBSE affiliation and recognition numbers remain null and statuses remain
NOT_ASSIGNED. Do not publish unverified recognition or affiliation
claims.

## 18. Approval checklist before implementation

-   [ ] Confirm spelling: ANVIL International School.
-   [ ] Approve Day and Residential School classification.
-   [ ] Approve navy/burgundy/ivory brand palette and logo variants.
-   [ ] Verify all contact numbers, email addresses, address and
    leadership records.
-   [ ] Approve original tuition, additional and transport fee values.
-   [ ] Approve hostel room categories, billing months and all proposed
    hostel charges.
-   [ ] Confirm hostel facilities, staffing and safeguarding procedures.
-   [ ] Approve user roles and create a detailed permission matrix.
-   [ ] Approve AI features, data handling and human-review controls.
-   [ ] Verify CBSE affiliation and recognition before public claims.
-   [ ] Approve PRD before architecture and coding.

**Development rule:** Work phase by phase. Do not begin implementation
until the configuration and PRD have been reviewed and approved.
