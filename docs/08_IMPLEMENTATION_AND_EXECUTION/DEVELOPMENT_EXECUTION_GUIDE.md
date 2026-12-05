# ANVIL — Development Execution Guide

**Version:** 1.0 | **Status:** Draft reconstructed from available audit context

## 1. Before starting a task
- Read the relevant PRD/SRS, architecture, API, database, RBAC, workflow and UI specification.
- Check the current branch and working tree.
- Identify the task's exact files and dependencies.
- Confirm the phase gate is approved.
- Record assumptions and unresolved decisions.

## 2. Standard task cycle
1. **Plan:** state goal, scope, non-goals, files and acceptance criteria.
2. **Inspect:** read existing implementation and conventions.
3. **Design:** define data flow, error handling, permissions and tests.
4. **Implement:** make the smallest coherent change.
5. **Verify:** run relevant unit, integration, E2E, lint and type checks.
6. **Review:** inspect diff, secrets, logs, migrations and accessibility.
7. **Report:** list changed files, commands, results, limitations and risks.
8. **Approve:** obtain reviewer acceptance before moving to dependent tasks.

## 3. Coding controls
- TypeScript strict mode; validate untrusted input at boundaries.
- Keep business logic out of route handlers where practical.
- Enforce authorization on the server, not only by hiding UI.
- Use database constraints for invariants that must never be violated.
- Use transactions for multi-step financial and enrollment operations.
- Use idempotency for payment callbacks and retryable commands.
- Never log passwords, tokens, full payment credentials or sensitive student details.
- Keep secrets in environment/secret management, not source control.
- Use migrations; do not make undocumented manual production schema edits.

## 4. Antigravity/AI coding-agent protocol
- Begin with read-only audit and plan.
- Do not generate all modules in one prompt.
- Execute one approved phase or feature slice at a time.
- Preserve user modifications and inspect diffs before accepting changes.
- Require actual test output; do not fabricate test success.
- Ask for approval before destructive, security-sensitive, financial or production changes.

## 5. Required completion report
- Task/phase ID and objective.
- Files created/modified/deleted.
- Design/API/schema changes.
- Commands executed and actual outcomes.
- Tests passed/failed/not run.
- Security/privacy considerations.
- Known issues and deferred work.
- Evidence links and approval request.
