# Requirement Traceability and Coverage Assessment

- Application: OrangeHRM Public Demo
- Assessment date: 2026-12-18 (Day 7)
- Prepared from the existing Day 4–6 portfolio records; no new test execution was performed.

## Traceability

[RTM.xlsx](RTM.xlsx) maps 45 candidate requirements to 45 scenarios and 75 unique scripted test cases. The candidate expected outcomes come from the test scenario register, not an official product specification. The workbook includes four sheets: Coverage, RTM, Case Mapping, and Findings.

| Metric | Result |
|---|---:|
| Candidate requirements mapped | 45/45 (100%) |
| Scripted tests executed | 22/75 (29.33%) |
| Passed | 22 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 53 |
| Pass rate among executed tests | 22/22 (100%) |
| Requirements with execution started | 16/45 (35.56%) |
| Requirements with every mapped test passed | 15/45 (33.33%) |
| Partially executed requirements | 1 |
| Requirements not started | 29 |

Execution coverage counts tests with a Pass or Fail result. Design coverage measures the presence of mapped test cases, not validation of product behavior.

## Module-level coverage

| Module | Requirements | All mapped tests passed | Partial | Not started | Tests executed / designed | Not Run |
|---|---:|---:|---:|---:|---:|---:|
| Authentication | 8 | 8 | 0 | 0 | 12/12 | 0 |
| PIM - Employee Management | 12 | 3 | 1 | 8 | 6/20 | 14 |
| Admin and User Management | 10 | 1 | 0 | 9 | 1/16 | 15 |
| Leave Management | 8 | 1 | 0 | 7 | 1/15 | 14 |
| Employee Directory | 4 | 1 | 0 | 3 | 1/7 | 6 |
| Dashboard and Navigation | 3 | 1 | 0 | 2 | 1/5 | 4 |
| **Total** | **45** | **15** | **1** | **29** | **22/75** | **53** |

## Coverage gaps and recommended next execution

1. Admin and User Management: prioritize role, user status and access-related scenarios. Only 1 of 16 cases has been executed.
2. PIM: complete the partially exercised employee creation requirement REQ_PIM_002 (TC_PIM_003 remains Not Run), followed by employee management validations and workflows.
3. Leave: prioritize applicable business rules and workflow checks with authorized synthetic data.
4. Employee Directory and Dashboard: execute remaining search, filter and navigation scenarios.
5. Authentication: all currently designed cases passed; repeat critical cases where regression testing is warranted.

## Exploratory findings

Three findings reported during Day 6 remain pending review or validation. The workbook links them to related requirement context for triage, not as proof of scripted test failures.

| Finding | Related requirement | Disposition |
|---|---|---|
| BUG_001 — Search icon requires sidebar expansion | REQ_DASH_002 | Usability/enhancement candidate; confirm intended behavior |
| BUG_002 — Sub-navigation readability at reduced zoom | REQ_ADM_001 | Potential UI readability defect; validate zoom and contrast |
| BUG_003 — Logo reportedly redirects away from authenticated application | REQ_DASH_002 | Requirement clarification; confirm intended destination |

No confirmed defects are established by the available records. No additional results have been inferred from exploratory observations.

## Conclusion

The designed suite is traceable, but coverage of executed functionality remains limited. The recorded 100% pass rate applies only to the 22 executed cases. With 53 cases unexecuted and three findings pending triage, the portfolio does not support a full product quality or release-readiness claim.

## Source records

- [Test scenarios](../03-test-design/test-scenarios.xlsx)
- [Detailed test cases](../03-test-design/test-cases.xlsx)
- [Smoke test results](../04-test-execution/smoke-test-results.xlsx)
- [Functional execution results](../04-test-execution/functional-test-results.xlsx)
- [Execution notes](../04-test-execution/execution-notes.md)
- [Defect log](../05-defect-management/defect-log.xlsx)

The Case Mapping sheet is a snapshot of the Day 5 master register; when additional tests are executed, synchronize their status with the master register before refreshing coverage. Findings reflect the Day 6 register.
