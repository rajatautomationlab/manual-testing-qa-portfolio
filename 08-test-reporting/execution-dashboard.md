# Test Execution Dashboard

Snapshot: 18 December 2026 (Day 8) | OrangeHRM Public Demo

> 22 of 75 designed test cases executed; all 22 passed. Full regression is incomplete.

## Cumulative execution

| Status | Cases | % of designed suite |
|---|---:|---:|
| Pass | 22 | 29.33% |
| Fail | 0 | 0.00% |
| Blocked | 0 | 0.00% |
| Not Run | 53 | 70.67% |
| **Total** | **75** | **100.00%** |

Pass rate among executed cases: **100% (22/22)**. Execution coverage: **29.33% (22/75)**.

## Execution sessions

| Session | Selected | Executed | Passed | Failed | Blocked |
|---|---:|---:|---:|---:|---:|
| Day 4 — Smoke | 8 | 8 | 8 | 0 | 0 |
| Day 5 — Functional / negative | 14 | 14 | 14 | 0 | 0 |
| **Total (unique cases)** | **22** | **22** | **22** | **0** | **0** |

Day 6 was exploratory testing, with three observations; Days 7–8 were traceability and reporting. These activities do not add to the scripted execution count.

## Coverage by module

| Module | Designed | Passed | Not Run | Execution coverage |
|---|---:|---:|---:|---:|
| Authentication | 12 | 12 | 0 | 100.00% |
| PIM - Employee Management | 20 | 6 | 14 | 30.00% |
| Admin and User Management | 16 | 1 | 15 | 6.25% |
| Leave Management | 15 | 1 | 14 | 6.67% |
| Employee Directory | 7 | 1 | 6 | 14.29% |
| Dashboard and Navigation | 5 | 1 | 4 | 20.00% |
| **Total** | **75** | **22** | **53** | **29.33%** |

## Priority coverage

| Priority | Designed | Passed | Not Run | Execution coverage |
|---|---:|---:|---:|---:|
| High | 54 | 18 | 36 | 33.33% |
| Medium | 21 | 4 | 17 | 19.05% |
| **Total** | **75** | **22** | **53** | **29.33%** |

36 of 53 outstanding cases are high priority. Priorities follow the existing test case register, not a new severity classification.

## Requirement validation

| Status | Requirements | Share |
|---|---:|---:|
| All mapped tests passed | 15 | 33.33% |
| Partially exercised | 1 | 2.22% |
| Not started | 29 | 64.44% |
| **Total** | **45** | **100% (rounding)** |

All 45 candidate requirements have mapped test cases. This design coverage is distinct from requirements validated through execution.

## Finding disposition

| Disposition | Count |
|---|---:|
| Needs review | 2 |
| Needs validation | 1 |
| Confirmed defects | 0 |

Source: Day 5 [master test cases](../03-test-design/test-cases.xlsx), Day 6 [defect register](../05-defect-management/defect-log.xlsx), Day 7 [requirement traceability matrix](../07-traceability/RTM.xlsx). This Markdown snapshot is intended for direct viewing on GitHub; update it when authoritative records change.
