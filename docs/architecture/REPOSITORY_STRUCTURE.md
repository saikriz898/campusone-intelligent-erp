# CampusOne – Repository Structure

**Product:** CampusOne – Intelligent School ERP  
**Demo Institution:** ANVIL International School  
**Phase:** 2.1 — Repository Folder Structure  

This document describes the responsibility of each top-level and nested directory in `campusone-intelligent-erp` and the architectural boundaries between frontend, backend, background workers, shared packages, database, AI, assets, and documentation.

> **Status:** Scaffolding baseline only. Application source code, package manifests, and database migrations are not yet implemented.

---

## Top-Level Overview

| Directory | Responsibility |
| --- | --- |
| `apps/` | Deployable applications (`web`, `api`, `worker`). |
| `packages/` | Shared workspace libraries (`shared`, `validation`, `ui`, `database`, `config`, `ai`). |
| `public/` | Static media, school branding, campus photography, and public assets. |
| `config/` | Structured configuration for school tenant settings, app config, permissions, and environments. |
| `docs/` | Complete product, architecture, database, API, security, UI/UX, implementation, and audit documentation. |
| `tests/` | Cross-application test suites (`unit`, `integration`, `e2e`, `security`, `fixtures`). |
| `scripts/` | Setup, database, seeding, backup, and maintenance automation scripts. |
| `.github/` | CI/CD workflows, issue templates, and pull request templates. |

---

## 1. Applications (`apps/`)

### `apps/web/` — Frontend Application (Proposed: Next.js, React, TypeScript, Tailwind CSS v4)
- `public/` — Web-specific static assets served at the frontend root.
- `src/app/` — App Router route groups:
  - `(public)/` — Public school website (`about`, `academics`, `admissions`, `campus`, `facilities`, `gallery`, `activities`, `hostel` [conditional], `contact`).
  - `(auth)/` — Authentication flows (`login`, `forgot-password`, `reset-password`, `verify-account`).
  - `(dashboard)/` — Staff/admin ERP modules (`dashboard`, `students`, `parents`, `staff`, `admissions`, `academics`, `classes`, `attendance`, `timetable`, `examinations`, `results`, `fees`, `accounts`, `hostel` [conditional], `transport`, `library`, `inventory`, `facilities`, `hr`, `payroll`, `communication`, `visitors`, `safety`, `reports`, `ai-assistant`, `documents`, `notifications`, `audit-logs`, `settings`).
  - `(portals)/` — Role-specific self-service portals (`student`, `parent`, `teacher`).
- `src/components/` — Reusable UI primitives and domain-agnostic components (`ui`, `layout`, `navigation`, `dashboard`, `forms`, `tables`, `charts`, `common`).
- `src/features/`, `hooks/`, `lib/`, `services/`, `store/`, `providers/`, `config/`, `types/` — Frontend feature modules, API clients, state management, and TypeScript types.

### `apps/api/` — Backend REST API (Proposed: Node.js, Express.js, TypeScript)
- `src/config/`, `database/`, `middleware/`, `routes/`, `controllers/`, `services/`, `validators/`, `policies/`, `errors/`, `utils/`, `jobs/`, `events/` — Core HTTP, RBAC policy, validation, and domain orchestration layers.
- `src/modules/` — Modular domain services aligned with ERP capabilities (`authentication`, `users`, `roles`, `permissions`, `students`, `parents`, `staff`, `admissions`, `academics`, `classes`, `attendance`, `timetable`, `examinations`, `results`, `fees`, `accounts`, `hostel` [conditional], `transport`, `library`, `inventory`, `facilities`, `hr`, `payroll`, `communication`, `visitors`, `safety`, `reports`, `notifications`, `documents`, `audit`, `settings`).
- `src/integrations/` — External provider adapters (`ai`, `email`, `sms`, `payments`, `storage`).
- `tests/` — API-level unit and integration tests.

### `apps/worker/` — Asynchronous Background Worker
- `src/jobs/`, `queues/`, `processors/`, `scheduler/` — Background job definitions, queue consumers, and scheduled tasks (e.g., notifications, exports, outbox processing).

---

## 2. Shared Packages (`packages/`)

- `packages/shared/` — Cross-app `types`, `constants`, `enums`, and `utils`.
- `packages/validation/` — Shared `schemas` (input validation contracts shared between `web` and `api`).
- `packages/ui/` — Shared design-system `components` and `styles`.
- `packages/database/` — Database `schema`, `relations`, `migrations`, `seeds`, and `tests` (Proposed: PostgreSQL + Drizzle ORM).
- `packages/config/` — Shared `eslint`, `typescript`, and `prettier` configurations.
- `packages/ai/` — AI orchestration layer (`prompts`, `tools`, `agents`, `retrieval`, `guardrails`) strictly separated from core ERP persistence so AI calls authorized backend services rather than querying the database directly.

---

## 3. Assets, Configuration, Documentation, Tests & Tooling

- `public/assets/` — Organized into `branding/` (`logo/`, `favicon/`, `brand-guidelines/`), `school/` (12 campus/facility categories), `hostel/` (`boys/`, `girls/`, `common-facilities/`, `staff/` — conditional), `gallery/`, `icons/`, `illustrations/`, `banners/`, and `videos/`.
- `config/` — `school/`, `application/`, `permissions/`, `environments/`.
- `docs/` — Preserves the existing `01_`–`10_` specification tree alongside `project/`, `requirements/`, `architecture/`, `database/`, `design/`, `modules/`, `api/`, `security/`, `testing/`, `deployment/`, `implementation/`, and `audit/`.
- `tests/` — Cross-system `unit/`, `integration/`, `e2e/`, `security/`, and `fixtures/`.
- `scripts/` — Operational scripts (`setup/`, `database/`, `seed/`, `backup/`, `maintenance/`).
- `.github/` — GitHub `workflows/` and `ISSUE_TEMPLATE/`.
