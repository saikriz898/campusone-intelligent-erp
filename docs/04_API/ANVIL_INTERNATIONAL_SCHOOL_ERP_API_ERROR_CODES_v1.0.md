# ANVIL International School ERP
# API Error Codes and Response Standards

**Version:** 1.0  
**Status:** Draft for review — not approved  
**Base path:** `/api/v1`

## 1. Standard error response

```json
{
  "error": {
    "code": "VALIDATION_FAILED",
    "message": "One or more fields need attention.",
    "details": [
      {
        "field": "dateOfBirth",
        "code": "INVALID_DATE",
        "message": "Enter a valid date."
      }
    ]
  },
  "meta": {
    "requestId": "req_example_05"
  }
}
```

### Rules

- `code` is a stable machine-readable identifier.
- `message` is safe for display and must not disclose protected information.
- `details` is optional and contains field/action-level issues.
- `requestId` correlates the response with internal logs.
- Never return stack traces, SQL errors, filesystem paths, secrets, session tokens or private record contents.
- Error messages must not reveal whether an account exists during login or password reset.
- A resource may return `404` rather than `403` when revealing its existence would disclose protected information.

## 2. HTTP status mapping

| HTTP | Meaning | Example |
|---|---|---|
| 400 | Malformed request | Invalid JSON or malformed query |
| 401 | Authentication required/invalid | Missing or expired session |
| 403 | Authenticated but forbidden | Missing permission |
| 404 | Not found or intentionally concealed | Unknown/out-of-scope resource |
| 409 | Conflict | Duplicate, state conflict, concurrency |
| 413 | Payload too large | Upload exceeds limit |
| 415 | Unsupported media type | Unsupported upload content |
| 422 | Semantically invalid | Business rule violation |
| 429 | Rate limited | Too many attempts |
| 500 | Internal failure | Unexpected error |
| 502 | Upstream failure | Invalid provider response |
| 503 | Temporarily unavailable | Maintenance/dependency outage |
| 504 | Upstream timeout | Provider timeout |

## 3. General request and validation errors

| Code | HTTP | Meaning |
|---|---:|---|
| `MALFORMED_REQUEST` | 400 | Request syntax is invalid |
| `INVALID_QUERY_PARAMETER` | 400 | Query parameter is unsupported or malformed |
| `VALIDATION_FAILED` | 422 | One or more fields failed validation |
| `REQUIRED_FIELD_MISSING` | 422 | Required field was omitted |
| `INVALID_FIELD_VALUE` | 422 | Value is outside accepted domain |
| `INVALID_DATE` | 422 | Date/time is invalid |
| `INVALID_IDENTIFIER` | 422 | Identifier format is invalid |
| `UNSUPPORTED_MEDIA_TYPE` | 415 | Content type is unsupported |
| `PAYLOAD_TOO_LARGE` | 413 | Request body/upload exceeds configured maximum |
| `UNSUPPORTED_FILE_TYPE` | 422 | File type is not allowed |
| `FILE_SCAN_REJECTED` | 422 | File did not pass security scanning |

## 4. Authentication and account errors

| Code | HTTP | Meaning |
|---|---:|---|
| `AUTHENTICATION_REQUIRED` | 401 | Protected route requires login |
| `INVALID_CREDENTIALS` | 401 | Credentials are invalid; generic response |
| `SESSION_EXPIRED` | 401 | Session expired |
| `SESSION_REVOKED` | 401 | Session was revoked |
| `ACCOUNT_INACTIVE` | 401 | Account cannot authenticate; avoid exposing extra account detail |
| `ACCOUNT_LOCKED` | 429 | Temporary authentication lockout |
| `VERIFICATION_REQUIRED` | 403 | Required account verification incomplete |
| `RESET_TOKEN_INVALID` | 422 | Reset token invalid or expired; generic response |
| `RESET_TOKEN_ALREADY_USED` | 409 | Reset token already consumed |
| `MFA_REQUIRED` | 401 | Additional authentication step required |
| `MFA_CHALLENGE_INVALID` | 422 | MFA challenge is invalid/expired |

## 5. Authorization and scope errors

| Code | HTTP | Meaning |
|---|---:|---|
| `PERMISSION_DENIED` | 403 | Required permission absent |
| `RESOURCE_ACCESS_DENIED` | 404 or 403 | User cannot access resource |
| `RECORD_SCOPE_VIOLATION` | 404 or 403 | Record is outside assigned scope |
| `GUARDIAN_RELATIONSHIP_NOT_VERIFIED` | 403 | Guardian relationship is not verified |
| `GUARDIAN_RELATIONSHIP_REVOKED` | 403 | Relationship access was revoked |
| `GUARDIAN_CONSENT_REQUIRED` | 403 | Required consent is missing |
| `CLASS_ASSIGNMENT_REQUIRED` | 403 | Staff member is not assigned to requested class |
| `HOSTEL_FACILITY_SCOPE_DENIED` | 403 | Warden lacks access to facility |
| `WELFARE_CASE_SCOPE_DENIED` | 403 | User lacks case-level authorization |

## 6. Resource and workflow conflicts

| Code | HTTP | Meaning |
|---|---:|---|
| `RESOURCE_NOT_FOUND` | 404 | Resource does not exist |
| `DUPLICATE_RESOURCE` | 409 | Unique business resource already exists |
| `INVALID_STATE_TRANSITION` | 409 | Requested transition is not allowed |
| `CONCURRENT_MODIFICATION` | 409 | Resource changed since client read it |
| `VERSION_CONFLICT` | 409 | Optimistic version does not match |
| `IDEMPOTENCY_KEY_REUSED` | 409 | Same key reused with a different request |
| `DUPLICATE_SUBMISSION` | 409 | Equivalent operation already processed |
| `APPROVAL_REQUIRED` | 409 | Required approval has not occurred |
| `FEATURE_DISABLED` | 503 | Feature is intentionally unavailable |
| `OPERATION_NOT_ALLOWED` | 422 | Operation is not allowed by current policy |

## 7. Admissions and student errors

| Code | HTTP | Meaning |
|---|---:|---|
| `ADMISSIONS_CLOSED` | 409 | Admission application window is closed |
| `APPLICATIONS_DISABLED` | 409 | Application submission is disabled |
| `APPLICATION_ALREADY_SUBMITTED` | 409 | Application cannot be submitted again |
| `APPLICATION_ALREADY_CONVERTED` | 409 | Application already created a student |
| `APPLICATION_DECISION_REQUIRED` | 409 | Decision required before next step |
| `DOCUMENT_REQUIRED` | 422 | Required document is missing |
| `DOCUMENT_VERIFICATION_FAILED` | 422 | Document was rejected |
| `STUDENT_NUMBER_CONFLICT` | 409 | Student identifier conflict |
| `ENROLMENT_ALREADY_EXISTS` | 409 | Conflicting enrolment exists |
| `AGE_POLICY_REVIEW_REQUIRED` | 422 | Eligibility cannot be decided under configured rules |

## 8. Academic, attendance and examination errors

| Code | HTTP | Meaning |
|---|---:|---|
| `ACADEMIC_YEAR_INACTIVE` | 409 | Academic year is not open for operation |
| `SECTION_CAPACITY_EXCEEDED` | 409 | Section capacity would be exceeded |
| `STUDENT_NOT_ENROLLED` | 422 | Student is not enrolled in relevant context |
| `ATTENDANCE_ALREADY_RECORDED` | 409 | Attendance already exists for context |
| `ATTENDANCE_CORRECTION_REQUIRED` | 409 | Correction workflow must be used |
| `ATTENDANCE_APPROVAL_REQUIRED` | 409 | Correction awaits approval |
| `MARKS_EXCEED_MAXIMUM` | 422 | Marks exceed configured maximum |
| `RESULT_NOT_APPROVED` | 409 | Result is not approved |
| `RESULT_ALREADY_PUBLISHED` | 409 | Publication state prevents operation |
| `RESULT_CORRECTION_REQUIRES_APPROVAL` | 409 | Published result correction requires approval |

## 9. Finance and payment errors

| Code | HTTP | Meaning |
|---|---:|---|
| `INVOICE_NOT_ISSUED` | 409 | Invoice is not payable |
| `INVOICE_ALREADY_SETTLED` | 409 | Invoice has no outstanding balance |
| `PAYMENT_PROVIDER_UNAVAILABLE` | 503 | Provider temporarily unavailable |
| `PAYMENT_VERIFICATION_FAILED` | 422 | Provider verification failed |
| `PAYMENT_NOT_SETTLED` | 409 | Payment is not settled |
| `PAYMENT_ALREADY_PROCESSED` | 409 | Duplicate payment event/operation |
| `PAYMENT_ALLOCATION_EXCEEDS_BALANCE` | 422 | Allocation exceeds payment or invoice balance |
| `REFUND_EXCEEDS_ELIGIBLE_AMOUNT` | 422 | Refund exceeds remaining refundable amount |
| `REFUND_APPROVAL_REQUIRED` | 409 | Refund awaits approval |
| `DEPOSIT_BALANCE_INSUFFICIENT` | 422 | Deposit transaction exceeds available balance |
| `FINANCIAL_PERIOD_LOCKED` | 409 | Posted/closed period cannot be changed directly |

## 10. Hostel and operational errors

| Code | HTTP | Meaning |
|---|---:|---|
| `HOSTEL_FEATURE_DISABLED` | 503 | Hostel capability is not enabled |
| `HOSTEL_ALLOCATION_CONFLICT` | 409 | Bed allocation overlaps an existing allocation |
| `HOSTEL_BED_UNAVAILABLE` | 409 | Bed is not available |
| `HOSTEL_FACILITY_SCOPE_DENIED` | 403 | User lacks facility-specific scope |
| `HOSTEL_LEAVE_NOT_APPROVED` | 409 | Leave has not received required approval |
| `OUTPASS_ALREADY_CLOSED` | 409 | Check-in/out operation is already complete |
| `VEHICLE_CAPACITY_EXCEEDED` | 409 | Route assignment exceeds capacity |
| `LIBRARY_COPY_UNAVAILABLE` | 409 | Copy cannot be issued |
| `VISITOR_CHECKOUT_ALREADY_RECORDED` | 409 | Visitor already checked out |

## 11. Rate limit and service errors

| Code | HTTP | Meaning |
|---|---:|---|
| `RATE_LIMIT_EXCEEDED` | 429 | Request limit reached |
| `SERVICE_UNAVAILABLE` | 503 | Service temporarily unavailable |
| `UPSTREAM_TIMEOUT` | 504 | External provider timed out |
| `UPSTREAM_FAILURE` | 502 | External provider failed |
| `INTERNAL_ERROR` | 500 | Unexpected internal failure |

## 12. Implementation rules

1. Centralize error mapping in the Express error middleware.
2. Domain services throw typed application errors; controllers do not invent arbitrary response formats.
3. Map database constraint failures to safe domain errors where known.
4. Preserve internal causes in structured logs, not public responses.
5. Include `requestId` in every error response.
6. Never echo untrusted input without safe encoding.
7. Avoid leaking whether a student, guardian, account or welfare case exists.
8. Use `Retry-After` for rate limiting and temporary upstream failures where applicable.
9. Do not retry non-idempotent operations without idempotency protection.
10. Test every error family, especially authorization and child-record isolation.

## 13. Error catalogue governance

New error codes require:
- stable unique name;
- documented HTTP status;
- safe user-facing message;
- owning domain;
- retryability classification;
- logging/alert severity;
- contract tests;
- backward compatibility review.
