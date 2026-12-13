# Business Rules and Assumptions

## 1. Candidate Business Rules

| Rule ID | Business Rule | Related Requirement | Status |
|---|---|---|---|
| BR_001 | Only valid active users should authenticate | REQ_AUTH_001 | Pending Validation |
| BR_002 | Mandatory fields should prevent incomplete submissions | REQ_PIM_003 | Pending Validation |
| BR_003 | Employee IDs should be unique | REQ_PIM_005 | Pending Validation |
| BR_004 | System usernames should be unique | REQ_ADM_004 | Pending Validation |
| BR_005 | Password and confirmation should match | REQ_ADM_007 | Pending Validation |
| BR_006 | Module access should depend on user permissions | REQ_ADM_010 | Pending Validation |
| BR_007 | Leave end date should not precede start date | REQ_LEAVE_006 | Pending Validation |
| BR_008 | Leave requests should follow applicable entitlement rules | REQ_LEAVE_007 | Pending Validation |

## 2. Assumptions

- The application is available during testing.
- The demo environment provides sufficient access for selected workflows.
- Synthetic test data will be used wherever required.
- Available roles and permissions may limit testing coverage.
- Existing shared records must not be modified or deleted.
- Requirements may change after detailed validation.

## 3. Environment Constraints

- Public shared demo environment.
- Test records may be modified by other users.
- Application data may reset periodically.
- Backend logs and database access are unavailable.
- Official internal product requirements are unavailable.

## 4. Defect Classification Guidelines

- Confirmed Defect: Reproducible deviation from a supported expectation.
- Potential Defect: Unexpected behaviour requiring investigation.
- Requirement Clarification: Behaviour with an uncertain business rule.
- Environment Issue: Failure caused by external environment limitations.
- Blocked: Testing cannot proceed because a prerequisite is unavailable.

An unverified assumption alone is not sufficient evidence
to classify application behaviour as a confirmed defect.

## 5. Test Data Policy

- Use synthetic employee and user information.
- Use unique identifiers for test records.
- Avoid exposing real personal information.
- Only modify or remove records created specifically for testing,
  where the demo environment permits it.
- Redact credentials and sensitive information from evidence.
