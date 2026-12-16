# Smoke Test Suite - OrangeHRM

## 1. Document Information

- Document ID: SMOKE_OHRM_001
- Author: Rajat Patil
- Version: 1.0
- Environment: Public Demo
- Execution Status: Completed - Passed

## 2. Objective

Verify critical application workflows and determine
whether the environment is suitable for detailed
functional testing.

## 3. Reference Documents

- [Test Plan](../02-test-planning/test-plan.md)
- [Test Strategy](../02-test-planning/test-strategy.md)
- [Test Scenarios](test-scenarios.xlsx)
- [Detailed Test Cases](test-cases.xlsx)
- [Test Data](test-data.xlsx)

## 4. Entry Criteria

- OrangeHRM demo environment is accessible.
- Valid demo credentials are available.
- Primary browser is available.
- Required synthetic test data is prepared.
- Existing shared records are protected from changes.

## 5. Smoke Test Execution Order

| Order | Test Case ID | Test Scenario ID | Test Objective | Priority | Status |
|---:|---|---|---|---|---|
| 1 | TC_AUTH_001 | TS_AUTH_001 | Valid login | High | Pass |
| 2 | TC_DASH_001 | TS_DASH_001 | Dashboard after login | High | Pass |
| 3 | TC_PIM_001 | TS_PIM_001 | Open employee list | High | Pass |
| 4 | TC_PIM_002 | TS_PIM_002 | Create minimum employee | High | Pass |
| 5 | TC_ADM_001 | TS_ADM_001 | Open system users | High | Pass |
| 6 | TC_LEAVE_001 | TS_LEAVE_001 | Open leave records | High | Pass |
| 7 | TC_DIR_001 | TS_DIR_001 | Open employee directory | Medium | Pass |
| 8 | TC_AUTH_008 | TS_AUTH_006 | Logout from dashboard | High | Pass |

## 6. Execution Guidelines

1. Resolve the test data prerequisites.
2. Execute smoke tests in the specified order.
3. Follow detailed steps in the test case workbook.
4. Record actual results and execution status.
5. Capture evidence for failures.
6. Investigate blocking failures before continuing.
7. Log reproducible defects where applicable.

Employee creation must use synthetic test data E1.
Record the generated employee identifier for later tests.
Do not modify or delete existing shared records.

TC_AUTH_001 and TC_DASH_001 can be verified during
the same login workflow. Record their results separately.

Return to the dashboard before executing logout.

## 7. Smoke Exit Criteria

- All eight smoke test cases have been attempted.
- Critical workflows are available.
- No unresolved blocking smoke failure.
- All failures and blockers are documented.

If a critical workflow fails, suspend dependent tests
and investigate the cause.

## 8. Smoke Execution Summary

| Metric | Count |
|---|---:|
| Planned smoke tests | 8 |
| Executed | 8 |
| Passed | 8 |
| Failed | 0 |
| Blocked | 0 |
| Pass | 8 |
| Not Applicable | 0 |

Smoke readiness: Passed. All eight smoke tests passed on 2026-12-16.

## 9. Limitations

The smoke suite is a subset of the 75 detailed test cases.
It does not represent complete functional coverage.

Expected outcomes are independently derived candidate
expectations and require application validation.

No test results have been claimed before execution.
