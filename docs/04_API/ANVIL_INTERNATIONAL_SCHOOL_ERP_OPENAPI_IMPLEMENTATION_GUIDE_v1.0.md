# ANVIL International School ERP
# OpenAPI Implementation Guide

**Version:** 1.0  
**Status:** Draft for review — implementation guidance  
**Target:** OpenAPI 3.1.x (confirm toolchain compatibility before adoption)

## 1. Purpose

This guide explains how the approved API specification and endpoint catalogue should be converted into an OpenAPI contract, validated in CI, used to generate documentation and optionally generate typed clients. It does not itself define the final complete machine-readable OpenAPI file.

## 2. Contract-first workflow

```mermaid
flowchart TD
  REQ[Approved PRD / SRS] --> API[Reviewed API Specification]
  API --> CATALOG[Endpoint Catalogue]
  CATALOG --> OAS[OpenAPI YAML]
  OAS --> REVIEW[Contract Review]
  REVIEW --> LINT[Lint and Validate]
  LINT --> TEST[Contract and Integration Tests]
  TEST --> IMPLEMENT[Express Routes and Services]
  IMPLEMENT --> DRIFT[Detect Contract Drift]
  DRIFT --> RELEASE[Versioned API Documentation]
```

Recommended sequence:
1. Resolve API open decisions that affect contract shape.
2. Assign stable operation IDs and permission keys.
3. Define schemas and endpoint operations in OpenAPI.
4. Validate and lint the document.
5. Review security requirements and response codes.
6. Implement Express handlers against the contract.
7. Add request/response contract tests.
8. Generate documentation and optional typed clients.
9. Fail CI on invalid or materially drifting contracts.

## 3. Proposed repository placement

```text
apps/
  api/
    src/
      modules/
      middleware/
      app.ts
      server.ts
packages/
  contracts/
    openapi/
      openapi.yaml
      paths/
      schemas/
      responses/
      parameters/
    src/
      generated/
docs/
  api/
    API_SPECIFICATION.md
    API_ENDPOINT_CATALOG.md
    API_ERROR_CODES.md
```

This is a proposed organization and should be reconciled with the approved monorepo structure in the TDD.

## 4. OpenAPI document structure

Recommended top-level structure:

```yaml
openapi: 3.1.0
info:
  title: ANVIL International School ERP API
  version: 1.0.0
  description: Versioned REST API contract for ANVIL.
servers:
  - url: https://api.example.invalid/api/v1
    description: Placeholder only; replace after domain approval.
tags:
  - name: Authentication
  - name: Admissions
  - name: Students
  - name: Guardians
  - name: Academics
  - name: Attendance
  - name: Examinations
  - name: Finance
  - name: Staff
  - name: Transport
  - name: Library
  - name: Communication
  - name: Welfare
  - name: Hostel
  - name: Operations
  - name: Files
  - name: Reports
  - name: System
paths: {}
components:
  schemas: {}
  parameters: {}
  responses: {}
  securitySchemes: {}
```

The server URL above is a placeholder and must not be used as a real deployment endpoint.

## 5. Security schemes

The final scheme depends on the authentication/session decision.

For cookie-based sessions, document an API key-style cookie security scheme for the session cookie, but never publish cookie values or secrets:

```yaml
components:
  securitySchemes:
    sessionCookie:
      type: apiKey
      in: cookie
      name: __Host-anvil_session
```

The actual cookie name, domain, path, SameSite, Secure, HttpOnly and CSRF behavior must be finalized with the selected authentication architecture. Do not copy this illustrative cookie name into production without review.

If a bearer-token design is selected instead, document the actual reviewed HTTP bearer scheme and its lifecycle. Do not define both casually; select one coherent model.

## 6. Reusable schemas

Define shared schemas for:
- `ApiSuccess`
- `ApiError`
- `ValidationIssue`
- `RequestMeta`
- `PaginationMeta`
- `PageInfo`
- `Uuid`
- `Date`
- `DateTime`
- `Money`
- `FileAssetSummary`
- workflow status values where stable.

Use explicit request and response schemas. Avoid `additionalProperties: true` for sensitive domain payloads unless a specific extensibility need is documented.

## 7. Example operation

Illustrative login operation only:

```yaml
paths:
  /auth/sessions:
    post:
      operationId: createSession
      tags: [Authentication]
      summary: Authenticate a user and create a session
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              required: [loginIdentifier, password]
              properties:
                loginIdentifier:
                  type: string
                  maxLength: 254
                password:
                  type: string
                  format: password
                  writeOnly: true
      responses:
        "200":
          description: Authenticated; secure session cookie is set
          headers:
            Set-Cookie:
              description: Secure session cookie; exact attributes depend on deployment.
              schema:
                type: string
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/SessionCreated"
        "401":
          $ref: "#/components/responses/InvalidCredentials"
        "429":
          $ref: "#/components/responses/RateLimited"
```

Do not include real credentials or secret examples.

## 8. Endpoint documentation requirements

Each operation must specify:
- unique `operationId`;
- tag/domain;
- summary and description;
- security requirements;
- permission key and record scope in description or extension metadata;
- path/query/header parameters;
- request body schema;
- success response schema;
- possible error responses;
- idempotency behavior;
- audit behavior;
- state transition/business rules;
- rate-limit category;
- pagination contract if collection;
- examples using synthetic data only.

Suggested vendor extension (internal documentation convention):

```yaml
x-anvil-authorization:
  permission: students.read
  recordScope: verified-relationship-or-assigned-school-scope
x-anvil-audit:
  event: student.profile.read
x-anvil-idempotency:
  required: false
```

These extensions are project conventions, not standard OpenAPI fields.

## 9. Validation and tooling

Select and pin compatible tooling during implementation freeze. Candidate workflow:
- OpenAPI parser/validator to catch structural errors.
- Spectral or equivalent lint rules for naming, descriptions, security and response consistency.
- Swagger UI or Redoc for review documentation.
- Generated TypeScript client only if generation quality and runtime validation are acceptable.
- Contract tests to verify implementation matches schemas.

Do not let generated client types replace runtime validation at the API boundary.

## 10. CI quality gates

A pull request changing the API contract should:
1. parse and validate OpenAPI;
2. run lint rules;
3. detect breaking changes against the released contract;
4. run contract tests for affected endpoints;
5. verify every protected operation has security metadata;
6. verify every operation documents expected errors;
7. verify no secret, real student record or production URL appears in examples;
8. require API owner review for breaking changes.

## 11. Breaking-change policy

Breaking changes include:
- removing or renaming a field/endpoint;
- changing field type or meaning;
- making optional input required;
- changing response semantics;
- changing authorization behavior in a way that breaks clients;
- changing pagination semantics;
- changing workflow states incompatibly.

Prefer additive changes. For unavoidable breaks, introduce a new version or an explicitly approved migration/deprecation window. Monitor clients before removal.

## 12. Security review checklist

- Is the endpoint public or protected?
- Is the security scheme correct?
- Is permission plus record scope documented?
- Could an identifier be used to access another student's record?
- Are guardian relationship and revocation states checked?
- Are welfare/medical/payroll/finance fields excluded from broad schemas?
- Are file downloads authorization-checked?
- Is the endpoint idempotent or protected against duplicate retries?
- Are webhook signatures and replay protection defined?
- Are pagination, filters and exports bounded?
- Are examples synthetic and free of PII/secrets?
- Does the endpoint emit an appropriate audit event?

## 13. Readiness gate

Do not generate the full OpenAPI YAML until:
- API specification review is complete;
- endpoint catalogue is reconciled with approved RBAC matrix;
- authentication/session design is selected;
- attendance model is decided;
- payment and file provider contracts are known where relevant;
- request/response schemas are agreed;
- open decisions are either resolved or explicitly isolated behind feature gates.
