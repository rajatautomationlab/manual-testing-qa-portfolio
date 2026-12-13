# Test Strategy - OrangeHRM

## 1. Document Information

- Document ID: TS_OHRM_001
- Version: 1.0
- Author: Rajat Patil
- Status: Planned
- Application: OrangeHRM
- Environment: Public Demo

## 2. Strategy Objective

Establish a structured, risk-based manual testing approach
that maximizes business-critical coverage while accounting
for public demo environment limitations.

## 3. Reference Documents

- [Master Test Plan](test-plan.md)
- [Functional Requirements](../01-requirements/functional-requirements.md)
- [Business Rules](../01-requirements/business-rules.md)

## 4. Risk-Based Testing Strategy

Testing priority will be determined by:

- Business impact.
- Functional complexity.
- Likelihood of failure.
- Data integrity risk.
- Workflow dependencies.
- User permission dependencies.

High-risk workflows will be tested before medium-risk
and low-risk workflows.

## 5. Module-Level Testing Strategy

| Module | Primary Focus | Priority |
|---|---|---|
| Authentication | Valid and invalid login, logout, session behaviour | High |
| PIM | Employee creation, search, update and validation | High |
| Admin | User management, roles and permissions | High |
| Leave | Date validation, entitlement and leave workflows | Medium |
| Directory | Search, filtering and result accuracy | Medium |
| Dashboard | Navigation, accessibility and widgets | Medium |

## 6. Test Design Techniques

| Technique | Planned Application |
|---|---|
| Equivalence Partitioning | Valid and invalid input categories |
| Boundary Value Analysis | Field lengths and date boundaries |
| Decision Table Testing | Role, status and permission combinations |
| State Transition Testing | Login, logout and leave status changes |
| Use Case Testing | End-to-end employee management workflows |
| Error Guessing | Missing fields, duplicates and unexpected inputs |
| Exploratory Testing | Unscripted functional and usability investigation |

Field limits and business rules must be validated before
being treated as confirmed expected results.

## 7. Test Execution Sequence

1. Verify environment availability.
2. Execute smoke test suite.
3. Execute high-priority functional tests.
4. Execute positive business workflows.
5. Execute negative and boundary-value tests.
6. Execute available role-based scenarios.
7. Execute medium-priority functional tests.
8. Conduct exploratory testing sessions.
9. Repeat selected tests to establish regression baseline.
10. Consolidate results and update traceability.

## 8. Smoke Testing Strategy

Smoke testing will cover:

- Application accessibility.
- Valid login.
- Dashboard availability.
- Employee list accessibility.
- Admin module accessibility.
- Employee directory accessibility.
- Logout.

Blocking smoke failures will be investigated before
dependent functional testing continues.

## 9. Functional Testing Strategy

Each applicable requirement will be mapped to at least
one test case.

Critical requirements will include positive, negative
and boundary-value scenarios where applicable.

Expected results will be based on supported requirements
and clearly documented assumptions.

## 10. End-to-End Testing Strategy

Planned business workflows include:

### Employee Management

Login -> Add Employee -> Search Employee ->
View Details -> Update Details -> Verify Changes

### User Management

Login -> Create Test Employee -> Create Test User ->
Search User -> Verify Role and Status

### Leave Management

Login -> Select Eligible Employee or User ->
Submit or Assign Leave -> Verify Leave Record

Execution depends on available permissions, configuration
and synthetic test data.

## 11. Regression Testing Strategy

Maintain a reusable regression suite covering:

- Authentication.
- Critical employee management workflows.
- User management.
- Search and filtering.
- Leave management.
- Navigation.

Where no application change can be identified, repeated
execution will be documented as baseline repeatability
testing rather than verified post-change regression.

## 12. Negative Testing Strategy

Planned negative scenarios include:

- Invalid credentials.
- Missing mandatory fields.
- Duplicate employee IDs.
- Duplicate usernames.
- Password confirmation mismatch.
- Invalid date ranges.
- Searches with nonexistent records.
- Invalid field values.

Testing will remain non-disruptive and within the
permitted functionality of the public demo.

## 13. Test Data Strategy

- Use synthetic employee and user records.
- Use a recognizable QA_PORTFOLIO prefix.
- Maintain unique identifiers.
- Document test data dependencies.
- Avoid modifying existing shared records.
- Recreate test data after environment resets.
- Redact credentials and personal information.

## 14. Browser Compatibility Strategy

Primary browser: Google Chrome.

Secondary browser: Microsoft Edge.

Selected critical workflows will be repeated on the
secondary browser to identify browser-specific behaviour.

Full cross-browser certification is outside project scope.

## 15. Exploratory Testing Strategy

Exploratory sessions will be time-boxed and charter-based.

Each session will record:

- Session ID.
- Testing objective.
- Module.
- Duration.
- Areas covered.
- Observations.
- Potential defects.
- Environment limitations.
- Follow-up actions.

## 16. Defect Investigation Strategy

Before reporting a confirmed defect:

- Repeat the scenario where practical.
- Verify test data and preconditions.
- Check the supported expected behaviour.
- Rule out shared environment interference.
- Capture relevant evidence.
- Assign severity and priority.
- Link the defect to its requirement and test case.

Unconfirmed business expectations will be recorded as
requirement clarifications rather than confirmed defects.

## 17. Traceability Strategy

Maintain the following relationships:

Requirement ID -> Test Scenario ID -> Test Case ID ->
Execution Result -> Defect ID, where applicable.

Traceability will be maintained through the RTM.

## 18. Reporting Strategy

Report actual test execution outcomes using:

- Pass.
- Fail.
- Blocked.
- Not Run.
- Not Applicable.

Coverage and pass-rate metrics will follow the definitions
established in the master test plan.

## 19. Automation Candidate Identification

Stable and repeatable scenarios may be identified as
future automation candidates.

Potential candidates include:

- Login validation.
- Employee search.
- Mandatory field validation.
- User search.
- Smoke and regression workflows.

Automation implementation is outside this manual
testing portfolio's current scope.

## 20. Strategy Limitations

- Shared public environment.
- Limited control over application releases.
- Unverified internal business requirements.
- Restricted backend visibility.
- Limited role-based testing availability.
- No dedicated development or product management team.

All limitations will be reflected in the final report.
