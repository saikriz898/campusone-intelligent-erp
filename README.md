<div align="center">

<img src="public/assets/branding/anvil-school-logo.png" alt="ANVIL International School – demo institution logo" width="420" />

<sub>Demo institution: ANVIL International School</sub>

# CampusOne

### Intelligent School ERP

**One Campus. One Platform. One Intelligent Future.**

An AI-powered EdTech SaaS platform that connects institutional operations through real-time data, intelligent automation, and permission-aware AI assistance.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

</div>

> **Status note.** Badges and stack entries reflect the project baseline. Items are labelled **Implemented**, **In progress**, or **Planned** throughout this document. Nothing is marked Implemented without evidence in the source code.

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Product Features](#product-features)
3. [AI-Powered Intelligence](#ai-powered-intelligence)
4. [Technology Stack](#technology-stack)
5. [System Architecture](#system-architecture)
6. [Repository Structure](#repository-structure)
7. [Getting Started](#getting-started)
8. [Environment Variables](#environment-variables)
9. [Security Architecture](#security-architecture)
10. [Development Roadmap](#development-roadmap)
11. [Testing and Quality](#testing-and-quality)
12. [Deployment](#deployment)
13. [Screenshots](#screenshots)
14. [Documentation](#documentation)
15. [Contributing](#contributing)
16. [License](#license)
17. [Author and Project Information](#author-and-project-information)

---

## Project Overview

**CampusOne** is an independent, AI-powered School ERP product. It brings admissions, academics, attendance, examinations, finance, and communication into one secure platform, with an AI assistant layered on top of live institutional data.

**Problem it solves.** Schools commonly run on disconnected tools: spreadsheets, paper registers, separate fee systems, and messaging apps. This fragments data, slows reporting, and makes it hard for leadership to see the whole institution.

**Who uses it.**

| Role | Primary use |
| --- | --- |
| Administrators | Institution-wide configuration, oversight, and reporting |
| Teachers and staff | Attendance, assessments, and class management |
| Students | Timetables, results, and announcements |
| Parents | Progress, attendance, fees, and communication |

**Why an intelligent ERP.** Natural-language access to authorized data, AI-assisted reporting, and controlled automation reduce manual effort while keeping people in control of sensitive decisions.

**Demo institution.** **ANVIL International School** is the demonstration institution configured for this project. CampusOne is the product; ANVIL International School is sample tenant data used to demonstrate it. Demo content is illustrative and is not verified institutional information.

---

## Product Features

| Category | Capabilities | Status |
| --- | --- | --- |
| **Core ERP** | Institution setup, academic years, classes and sections | Planned |
| **Student Management** | Admissions, profiles, enrolment records | Planned |
| **Staff Management** | Staff profiles, roles, assignments | Planned |
| **Academic Management** | Subjects, timetables, curriculum mapping | Planned |
| **Attendance** | Daily and period attendance, absence reports | Planned |
| **Examinations** | Exam scheduling, marks entry, report cards | Planned |
| **Fees and Finance** | Fee structures, invoicing, payment tracking | Planned |
| **Parent and Student Portals** | Self-service dashboards | Planned |
| **Communication** | Announcements and notifications | Planned |
| **Reports and Analytics** | Operational dashboards and exports | Planned |
| **AI-Powered Assistance** | Conversational assistant over live ERP data | Planned |
| **Security and Administration** | Authentication, RBAC, audit logging | Planned |

> Update the **Status** column per module as implementation is verified.

---

## AI-Powered Intelligence

The AI layer is designed so that **operational answers always come from authorized application APIs and current database records, never from model memory.**

| Capability | Description | Status |
| --- | --- | --- |
| Conversational assistant | Chat interface for staff, students, and parents | Planned |
| Natural-language interaction | Plain-language questions mapped to ERP operations | Planned |
| Live ERP retrieval | Real-time data fetched through authorized APIs | Planned |
| Permission-aware tools | Every AI tool call runs with the requesting user's permissions | Planned |
| AI-assisted reporting | Draft summaries and reports from live data | Planned |
| Document knowledge retrieval | Policies and handbooks searchable via RAG | Planned |
| Controlled AI actions | AI proposes actions through typed, validated tools | Planned |
| Human approval workflows | Sensitive operations require explicit human confirmation | Planned |

**Design principles**

- The AI never queries the database directly; it calls the same authorized APIs as the UI.
- A user can only retrieve what their role permits.
- Write operations are proposed, validated, and approved before execution.
- Institutional documents use Retrieval-Augmented Generation (RAG); live operational data uses API tools.

---

## Technology Stack

### Project baseline

> Verify each entry against `package.json` and workspace manifests, then update its status.

| Layer | Technology | Status |
| --- | --- | --- |
| Frontend | Next.js, React, TypeScript, Tailwind CSS | Verify |
| Backend | Node.js, Express.js, TypeScript | Verify |
| Database | PostgreSQL, Drizzle ORM, Neon | Verify |
| Infrastructure | Redis, Vercel, Render | Planned |
| AI | LLM API integration | Planned |

---

## System Architecture

The diagram shows the **target architecture**. Components are conceptual until marked implemented in the roadmap.

```mermaid
flowchart TD
    UI["User Interface"] --> AUTH["Authentication and RBAC"]
    AUTH --> API["Backend API"]
    API --> SVC["Business Services"]
    SVC --> DB[("PostgreSQL")]

    AI["AI Assistant"] --> ORCH["AI Orchestration"]
    ORCH --> TOOLS["Permission-Aware Tools"]
    TOOLS --> API
    ORCH --> RAG["Document Knowledge (RAG)"]
    ORCH --> APPROVAL["Human Approval for Sensitive Actions"]
    APPROVAL --> TOOLS
```

---

## Repository Structure

> Replace this section with the real directory tree from the repository. Do not list folders that do not exist.

```text
campusone-intelligent-erp/
├── .gitignore
├── README.md
├── anvil-school-config.json
└── docs/
    ├── 01_FOUNDATION_AND_PRODUCT/
    ├── 02_ARCHITECTURE_AND_DESIGN/
    ├── 03_DATABASE/
    ├── 04_API/
    ├── 05_SECURITY_AND_RBAC/
    ├── 06_WORKFLOWS_AND_BUSINESS_RULES/
    ├── 07_UI_UX/
    ├── 08_IMPLEMENTATION_AND_EXECUTION/
    ├── 09_TESTING_AND_QUALITY/
    ├── 10_GOVERNANCE_AND_SCHOOL_POLICIES/
    └── audit/
```

> **Note:** `public/assets/branding/anvil-school-logo.png` is referenced in the header above as a placeholder; no image or media assets are currently present in the repository.

---

## Getting Started

> Commands below must be confirmed against the repository's `package.json` scripts. Entries marked **Requires configuration** are not yet verified.

### Prerequisites

- Node.js and a package manager. Required versions: **Requires configuration**
- A PostgreSQL database (for example Neon)
- Git

### Installation

```bash
git clone https://github.com/saikriz898/campusone-intelligent-erp.git
cd campusone-intelligent-erp
```

| Step | Command |
| --- | --- |
| Install dependencies | Requires configuration |
| Configure environment | Copy `.env.example` to `.env` if present, then fill in values |
| Database migrations | Requires configuration |
| Start development server | Requires configuration |
| Open the application | Requires configuration (URL and port) |

---

## Environment Variables

Document variables from the actual `.env.example`. Never commit real values.

| Variable | Purpose | Required |
| --- | --- | --- |
| `DATABASE_URL` | PostgreSQL connection string | Verify |
| _Additional variables_ | Authentication, AI provider, Redis | Verify |

**Do not commit** API keys, database passwords, authentication secrets, or private tokens. Keep `.env` in `.gitignore`.

---

## Security Architecture

| Control | Description | Status |
| --- | --- | --- |
| Authentication | Verified user identity for every session | Planned |
| Role-Based Access Control | Permissions by role (admin, teacher, student, parent) | Planned |
| Resource-level authorization | Ownership and relationship checks on each record | Planned |
| API validation | Schema validation on all inputs | Planned |
| Secure session handling | Secure, expiring sessions | Planned |
| Data protection | Encryption in transit and safe handling of personal data | Planned |
| Audit logging | Traceable record of sensitive actions | Planned |
| AI permission enforcement | AI tools inherit the requesting user's permissions | Planned |
| Human approval | Confirmation required for sensitive AI-proposed actions | Planned |

---

## Development Roadmap

No item is marked complete without implementation evidence.

- [ ] **Project Foundation** — repository, tooling, conventions
- [ ] **Core ERP Development** — institution, students, staff
- [ ] **Authentication and Authorization** — login, RBAC, resource-level checks
- [ ] **Academic Modules** — classes, timetables, attendance, examinations
- [ ] **Finance Modules** — fee structures, invoicing, payments
- [ ] **AI Assistant** — conversational interface, permission-aware tools, RAG
- [ ] **Intelligent Automation** — reporting, approval workflows
- [ ] **Testing and Security** — automated tests, security review
- [ ] **Production Deployment** — hosting, monitoring, backups

---

## Testing and Quality

| Area | Command | Status |
| --- | --- | --- |
| Unit testing | Requires configuration | Verify |
| Integration testing | Requires configuration | Verify |
| End-to-end testing | Requires configuration | Verify |
| Linting | Requires configuration | Verify |
| Type checking | Requires configuration | Verify |
| Build validation | Requires configuration | Verify |

---

## Deployment

Target deployment approach (not yet confirmed as configured):

| Component | Target | Status |
| --- | --- | --- |
| Frontend | Vercel | Planned |
| Backend | Render | Planned |
| Database | Neon (PostgreSQL) | Planned |
| Cache | Redis | Planned |
| Configuration | Environment variables set per platform | Planned |

---

## Screenshots

_No application screenshots have been added yet._

Add real screenshots to `docs/screenshots/` and reference them here. Do not use mock-ups presented as the live application.

---

## Documentation

Link each document here once the file exists in the repository.

| Document | Location |
| --- | --- |
| Product Requirements Document | [PRD v1.0](docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_PRD_v1.0.md) |
| Software Requirements Specification | [SRS v1.0](docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_SRS_v1.0.md) |
| Project Baseline | [Project Baseline](docs/01_FOUNDATION_AND_PRODUCT/ANVIL_ERP_PROJECT_BASELINE.md) |
| Architecture Documentation | [System Architecture v1.0](docs/02_ARCHITECTURE_AND_DESIGN/ANVIL_INTERNATIONAL_SCHOOL_ERP_SYSTEM_ARCHITECTURE_v1.0.md) |
| AI Architecture Specification | [AI ERP Architecture v1.0](docs/02_ARCHITECTURE_AND_DESIGN/ANVIL_AI_POWERED_ERP_ARCHITECTURE_AND_IMPLEMENTATION_SPEC_v1.0.md) |
| Database Documentation | [Database Design v1.0](docs/03_DATABASE/ANVIL_INTERNATIONAL_SCHOOL_ERP_DATABASE_DESIGN_DOCUMENT_v1.0.md) |
| API Documentation | [API Specification v1.0](docs/04_API/ANVIL_INTERNATIONAL_SCHOOL_ERP_API_SPECIFICATION_v1.0.md) |
| Security & RBAC Documentation | [RBAC Permission Matrix v1.0](docs/05_SECURITY_AND_RBAC/ANVIL_INTERNATIONAL_SCHOOL_ERP_RBAC_PERMISSION_MATRIX_v1.0.md) |
| UI/UX Page Inventory | [Complete Application Page Inventory v1.0](docs/07_UI_UX/CAMPUSONE_COMPLETE_PAGE_INVENTORY_v1.0.md) |
| Public Website UI/UX Floorplan | [Public Website UI/UX Floorplan v1.0](docs/07_UI_UX/CAMPUSONE_ANVIL_PUBLIC_WEBSITE_UI_UX_FLOORPLAN_v1.0.md) |
| Implementation Roadmap | [Master Implementation Plan](docs/08_IMPLEMENTATION_AND_EXECUTION/MASTER_IMPLEMENTATION_PLAN.md) |
| Repository Audit Report | [Repository Audit Report](docs/audit/REPOSITORY_AUDIT_REPORT.md) |

---

## Contributing

1. Fork the repository and create a branch: `git checkout -b feature/your-feature`.
2. Keep changes focused and follow the existing code style.
3. Run linting, type checking, and tests before committing.
4. Use clear, descriptive commit messages.
5. Open a pull request describing the change and its motivation.

Never commit secrets or personal data.

---

## License

A license has not yet been specified for this project. Until one is added, all rights are reserved by the project owner.

---

## Author and Project Information

| | |
| --- | --- |
| **Product** | CampusOne – Intelligent School ERP |
| **Repository** | `campusone-intelligent-erp` |
| **Category** | AI-Powered EdTech SaaS |
| **Demo institution** | ANVIL International School |
| **Owner** | `saikriz898` ([GitHub](https://github.com/saikriz898)) |

The ANVIL International School name and logo are used only to demonstrate CampusOne and remain the property of their respective owner.

---

<div align="center">

**CampusOne — One Campus. One Platform. One Intelligent Future.**

</div>
