# OrangeHRM Manual Testing — Test Summary Report

| Field | Details |
|---|---|
| Report | TSR-001 |
| Reporting date | 18 December 2026 (Day 8) |
| Prepared for | Rajat Patil — QA Portfolio |
| Application | OrangeHRM Public Demo |
| Test cycle | Portfolio smoke, selected functional and exploratory testing |
| Assessment | Limited execution completed; full regression and finding triage outstanding |

## 1. Executive summary

This portfolio demonstrates requirements analysis, risk-based planning, scenario and test case design, test data preparation, manual execution, exploratory testing, defect management and requirement traceability. The completed execution consists of eight smoke tests and fourteen additional functional tests, all reported as passed. Three exploratory observations were documented separately for triage.

The cycle produced a traceable test suite but did not execute the full planned test inventory. No additional tests were run to prepare this report. Ongoing product release assurance is outside the portfolio's authority.

## 2. Test scope and environment

- Authentication: login, negative input, logout, password reset navigation and session behavior.
- PIM: employee list, employee creation, mandatory validations and search.
- Admin and User Management, Leave Management, Employee Directory and Dashboard/Navigation: selected smoke coverage with further functional tests designed.
- Exploratory session: search and filters, form validations, navigation, UI/usability and data persistence.
- Environment: public OrangeHRM demo accessed using Google Chrome on Windows; shared demo data may change independently of this cycle.
- Test data: synthetic portfolio data, with reusable test data mappings. No production environment or official release acceptance was assessed.

See [environment details](../04-test-execution/environment-details.md) and [test plan](../02-test-planning/test-plan.md) for the recorded environment and intended scope.

## 3. Execution summary

| Metric | Count / result |
|---|---:|
| Candidate requirements | 45 |
| Test scenarios | 45 |
| Designed test cases | 75 |
| Executed scripted tests | 22 |
| Passed | 22 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 53 |
| Smoke tests | 8/8 passed |
| Additional functional tests | 14/14 passed |
| Pass rate among executed tests | 100.00% |
| Overall test execution coverage | 29.33% |
| Exploratory findings pending triage | 3 |
| Confirmed defects established by records | 0 |

Pass rate = passed / executed. Execution coverage = executed / designed. Executed counts Pass + Fail. Exploratory observations are not additional scripted tests and are not counted as failures or confirmed defects.

## 4. Requirement coverage

- Design traceability: 45/45 mapped candidate requirements (100%).
- Execution started: 16/45 (35.56%).
- Every mapped test passed: 15/45 (33.33%).
- Partially exercised: 1 requirement.
- Not started: 29 requirements.

These are portfolio-defined candidate requirements; they do not represent certified coverage of official OrangeHRM product requirements.

See the [RTM](../07-traceability/RTM.xlsx) and [coverage assessment](../07-traceability/coverage-assessment.md).

## 5. Exploratory findings and defects

| ID | Observation | Current disposition |
|---|---|---|
| BUG_001 | Search icon requires sidebar expansion | Usability/enhancement candidate; needs review |
| BUG_002 | Sub-navigation labels difficult to read at reduced zoom | Potential UI readability defect; needs validation |
| BUG_003 | Logo reportedly redirects away from authenticated application | Requirement clarification; needs review |

The three findings carry proposed S3 Minor severity and P2 Medium priority in the defect register, not confirmed triage decisions. No retest, fix verification or closure is claimed.

## 6. Results against reporting objectives

| Objective | Assessment |
|---|---|
| Establish a traceable test inventory | Achieved within portfolio-defined scope |
| Execute selected smoke coverage | Achieved, 8/8 passed |
| Execute selected additional functional tests | Achieved, 14/14 passed |
| Complete all designed regression candidates | Not achieved, 53 remain Not Run |
| Explore and document observations | Achieved, one short exploratory session |
| Validate and triage all exploratory findings | Not achieved, 3 pending |
| Establish full release readiness | Not established |

These are reporting checkpoints, not a replacement for the original test plan or official product acceptance criteria.

## 7. Recommendation

**Defer full release sign-off.** The recorded results support a limited smoke and selected functional pass assessment only. Further high-priority regression coverage, confirmation of intended behavior, validation of the three exploratory findings and review of exit criteria are required for a broader readiness decision.

The portfolio reporting cycle can conclude as a demonstration with documented limitations; this is not product acceptance.

## 8. Supporting records

- [Test strategy](../02-test-planning/test-strategy.md)
- [Risk assessment](../02-test-planning/risk-assessment.md)
- [Test scenarios](../03-test-design/test-scenarios.xlsx)
- [Master test cases](../03-test-design/test-cases.xlsx)
- [Test data](../03-test-design/test-data.xlsx)
- [Smoke execution](../04-test-execution/smoke-test-results.xlsx)
- [Functional execution](../04-test-execution/functional-test-results.xlsx)
- [Execution notes](../04-test-execution/execution-notes.md)
- [Exploratory report](../06-exploratory-testing/exploratory-test-report.md)
- [Defect register](../05-defect-management/defect-log.xlsx)
- [Execution dashboard](execution-dashboard.md)
- [Closure and residual risk report](test-closure-report.md)
