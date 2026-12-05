# ANVIL — Phase Acceptance Checklists

**Version:** 1.0 | **Status:** Draft reconstructed from available audit context

Use `[ ]` for pending, `[x]` for evidenced completion and `[!]` for blocked. A checked item must have evidence.

## Phase 0 — Audit
- [ ] Branch, commit and working tree recorded.
- [ ] Existing changes preserved.
- [ ] Manifest and all referenced paths verified.
- [ ] Code, assets, configuration and tests inventoried.
- [ ] Contradictions and decisions logged.
- [ ] G0 approval recorded.

## Phase 1 — Foundation
- [ ] Supported runtime/package manager confirmed.
- [ ] Workspace installs reproducibly.
- [ ] Typecheck/lint/format scripts work.
- [ ] CI runs on pull requests.
- [ ] No secrets committed.
- [ ] G1 approval recorded.

## Phase 2 — Developer setup
- [ ] Fresh setup steps tested.
- [ ] Environment variables documented and validated.
- [ ] Local DB/service startup documented.
- [ ] Migration/seed/reset instructions safe and clear.

## Phase 3–5 — Design
- [ ] Screen inventory reconciled with requirements.
- [ ] Critical journeys mapped.
- [ ] Desktop/tablet/mobile designs reviewed.
- [ ] Loading, empty, error, denied and success states covered.
- [ ] Tokens and reusable components documented.
- [ ] Stitch-to-code handoff approved.

## Phase 6 — Assets
- [ ] Individual assets available.
- [ ] Provenance/rights recorded.
- [ ] School identity and claims verified.
- [ ] Alt text and responsive variants supplied.
- [ ] No collage used as a production substitute.
- [ ] Asset manifest reviewed.

## Phase 7–8 — Frontend
- [ ] App shell matches approved design.
- [ ] Navigation and route protection work.
- [ ] Responsive behavior verified.
- [ ] Synthetic data clearly labelled.
- [ ] Accessibility smoke tests pass.
- [ ] No private data exposed publicly.

## Phase 9–10 — API and database
- [ ] API contract validated.
- [ ] Request validation and standard errors implemented.
- [ ] Migrations are repeatable and reviewed.
- [ ] Constraints/indexes/transactions verified.
- [ ] Backup and restore approach tested.

## Phase 11–13 — Identity and integration
- [ ] Authentication/session model reviewed.
- [ ] RBAC and record-scope tests pass.
- [ ] Parent-child links are verified by school process.
- [ ] Sensitive records are restricted.
- [ ] API/database/frontend integration tests pass.
- [ ] Audit events recorded for sensitive actions.

## Phase 14–16 — Modules and operations
- [ ] Each module has acceptance criteria.
- [ ] Financial flows reconcile.
- [ ] Duplicate/retry behavior is safe.
- [ ] Rate limits and timeouts tested.
- [ ] Logs/metrics/errors/health checks work.
- [ ] Operational runbooks exist.

## Phase 17–18 — Quality and security
- [ ] Unit/integration/E2E regression tests pass.
- [ ] Accessibility and performance reviewed.
- [ ] Dependency and secret scans reviewed.
- [ ] Threat model and privacy review complete.
- [ ] Critical/high findings closed or formally blocked.
- [ ] Security sign-off recorded.

## Phase 19–20 — Release
- [ ] Staging smoke tests pass.
- [ ] Production config and secrets verified.
- [ ] Backup restore rehearsal completed.
- [ ] Rollback tested/documented.
- [ ] Monitoring and incident ownership confirmed.
- [ ] School content and legal/compliance claims approved.
- [ ] Go/no-go and release record signed.

## Phase 21 — Optional AI
- [ ] Use case and data classification approved.
- [ ] Provider/model and retention reviewed.
- [ ] Retrieval respects user permissions.
- [ ] Prompt injection/data leakage tested.
- [ ] Usage/cost limits and evaluations configured.
- [ ] Human oversight and failure behavior defined.
