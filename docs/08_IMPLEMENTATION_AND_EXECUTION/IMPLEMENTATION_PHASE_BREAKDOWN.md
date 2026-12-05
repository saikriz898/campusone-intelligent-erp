# ANVIL — Implementation Phase Breakdown

**Version:** 1.0 | **Status:** Draft reconstructed from available audit context

## Phase 0 — Re-audit
- Inspect branch, commit, working tree and all untracked/modified files.
- Verify manifest paths and document counts.
- Inventory code, assets, secrets/config files and tests.
- Do not delete, overwrite, format or reset pre-existing work.
- Deliver: audit report, manifest verification, blocker list.

## Phase 1 — Foundation
- Confirm Node LTS and package manager.
- Initialize pnpm workspace/Turborepo only after confirming current repo state.
- Establish `apps/web`, `apps/api`, shared packages and database package.
- Add strict TypeScript, lint, formatting, environment validation and CI.
- Deliver: reproducible install, lint, typecheck and CI run.

## Phase 2 — Developer experience
- Document local setup, environment variables, local services, database setup, migration/seed commands and troubleshooting.
- Ensure secrets are never committed.
- Deliver: clean-machine setup walkthrough.

## Phase 3 — UX planning
- Reconcile page inventory with requirements, RBAC and workflow documents.
- Define screen states and responsive breakpoints.
- Deliver: approved screen register and design backlog.

## Phase 4 — Stitch design
- Create design project and page families.
- Produce public website, login, dashboards and module screens.
- Include mobile/tablet and all important states.
- Deliver: approved Stitch screens.

## Phase 5 — Design handoff
- Extract tokens, typography, spacing, components, interaction rules and assets.
- Map screens to components and requirements.
- Deliver: design QA and handoff approval.

## Phase 6 — Assets
- Create individual logo variants, favicon, approved campus/facility images, banners and media.
- Maintain asset manifest, provenance and approvals.
- Deliver: organized, optimized asset library.

## Phase 7 — Frontend shell
- Implement app shell, routes, navigation, responsive layout, theme and shared components.
- Deliver: shell review and accessibility smoke test.

## Phase 8 — Frontend prototype
- Implement approved screens with synthetic, clearly labelled demo data.
- Cover loading/empty/error/unauthorized states.
- Deliver: clickable prototype and screen acceptance evidence.

## Phase 9 — Backend/API
- Implement API foundation, validation, versioning, errors, logging and OpenAPI contract.
- Deliver: contract validation and API smoke tests.

## Phase 10 — Database
- Reconcile data dictionary/ERD, implement migrations, constraints and indexes.
- Define backup, restore, seed and migration rollback approach.
- Deliver: migration tests and schema review.

## Phase 11 — Identity and authorization
- Prove authentication/session topology.
- Implement account provisioning, secure sessions, role permissions and record-level scopes.
- Test IDOR, parent-child relationship verification and sensitive-data boundaries.
- Deliver: authorization test evidence.

## Phase 12 — Persistence integration
- Connect API services to database and seed synthetic demo data.
- Add transaction boundaries, idempotency and audit events.
- Deliver: integration tests.

## Phase 13 — Frontend/API integration
- Connect screens to APIs; handle errors, retries and session expiry.
- Deliver: end-to-end critical journeys.

## Phase 14 — ERP modules
- Prioritize core modules and implement feature slices.
- Candidate order: institution setup, users, admissions, students/guardians, academics, attendance, examinations, fees, communication, transport, library, HR and operations.
- Hostel remains disabled until approval.
- Deliver: per-module acceptance.

## Phase 15 — Resilience
- Rate limiting, timeouts, retries, circuit-breaker decisions, job retry policy and connectivity tests.
- Deliver: abuse/resilience evidence.

## Phase 16 — Observability
- Structured logs, error tracking, metrics, tracing, health checks and runbooks.
- Deliver: operational dashboard and alert test.

## Phase 17 — Quality
- Unit, integration, E2E, accessibility, performance, browser/device and regression tests.
- Deliver: test report and defect disposition.

## Phase 18 — Security/privacy
- Threat model review, dependency scanning, secret scanning, security headers, access-control tests, data-retention and incident response review.
- Deliver: security sign-off.

## Phase 19 — Release readiness
- Staging deployment, production configuration, domain/SSL, backup restore rehearsal, rollback and support ownership.
- Deliver: go/no-go review.

## Phase 20 — Production
- Controlled release, smoke tests, monitoring and incident watch.
- Deliver: release record and handover.

## Phase 21 — Optional AI
- Only after separate approval: use cases, provider/model, data boundaries, consent, retrieval permissions, cost controls, evaluation and abuse testing.
- Deliver: AI-specific safety and acceptance report.
