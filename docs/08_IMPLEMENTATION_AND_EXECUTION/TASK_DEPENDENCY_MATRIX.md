# ANVIL — Task Dependency Matrix

**Version:** 1.0 | **Status:** Draft reconstructed from available audit context

| ID | Task | Depends on | Required output | Gate |
|---|---|---|---|---|
| T00 | Re-audit repository | None | Current inventory and git status | G0 |
| T01 | Resolve project blockers | T00 | Decision register | G0 |
| T02 | Initialize workspace | T01 | Workspace/toolchain | G1 |
| T03 | CI and quality baseline | T02 | CI checks | G1 |
| T04 | Reconcile screen inventory | T01 | Screen register | G2 |
| T05 | Stitch design | T04 | Approved screen designs | G2 |
| T06 | Design handoff | T05 | Tokens/components/spec | G2 |
| T07 | Asset production | T05, T06 | Asset library and manifest | G2 |
| T08 | Frontend shell | T02, T06 | App shell | G3 |
| T09 | Frontend prototype | T08, T07 | Approved prototype | G3 |
| T10 | API foundation | T02, T01 | API contract and server | G3 |
| T11 | Database schema/migrations | T01, data docs | Schema and migrations | G3 |
| T12 | Authentication/RBAC | T10, T11, policy decisions | Secure identity and authorization | G3 |
| T13 | API/database integration | T10, T11, T12 | Persisted services | G4 |
| T14 | Frontend/API integration | T09, T13 | End-to-end journeys | G4 |
| T15 | ERP modules | T14, approved scope | Feature slices | G4 |
| T16 | Resilience/observability | T13 | Monitoring and recovery | G4 |
| T17 | Quality/security verification | T15, T16 | Test and security reports | G5 |
| T18 | Staging/release readiness | T17 | Go/no-go evidence | G5 |
| T19 | Production release | T18 | Release record | G5 |
| T20 | Optional AI capabilities | T19 or separately approved baseline | AI evaluation and safety evidence | Separate approval |

## Dependency rules
- A dependent task cannot start until its prerequisites are accepted.
- Parallel work is allowed only when interfaces and ownership are clear.
- Database migrations cannot be generated from stale or unreconciled data definitions.
- Frontend integration cannot treat mock responses as production persistence.
- Hostel work is blocked by hostel policy, safety and operational approval.
- Public admissions content is blocked until the admissions state is approved.
