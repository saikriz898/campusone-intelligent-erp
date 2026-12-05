# ANVIL International School ERP — UI/UX Master Specification
**Version:** 1.0 | **Status:** Draft for review | **Phase:** 12

## Purpose
Define the complete screen-level experience for the public website, authentication, ERP, system management and settings. This package is a design and implementation reference, not authorization to publish unverified school claims or activate disabled features.

## Design baseline
- Navy `#142747`; deep navy `#0B1930`; burgundy `#8B3A45`; soft burgundy `#F5EDEF`; ivory `#F9F5EF`; white `#FFFFFF`; slate `#64748B`; border `#E2E8F0`.
- Inter typography; premium institutional design; restrained shadows; no neon/glow/circuit motifs.
- Original JSON uses gold `#D9A52E`; Phase 11 uses burgundy. Final brand approval must resolve this difference rather than silently mixing accents.

## Product surfaces
1. Public Website
2. Authentication
3. School ERP
4. System Management
5. Settings

## Responsive strategy
One responsive application, not separate device applications. Initial ranges: small mobile 320–374px; mobile 375–767px; tablet 768–1023px; desktop 1024–1439px; wide desktop 1440px+. Adjust breakpoints based on content. No unintended page-level horizontal scrolling.

## Navigation
Public: Home, About, Academics, Admissions, Campus & Facilities, Clubs & Activities, Gallery, News & Events, Leadership, Contact, Login.
ERP: permission-aware navigation; desktop persistent sidebar, tablet collapsed/collapsible, mobile drawer.
System Management and Settings remain separate from day-to-day school modules.

## Authentication decision
Recommended: one login page, no role selector before login. Server authenticates, checks account state and loads assigned roles/scopes. One workspace opens directly; multiple authorized workspaces trigger a post-login workspace selector. Parent child selection occurs inside Parent Portal. Workspace selection never grants permission. Server checks every request.

## Screen contract
Every screen must specify: ID, name, purpose, route, roles, permissions, navigation, desktop/tablet/mobile layout, components, fields, actions, validation, API dependencies, assets, loading/empty/error/success/disabled states, accessibility and acceptance criteria.

## Global interaction rules
Visible labels; server-side validation; preserve values after recoverable errors; prevent duplicate submissions; confirm destructive actions; show success only after server confirmation; do not expose sensitive data in URLs/logs/notification previews; status never color-only; respect reduced motion.

## Source safeguards
Current source data is DEMO. Academic year is 2027–2028; admissions CLOSED and applications disabled; hostel unavailable; affiliation and recognition IDs unassigned. Do not present invented statistics, active hostel operations or verified affiliation claims. Admission API must reject submissions while disabled.

## Screen ID prefixes
PUB public; AUTH authentication; DASH dashboards; ADM administration; ACA academics; STU student; GUA guardian; HR staff; APP admissions; ATT attendance; EXM exams; FEE finance; HOS hostel; TRN transport; LIB library; COM communication; WEL welfare; OPS operations; SYS system; SET settings.

## Definition of ready
Every screen has reviewed scope, responsive behavior, API and permission mapping, approved assets or explicit pending status, accessibility requirements, acceptance tests and an owner. Exact endpoints and permission keys must be reconciled with approved API/RBAC documents before implementation.

## Package index
See documents 01–20. All documents are drafts for review.
