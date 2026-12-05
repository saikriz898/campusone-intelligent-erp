# ANVIL International School ERP
# System Architecture Document (SAD)

**Document ID:** ANV-SAD-001  
**Version:** 1.0  
**Status:** Draft for architecture review — not approved for implementation  
**Prepared:** 05 December 2026  
**Product:** ANVIL International School Digital Platform and ERP  
**Parent documents:** PRD v1.0 (stakeholder approval pending); SRS v1.0 (draft, approval pending)  
**Institutional baseline:** `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_ERP_PROJECT_BASELINE.md` and supplied configuration JSON  
**Academic baseline:** 2027–2028  
**Environment:** DEMO  
**Location:** Pollachi, Tamil Nadu, India  
**Timezone:** Asia/Kolkata  

> **Important status note:** This document is an architecture proposal derived from the current PRD, SRS and project configuration baseline. It is not evidence that the school profile, fees, hostel, compliance claims, technical stack or architecture have been formally approved. Technology and deployment choices are recommendations pending the Technical Design Document (TDD) and project-owner approval.

---

## Document Control

| Field | Value |
|---|---|
| Document owner | Product / Project Team |
| Reviewers | Project owner, school management, lead engineer, security reviewer, QA |
| Approval authority | Authorized project owner and school management |
| Current status | Draft |
| Supersedes | None |
| Change control | Versioned review; approved changes recorded in the ADR register |

### Revision History

| Version | Date | Description | Status |
|---|---|---|---|
| 1.0 | 05-12-2026 | Initial system architecture proposal based on current project source documents | Draft |

## 1. Purpose and Architecture Scope

This document describes the proposed structural design of the ANVIL platform: its system boundaries, logical components, responsibilities, communication paths, data boundaries, security controls, integration points, deployment topology, operational qualities and major architecture decisions.

The architecture must support five connected product areas:

1. Public Website
2. Authentication and Account Access
3. School ERP
4. System Management
5. Application Settings

The system serves a school configuration spanning Pre-KG through Grade 12, with academic, administrative, financial, communication, operational and student-support capabilities. Hostel management is a conditional capability and must remain disabled until school management verifies facilities, staffing, safeguarding arrangements, policies and fees.

### 1.1 Architecture goals

- Establish clear boundaries between public and private school functions.
- Keep student, guardian, financial, HR and welfare information protected by default.
- Support role-based and record-level authorization enforced by the backend.
- Preserve data integrity across admissions, student lifecycle, attendance, examinations and finance.
- Make approvals, sensitive changes and financial actions traceable.
- Keep modules independently understandable and testable without prematurely splitting the application into microservices.
- Support responsive public, staff, parent and student experiences.
- Allow controlled integrations for messaging, payments and file storage.
- Provide an incremental path from DEMO to production without treating demo data as verified institutional data.

### 1.2 Architecture non-goals

This document does not finalize:
- Database tables, columns, indexes or complete ER diagrams.
- API endpoint paths, request/response schemas or OpenAPI definitions.
- Detailed framework/library versions, folder structures or code conventions.
- The final permission-by-permission matrix.
- Final hosting, cloud region, vendor contract or service-level agreement.
- Legal interpretations of CBSE, child-data, employment, payment or record-retention obligations.
- An approved operational policy for hostel, admissions, fee tariffs or student age eligibility.

These are handled by the TDD, Database Design, API Specification, RBAC Matrix, Security/Privacy Architecture and stakeholder approvals.

## 2. Architecture Inputs, Evidence and Constraints

### 2.1 Source documents used

| Source | Use in this SAD | Source status |
|---|---|---|
| `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_PRD_v1.0.md` | Product scope, goals, modules, workflows, risks, NFRs and delivery strategy | Review baseline; approval pending |
| `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_INTERNATIONAL_SCHOOL_ERP_SRS_v1.0.md` | System requirements, use cases, interfaces, quality requirements and acceptance criteria | Draft; approval pending |
| `docs/01_FOUNDATION_AND_PRODUCT/ANVIL_ERP_PROJECT_BASELINE.md` | Brand, institution configuration, proposed hostel and technical baseline | Review baseline; includes proposed values |
| Original configuration JSON | Source-configured institutional values and original structure | Demo configuration; not independently verified |

### 2.2 Architecture constraints

- Product is school-first; AI is optional supporting functionality, not the product identity.
- The original configuration identifies a **Day School** and `hostelAvailable: false`.
- A later configuration proposes day-and-residential operation. This is a proposed change and requires approval. Hostel modules must be feature-disabled by default.
- Admissions are configured as CLOSED and applications are disabled. The public site must reflect this and the backend must reject application submission while the window is closed.
- Institutional contact details, leadership, fees, admission dates and school claims are demo values until verified.
- CBSE affiliation/recognition identifiers are not assigned in the supplied configuration. The public site must not claim verified affiliation/recognition without evidence.
- Guardian access must be based on a school-verified relationship, not a matching surname, phone number or address.
- Role names alone are insufficient: authorization must include action, scope, relationship and record-level checks.
- Boys' and girls' hostel records must be separated by explicit access policy if hostel operations are approved.
- Financial, medical, welfare, safeguarding and identity data require stronger protection than ordinary public content.

### 2.3 Requirements interpretation

The PRD and SRS are not yet approved. If a requirement changes during review, update the parent requirement first, then assess architecture impact. A proposed architecture feature must not silently become an approved school policy.

## 3. Architecture Principles

| Principle | Application to ANVIL |
|---|---|
| Modular monolith first | One deployable backend with strict internal domain boundaries; avoid premature distributed services. |
| Secure by default | Deny access unless an explicit policy grants it. |
| Server-side authorization | UI visibility is not security; every protected operation is authorized by backend policy. |
| Privacy by design | Minimize collection, exposure, retention and external sharing of student and guardian data. |
| Domain ownership | Each module owns its business rules and writes to its own logical data domain. |
| Transaction integrity | Related business changes occur atomically where required. |
| Auditable operations | Record actor, action, target, timestamp, outcome and relevant approval context. |
| Human accountability | AI or automation cannot autonomously approve admissions, change marks, collect/refund money, decide discipline or determine student risk. |
| Configuration over hard-coding | Academic years, grading, fee schedules, cutoff dates and school policies are versioned configuration. |
| Progressive delivery | Deliver safe foundations and core school operations before optional or conditional modules. |
| Accessible experience | Support keyboard navigation, readable contrast, responsive layouts and age-appropriate journeys. |
| Observable operations | Logs, metrics, traces, alerts and health checks must support diagnosis without leaking sensitive data. |

## 4. System Context

### 4.1 External actors

- Public visitor / prospective family
- Student
- Parent / guardian
- Teacher / class teacher
- School leadership and academic administration
- Admissions and front-office staff
- Accountant / finance staff
- HR and payroll staff
- Librarian, transport and facility staff
- Hostel warden / supervisor (conditional)
- System administrator / support engineer
- External payment provider
- Email/SMS/push notification providers
- File/object storage provider
- Optional AI/LLM provider, only if approved

### 4.2 Context diagram

```mermaid
flowchart TB
    Visitor[Public visitor / prospective family]
    Student[Student]
    Guardian[Parent / verified guardian]
    Staff[Teachers and school staff]
    Admin[School leadership / administrators]
    Ops[System administrator / support]
    Pay[Payment provider]
    Msg[Email / SMS / push provider]
    Store[Object / file storage]
    AI[Optional AI provider]

    ANVIL[ANVIL International School Platform]

    Visitor -->|Public pages / enquiries| ANVIL
    Student -->|Age-appropriate portal| ANVIL
    Guardian -->|Verified child-linked portal| ANVIL
    Staff -->|Role-scoped ERP operations| ANVIL
    Admin -->|Approvals / oversight| ANVIL
    Ops -->|Platform operations| ANVIL
    ANVIL <-->|Payment status / references| Pay
    ANVIL -->|Approved notifications| Msg
    ANVIL <-->|Authorized files| Store
    ANVIL <-->|Minimized, approved requests| AI
```

### 4.3 Trust boundaries

1. **Public boundary:** anonymous visitors can access published content and submit permitted enquiries only. No private ERP data is exposed.
2. **Identity boundary:** authentication establishes the account identity; it does not automatically grant access to a student or business record.
3. **Application boundary:** backend services validate authorization, workflow state and business rules for every protected operation.
4. **Data boundary:** the database is private and reachable only by trusted application components and authorized operational tooling.
5. **Provider boundary:** payment, messaging, file storage and AI providers are external processors. Only necessary data is sent, with credentials and webhooks protected.
6. **Operations boundary:** production administration, database access, backups and secrets are restricted to named authorized operators and audited.

## 5. High-Level Logical Architecture

### 5.1 Proposed architecture style

**Recommendation: modular monolith with a layered application architecture.**

A modular monolith is appropriate for the current project stage because it keeps deployment and debugging manageable for a small project team while allowing clear domain separation. Modules communicate through defined internal interfaces and application services. They should not access each other's persistence logic directly.

Microservices are not recommended for the initial release. They introduce distributed transactions, service discovery, network failure modes, deployment overhead and operational complexity before scale or team structure justifies them.

### 5.2 Logical architecture diagram

```mermaid
flowchart TB
    subgraph Clients[Experience Layer]
      Web[Public Website]
      ERP[Staff ERP Portal]
      Parent[Parent / Guardian Portal]
      Student[Student Portal]
    end

    subgraph Edge[Edge and Access Layer]
      CDN[CDN / Static Asset Delivery]
      Gateway[HTTPS Entry / Reverse Proxy]
      Auth[Authentication and Session Handling]
    end

    subgraph App[Application Layer - Modular Monolith]
      API[API / Request Controllers]
      IAM[Identity, Roles and Policy Enforcement]
      Core[Core Platform Services]
      Public[Website and Enquiry]
      Admissions[Admissions]
      StudentDomain[Student and Guardian]
      Academic[Academics, Timetable and Attendance]
      Exam[Examinations and Results]
      Finance[Fees and Accounts]
      Operations[Transport, Library, HR, Inventory, Facilities]
      Welfare[Student Safety and Welfare]
      Hostel[Conditional Hostel Module]
      Comms[Communication and Notifications]
      Reports[Reports and Analytics]
      Admin[Administration, Settings and System Management]
      Audit[Audit and Outbox]
    end

    subgraph Data[Data and Storage Layer]
      DB[(PostgreSQL)]
      Cache[(Optional Redis Cache)]
      Files[(Private Object Storage)]
      Queue[(Background Job Queue)]
    end

    subgraph Providers[External Providers]
      Payment[Payment Gateway]
      Messaging[Email / SMS Provider]
      AIProvider[Optional AI Provider]
    end

    Clients --> CDN
    Clients --> Gateway
    Gateway --> Auth
    Gateway --> API
    API --> IAM
    API --> Core
    API --> Public
    API --> Admissions
    API --> StudentDomain
    API --> Academic
    API --> Exam
    API --> Finance
    API --> Operations
    API --> Welfare
    API --> Hostel
    API --> Comms
    API --> Reports
    API --> Admin
    Core --> DB
    Public --> DB
    Admissions --> DB
    StudentDomain --> DB
    Academic --> DB
    Exam --> DB
    Finance --> DB
    Operations --> DB
    Welfare --> DB
    Hostel --> DB
    Comms --> DB
    Reports --> DB
    Admin --> DB
    Audit --> DB
    App --> Cache
    App --> Files
    App --> Queue
    Finance <--> Payment
    Queue --> Messaging
    App --> AIProvider
```

**Diagram interpretation:** this is a logical view, not a final deployment or code-level diagram. The module list represents bounded business capabilities inside one backend application. The final TDD must define concrete runtime processes and libraries.

### 5.3 Main layers

| Layer | Responsibility | Must not do |
|---|---|---|
| Experience | Render public, staff, parent and student workflows | Enforce security only through hidden UI controls |
| Edge | HTTPS, routing, static delivery, basic request protection | Contain business authorization rules |
| Identity | Sign-in, session lifecycle, account state, MFA policy if selected | Assume identity alone grants record access |
| API / application | Validate input, orchestrate use cases, enforce policies | Put all domain rules in controllers |
| Domain modules | Own school-specific business rules and state transitions | Bypass other modules' published interfaces |
| Persistence | Store and retrieve durable records and transactions | Be directly exposed to browsers |
| Integration | Adapt external provider protocols and webhooks | Trust provider callbacks without verification |
| Operations | Logging, metrics, tracing, backup, alerting and audit | Log passwords, tokens or unnecessary student data |

## 6. Application and Domain Architecture

### 6.1 Frontend experience applications

The product has multiple experiences but may share a common frontend codebase and design system:

- **Public Website:** published school information, admissions status, approved hostel information, campus/facilities, events, enquiries and login entry.
- **Staff ERP:** operational dashboards and workflows based on staff role and assigned scope.
- **Parent/Guardian Portal:** only school-verified linked children, permitted records, fee information, communications, approvals and requests.
- **Student Portal:** grade- and age-appropriate academic information and permitted learning features.

The experiences may be implemented as route groups or separate frontend applications. The TDD must choose the exact arrangement after evaluating deployment, authentication, accessibility and maintainability.

### 6.2 Backend domain modules

| Domain module | Owns | Important dependencies |
|---|---|---|
| Identity and Access | Accounts, sessions, roles, permissions, account state | All protected modules |
| Institution and Configuration | School profile, academic year, departments, configurable policies | Most modules |
| Website and CMS | Published content, media references, page status | File storage, public enquiry |
| Admissions | Enquiries, application windows, applications, review decisions | Student, guardian, finance |
| Student Records | Student profile, enrolment, lifecycle, class placement | Guardian, academics |
| Guardian Management | Verified relationships, legal status, consents, pickup authorizations | Student, communication |
| Staff and HR | Staff profiles, employment records, leave, payroll data | Identity, finance |
| Academics | Grades, sections, subjects, timetable, curriculum structure | Student, staff |
| Attendance | Student/staff attendance, correction workflow | Academics, student, audit |
| Examinations | Assessment, marks, moderation, approval, report cards | Academics, student |
| Fees and Accounts | Fee plans, invoices/demands, payments, receipts, refunds, deposits | Student, payment adapter |
| Transport | Routes, stops, vehicles, allocation, transport fees | Student, staff |
| Library | Catalogue, issue/return, fines, inventory links | Student, staff |
| Student Safety and Welfare | Restricted incidents, medical/support records, escalation | Student, guardian, audit |
| Reception and Visitors | Visitor records, check-in/out, pickup verification | Guardian, student |
| Inventory and Facilities | Assets, stock, maintenance and facility records | Finance, operations |
| Hostel (conditional) | Buildings, rooms, beds, residents, wardens, leave, mess and complaints | Student, guardian, welfare, finance |
| Communication | Templates, announcements, delivery preferences and provider status | All modules via events |
| Reports and Analytics | Authorized reports and read models | Domain modules |
| System Management | Audit search, operational controls, imports/exports, system health | Identity, audit, operations |

### 6.3 Module boundary rules

- Each module exposes application-level operations through documented interfaces.
- A module may read another module's published query interface, but must not write directly into another module's tables.
- Shared cross-cutting services (identity, audit, file metadata, notifications, configuration) must have explicit ownership.
- Cross-module workflows use application orchestration and explicit state transitions.
- Avoid circular dependencies. For example, Finance may reference a student identifier but should not own or mutate the student profile.
- Reports should use approved query services or reporting projections, not unrestricted access to sensitive tables.
- A module being logically separate does not mean it must be a separately deployed service.

## 7. Backend Request and Business Workflow Architecture

### 7.1 Standard request lifecycle

1. Client sends an HTTPS request.
2. Edge layer applies transport-level controls and forwards the request.
3. Authentication middleware validates the session/token and account state.
4. Authorization policy evaluates role, action, scope, relationship, record state and contextual restrictions.
5. Request validation checks schema, format, size and allowed values.
6. Application service executes the use case and domain rules.
7. Repository/persistence layer performs the required database transaction.
8. Audit event and required outbox event are recorded consistently with the business transaction.
9. Response is returned with only fields the caller is allowed to see.
10. Background workers process non-blocking tasks such as notifications and report generation.

### 7.2 Example: teacher records attendance

```mermaid
sequenceDiagram
    actor Teacher
    participant UI as Staff Portal
    participant API as Backend API
    participant Policy as Authorization
    participant Attendance as Attendance Module
    participant DB as PostgreSQL
    participant Audit as Audit / Outbox
    Teacher->>UI: Open assigned class attendance
    UI->>API: Request class roster
    API->>Policy: Verify teacher, class and date scope
    Policy-->>API: Permit or deny
    API->>Attendance: Load roster and attendance state
    Attendance->>DB: Read permitted records
    DB-->>Attendance: Roster and existing status
    Attendance-->>UI: Return scoped roster
    Teacher->>UI: Submit attendance
    UI->>API: Submit attendance entries
    API->>Policy: Re-check write permission
    API->>Attendance: Validate and save
    Attendance->>DB: Transaction: save attendance
    Attendance->>Audit: Record actor and change
    Attendance-->>UI: Success / validation errors
```

### 7.3 Example: parent accesses a child's information

- Authenticate the parent account.
- Resolve active, school-verified guardian relationships.
- Confirm the relationship grants the requested access category.
- Confirm the student record is active and within the guardian's permitted scope.
- Apply field-level restrictions where necessary (for example, sensitive welfare notes).
- Record access to especially sensitive records where required.
- Return only the permitted child-specific data.

A parent must never obtain access merely by guessing a student ID or supplying a matching phone number.

### 7.4 Cross-module transactions and asynchronous work

- Use database transactions for atomic operations within the same database boundary.
- For workflows spanning modules, define an orchestrating application service and explicit pending/approved/rejected/completed states.
- Use a transactional outbox pattern for important events that must be published after a database commit.
- Make background jobs idempotent so retries do not duplicate receipts, notifications or payments.
- Do not assume distributed transaction support from external providers.

## 8. Data Architecture Overview

### 8.1 Proposed data platform

**Recommendation:** relational PostgreSQL as the primary transactional database. The project baseline proposes Neon-hosted PostgreSQL and Drizzle ORM, but final provider, ORM, region, pooling and operational settings must be confirmed in the TDD.

The relational model is appropriate for linked student/guardian relationships, enrolment, attendance, examination results, fee transactions, hostel bed allocation and approval workflows where referential integrity is important.

### 8.2 Logical data domains

1. Institution and academic configuration
2. Identity, roles, permissions and sessions
3. Students and enrolment history
4. Parents, guardians, relationships and consents
5. Staff and HR
6. Admissions and enquiries
7. Academics, classes, sections, subjects and timetable
8. Attendance
9. Examinations and results
10. Fees, invoices, payments, receipts, refunds and deposits
11. Transport
12. Library
13. Student welfare and medical/support records
14. Hostel (conditional)
15. Communication and notification delivery
16. Inventory, assets and facilities
17. Website content and media metadata
18. Audit, system events and integration records

### 8.3 Data ownership and integrity

- Every entity must have a defined owning module and lifecycle.
- Use stable internal identifiers; do not use names, phone numbers or admission numbers as database primary keys.
- Admission numbers and student IDs must be unique within their configured scope and generated by a controlled process.
- Academic year, class, section and enrolment history must be represented so historical records remain meaningful after promotion.
- Do not overwrite historical fee schedules, grading policies or academic configurations; version them with effective dates.
- Financial entries must be traceable. Corrections should use reversals/adjustments rather than destructive edits to posted transactions.
- Refundable deposits must be represented separately from earned revenue.
- Bed allocation must prevent overlapping active allocations for the same bed and date range.
- Guardian relationships must support multiple guardians per student and multiple students per guardian, with relationship type, verification state, legal/consent context and revocation history.
- Soft deletion must not be used as a substitute for a documented retention and legal deletion policy.

### 8.4 Sensitive data segregation

The data model and query policies must distinguish:
- Public institutional content
- General student/academic records
- Guardian contact and identity evidence
- Financial records
- HR/payroll records
- Medical, counselling, welfare and safeguarding records
- Hostel residence, movement and leave records
- Authentication secrets and security events

Highly sensitive data should have narrower service-level access, field-level response filtering, explicit audit requirements and encryption controls. Consider separate schemas or storage boundaries for particularly sensitive domains after threat modelling; do not assume schema separation alone provides security.

### 8.5 Database architecture diagram

```mermaid
flowchart TB
    Modules[Backend domain modules]
    Access[Data access / repositories]
    DB[(PostgreSQL primary)]
    Backup[Encrypted backups / point-in-time recovery]
    Read[Optional read replica / reporting projection]
    Object[Private object storage]
    Modules --> Access --> DB
    DB --> Backup
    DB --> Read
    Modules --> Object
```

### 8.6 Files and documents

- Store file bytes in private object storage; store metadata and access references in PostgreSQL.
- Use short-lived signed download/upload URLs or an authenticated file proxy.
- Validate file type, extension, size and content; scan uploads where supported.
- Keep public website media separate from private student/HR/welfare documents.
- Do not expose predictable public object URLs for private files.
- Log sensitive file access and administrative changes.
- Define retention, export and deletion rules for each document category.

### 8.7 Cache and search

Redis is optional and should be introduced only for measured needs such as short-lived caching, rate-limit counters, distributed locks or job coordination. PostgreSQL remains the source of truth. Do not cache sensitive student or guardian data without a documented TTL, authorization-aware key strategy and invalidation plan.

A dedicated search engine is not required for the first release unless search volume or query complexity justifies it. If introduced, index only necessary fields, enforce access filtering at query time, and support deletion/update propagation.

## 9. Identity, Authentication and Authorization Architecture

### 9.1 Authentication

Authentication establishes who is signed in. It does not determine what records they can access.

Proposed controls:
- No public self-registration for internal ERP accounts.
- Staff accounts are provisioned by an authorized administrator or controlled invitation.
- Parent/student accounts are created or activated through a school-controlled verification process.
- Secure password hashing using a modern password-hashing algorithm and managed parameters.
- Secure session lifecycle: issue, refresh/rotate where applicable, expire, revoke and terminate.
- Rate limiting and progressive protection against credential stuffing and brute force.
- Secure password reset with single-use, short-lived tokens.
- Email/phone verification where the school selects and can operate the process.
- MFA for privileged roles is strongly recommended; final mechanism and rollout must be decided in TDD.
- Session revocation after account disablement, role changes, suspected compromise or relevant guardian relationship revocation.
- Avoid storing bearer tokens in browser local storage where a safer cookie-based design is feasible.

The TDD must select the authentication implementation and document cookie, CSRF, CORS, refresh-token, session-store and MFA details.

### 9.2 Authorization model

**Recommendation:** RBAC combined with relationship-based and attribute/context-based checks.

Authorization decision inputs should include:
- User identity and account state
- Assigned roles and explicit permissions
- Action being requested
- Module and resource type
- Record ownership/assignment scope
- Class, section, department or campus scope
- Verified parent/guardian relationship
- Student age/grade access policy
- Sensitivity classification
- Workflow state and approval authority
- Hostel gender/facility boundary, if hostel is enabled
- Time-bound delegation, where approved

Example conceptual policy:

```text
ALLOW only when:
  account is active
  AND requested action is explicitly permitted
  AND record is within the user's assigned scope
  AND relationship/assignment is valid
  AND workflow state permits the action
  AND no sensitivity or segregation rule denies access
```

### 9.3 Authorization enforcement points

- Backend API middleware for coarse permission checks.
- Domain/application service for business-specific authorization.
- Repository/query layer for record-level filtering.
- Response serializer for field-level filtering.
- Background job execution context for service identity and least privilege.
- Audit layer for sensitive access and privileged changes.

Never rely only on frontend route guards, hidden navigation items or disabled buttons.

### 9.4 Special access rules

- Parent access is limited to verified linked children and permitted data categories.
- Multiple guardians and legal guardians must be supported, including access revocation and disputes.
- Student access must be age-/grade-appropriate and policy-configurable; age is derived from date of birth and configured academic-year cutoff, not hard-coded.
- Teachers see only assigned classes/students and permitted academic data.
- Finance users see necessary financial information, not unrestricted welfare or counselling notes.
- Welfare/medical records require a small, explicitly authorized group.
- Hostel wardens see only their assigned hostel/facility and operational records; boys/girls separation must be enforced if the school approves separate hostels.
- System administrators do not automatically receive unrestricted business-data access. Break-glass access, if required, must be time-limited, justified and audited.
- Role templates and custom permission bundles must be reviewed in the RBAC Matrix phase.

## 10. Integration Architecture

### 10.1 Integration principles

- Use provider adapters so business modules do not depend directly on a vendor SDK.
- Store credentials in a managed secrets facility, never in source code or frontend bundles.
- Verify signatures and authenticity for inbound webhooks.
- Make webhook handlers idempotent and record provider event identifiers.
- Use retries with backoff, dead-letter handling and operational visibility.
- Minimize personal data shared with providers.
- Define provider outage behaviour and manual fallback procedures.

### 10.2 Integration register

| Integration | Purpose | Architecture approach | Decision status |
|---|---|---|---|
| Payment gateway | Online fee payments and payment status | Payment adapter, signed webhook, reconciliation and idempotency | Provider and settlement process open |
| Email provider | Account verification, receipts and approved notices | Notification adapter and background jobs | Provider open |
| SMS provider | Time-sensitive notices and OTP if selected | Notification adapter, templates and delivery status | Provider open |
| Push notifications | Optional portal notifications | Browser/mobile push adapter | Release decision open |
| Object storage | Private documents and public media | Storage adapter, private buckets and signed URLs | Provider open |
| Optional AI/LLM | Approved assistant or summarization functions | Isolated AI gateway/adapter with redaction, policy checks and human review | Optional; approval pending |
| Import/export | Migration and reporting exchange | Validated asynchronous import/export jobs | Formats and ownership open |
| Search | Cross-record search | Database search initially; dedicated engine only if justified | Optional |

### 10.3 Payment workflow safeguards

- The backend creates a payment intent/order with a unique reference.
- The browser is redirected or receives provider checkout data without exposing secret credentials.
- Payment completion is confirmed by a verified provider callback and/or server-side status verification.
- A user-facing success redirect alone must never mark a fee as paid.
- Duplicate callbacks must not create duplicate receipts or ledger entries.
- Failed, pending, reversed and refunded states must be represented.
- Reconciliation must compare internal records with provider settlement reports.
- Manual payment entry requires permissions, evidence/reference and audit trail.

### 10.4 AI boundary (optional)

If approved, AI must be a supporting service behind a controlled adapter. It must:
- Receive only minimum necessary data.
- Enforce the same user permissions as the originating workflow.
- Avoid training or retention by external providers unless explicitly approved and contractually understood.
- Never autonomously decide admission, promotion, marks, fees, refunds, leave, discipline, medical treatment or safeguarding risk.
- Require human review before sending external messages or changing official records.
- Log prompts/outputs only under a documented privacy and retention policy; avoid logging sensitive raw content by default.
- Clearly identify generated suggestions and uncertainty.

## 11. Security Architecture

### 11.1 Security layers

1. **Transport:** HTTPS/TLS for all external traffic; secure headers and controlled CORS.
2. **Identity:** secure password storage, session controls, MFA for privileged accounts when selected.
3. **Authorization:** least privilege, record-level checks, relationship verification and deny-by-default.
4. **Application:** schema validation, output encoding, CSRF protection where cookie-based sessions are used, rate limits and safe error responses.
5. **Data:** encryption at rest where supported, encrypted backups, restricted database credentials and sensitive-field protection.
6. **Files:** private storage, signed access, upload validation and malware scanning where available.
7. **Integrations:** secret management, webhook verification, idempotency and provider isolation.
8. **Operations:** audit logs, dependency scanning, patching, incident response and restricted production access.

### 11.2 Threat areas to address

- Unauthorized access to student or guardian records.
- Parent account takeover or false guardian linking.
- Privilege escalation and insecure direct object references.
- Exposure of medical, welfare, counselling or safeguarding records.
- Fee manipulation, duplicate payments, fraudulent refunds or altered receipts.
- Attendance or marks tampering.
- Unauthorized student pickup or hostel outpass.
- Cross-hostel access, if separate residential facilities are approved.
- Malicious uploads and public exposure of private documents.
- Webhook spoofing, replay and provider compromise.
- Secrets leakage, dependency compromise and insecure deployment configuration.
- Excessive data disclosure through exports, logs, analytics or optional AI.

### 11.3 Audit architecture

Audit records should capture at least:
- Actor/service identity
- Action and target record
- Timestamp and outcome
- Request/correlation identifier
- Relevant approval or reason
- Before/after values for approved auditable fields, with sensitive values redacted
- Source channel and relevant context

Audit logs must be append-oriented and protected against ordinary user modification. Access to audit search/export must itself be permission-controlled and logged. Avoid recording passwords, tokens, payment secrets or full sensitive document contents.

### 11.4 Security design follow-up

The separate Security and Privacy Architecture must define threat model, data classification, encryption/key management, retention, incident response, vulnerability management, secure development lifecycle and security acceptance tests.

## 12. Deployment Architecture

### 12.1 Proposed deployment shape

The project configuration baseline proposes:
- Frontend: Next.js / React / TypeScript / Tailwind CSS v4
- Backend: Node.js / Express / TypeScript
- Database: PostgreSQL on Neon
- ORM: Drizzle ORM
- Frontend hosting: Vercel
- Backend hosting: Render
- File storage: Cloudinary or ImageKit
- Cache: Redis (optional)

These are proposed technical choices, not confirmed production decisions. The TDD must validate compatibility, operational requirements, cost, data location, backup/restore, security, support and provider terms before selection.

### 12.2 Environment separation

| Environment | Purpose | Data rules |
|---|---|---|
| Local development | Developer implementation and tests | Synthetic/fake data only |
| CI/test | Automated tests and build validation | Ephemeral isolated data |
| Staging/UAT | Stakeholder review and end-to-end validation | Synthetic or explicitly approved masked data |
| Production | Live school operations | Verified institutional data, strict access and backups |

Never copy production student records into local development or public preview environments by default. Use synthetic fixtures for demos.

### 12.3 Deployment diagram

```mermaid
flowchart TB
    User[Browser / device]
    CDN[Frontend hosting / CDN]
    APIHost[Backend application hosting]
    DB[(Managed PostgreSQL)]
    Object[(Private object storage)]
    Jobs[Background worker / scheduled jobs]
    Providers[Payment / email / SMS providers]
    Monitor[Logs / metrics / alerts]

    User -->|HTTPS| CDN
    User -->|HTTPS API| APIHost
    CDN --> APIHost
    APIHost --> DB
    APIHost --> Object
    APIHost --> Jobs
    Jobs --> DB
    Jobs --> Providers
    APIHost --> Providers
    APIHost --> Monitor
    Jobs --> Monitor
```

This is a logical deployment proposal. Exact regions, network paths, worker hosting, database pooling, private connectivity and provider-specific controls remain open.

### 12.4 Release and configuration controls

- Separate configuration and secrets per environment.
- Use migrations with review, backups and rollback/forward-fix plans.
- Do not run destructive schema changes without a tested recovery plan.
- Use CI checks for linting, type checks, unit tests, integration tests and build.
- Use staged deployment and health checks.
- Keep feature flags for conditional capabilities such as hostel and optional AI.
- Disable demo credentials, sample accounts and debug routes in production.
- Use explicit release approval and a rollback decision owner.

## 13. Scalability and Performance

### 13.1 Initial strategy

- Start with a single modular backend deployment and managed relational database.
- Use pagination and filtering for large lists.
- Add indexes based on measured query patterns and explain plans.
- Avoid N+1 query patterns and oversized response payloads.
- Move slow work (bulk imports, exports, notifications, report generation) to background jobs.
- Cache only low-risk, frequently read data with explicit invalidation.
- Use database connection pooling appropriate to the hosting provider.
- Monitor query latency, connection saturation, job backlog and error rates.
- Add read replicas or reporting projections only when measured read load warrants them.

### 13.2 Likely growth hotspots

- Attendance entry and daily class roster loading.
- Bulk student/guardian imports and academic-year rollover.
- Examination result processing and report-card generation.
- Fee billing cycles and payment reconciliation.
- Notification bursts during school-wide announcements.
- Document upload/download.
- Analytics and report exports.

### 13.3 Performance validation

The SRS contains proposed performance targets. The TDD and test plan must turn them into measurable tests using realistic concurrent users, data volumes, peak workflows and device/network profiles. Do not claim performance compliance until tested.

## 14. Reliability, Background Jobs and Recovery

### 14.1 Reliability patterns

- Health and readiness endpoints for application dependencies.
- Graceful handling of database/provider outages.
- Bounded retries with exponential backoff and jitter.
- Idempotent job handlers and webhook processors.
- Dead-letter or failed-job visibility with safe replay.
- Timeouts and circuit-breaker-like protection for unreliable external providers.
- Transactional outbox for durable event publication.
- Correlation IDs across API, worker and provider activity.

### 14.2 Backup and disaster recovery

The production design must define:
- Automated database backups and point-in-time recovery availability.
- Encrypted backup storage and restricted restore permissions.
- File/object storage versioning or backup strategy.
- Recovery Point Objective (RPO) and Recovery Time Objective (RTO), approved by school management.
- Restore drills and evidence that backups can actually be restored.
- Incident ownership, escalation and communication plan.
- Recovery priorities: identity/access, student safety-critical workflows, attendance/academics, finance, then secondary capabilities as agreed.

No numeric RPO/RTO is approved in the current source documents; do not invent one as a committed service level.

## 15. Observability and Operations

### 15.1 Required operational signals

- Application availability and health.
- API request rate, latency and error rate.
- Authentication failures, lockouts and suspicious activity.
- Authorization denials and unusual access patterns.
- Database latency, connection usage and storage.
- Background job throughput, age and failure count.
- Payment webhook failures and reconciliation exceptions.
- Notification delivery failures.
- File upload/download errors.
- Backup completion and restore-test status.
- Security events and audit integrity.

### 15.2 Logging rules

- Use structured logs with timestamp, severity, environment, service/module and correlation ID.
- Redact secrets, session identifiers, personal contact data and sensitive student details.
- Keep application diagnostics separate from business audit history.
- Define access, retention and deletion policies for logs.
- Never expose stack traces, SQL details or provider secrets to end users.

### 15.3 Operational runbooks

Before production, prepare runbooks for deployment/rollback, database restore, failed migrations, payment mismatch, provider outage, suspected account compromise, privacy incident, notification backlog, failed imports and emergency access revocation.

## 16. User Experience Architecture

### 16.1 Shared design system

The project baseline establishes:
- Primary navy `#142747`
- Deep navy `#0B1930`
- Burgundy `#8B3A45`
- Soft burgundy `#F5EDEF`
- Ivory `#F9F5EF`
- White `#FFFFFF`
- Slate `#64748B`
- Border `#E2E8F0`
- Inter typography
- Premium institutional visual direction; no neon/glow/circuit-board styling

A shared component and token system should be used across public and authenticated experiences, with different navigation patterns appropriate to each user group.

### 16.2 Navigation and experience boundaries

- Public pages must contain only approved published information.
- Staff ERP navigation is role- and permission-aware.
- Parent portal navigation is limited to verified child relationships.
- Student portal is age-/grade-appropriate and excludes administrative functions.
- Sensitive workflows should not expose unnecessary details in dashboard cards, notifications or browser previews.
- Mobile-responsive design is required for parent/student access and practical staff use.

### 16.3 Accessibility

The UI implementation should target WCAG 2.2 AA as a project quality goal, subject to verification. Include keyboard access, visible focus, semantic headings, labels, contrast, screen-reader support, form error association and accessible tables/dialogs.

## 17. Conditional Capabilities and Feature Flags

### 17.1 Hostel

Hostel module remains **OFF** by default. Enable only after documented approval of:
- Day/residential school classification
- Actual facilities and occupancy capacity
- Warden and supervisor staffing
- Separate boys/girls operational access policy
- Child safeguarding and emergency procedures
- Visitor, leave, outpass, pickup and curfew policies
- Medical response arrangements
- Approved fee schedules and billing calendar
- Parent communication and consent procedures

When enabled, enforce facility-scoped access, bed-allocation conflict prevention, check-in/out traceability and guardian approval rules. Proposed hostel charges in the configuration baseline are demo assumptions, not approved tariffs.

### 17.2 Optional AI functions

AI features remain OFF until purpose, provider, data handling, consent, risk review, costs and human oversight are approved. They must use the same authorization boundary as the originating module and cannot become a privileged path around normal workflows.

### 17.3 Admissions

Admissions status is configured CLOSED and `applicationsEnabled=false`. Both public UI and server-side application processing must enforce the closed state. Opening admissions requires authorized configuration change, effective dates, approved fees and published policy.

## 18. Architecture Decisions and ADR Register

The following are recommendations, not approved decisions.

| ADR | Decision topic | Current recommendation | Alternatives considered | Status |
|---|---|---|---|---|
| ADR-001 | Overall architecture style | Modular monolith | Microservices; unstructured monolith | Proposed |
| ADR-002 | Primary database | PostgreSQL | MySQL; document database as primary | Proposed |
| ADR-003 | Backend deployment | One API application initially; worker process for async jobs when needed | Per-module services | Proposed |
| ADR-004 | Frontend experience | Shared design system and codebase with separated public/staff/parent/student experiences | Separate apps from day one | Open for TDD |
| ADR-005 | Authorization | RBAC + relationship/attribute/context checks | Pure role-only RBAC | Proposed |
| ADR-006 | File storage | Private object storage with metadata in database | Database BLOBs; public media-only storage | Proposed |
| ADR-007 | Async events | Transactional outbox + idempotent workers | Synchronous-only; direct fire-and-forget | Proposed |
| ADR-008 | Cache | Add Redis only when justified by use case/measurement | No cache initially; cache from day one | Open |
| ADR-009 | Search | PostgreSQL search initially; dedicated search only if needed | Dedicated search from day one | Open |
| ADR-010 | Hostel | Feature disabled until verified and approved | Enable with initial release | Required gate |
| ADR-011 | AI | Optional isolated integration with human approval | No AI; broad AI integration | Approval pending |
| ADR-012 | Authentication implementation | Secure managed/session-based approach to be selected in TDD | Custom auth implementation; third-party identity provider | Open |
| ADR-013 | Hosting providers | Validate proposed Vercel/Render/Neon arrangement | Alternative managed platforms | Open |
| ADR-014 | Multi-school tenancy | Single-school deployment/data boundary for initial scope unless owner confirms otherwise | Multi-tenant SaaS | Open; critical scope question |

### 18.1 ADR acceptance template

Each ADR should record:
- Identifier and title
- Context/problem
- Decision and rationale
- Alternatives considered
- Security/privacy implications
- Operational and cost implications
- Consequences and migration path
- Owner, date and approval status

## 19. Risks and Architecture Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| PRD/SRS not approved | Architecture may be based on changing requirements | Obtain parent-document approval and maintain traceability |
| Demo data mistaken for real school data | False public claims or incorrect operations | Data provenance labels, verification checklist and production data review |
| Unauthorized guardian linkage | Child privacy and safety harm | School verification, multi-guardian model, revocation and audit |
| Role-only access model | Cross-class or cross-student data exposure | Relationship-, scope- and record-level authorization |
| Sensitive welfare data broadly accessible | Serious privacy and safeguarding risk | Restricted domain access, field filtering and audit |
| Finance records edited destructively | Accounting inconsistency | Immutable posted transactions, reversals and reconciliation |
| Payment callback spoofing/replay | Incorrect fee status or duplicate receipts | Signature verification, idempotency and server-side confirmation |
| Hostel policy/facilities not verified | Unsafe or invalid residential operations | Keep module disabled until formal approval |
| AI provider receives excess student data | Privacy and compliance exposure | Optional feature gate, minimization, provider review and human oversight |
| Premature microservices | Delivery and operational complexity | Modular monolith initially |
| Provider outage | Payment, messaging or file workflow disruption | Adapters, retries, queueing and manual fallback |
| Backups never tested | Irrecoverable data loss | Scheduled restore drills and documented RPO/RTO |
| No data migration plan | Poor data quality and duplicate records | Mapping, validation, dry runs and reconciliation |
| Unclear tenancy model | Costly architecture rework | Confirm single-school vs multi-school scope before schema design |

## 20. Open Architecture Questions — Must Resolve Before TDD Sign-off

1. Is the product strictly for one ANVIL school, or is it intended to become a multi-school ERP/SaaS platform?
2. Is the official school classification Day School or Day and Residential School? The original source says Day School; residential is a proposed extension.
3. Which authentication method and identity provider, if any, will be used? Is MFA mandatory for administrators?
4. Are parent/student accounts activated by invitation, verified phone/email, school-issued credentials or a combination?
5. Which payment provider and settlement/reconciliation process are approved?
6. Which email/SMS providers, sender identities and notification templates are approved?
7. Which private object-storage provider and region are acceptable for student documents?
8. What are the school-approved data retention, deletion, consent and privacy policies?
9. What recovery objectives (RPO/RTO), availability expectations and support hours are required?
10. Who can approve fee changes, refunds, marks publication, attendance corrections and student pickup exceptions?
11. What exact class/section/subject/timetable rules and academic-year rollover process apply?
12. What are the approved student-age cutoff and exception rules, and which authority validates them?
13. What are the final hostel operating policies, if residential capability is required?
14. Is optional AI approved? Which use cases, data classes and provider terms are permitted?
15. Are external integrations required for accounting, transport GPS, biometric attendance, government reporting or learning platforms?
16. What data migration sources exist, who owns cleansing, and which historical records must be imported?
17. What is the expected number of students, guardians, staff, concurrent users, campuses and annual data growth?
18. What are the required languages beyond en-IN/English, if any?
19. What are the production support, incident escalation and release approval responsibilities?
20. Which compliance obligations and contractual requirements have been reviewed by qualified school/legal stakeholders?

## 21. Missing Items Identified in the Current Project Baseline

The PRD, SRS and configuration provide a strong functional starting point. The following are not sufficiently defined to finalize architecture and should be added to the project documentation:

### 21.1 Product and operational scope gaps

- Single-school vs multi-school tenancy and future SaaS intent.
- Campus/branch model, if more than one campus is possible.
- Expected student, guardian, staff, visitor and concurrent-user volumes.
- Data migration sources, ownership, cleanup, duplicate resolution and acceptance.
- Support hours, helpdesk ownership, escalation and service-level expectations.
- Production data ownership and school-side system administrator responsibilities.

### 21.2 Business workflow gaps

- Detailed approval authority matrix and maker-checker controls.
- Academic-year rollover, promotion, detention, transfer, withdrawal and re-admission rules.
- Timetable conflict resolution and substitute teacher workflow.
- Fee waiver, scholarship, discount, installment, late fee, cancellation, refund and reconciliation policies.
- Parent/guardian dispute, legal custody, access revocation and emergency-contact procedures.
- Student pickup exception and emergency release workflow.
- Incident severity, safeguarding escalation and case closure.
- Document verification, expiry and re-verification rules.
- Hostel occupancy, curfew, emergency evacuation and missing-student response if enabled.

### 21.3 Data and compliance gaps

- Approved data classification and field-level sensitivity catalogue.
- Data retention schedules by record category.
- Consent and privacy notice requirements, including guardian/child flows.
- Data subject access/correction/export/deletion handling as applicable.
- Data residency and provider contractual requirements.
- Legal review of child-data, education, employment, payment and record-keeping obligations.
- Official evidence for school identity, leadership, address, curriculum and affiliation claims.
- Financial accounting, tax, invoice and receipt requirements confirmed by the school's accountant.

### 21.4 Technical and operational gaps

- Final tenancy model and environment topology.
- Authentication/session/MFA implementation.
- API versioning, rate limits, idempotency and error contract.
- Database backup, restore, migration and retention policy.
- RPO/RTO and availability targets.
- Secrets management, key rotation and access review.
- Monitoring, alerting, incident response and audit retention.
- Accessibility test plan and supported browser/device matrix.
- Load-test volumes and peak-season performance acceptance.
- Integration provider selection and outage fallback.
- CI/CD approvals, rollback and release ownership.

These gaps do not invalidate this SAD draft. They prevent it from being treated as a final implementation-ready architecture until decisions are recorded.

## 22. Architecture Validation and Acceptance

The architecture review should verify:

- [ ] PRD and SRS versions are reviewed and approved or explicitly baselined.
- [ ] Every major SRS domain has a mapped architecture component.
- [ ] Public and private trust boundaries are clear.
- [ ] Modular monolith recommendation is accepted or replaced with a documented rationale.
- [ ] Module ownership and dependency rules are reviewed.
- [ ] Parent/guardian relationship authorization is enforceable server-side.
- [ ] Student age/grade policy is configurable and not hard-coded.
- [ ] Financial transaction and payment integrity controls are defined.
- [ ] Sensitive welfare, HR and medical access boundaries are defined.
- [ ] Hostel remains disabled until its approval gate is satisfied.
- [ ] AI remains optional and subject to data minimization and human review.
- [ ] Database, file storage and external integration boundaries are documented.
- [ ] Environment separation, secrets and production access are addressed.
- [ ] Backup/restore, monitoring, incident response and RPO/RTO owners are identified.
- [ ] Open questions have owners and target decision dates.
- [ ] ADRs are accepted and architecture diagrams are updated.

## 23. Downstream Engineering Documents

After SAD review, prepare these documents in order:

1. **Technical Design Document (TDD):** exact stack, runtime, repository structure, libraries, authentication/session implementation, validation, error contracts, logging, testing and CI/CD.
2. **Database Design Document:** entities, relationships, constraints, indexes, migrations, data dictionary and ERD.
3. **API Specification:** endpoints, schemas, authorization requirements, error codes, pagination, idempotency and webhooks.
4. **RBAC Permission Matrix:** roles, permissions, record scopes, sensitive-field rules and approval authorities.
5. **Workflow and Business Rules Specification:** state machines, approvals, exceptions and audit events.
6. **Security and Privacy Architecture:** threat model, data classification, retention, consent, encryption, incident response and security tests.
7. **UI/UX Design System and Screen Specification:** navigation, layouts, components, responsive behavior and accessibility.
8. **Testing and Quality Strategy:** unit, integration, E2E, security, accessibility, performance and recovery tests.
9. **Infrastructure and Deployment Plan:** environments, hosting, network, secrets, backups, monitoring and release/rollback.
10. **Implementation Roadmap:** milestones, dependencies, owners, estimates and acceptance gates.

## 24. Development Readiness Gate

Development must not begin merely because this SAD exists. The project owner should authorize implementation only after:

- PRD and SRS are approved or formally baselined.
- SAD decisions and unresolved questions are accepted.
- TDD and database/API/RBAC/workflow specifications are reviewed.
- Security/privacy controls and child-safety requirements are testable.
- UX flows and key screens are approved.
- Testing, deployment, backup and operational ownership are planned.
- Demo data and unverified institutional values are clearly separated from production data.
- Conditional features (hostel and AI) are disabled unless separately approved.

## 25. Review and Approval Record

| Role | Name | Decision | Date | Comments |
|---|---|---|---|---|
| Project Owner | Pending | Pending | Pending | |
| School Management Representative | Pending | Pending | Pending | |
| Lead Engineer / Architect | Pending | Pending | Pending | |
| Security / Privacy Reviewer | Pending | Pending | Pending | |

**Current decision:** Draft only. No implementation approval is implied.

---

## Appendix A — Requirement-to-Architecture Traceability (High Level)

| Requirement area in SRS | Architecture location |
|---|---|
| Public website and admissions status | Sections 4, 6, 10, 17 |
| Authentication and account management | Section 9 |
| User, role and permission management | Section 9 |
| Institution and configuration | Sections 6, 8 |
| Admissions and student lifecycle | Sections 6, 7, 8 |
| Guardian management and portals | Sections 7, 9 |
| Academics and attendance | Sections 6, 7 |
| Examinations and results | Sections 6, 7 |
| Fees, payments and refunds | Sections 6, 10, 11 |
| Transport, library, HR and payroll | Sections 6, 8 |
| Communication and notifications | Sections 6, 10, 14 |
| Student safety and welfare | Sections 8, 9, 11 |
| Reception, inventory and facilities | Sections 6, 8 |
| Conditional hostel | Sections 2, 6, 9, 17 |
| Reports and analytics | Sections 6, 8, 13 |
| System management and settings | Sections 6, 11, 15 |
| Non-functional requirements | Sections 11–16 |
| Backup, recovery and operations | Sections 14–15 |

## Appendix B — Glossary

| Term | Meaning |
|---|---|
| ADR | Architecture Decision Record |
| API | Application Programming Interface |
| RBAC | Role-Based Access Control |
| ABAC | Attribute-Based Access Control |
| RPO | Recovery Point Objective |
| RTO | Recovery Time Objective |
| Outbox pattern | Persisting an event in the same transaction as business data, then publishing it asynchronously |
| Modular monolith | One deployable application with explicit internal module boundaries |
| Feature flag | Controlled switch to enable/disable a capability without changing the application code |
| Record-level authorization | Permission determined partly by the specific record and user's relationship/scope |

---
**End of document — ANVIL System Architecture Document v1.0**
