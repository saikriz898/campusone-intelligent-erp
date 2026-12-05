# ANVIL International School ERP — Master Implementation Plan

**Version:** 1.0  
**Status:** Draft reconstructed from the available ANVIL project audit and planning context  
**Authority:** This plan is an execution guide; it does not approve unresolved school policies or technical choices.

## 1. Purpose
Provide one controlled, end-to-end route from repository verification to design, asset preparation, implementation, testing, deployment and handover.

## 2. Execution principles
1. Inspect before changing; preserve all existing user work.
2. One approved phase at a time. Do not silently advance through approval gates.
3. Treat approved requirements, architecture, API, database, security and design specifications as the sources of truth.
4. Mark demo data and unverified institutional claims clearly.
5. Never expose student, guardian, staff, health, welfare, payroll or financial records without authorization.
6. Every implementation task must have a requirement reference, owner, dependencies, acceptance criteria and evidence.
7. Prefer small, reviewable changes over one large generation.
8. Do not claim a test passed unless it was actually executed and its result recorded.

## 3. Product baseline
- Product: ANVIL International School Digital Platform and ERP.
- School identity in the current project direction: ANVIL International School.
- Curriculum direction: CBSE; affiliation/recognition claims remain unverified until documentary evidence is approved.
- Academic year baseline: 2027–2028 (confirm before public use).
- Proposed architecture: Next.js 16 / React 19 / TypeScript frontend; Express 5 / TypeScript backend; PostgreSQL / Neon; Drizzle; pnpm/Turborepo. These are proposed baselines pending technical proof and approval.
- Hostel: feature-gated and disabled until operational, safeguarding, staffing and policy readiness is approved.
- Admissions state: unresolved conflict; do not publish a status until the school owner approves it.
- OpenClone is not an ANVIL runtime dependency.

## 4. Phase sequence
| Phase | Workstream | Exit evidence |
|---|---|---|
| 0 | Repository and documentation audit | Current file inventory, git status, gap report |
| 1 | Project foundation | Workspace, toolchain, lint/typecheck and CI baseline |
| 2 | Developer experience and environment | Reproducible setup and environment validation |
| 3 | UX planning and screen inventory | Approved flows and screen list |
| 4 | Stitch design execution | Approved desktop/tablet/mobile screens |
| 5 | Design handoff and design QA | Tokens, components, states and handoff accepted |
| 6 | Brand and media asset production | Individual approved assets and asset manifest |
| 7 | Frontend application shell | Navigation, layouts, routing and design tokens |
| 8 | Frontend functional prototype | Screens and synthetic data, no false production claims |
| 9 | Backend foundation and API contracts | API contract, validation, error and logging standards |
| 10 | Database implementation | Reviewed migrations, constraints, seed strategy |
| 11 | Authentication and authorization | Session model, RBAC and record-scope tests |
| 12 | Backend/database integration | Working persistence and integration evidence |
| 13 | Frontend/backend integration | End-to-end data flows |
| 14 | ERP module delivery | Prioritized modules accepted individually |
| 15 | Rate limiting and connectivity hardening | Abuse, timeout, retry and resilience evidence |
| 16 | Observability and debugging | Logs, metrics, tracing and incident runbooks |
| 17 | Quality, accessibility and performance | Automated/manual test evidence |
| 18 | Security and privacy hardening | Threat review and remediation evidence |
| 19 | Deployment and release readiness | Staging, backups, rollback and operational approval |
| 20 | Production release | Release checklist and monitored rollout |
| 21 | Optional AI capabilities | Separate privacy, cost, security and evaluation approval |

## 5. Design-first sequence
Before production frontend implementation:
1. Freeze product scope and page inventory.
2. Prepare Stitch project structure and screen prompts.
3. Design public website, authentication, ERP shell and module screens.
4. Cover loading, empty, error, permission-denied, success and destructive-confirmation states.
5. Review desktop, tablet and mobile variants.
6. Approve design tokens and reusable component patterns.
7. Map each approved design to implementation tasks.
8. Only then create/integrate final media assets and implement screens.

## 6. Asset production and video
- Create individual source files, not only collage images.
- Record filename, purpose, source, rights/permission, dimensions, format, alt text, approval state and destination screen.
- Distinguish real school photography from generated concept imagery.
- Do not publish generated people as actual school leadership or staff.
- Promotional video requires approved storyboard, scene script, consistent character references, voice-over, shot directions, Flow prompts, music/subtitle plan, edit sequence and final review.
- Verify all school claims, names, dates, fees and affiliation statements before publication.

## 7. Implementation controls
Each task must state:
- Task ID and phase.
- Requirement/document reference.
- Exact scope and files expected to change.
- Dependencies and assumptions.
- Security/privacy impact.
- Acceptance criteria.
- Tests to run.
- Evidence to attach.
- Reviewer and approval state.

## 8. Release controls
No production release while any of these remain unresolved:
- Critical/high security defects.
- Unverified public school claims.
- Broken authorization or cross-student data access.
- Unreconciled financial balances.
- Unrecoverable backup/restore path.
- Missing monitoring or incident ownership.
- Failed critical user journeys.
- No rollback plan.

## 9. Current known blockers
1. Admissions state conflict.
2. Hostel availability/contact contradiction.
3. Demo/proposed school details, fees, schedule and leadership need approval.
4. CBSE affiliation/recognition status is not assigned/verified.
5. Role catalogue mismatch (14 source roles versus 15 canonical roles in one audit).
6. Better Auth/session topology across separate Next.js and Express apps needs a proof of concept.
7. Redis/BullMQ should be adopted only after compatibility and need are demonstrated.
8. Data dictionary, ERD and eventual Drizzle schema require reconciliation.
9. RPO/RTO and MVP scope need approval.
10. Actual school visual assets were not present in the historical repository audit.

## 10. Definition of completion
A phase is complete only when its acceptance checklist passes, evidence is stored, unresolved issues are logged, affected documents are reconciled and the designated reviewer approves the gate.
