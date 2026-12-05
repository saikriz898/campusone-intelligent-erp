# CampusOne — Phase 2.1 Folder Structure Report

**Date:** 2026-12-05  
**Product:** CampusOne – Intelligent School ERP  
**Demo Institution:** ANVIL International School  
**Repository:** `https://github.com/saikriz898/campusone-intelligent-erp.git`  
**Branch:** `main`  

---

## 1. Project Repository Inspection

- Inspected `d:\Personal\campusone-intelligent-erp` prior to scaffolding.
- **Pre-existing root files:** `README.md`, `.gitignore`, `anvil-school-config.json`.
- **Pre-existing folders:** `docs/01_FOUNDATION_AND_PRODUCT/` through `docs/10_GOVERNANCE_AND_SCHOOL_POLICIES/`, plus `docs/audit/` (68 files total).

## 2. `scaffold.md` Discovery Result

- Searched the entire repository case-insensitively for `scaffold.md`, `SCAFFOLD.md`, and `Scaffold.md`.
- **Result:** **Not found.** No `scaffold.md` exists in the repository root, `docs/`, or any nested directory.
- **Action taken:** Proceeded using the existing PRD, SRS, Project Baseline, `anvil-school-config.json`, and the Phase 2.1 specification as the authoritative sources.

## 3. Existing Repository Structure

Before Phase 2.1, only the root files and `docs/01_*`–`docs/10_*` + `docs/audit/` existed. No `apps/`, `packages/`, `public/`, `config/`, `tests/`, `scripts/`, or `.github/` directories existed.

## 4. New Folders Created

Created the full target directory tree across:
- `apps/web/` (App Router groups `(public)`, `(auth)`, `(dashboard)`, `(portals)`, `components/`, `features/`, `hooks/`, `lib/`, `services/`, `store/`, `providers/`, `config/`, `types/`)
- `apps/api/` (`src/` core layers, 31 domain `modules/`, 5 `integrations/`, `tests/`)
- `apps/worker/` (`src/jobs`, `queues`, `processors`, `scheduler`)
- `packages/` (`shared`, `validation`, `ui`, `database`, `config`, `ai`)
- `public/assets/` (`branding/`, `school/`, `hostel/`, `gallery/`, `icons/`, `illustrations/`, `banners/`, `videos/`)
- `config/` (`school`, `application`, `permissions`, `environments`)
- `docs/` (`project`, `requirements`, `architecture`, `database`, `design`, `modules`, `api`, `security`, `testing`, `deployment`, `implementation`)
- `tests/` (`unit`, `integration`, `e2e`, `security`, `fixtures`)
- `scripts/` (`setup`, `database`, `seed`, `backup`, `maintenance`)
- `.github/` (`workflows`, `ISSUE_TEMPLATE`)

## 5. Existing Folders Preserved

All 10 pre-existing documentation folders (`docs/01_FOUNDATION_AND_PRODUCT/` through `docs/10_GOVERNANCE_AND_SCHOOL_POLICIES/`) and `docs/audit/` were preserved untouched without relocating or renaming any files.

## 6. `.gitkeep` Files Created

- **Total `.gitkeep` files created:** **185** (placed in every newly created empty leaf directory).
- **Excluded from `.gitkeep`:** `docs/audit/` (contains audit reports) and `docs/architecture/` (contains `REPOSITORY_STRUCTURE.md`), plus all pre-existing `docs/01_*`–`docs/10_*` directories containing real files.
- No dummy `.ts`, `.tsx`, `.js`, `README.md`, or `package.json` files were created.

## 7. Existing Documents Preserved

All 68 pre-existing files (`README.md`, `anvil-school-config.json`, 66 `docs/` specs, and 2 prior audit reports) remain completely intact and unmodified.

## 8. PRD / SRS / Baseline Locations

- **Project Baseline:** `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_ERP_PROJECT_BASELINE.md`
- **PRD:** `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_PRD_v1.0.md`
- **SRS:** `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_SRS_v1.0.md`
- **School Config:** `anvil-school-config.json` (root)
- **Root README:** `README.md` (root)

## 9. Asset Directories Created

Created `public/assets/branding/` (`logo/`, `favicon/`, `brand-guidelines/`), `public/assets/school/` (12 subdirectories), `public/assets/hostel/` (`boys/`, `girls/`, `common-facilities/`, `staff/`), `public/assets/gallery/`, `icons/`, `illustrations/`, `banners/`, and `videos/`. No placeholder images or modified logos were created.

## 10. Actual Technology Stack Findings

- **Current state:** Documentation and JSON configuration only; no `package.json`, `tsconfig.json`, lockfiles, or source code files exist.

## 11. Proposed Technology Stack Differences

- **Proposed stack:** Next.js, React, TypeScript, Tailwind CSS v4 (`apps/web`), Node.js, Express.js, TypeScript (`apps/api`), PostgreSQL + Drizzle ORM (`packages/database`), Redis (`apps/worker`), LLM integration (`packages/ai`), Vercel/Render.
- **Difference:** Proposed stack is documented and structurally scaffolded, but not yet initialized or installed.

## 12. Hostel Conditional-Module Status

- Architectural directories for hostel (`apps/web/src/app/(public)/hostel`, `apps/web/src/app/(dashboard)/hostel`, `apps/api/src/modules/hostel`, and `public/assets/hostel/boys`, `girls`, `common-facilities`, `staff`) are scaffolded.
- **Status:** Conditional / disabled per PRD Day School baseline; activation requires separate school management approval.

## 13. Duplicate or Conflicting Folder Names

- **Documentation dual structure:** `docs/` now contains both the pre-existing `01_`–`10_` specification folders and the Phase 2.1 target `docs/` folders (`project/`, `requirements/`, `architecture/`, etc.). Existing files were intentionally left in `01_`–`10_` pending owner approval for any future consolidation.

## 14. Missing Requirements

- `scaffold.md` is missing from the repository.
- Official ANVIL branding assets (`public/assets/branding/anvil-school-logo.png`, etc.) are not yet supplied.
- Root `LICENSE`, `.editorconfig`, `.nvmrc`, `.env.example`, `package.json`, `tsconfig.json`, and `.github/pull_request_template.md` are deferred until workspace tooling/licensing is approved.

## 15. Final Git Status

- Validated with `git status --short`, `git status --ignored`, and `git diff --check` prior to commit and push.
