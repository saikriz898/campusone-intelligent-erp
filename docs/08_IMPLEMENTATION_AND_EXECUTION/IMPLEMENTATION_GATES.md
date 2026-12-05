# ANVIL — Implementation Gates and Approval Policy

**Version:** 1.0 | **Status:** Draft reconstructed from available audit context

## Gate model
| Gate | Decision | Required evidence | Blocking conditions |
|---|---|---|---|
| G0 | Project baseline approval | Repository audit, docs inventory, scope and decision register | Unknown repo state, unresolved critical product decisions |
| G1 | Foundation approval | Reproducible setup, lint, typecheck, CI | Broken install/build/CI or secrets committed |
| G2 | Design and asset approval | Stitch screens, responsive variants, design tokens, asset manifest | Incomplete critical screens or unverified public claims |
| G3 | Engineering foundation approval | API, DB, auth, RBAC, migrations and test evidence | Authorization gaps, unreviewed schema, unstable contracts |
| G4 | Feature integration approval | Critical journeys, module tests, observability | Data corruption, broken workflows, missing audit |
| G5 | Release approval | Security, QA, accessibility, performance, backup/restore, rollback, support | Critical defects, no recovery, no operational owner |

## Approval rules
1. The project owner approves product scope and public school content.
2. Technical lead approves architecture, implementation and migration plans.
3. Security reviewer approves security-sensitive changes.
4. Finance owner approves financial rules and reconciliation.
5. School authority approves school policies, admissions, fees, hostel and safeguarding rules.
6. A developer cannot self-approve a high-risk permission, finance or production change without independent review.
7. Gate approval must be recorded with reviewer, date, evidence links, exceptions and expiry/conditions.

## Gate outcomes
- **PASS:** All mandatory criteria satisfied.
- **PASS WITH CONDITIONS:** Only low-risk documented conditions remain, with owner and due date.
- **BLOCKED:** One or more mandatory criteria fail.
- **REJECTED:** Scope or design is not acceptable and must be revised.

## Change control
Changes to requirements, permissions, financial rules, public claims, architecture or schema require impact analysis and re-approval of affected artifacts.
