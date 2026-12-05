# ANVIL International School ERP
# Complete End-to-End Implementation Plan for Antigravity
**Version:** 1.0  
**Date:** 05 December 2026  
**Status:** Proposed execution plan — approval required before implementation  
**Product:** ANVIL International School ERP  
**Implementation workspace:** Existing ANVIL Git repository  
**AI coding environment:** Antigravity  
**Design workflow:** Google Stitch (design exploration and screen generation), followed by design review and implementation

---

# 1. Purpose and Execution Principles

This is the end-to-end implementation plan for taking ANVIL from its current documented/scaffolded repository state to a tested, secure, deployable school ERP.

It deliberately places **product/design validation before application implementation**:

1. Re-audit the repository and existing documents.
2. Approve the implementation baseline.
3. Establish the engineering foundation.
4. Create the UI/UX designs in Stitch.
5. Review and approve the designs.
6. Create, verify and organize the required visual assets.
7. Build the frontend demo with synthetic data.
8. Build the backend API.
9. Implement the database, migrations and safe seed data.
10. Connect the real frontend, backend and database.
11. Complete ERP modules through vertical slices.
12. Complete rate limiting, connectivity hardening, debugging, testing and security verification.
13. Deploy only after release gates pass.

## 1.1 Non-negotiable rules

- Antigravity must inspect the repository before changing anything.
- Preserve all existing user changes, documentation and assets.
- Do not delete, rename, overwrite or reorganize existing files without approval.
- Do not invent school facts, fees, staff credentials, affiliations, contacts or facilities.
- Do not treat demo configuration as approved institutional policy.
- Do not use real student/guardian data in development, screenshots, test fixtures or seed scripts.
- Do not build every ERP module in one large unreviewable change.
- Do not claim a phase is complete without execution evidence.
- Do not bypass tests, lint, typecheck, security checks or build failures to make a phase appear complete.
- Keep OpenClone separate from the ANVIL runtime and repository dependencies.
- Antigravity may propose changes, but approval gates remain human-controlled.

## 1.2 Source-of-truth order

When documents disagree, Antigravity must not silently choose one. It must report the conflict and request a decision.

Recommended precedence after owner approval:

1. Explicit decisions made by the project owner.
2. Approved PRD/SRS and signed-off business rules.
3. Approved architecture, database, API and RBAC specifications.
4. Approved UI/UX design and screen specifications.
5. Existing demo JSON and sample content, clearly marked as unverified.
6. Agent assumptions, which must never be treated as approved facts.

---

# 2. Current Baseline and Initial Verification

The available Phase 0 audit report records that the repository was documentation-only with empty application folder scaffolds at the time of that audit. It reported no package manifests, application source code, database runtime, test implementation or real visual assets. It also reported existing documentation and ten implementation-control files.

This is historical audit evidence, not a fresh live repository check. Antigravity must re-verify the current working tree.

## 2.1 Required first inspection

Antigravity must inspect:

- Current branch, latest commit and remote.
- `git status --short`.
- All tracked, untracked, ignored and deleted files relevant to the project.
- Root `README.md`.
- `docs/README.md` and `DOCUMENT_MANIFEST.json`.
- Existing product, architecture, database, API, RBAC, UI/UX, testing, security and deployment documents.
- `docs/implementation/` control documents.
- `apps/`, `packages/`, `tests/`, `public/`, `.github/` and `scripts/`.
- Existing assets and `.gitkeep` placeholders.
- Existing package manifests, lockfiles, environment files and configuration.
- Existing test commands and CI workflows.

## 2.2 Required audit output

Create or update only after inspecting existing equivalents:

- `docs/implementation/REPOSITORY_REAUDIT_REPORT.md`
- `docs/implementation/IMPLEMENTATION_STATUS.md`
- `docs/implementation/IMPLEMENTATION_DECISIONS_REGISTER.md`
- `docs/implementation/IMPLEMENTATION_GAP_REGISTER.md`

The audit must classify each item as:

- Present and verified.
- Present but incomplete.
- Present but conflicting.
- Missing.
- Not applicable.
- Requires owner decision.

Do not duplicate existing documents just to match these suggested names. Reuse the repository's established naming convention if an equivalent exists.

## 2.3 G0 approval gate

Do not begin code implementation until the project owner accepts:

- Repository state and Git working-tree report.
- Existing documentation inventory.
- Conflict and gap register.
- Final phase order.
- Stack and architecture decisions.
- Scope of the first demo release.

---

# 3. Master Phase Map

| Phase | Name | Primary output | Gate |
|---|---|---|---|
| 0 | Repository re-audit and decision closure | Verified baseline and gap register | G0 |
| 1 | Project foundation | Working monorepo and CI | G1 |
| 2 | README and developer setup | Reproducible developer onboarding | G1 |
| 3 | UX planning and Stitch preparation | Approved design brief, complete screen inventory and AI assistant UX brief | G2A |
| 4 | UI design in Google Stitch | Screen designs including role-aware AI chat, contextual entry points and states | G2B |
| 5 | Design review and design handoff | Approved design tokens, components, AI chat interaction specs and screen specs | G2C |
| 6 | Visual asset creation and asset integration | Verified asset library | G2D |
| 7 | Frontend architecture and application shell | Running Next.js shell and component system | G3A |
| 8 | Complete frontend demo | Navigable demo with synthetic data | G3B |
| 9 | Backend foundation and API contracts | Running Express API and OpenAPI | G4A |
| 10 | Database implementation | Schema, migrations and constraints | G4B |
| 11 | Authentication and authorization | Secure identity, sessions and RBAC | G4C |
| 12 | Backend/database integration and seed data | Persisted synthetic records | G4D |
| 13 | Frontend/backend integration | First real end-to-end vertical slice | G5 |
| 14 | ERP module implementation | Approved modules delivered incrementally | G6 |
| 15 | Rate limiting and connectivity hardening | Abuse controls and resilient integrations | G7A |
| 16 | Debugging and observability | Logs, traces, metrics, alerts and runbooks | G7B |
| 17 | Testing, accessibility and performance | Verified quality evidence and UAT | G8A |
| 18 | Security hardening and independent review | Security evidence and remediation | G8B |
| 19 | Deployment and release readiness | Staging, recovery and release checklist | G9 |
| 20 | Production release and post-release monitoring | Approved production release | G10 |
| 21 | ANVIL AI implementation (AI-01 to AI-10) | Secure, permission-aware AI assistant delivered in gated increments | AI-G1 to AI-G9 |

**Note:** Existing project documents may use a different roadmap numbering. During Phase 0, reconcile the existing 18 execution phases and high-level roadmap. This table is a proposed end-to-end sequence, not permission to silently renumber existing documentation.

---

# 4. Phase 0 — Repository Re-Audit and Decision Closure

## Objective
Know exactly what exists and prevent duplicate, destructive or conflicting work.

## Tasks
1. Inspect Git branch, remotes, latest commit and working tree.
2. Preserve pre-existing uncommitted documentation changes.
3. Verify the existing README and docs index.
4. Verify document manifest entries against actual files.
5. Inspect existing implementation plans and acceptance gates.
6. Verify the existing test strategy, test cases and Definition of Done.
7. Verify current tech stack decisions.
8. Compare database design, ERDs, data dictionary and API contracts.
9. Compare roles in demo configuration with the canonical RBAC role catalogue.
10. Resolve admissions status conflict.
11. Resolve hostel availability/contact conflict.
12. Identify all demo/proposed school facts that need owner verification.
13. Record the assets still missing.
14. Record technical decisions requiring a proof of concept.

## Decisions to close
- Single-school launch versus multi-school tenancy.
- Next.js/Express deployment and authentication/session topology.
- Authentication library choice and proof of concept.
- Database connection pooling and migration ownership.
- Role catalogue and custom-role policy.
- Approved admissions status and opening dates.
- Hostel launch status and safeguarding approval.
- File storage provider and access model.
- Payment, email and SMS providers if in scope.
- RPO/RTO and backup retention.
- First release MVP module scope.

## Deliverables
- Verified repository re-audit.
- Updated implementation status.
- Gap register.
- Decision register.
- Approved first-release scope.

## Exit criteria
Owner accepts G0. No implementation phase is marked approved before this gate.

---

# 5. Phase 1 — Project Foundation

## Objective
Create a reliable, reproducible monorepo that supports frontend, backend, shared packages and automated checks.

## Proposed technology baseline
- Node.js LTS (pin exact supported major/minor after checking current toolchain).
- pnpm workspaces.
- Turborepo.
- TypeScript strict mode.
- Next.js 16 and React 19 for frontend, subject to compatibility verification.
- Express 5 for API, subject to compatibility verification.
- PostgreSQL and Drizzle ORM/Kit.
- Tailwind CSS v4 and shadcn/ui.
- Vitest, Supertest and Playwright.
- GitHub Actions.

## Tasks
1. Create or verify root `package.json`.
2. Create or verify `pnpm-workspace.yaml`.
3. Generate and commit `pnpm-lock.yaml`.
4. Configure `turbo.json`.
5. Configure root scripts.
6. Configure `tsconfig.base.json` with strict checks.
7. Configure ESLint and Prettier.
8. Configure `.editorconfig` and `.gitignore`.
9. Pin Node and pnpm versions.
10. Create package manifests for apps and shared packages.
11. Configure path aliases and package exports.
12. Configure environment variable validation.
13. Create `.env.example` with placeholders only.
14. Add Docker Compose for local PostgreSQL.
15. Add Redis service only if a confirmed feature needs it.
16. Add GitHub Actions for install, lint, typecheck, test and build.
17. Add dependency caching and lockfile enforcement.
18. Add basic startup and health-check scripts.

## Target structure

```text
anvil-school-erp/
├── apps/
│   ├── web/
│   └── api/
├── packages/
│   ├── config/
│   ├── database/
│   ├── shared/
│   └── ui/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   ├── security/
│   └── performance/
├── docs/
├── public/
│   ├── branding/
│   ├── school/
│   └── assets/
├── scripts/
├── .github/workflows/
├── package.json
├── pnpm-workspace.yaml
├── pnpm-lock.yaml
├── turbo.json
├── tsconfig.base.json
├── .env.example
├── docker-compose.yml
└── README.md
```

This is a target structure. Reuse existing paths and avoid unnecessary restructuring.

## Exit criteria
- Clean install from lockfile.
- Lint, typecheck and build succeed.
- CI runs successfully.
- No secrets committed.
- Web and API start independently.

---

# 6. Phase 2 — README and Developer Setup

## Objective
A new developer can set up the project using documented commands only.

## Root README must contain
1. ANVIL product overview.
2. Current project status and demo disclaimer.
3. Main features and user groups.
4. Architecture overview.
5. Technology stack.
6. Repository structure.
7. Prerequisites.
8. Installation steps.
9. Environment configuration.
10. Local PostgreSQL setup.
11. Migration and seed commands.
12. Start frontend command.
13. Start backend command.
14. Test, lint, typecheck and build commands.
15. API documentation location.
16. Demo account policy (synthetic only).
17. Deployment overview.
18. Security and contribution guidance.
19. Known limitations and open decisions.

## Additional developer documentation
Create only if no equivalent exists:
- Local development setup.
- Environment variables reference.
- Database setup.
- Migration and seed guide.
- Testing guide.
- Debugging guide.
- Common errors.
- Contribution guide.

## Exit criteria
A clean-clone setup walkthrough succeeds on the supported developer environment. Every command in README is executed and verified.

---

# 7. Phase 3 — UX Planning and Stitch Preparation

## Objective
Prepare a complete design brief before generating screens in Stitch.

## Tasks
1. Read approved PRD, SRS, page inventory and Phase 12 UI/UX specification.
2. Build a route and screen inventory.
3. Map each screen to user role and permissions.
4. Identify desktop, tablet and mobile behavior.
5. Identify form, table, dialog, drawer and navigation patterns.
6. Define empty, loading, error, success, disabled and unauthorized states.
7. Define design tokens from the approved ANVIL brand direction.
8. Identify required visual assets per screen.
9. Prepare a screen-by-screen Stitch prompt pack.
10. Mark screens requiring real data versus synthetic demo data.

## Design principles
- Premium, traditional educational institution.
- Navy, ivory, white and restrained burgundy accents.
- Avoid neon, excessive gradients and generic AI-themed visuals.
- Inter as primary UI font unless approved brand design specifies otherwise.
- WCAG 2.2 AA target.
- Responsive web application, not separate desktop/mobile products.

## Deliverables
- Stitch design brief.
- Screen inventory.
- Role-to-screen matrix.
- Responsive behavior matrix.
- Component inventory.
- Stitch prompt pack.

## Exit criteria
The owner approves the design brief and screen list before Stitch generation.

---

# 8. Phase 4 — UI Design in Google Stitch

## Objective
Generate and refine the visual UI before coding the full frontend.

## Recommended design order

### A. Public website
1. Home page.
2. About school.
3. Academics.
4. Admissions.
5. Campus and facilities.
6. Hostel (conditional; hidden/informational until approved).
7. Clubs and activities.
8. Gallery.
9. News and events.
10. Leadership.
11. Contact.
12. Login entry point.

### B. Authentication
1. Login.
2. Forgot password.
3. Reset password.
4. Account verification.
5. Session expired.
6. Unauthorized/access denied.

### C. ERP shell
1. Main dashboard.
2. Sidebar expanded/collapsed.
3. Topbar.
4. Notifications.
5. Profile menu.
6. Workspace selection if multiple workspaces are authorized.

### D. ERP modules
Design the screens from the approved screen inventory, grouped by:
- Administration.
- Academics.
- Students.
- Parents and guardians.
- Teachers and staff.
- Admissions.
- Attendance.
- Examinations.
- Fees and accounts.
- Transport.
- Library.
- HR and payroll.
- Communication.
- Reports.
- Student safety and welfare.
- Inventory and facilities.
- Reception and visitors.
- Hostel, only if approved for the product scope.

### E. Settings and system management
1. User management.
2. Roles and permissions.
3. Audit logs.
4. General settings.
5. Academic settings.
6. Fee settings.
7. Communication settings.
8. Security settings.
9. System health and integrations.

## Stitch workflow for each screen
1. Provide Stitch the approved design brief and relevant screen specification.
2. Generate one screen or a coherent small group.
3. Check hierarchy, spacing, typography and brand consistency.
4. Check real content density and realistic school workflows.
5. Generate mobile and tablet adaptations.
6. Review loading, empty, error and permission-denied states.
7. Record design decisions.
8. Export or hand off the design in the format supported by the current Stitch workflow.
9. Preserve source design references and version identifiers.
10. Obtain owner approval.

## Important
- Stitch is used for design exploration and screen design. It is not the source of backend business logic.
- Do not invent data fields or workflows that conflict with the SRS/API specification.
- Do not treat generated visuals as approved until reviewed.
- Verify current Stitch export/integration capabilities rather than assuming a particular code-export format.

## Deliverables
- Approved Stitch designs.
- Screen references and versions.
- Responsive design variants.
- Interaction/state references.
- Design decision log.

## Exit criteria
Owner approves the core public website, authentication, ERP shell and representative module screens. Remaining module screens may be approved in batches.

---

# 9. Phase 5 — Design Review and Handoff

## Objective
Convert approved Stitch designs into implementation-ready specifications.

## Tasks
1. Review all screens against the design system.
2. Check screen completeness against the page inventory.
3. Check role and permission visibility.
4. Check responsive variants.
5. Check accessibility and keyboard behavior.
6. Check realistic form/table density.
7. Check content and labels against product requirements.
8. Identify reusable components.
9. Finalize color, typography, spacing, radius and elevation tokens.
10. Define interaction behavior and validation messages.
11. Map each screen to its API data requirements.
12. Map actions to permission identifiers.
13. Record unresolved questions.

## Handoff package
- Design token specification.
- Component inventory.
- Screen specifications.
- Interaction specification.
- Responsive behavior specification.
- Asset requirements list.
- Screen-to-route mapping.
- Screen-to-API mapping.
- Screen-to-permission mapping.

## Exit criteria
The frontend team can implement screens without guessing key layout, content or interaction behavior.

---

# 10. Phase 6 — Asset Creation and Integration

## Objective
Create, verify and organize the visual assets needed by the approved designs.

The user’s “assets” workstream is separate from Stitch design. Designs define where assets are needed; the asset phase creates or sources those assets.

## 10.1 Required asset groups

### Brand assets
- Primary ANVIL logo.
- Monochrome/dark logo.
- Light logo for dark backgrounds.
- Favicon.
- App icon.
- Social sharing/OG image.
- Optional approved school crest.

### School and campus assets
- Campus exterior.
- Reception.
- Smart classrooms.
- Library.
- Science and computer laboratories.
- Auditorium.
- Playground and sports areas.
- Transport.
- Cafeteria/canteen.
- Medical room.
- Other verified facilities.

### Banners and promotional assets
- Admissions banner (only when admission status is approved).
- Campus feature banners.
- Facilities banners.
- Events and activities.
- Hostel banners only if hostel is confirmed.

### UI assets
- Icons.
- Illustrations.
- Empty-state illustrations.
- Placeholder images.
- Approved font files if self-hosting.

## 10.2 Asset creation rules
- Create separate files for separate requested assets.
- Use consistent visual style and appropriate dimensions.
- Do not put multiple unrelated facilities into one image when separate assets are required.
- Avoid visible text baked into images unless specifically requested.
- Do not fabricate a real photograph of the actual school.
- AI-generated illustrative visuals must not be presented as actual campus photography.
- Verify usage rights, source and licensing for external assets.
- Optimize images and provide responsive variants.
- Add alt text and accessibility descriptions.

## 10.3 Asset directory

```text
public/
├── branding/
│   ├── logos/
│   ├── favicon/
│   └── icons/
├── school/
│   ├── campus/
│   ├── facilities/
│   ├── banners/
│   ├── classrooms/
│   ├── activities/
│   └── hostel/
└── assets/
    ├── fonts/
    ├── illustrations/
    ├── icons/
    └── placeholders/
```

## 10.4 Asset manifest

Maintain a manifest containing:
- Asset ID.
- File path.
- Asset type.
- Intended screen.
- Dimensions and format.
- Source/creator.
- License/usage rights.
- Actual versus illustrative classification.
- Approval status.
- Alt text.
- Optimization status.

## Exit criteria
All required assets are either approved and integrated or explicitly tracked as placeholders. No unverified illustrative asset is represented as a real school photograph.

---

# 11. Phase 7 — Frontend Architecture and Application Shell

## Objective
Build the actual Next.js application foundation using approved Stitch designs.

## Tasks
1. Initialize Next.js App Router app.
2. Configure TypeScript strict mode.
3. Configure Tailwind CSS v4 and shadcn/ui.
4. Implement design tokens.
5. Implement typography and layout primitives.
6. Implement reusable buttons, inputs, selects, cards, badges, tables and form controls.
7. Implement dialogs, drawers, dropdowns, tabs, toasts and tooltips.
8. Implement public site header/footer.
9. Implement ERP sidebar/topbar.
10. Implement responsive layouts.
11. Implement route groups and protected layout boundaries.
12. Implement shared loading, empty, error, not-found and unauthorized states.
13. Add accessibility and component tests.
14. Add frontend logging/error boundary foundations.

## Suggested organization

```text
apps/web/
├── app/
│   ├── (public)/
│   ├── (auth)/
│   ├── (erp)/
│   ├── forbidden/
│   └── not-found.tsx
├── components/
│   ├── layout/
│   ├── navigation/
│   ├── forms/
│   └── feedback/
├── features/
├── lib/
│   ├── api/
│   ├── auth/
│   ├── config/
│   └── utils/
├── styles/
└── tests/
```

## Exit criteria
Frontend starts, routes render, shared components pass tests and responsive shell matches approved designs.

---

# 12. Phase 8 — Complete Frontend Demo

## Objective
Deliver a complete navigable frontend demonstration while backend services are being built.

## Tasks
1. Implement public pages.
2. Implement authentication screens and non-production demo flow.
3. Implement ERP shell and dashboard.
4. Implement module pages from the approved screen inventory.
5. Implement forms, tables, filters, dialogs and detail views.
6. Add realistic synthetic demo records.
7. Implement mock data adapter behind service interfaces.
8. Add explicit DEMO mode banner/indicator.
9. Implement all UI states.
10. Add responsive checks.
11. Add Playwright route and interaction smoke tests.
12. Add accessibility checks.

## Demo safety
- Mock authentication must be visibly non-production.
- Never use real school or student data.
- Never store mock data in production databases.
- Never silently fall back to mock data when the real API fails.
- Admissions/hostel availability must use approved configuration.
- Do not claim official affiliation or recognition unless verified.

## Exit criteria
Owner can navigate the complete agreed demo scope on desktop, tablet and mobile. Demo data is clearly synthetic and isolated.

---

# 13. Phase 9 — Backend Foundation and API Contracts

## Objective
Build the Express API with a stable contract before connecting the real frontend.

## Tasks
1. Initialize Express 5 and TypeScript.
2. Implement application bootstrap and configuration.
3. Add `/api/v1` route structure.
4. Implement request validation with shared schemas where appropriate.
5. Implement response/error conventions.
6. Add centralized error handler.
7. Add request/correlation IDs.
8. Add structured logging.
9. Add CORS allowlist and security headers.
10. Add health and readiness endpoints.
11. Generate/maintain OpenAPI contract.
12. Add API integration test harness.
13. Add service/repository/domain separation.
14. Add basic request size and timeout controls.
15. Add backend debugging foundations.

## Exit criteria
API starts, validates requests, returns safe errors, exposes health status and passes API tests.

---

# 14. Phase 10 — Database Implementation

## Objective
Implement the approved logical database design in PostgreSQL.

## Tasks
1. Reconcile database design, ERDs and data dictionary.
2. Close schema decisions.
3. Configure Drizzle ORM and Drizzle Kit.
4. Create schema modules by domain.
5. Implement relations and foreign keys.
6. Add unique/check constraints.
7. Add indexes based on query patterns.
8. Add migration scripts.
9. Test migrations from an empty database.
10. Test upgrades from the previous schema version.
11. Add transaction helpers.
12. Configure connection pooling and timeouts.
13. Add isolated test database setup.
14. Document recovery and rollback procedure.

## Important data rules
- Use consistent ID strategy.
- Use exact decimal/numeric representation or integer minor units for money; never floating-point arithmetic for financial amounts.
- Enforce uniqueness and relationship constraints in the database.
- Preserve academic history.
- Separate invoice, payment, allocation, refund and refundable deposit records.
- Deposits must not be treated as earned revenue.
- Protect sensitive welfare, medical and payroll records.
- Keep hostel-specific records disabled until approved.
- Avoid storing unnecessary personal information.

## Exit criteria
Migrations run cleanly, constraints work and schema matches approved data design.

---

# 15. Phase 11 — Authentication and Authorization

## Objective
Protect identity, sessions and all private school data.

## Tasks
1. Run and document authentication-library proof of concept for Next.js and Express topology.
2. Select the final session model.
3. Implement Argon2id password hashing or approved equivalent.
4. Implement secure session creation, renewal and revocation.
5. Configure secure, HttpOnly, SameSite cookies as appropriate.
6. Implement password reset with expiring, single-use tokens.
7. Implement account status and lockout policy.
8. Define and implement privileged-user MFA.
9. Implement RBAC and custom role support.
10. Implement record-level authorization.
11. Verify parent/guardian relationship before child access.
12. Enforce class/section/subject scope for teaching staff.
13. Separate boys/girls hostel facility access if enabled.
14. Add sensitive-action audit events.
15. Add negative authorization tests for every protected resource.

## Required denial tests
- Parent A cannot access Parent B’s child.
- Teacher cannot access an unassigned class or student record.
- Student cannot access another student’s information.
- Staff cannot access payroll without permission.
- Hostel staff cannot cross facility scope.
- Revoked guardian cannot continue to access records.
- Client-supplied role or student ID cannot grant access.

## Exit criteria
Protected routes enforce server-side permission and record scope. Negative tests pass.

---

# 16. Phase 12 — Backend/Database Connection and Seed Data

## Objective
Make the backend persist and retrieve records from PostgreSQL.

## Tasks
1. Connect API to database package.
2. Configure database readiness checks.
3. Implement repository operations for first vertical slice.
4. Add transactions and safe error mapping.
5. Create reference data seeds.
6. Create synthetic demo seeds.
7. Create deterministic test fixtures.
8. Make seed scripts idempotent.
9. Block demo seeding in production.
10. Add seed versioning and documentation.
11. Verify records persist after API restart.
12. Add database integration tests.

## Seed categories

| Type | Content | Allowed environments |
|---|---|---|
| Reference | Roles, permissions, grade levels, standard configuration | Approved environments |
| Demo | Synthetic staff, students, guardians and records | Local/demo |
| Test fixtures | Small deterministic test records | Isolated test DB |
| Production bootstrap | Minimum approved initial configuration | Controlled production setup only |

## Exit criteria
API can create, read and update permitted synthetic records. Seeds can be rerun safely. No demo data is inserted into production.

---

# 17. Phase 13 — Real Frontend/Backend Integration

## Objective
Replace mock services with real API services through a controlled vertical slice.

## Recommended first vertical slice
1. Login/session state.
2. Authenticated dashboard summary.
3. Institution and academic master data.
4. Student list/detail.
5. Guardian relationship and permitted child view.
6. One student update workflow.
7. Audit event.
8. Browser-to-API-to-database E2E test.

## Tasks
- Create typed API client.
- Configure API base URL per environment.
- Implement session-aware requests.
- Add request cancellation and timeout handling.
- Map API errors to UI states.
- Implement retry only for safe/idempotent operations.
- Connect frontend pages to real services.
- Remove mock adapter from real mode.
- Keep explicit demo mode separate.
- Add Playwright tests against running API and database.

## Exit criteria
A browser action is persisted through API to PostgreSQL and retrieved again. Authorization is enforced by the backend.

---

# 18. Phase 14 — ERP Module Implementation

Implement modules as vertical slices. Each slice includes schema, API, authorization, UI, tests and acceptance.

## Recommended delivery order

### Release A — Core school operations
1. Institution configuration.
2. Academic year, grade, section and subject setup.
3. User and staff management.
4. Student management.
5. Parent/guardian management.
6. Admissions (only when approved as open/enabled).
7. Class and timetable management.
8. Attendance.

### Release B — Academic operations
9. Examination setup.
10. Marks entry.
11. Result review and approval.
12. Result publication.
13. Academic reports.

### Release C — Finance
14. Fee plans.
15. Invoice generation.
16. Payment recording.
17. Payment gateway integration if approved.
18. Allocation and reconciliation.
19. Refund approval and processing.
20. Financial reports.

### Release D — Campus operations
21. Transport.
22. Library.
23. Communication and notifications.
24. Inventory.
25. Facility management.
26. Reception and visitor management.

### Release E — Staff and welfare
27. HR.
28. Payroll with strict access and approval.
29. Medical/welfare case handling with restricted scopes.
30. Student safety workflows.
31. Hostel only after explicit school approval and safeguarding readiness.

### Release F — Reporting
32. Role-aware dashboards.
33. Attendance reports.
34. Academic reports.
35. Financial reports.
36. Operational reports.
37. Authorized exports.

## Per-module definition of done
- Requirements mapped.
- Business rules documented.
- State transitions implemented.
- Schema and constraints implemented.
- API contract updated.
- Permission catalog updated.
- UI implemented from approved design.
- Unit and integration tests pass.
- E2E tests cover critical workflow.
- Security negative tests pass.
- Audit events exist for sensitive actions.
- Documentation and traceability updated.
- Owner accepts the module.

---

# 19. Phase 15 — Rate Limiting and Connectivity Hardening

## Objective
Protect public and private endpoints from abuse and improve service resilience.

## Rate-limit classes
- Authentication and login.
- Password reset and verification.
- MFA/OTP.
- Public forms.
- General API reads.
- API writes.
- Search and report generation.
- Exports.
- File uploads.
- Payment/webhooks.
- AI endpoints if enabled.

## Tasks
1. Define route-specific limit policy.
2. Add per-IP and per-account limits for authentication.
3. Add per-user and per-IP API limits.
4. Use shared Redis/Upstash store when multiple API instances require coordinated limits.
5. Define fail-open/fail-closed behavior per route risk.
6. Add request-body and upload-size limits.
7. Add pagination and query complexity limits.
8. Add concurrency controls for expensive operations.
9. Add webhook signature verification and replay protection.
10. Add idempotency keys for payments and retry-sensitive writes.
11. Add outbound timeouts and bounded retry budgets.
12. Add circuit breakers where justified.
13. Add connection pool and queue limits.
14. Add rate-limit response headers and safe 429 responses.
15. Test multiple API instances and store outages.

Do not copy arbitrary example thresholds into production. Establish limits from expected usage, abuse risk and load tests.

## Exit criteria
Route-specific controls work under load and cannot be bypassed by using multiple application instances.

---

# 20. Phase 16 — Debugging and Observability

## Objective
Trace errors from browser to API, database and external provider.

## Tasks
1. Frontend error boundaries.
2. Centralized API error handling.
3. Pino structured logging.
4. Request/correlation ID propagation.
5. Error tracking with PII scrubbing.
6. OpenTelemetry traces.
7. Metrics for latency, throughput and errors.
8. Database pool and slow-query monitoring.
9. Redis/queue monitoring if enabled.
10. Provider connectivity and failure metrics.
11. Health and readiness endpoints.
12. Restricted operational diagnostics.
13. Alert rules and dashboards.
14. Incident response runbooks.
15. Common errors/debugging guide.
16. Log/trace privacy verification.

## Sensitive data that must not be logged
- Passwords.
- Access tokens.
- Session cookies.
- Reset tokens.
- Payment secrets.
- Full student/guardian records.
- Medical/welfare details.
- Unnecessary personal identifiers.

## Exit criteria
A request can be traced by correlation ID without exposing sensitive information.

---

# 21. Phase 17 — Testing, Accessibility and Performance

## Required test layers
- Unit tests.
- Component tests.
- API integration tests.
- Database migration and constraint tests.
- Contract/OpenAPI tests.
- Browser E2E tests.
- Authorization/IDOR negative tests.
- Accessibility checks.
- Responsive tests.
- Load and performance tests.
- Backup/restore drills.
- UAT and regression.

## Critical workflows
- Login and session revocation.
- Student creation and update.
- Guardian verification and child access.
- Attendance recording and correction.
- Examination marks and result approval.
- Fee invoice, payment and reconciliation.
- Refund approval.
- User role and permission changes.
- File upload/download.
- Visitor and safeguarding workflows.
- Hostel access and leave, only if enabled.

## Quality rules
- No critical security or data-loss issue may be accepted as a release exception.
- Performance targets must be approved against expected workload.
- RPO/RTO must be approved and restore drills completed.
- Test evidence must be retained.
- Skipped tests must be disclosed.

## Exit criteria
Critical tests pass, UAT is approved and unresolved release blockers are zero.

---

# 22. Phase 18 — Security Hardening and Independent Review

## Objective
Verify layered security appropriate for a system holding minors' personal, academic, financial and welfare information.

## Identity and access
- MFA for privileged roles.
- Secure session lifecycle.
- Least privilege.
- Deny-by-default authorization.
- Record-level scope on every protected operation.
- Separation of duties.
- Privileged-action audit.
- Re-authentication for high-risk actions where appropriate.

## Application
- Input schema validation.
- Output encoding.
- CSRF protection where applicable.
- Strict CORS allowlist.
- Content Security Policy and security headers.
- Parameterized database access.
- SSRF defenses for server-side fetching.
- Safe file upload and private file delivery.
- Safe redirect validation.
- Rate limiting and abuse detection.
- Safe error handling.

## Data
- TLS in transit.
- Encryption at rest through approved providers.
- Secret manager and rotation.
- Data minimization.
- Retention and deletion policies.
- Sensitive-record access logs.
- Export controls.
- Encrypted backups.
- Restricted database access.

## Supply chain and infrastructure
- Dependency scanning.
- Secret scanning.
- SAST.
- Container scanning if containers are used.
- Protected branches and reviews.
- Least-privilege cloud credentials.
- Separate dev, preview, staging and production environments.
- Hardened production configuration.
- Key rotation and incident revocation.

## Verification
- Threat model review.
- OWASP ASVS-aligned verification target selected by risk.
- OWASP Top 10 coverage.
- Semgrep/static analysis.
- Dependency audit.
- OWASP ZAP/DAST against staging.
- Manual IDOR and privilege escalation testing.
- Session/CSRF testing.
- File and webhook security testing.
- Independent penetration test before production handling of real student data.
- Remediation and retest.

## Absolute release blockers
- Cross-student or cross-parent data exposure.
- Unauthorized privilege escalation.
- Session or credential compromise.
- Sensitive student/welfare data leak.
- Financial integrity failure.
- Critical exploitable vulnerability.
- Unresolved critical safeguarding weakness.

---

# 23. Phase 19 — Deployment and Release Readiness

## Tasks
1. Approve hosting topology.
2. Create separate staging and production environments.
3. Configure secrets in provider secret management.
4. Configure CI/CD deployment gates.
5. Define database migration release process.
6. Configure database backups and retention.
7. Complete restore drill.
8. Approve RPO/RTO.
9. Configure observability and alerts.
10. Run full staging regression.
11. Run security scans and review.
12. Verify public content and legal/privacy pages.
13. Prepare rollback plan.
14. Train operators and define incident ownership.
15. Obtain institutional approval.

## Exit criteria
Staging is stable, recovery is proven, deployment and rollback steps are rehearsed, and owner signs release readiness.

---

# 24. Phase 20 — Production Release and Monitoring

## Tasks
1. Confirm final release approval.
2. Run final backup.
3. Apply reviewed migrations.
4. Deploy backend and frontend.
5. Run smoke tests.
6. Verify authentication and permission boundaries.
7. Verify database and provider connectivity.
8. Monitor errors, latency, security alerts and resource usage.
9. Keep rollback ready.
10. Record release version and deployment evidence.
11. Review early incidents and user feedback.
12. Schedule post-release security and reliability review.

No production release should occur solely because the UI looks complete.

---

# 25. Phase 21 — ANVIL AI Implementation (AI-01 to AI-10)

ANVIL AI is an approved product direction and a supporting capability across the School ERP. It is not a standalone AI product and must not become a dependency for core ERP operations.

The detailed, authoritative implementation baseline is:
`ANVIL_AI_POWERED_ERP_ARCHITECTURE_AND_IMPLEMENTATION_SPEC_v1.0.md`

Antigravity must read that document before planning or implementing AI. The AI workstream is split into ten gated phases:

| AI phase | Work | Required output | Gate |
|---|---|---|---|
| AI-01 | Requirements and traceability | AI requirements, scope, use cases and acceptance criteria | AI-G1 |
| AI-02 | Architecture, threat model and provider evaluation | Data-flow, ADRs, security/privacy review and provider decision | AI-G2 |
| AI-03 | UX and role experiences | Google Stitch designs, chat states, responsive/accessibility handoff | AI-G3 |
| AI-04 | Backend foundation | Provider adapter, orchestration, feature flags, quotas, telemetry | AI-G4 |
| AI-05 | Approved knowledge and RAG | Versioned ingestion, role/audience filtering, citations and evaluation | AI-G5 |
| AI-06 | Read-only live ERP tools | Allowlisted domain tools with independent server-side authorization | AI-G6 |
| AI-07 | Reporting and drafting | Grounded reports and human-reviewed drafts | AI-G7 |
| AI-08 | Controlled write assistance | Preview/confirm/approval/idempotency; separate owner approval required | Separate release gate |
| AI-09 | Security, quality and UAT | Prompt-injection, privacy, authorization, resilience and UAT evidence | AI-G8 |
| AI-10 | Production rollout | Staged rollout, budgets, monitoring, incident and rollback runbooks | AI-G9 |

## 25.1 Cross-cutting changes to earlier phases

AI design must be considered early, even though the AI runtime is delivered after core ERP foundations.

- **Phase 0:** confirm AI data classifications, policy owners, provider review owner, AI scope and unresolved decisions. Do not select a provider without review.
- **Phase 3:** include role-specific AI journeys, chat entry points, contextual assistance and empty/loading/error/denied states in the design brief.
- **Phase 4:** design the AI chat experience in Google Stitch using the approved ANVIL design system. Do not use generic neon/robot visuals.
- **Phase 5:** hand off chat components, streaming states, source cards, action previews, confirmation dialogs and accessibility behavior.
- **Phase 7:** reserve a clean frontend integration boundary for the AI chat UI; no direct browser-to-LLM calls.
- **Phase 9:** define AI conversation/tool contracts in OpenAPI only after reconciliation with the existing API catalogue.
- **Phase 10:** add only approved AI metadata, conversation and knowledge-index structures. Do not duplicate authoritative ERP records into AI tables.
- **Phase 11:** reuse ERP authentication and session architecture. AI tools must independently enforce current permissions.
- **Phase 12:** use synthetic AI test data and approved knowledge fixtures.
- **Phase 13:** prove one vertical slice end-to-end using a read-only AI query and a real authorized ERP API.
- **Phase 14:** integrate AI contextual entry points module-by-module; AI remains optional.
- **Phases 15–18:** include AI rate/cost limits, observability, prompt-injection testing, cross-role leakage tests, provider resilience and independent security review.
- **Phases 19–20:** AI rollout is separately feature-flagged and can be disabled without affecting ERP.

## 25.2 Non-negotiable AI controls

- AI is disabled by default until its phase gates are passed.
- Initial release is read-only.
- No direct database credentials, arbitrary SQL or unrestricted tool execution.
- Every tool call is authorized server-side using current identity, permissions and record scope.
- Parent access is limited to school-verified linked children.
- Student access is limited to permitted own-record and age-appropriate features.
- Sensitive welfare, medical, counselling, safeguarding and payroll information is denied by default.
- Hostel tools remain disabled until hostel operations are formally approved and access isolation is tested.
- Model-generated drafts are not sent externally without human review and confirmation.
- No autonomous admission, grading, fee, refund, leave, discipline, safeguarding or payroll decisions.
- Live facts are retrieved from authoritative ERP services; model memory is never the source of truth.
- Show source and retrieval time for live data.
- Provider outage must not break core ERP.
- Provider/model selection, data processing terms, retention, processing region and training settings require documented approval.
- Prompt injection, indirect document injection, data leakage, tool misuse, cost abuse and session revocation must be tested.
- Keep a global AI kill switch, per-feature flags, quotas and usage monitoring.

## 25.3 AI release gates

- **AI-G1:** AI requirements and traceability approved.
- **AI-G2:** Architecture, provider, data-flow, threat model and data-handling decisions approved.
- **AI-G3:** UX and accessibility handoff approved.
- **AI-G4:** Backend foundation reviewed; secrets, quotas, logging and kill switch tested.
- **AI-G5:** RAG access filters, source versioning and retrieval evaluation pass.
- **AI-G6:** Read-only tools pass positive and negative permission tests.
- **AI-G7:** Reports/drafts are grounded and cannot send or mutate records.
- **AI-G8:** Critical security issues closed; UAT and operational runbooks accepted.
- **AI-G9:** Staged production rollout explicitly approved.

Controlled write actions are not part of the initial AI release. They require a separate approval gate after preview/confirmation, re-authorization, idempotency, concurrency and audit tests pass.

## 25.4 AI Definition of Done

The first AI release is complete only when all P0 acceptance criteria in the AI specification pass, provider/data-handling decisions are approved, the kill switch and cost controls work, critical security findings are closed, role-based UAT passes, and the owner explicitly approves release.

Do not mark Phase 21 complete merely because a chat window renders or an LLM returns text.

# 26. OpenClone — Separate and Optional

OpenClone is not part of the ANVIL product runtime or implementation dependency graph.

Rules:
- Separate repository and release lifecycle.
- No OpenClone package required by ANVIL.
- No OpenClone code inside ANVIL production apps/packages.
- No production secrets provided to OpenClone by default.
- Scoped repository access only when deliberately configured.
- Human approval for code changes.
- ANVIL must build, test and deploy independently.

OpenClone can optionally assist with planning, code generation, test drafting, documentation and review. Its own adoption plan must remain separate.

---

# 27. Antigravity Execution Protocol

This section defines how Antigravity must work on the repository.

## 27.1 Before every phase
1. Read the current implementation status.
2. Read the relevant approved source documents.
3. Inspect the relevant existing code and files.
4. Check Git status.
5. Identify files to create/change.
6. Identify dependencies and risks.
7. State what will be changed.
8. Wait for approval when the phase gate requires it.

## 27.2 During implementation
- Work only on the approved phase.
- Prefer small, reviewable changes.
- Follow existing conventions.
- Keep types strict.
- Avoid `any` unless justified and documented.
- Validate external inputs.
- Keep business logic out of UI components.
- Keep database access out of route handlers.
- Use transactions for multi-record financial or state-changing operations.
- Add tests with each feature.
- Update docs and traceability with code changes.
- Do not hardcode secrets or production data.
- Do not create fake success responses.
- Do not silence errors.
- Do not disable security checks to pass tests.

## 27.3 After every implementation task
Run the relevant commands and report:
- Files created.
- Files modified.
- Commands executed.
- Test results.
- Lint/typecheck/build results.
- Security findings.
- Known limitations.
- Remaining tasks.
- Git status.
- Whether any existing user changes were touched.

## 27.4 Phase completion report
Every phase must finish with:
1. Objective.
2. Work completed.
3. Files changed.
4. Acceptance checklist.
5. Tests and command output summary.
6. Defects found and fixed.
7. Known issues.
8. Security considerations.
9. Documentation updates.
10. Evidence for gate review.
11. Explicit status: `PASS`, `FAIL` or `BLOCKED`.
12. Request for owner approval to proceed.

Never mark a phase `PASS` when required checks were not run.

---

# 28. Antigravity Master Prompt — Repository Audit and Implementation Planning

Paste this prompt into Antigravity from the ANVIL repository root. It is an audit-and-planning prompt only. It does not authorize implementation.

```text
You are the Senior Software Architect, Technical Lead, QA Lead and Security Reviewer for the ANVIL International School ERP project.

MISSION
Inspect the existing repository and prepare a verified, end-to-end implementation plan from the current repository state to a production-ready school ERP. The project owner wants the workflow to include:
1. Repository audit and documentation verification.
2. Project foundation.
3. README and developer setup.
4. UI/UX planning.
5. Google Stitch screen design and design review.
6. Visual asset creation and asset integration.
7. Complete frontend demo using synthetic data.
8. Backend API implementation.
9. PostgreSQL/Drizzle schema and migrations.
10. Authentication and server-side authorization.
11. Backend/database connection and safe seed data.
12. Real frontend/backend/database connectivity.
13. Complete ERP module implementation.
14. Rate limiting and connectivity hardening.
15. Debugging and observability.
16. Testing, accessibility and performance.
17. High-assurance security verification.
18. Deployment, recovery and production release.
19. Optional AI only after core ERP is stable.

IMPORTANT PROJECT RULES
- Do not include OpenClone as an ANVIL runtime dependency or product module. It is a separate optional engineering workstream.
- Do not assume this prompt authorizes code implementation.
- This task is audit and planning only.
- Do not overwrite, delete, rename or reorganize existing files.
- Preserve all pre-existing user changes and uncommitted work.
- Do not reset, clean, stash, checkout over or force-push user changes.
- Do not invent school details, affiliation, fees, staff information, policies or assets.
- Treat demo JSON values as unverified until approved.
- Do not use real student or guardian data.
- Do not claim tests/builds passed unless you actually ran them and captured results.
- Do not mark phases complete because documentation exists.

STEP 1 — REPOSITORY AUDIT
Inspect:
- Git branch, remote, commit and git status.
- Root README and docs index.
- Document manifest and actual files.
- Existing implementation-control documents.
- Product, SRS, architecture, database, API, RBAC, UI/UX, testing, security and deployment documents.
- apps, packages, tests, public, scripts and .github.
- package manifests, lockfiles, environment files, configs and assets.
- Existing tests, scripts and CI workflows.

Classify each expected artifact:
PRESENT_VERIFIED, PRESENT_INCOMPLETE, CONFLICTING, MISSING, NOT_APPLICABLE or OWNER_DECISION_REQUIRED.

STEP 2 — DOCUMENT RECONCILIATION
Compare relevant documents and report conflicts. At minimum inspect:
- admissions status and opening dates.
- hostel availability and contact details.
- school identity, contact, fees, leadership and schedule values.
- CBSE affiliation/recognition status.
- role catalogue differences.
- database design vs ERD vs data dictionary.
- API contract vs RBAC permission identifiers.
- screen inventory vs UI/UX specification.
- test strategy vs test cases vs Definition of Done.
- roadmap numbering and phase dependencies.

Do not silently resolve conflicts. Record the source documents and request an owner decision.

STEP 3 — STITCH DESIGN PREPARATION
Create a design execution plan for Google Stitch:
- public website screen inventory.
- authentication screen inventory.
- ERP shell.
- module screen inventory.
- settings/system-management screens.
- role-to-screen map.
- responsive behavior.
- loading, empty, error, success and unauthorized states.
- design token brief.
- screen-specific Stitch prompt pack.
Do not generate or implement UI designs yet unless the owner separately approves that phase.

STEP 4 — ASSET AUDIT AND PLAN
Inspect all public/asset directories. Create a missing asset register for:
- primary and monochrome logos.
- favicon and app icon.
- campus/facility images.
- banners.
- illustrations/icons.
- fonts/placeholders.
For every asset identify target screen, dimensions, source/creator, rights, actual-vs-illustrative classification, alt text and approval state.
Never present generated illustrative images as real campus photographs.

STEP 5 — IMPLEMENTATION ROADMAP
Create a dependency-aware plan that separates:
A. repository foundation,
B. README/developer setup,
C. Stitch design and approval,
D. asset creation and approval,
E. frontend shell,
F. complete frontend demo,
G. backend API,
H. database schema/migrations,
I. authentication and RBAC,
J. database connection and seed data,
K. real frontend/backend/database integration,
L. ERP vertical slices,
M. rate limiting/connectivity hardening,
N. debugging/observability,
O. testing/accessibility/performance,
P. security hardening and independent review,
Q. deployment/recovery/release,
R. optional AI.

For each phase include:
- objective,
- exact tasks,
- dependencies,
- files/packages expected,
- acceptance criteria,
- test evidence,
- security considerations,
- risks,
- owner approval gate.

STEP 6 — ANTIGRAVITY IMPLEMENTATION SAFETY
Define how Antigravity should work:
- inspect before edits;
- implement one approved phase at a time;
- make small changes;
- test after each meaningful change;
- preserve user modifications;
- update documentation and traceability;
- report exact files and commands;
- never hide failed checks;
- request approval at gates.

STEP 7 — OUTPUTS
First inspect whether equivalent documents already exist. Update existing files only when safe and authorized; otherwise prepare proposed content without overwriting.

Produce or propose:
- repository re-audit report.
- implementation gap register.
- decision register.
- updated master implementation plan.
- phase breakdown.
- dependency matrix.
- requirements traceability plan.
- implementation gates.
- Stitch design execution plan.
- asset integration plan.
- Antigravity execution guide.
- phase acceptance checklists.
- README update plan.
- testing/security integration plan.

FINAL RESPONSE
Return:
1. Current verified repository status.
2. What exists and what is missing.
3. Conflicts requiring owner decisions.
4. Complete implementation sequence.
5. Stitch design and approval workflow.
6. Asset creation/integration workflow.
7. Frontend demo → backend → database → real integration sequence.
8. Rate limiting, debugging, testing and security plan.
9. Files created/updated (if any) and exact paths.
10. Commands actually executed and results.
11. Risks and blockers.
12. The single next approval needed.

Do not start coding. Stop after the audit and implementation plan are ready for owner review.
```

---

# 29. Antigravity Master Prompt — Approved Phase Execution Template

Use this only after the owner approves a specific phase.

```text
You are implementing the approved ANVIL International School ERP phase.

APPROVED PHASE:
[INSERT PHASE NUMBER AND NAME]

APPROVAL REFERENCE:
[INSERT OWNER APPROVAL / GATE]

BEFORE CHANGING FILES:
1. Read the approved master plan and relevant specifications.
2. Inspect the current Git status.
3. Inspect existing implementation and tests.
4. Preserve all user changes.
5. List exact files expected to change.
6. Identify risks and dependencies.
7. Stop if a requirement conflicts with an approved document.

IMPLEMENTATION:
- Implement only this approved phase.
- Follow the approved architecture and design.
- Use strict TypeScript and existing conventions.
- Add or update tests for every behavior.
- Enforce server-side authorization for protected operations.
- Keep demo data separate from real data.
- Do not hardcode secrets.
- Do not bypass failing tests or checks.
- Update traceability and relevant documentation.

VERIFICATION:
Run the phase-specific:
- install/check commands where applicable.
- lint.
- typecheck.
- unit tests.
- integration tests.
- E2E tests where applicable.
- build.
- security checks relevant to the change.

REPORT:
- objective and implementation summary.
- exact files created/modified.
- commands actually executed.
- pass/fail results.
- test evidence.
- security review notes.
- known issues and deferred work.
- Git status and user changes preserved.
- acceptance checklist.
- final status: PASS, FAIL or BLOCKED.

Do not begin the next phase. Stop and request owner approval.
```

---

# 30. Final Approval Checklist

Before Antigravity begins implementation, the owner should approve:

- [ ] Current repository audit.
- [ ] Final phase order and roadmap numbering.
- [ ] Stack and architecture decisions.
- [ ] First release MVP scope.
- [ ] Stitch design brief and screen inventory.
- [ ] ANVIL visual identity and design tokens.
- [ ] Asset list and actual-vs-illustrative policy.
- [ ] Frontend demo scope.
- [ ] Backend and database implementation scope.
- [ ] Authentication/session architecture.
- [ ] RBAC and record-level authorization approach.
- [ ] Rate-limit and connectivity policy.
- [ ] Debugging/observability approach.
- [ ] Testing and release gates.
- [ ] Security review and production blockers.
- [ ] Deployment and recovery approach.

## Final recommendation

The immediate next step is **Phase 0: Repository Re-Audit and Decision Closure**. After its approval, proceed to the engineering foundation. Do not begin Stitch design from an unverified screen inventory, and do not begin asset creation before the designs identify what assets are actually needed.

The intended workflow is:

**Audit → Foundation → README → UX Planning → Stitch Design → Design Approval → Asset Creation → Frontend Shell → Frontend Demo → Backend → Database → Authentication/RBAC → Seed Data → Real Integration → ERP Modules → Rate Limiting → Debugging → Testing → Security Review → Deployment → Production.**

This document is a plan. It does not claim that any of these implementation phases have been executed.


---

# 30. Version 1.1 Change Record — AI Workstream Approval

**Version:** 1.1  
**Change:** Expanded Phase 21 from a generic optional-AI placeholder into the ten-stage ANVIL AI workstream (AI-01 to AI-10), and added AI requirements to design, API, database, authentication, integration, testing, security and release phases.

**Companion specification:** `ANVIL_AI_POWERED_ERP_ARCHITECTURE_AND_IMPLEMENTATION_SPEC_v1.0.md`

**Important:** This is a planning update. It does not claim that AI code, provider integration, RAG, live ERP tools, security controls or tests have been implemented. Phase 0 re-audit and all existing project approval gates remain in force. The AI runtime remains disabled until its specific gates pass.
