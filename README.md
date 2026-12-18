# Manual Testing QA Portfolio

An end-to-end manual software testing portfolio demonstrating
practical QA processes across the Software Testing Life Cycle (STLC).

![Project Status](https://img.shields.io/badge/Portfolio-Completed-brightgreen)
![Testing Type](https://img.shields.io/badge/Testing-Manual-blue)
![Application](https://img.shields.io/badge/Application-OrangeHRM-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

## Project Overview

This portfolio demonstrates a structured manual testing approach
for OrangeHRM, a web-based Human Resource Management application.

The project focuses on functional testing, risk-based test design,
negative testing, exploratory testing, regression testing, defect
management, requirement traceability and test reporting.

## Application Under Test

- Application: OrangeHRM
- Domain: Human Resource Management
- Application Type: Web Application
- Environment: Public Demo
- URL: https://opensource-demo.orangehrmlive.com/

## Final QA Metrics

| Metric | Current Status |
|---|---:|
| Modules explored | 6 |
| Candidate functional requirements | 45 |
| Candidate business rules | 8 |
| Identified risks | 12 |
| Test scenarios designed | 45 |
| Planned detailed test cases | 75 |
| Detailed test cases designed | 75 |
| Smoke scenario candidates | 8 |
| Smoke test cases | 8 |
| Non-smoke regression candidates | 67 |
| Requirements mapped to test cases | 45/45 |
| Requirement design coverage | 100% (45/45) |
| Requirements with execution started | 35.56% (16/45) |
| Requirements with all mapped tests passed | 33.33% (15/45) |
| Partially executed requirements | 1 |
| Requirements not started | 29 |
| Test cases with data mappings | 75/75 |
| Formal test cases executed | 22 |
| Passed test cases | 22 |
| Failed test cases | 0 |
| Blocked test cases | 0 |
| Not Run test cases | 53 |
| Smoke pass rate | 100% (8/8) |
| Overall executed test pass rate | 100% (22/22) |
| Overall execution coverage | 29.33% (22/75) |
| Exploratory sessions completed | 1 |
| Exploratory findings | 3 |
| Confirmed defects | 0 |
| Findings awaiting triage | 3 |

Selected smoke and functional testing sessions are complete, with 22 of 75 test cases executed and passed. Final reporting is complete; remaining regression coverage and exploratory finding triage are documented as outstanding.

## QA Deliverables

| Deliverable | Status |
|---|---|
| [Application Overview](01-requirements/application-overview.md) | Completed |
| [Functional Requirements](01-requirements/functional-requirements.md) | Draft prepared |
| [Business Rules](01-requirements/business-rules.md) | Draft prepared |
| [Master Test Plan](02-test-planning/test-plan.md) | Prepared |
| [Test Strategy](02-test-planning/test-strategy.md) | Prepared |
| [Risk Assessment](02-test-planning/risk-assessment.md) | Prepared |
| [Test Scenarios](03-test-design/test-scenarios.xlsx) | Draft designed |
| [Detailed Test Cases](03-test-design/test-cases.xlsx) | Draft designed |
| [Test Data](03-test-design/test-data.xlsx) | Prepared - Pending setup |
| [Smoke Test Suite](03-test-design/smoke-test-suite.md) | Completed - Passed |
| [Environment Details](04-test-execution/environment-details.md) | Prepared |
| [Smoke Test Results](04-test-execution/smoke-test-results.xlsx) | 8/8 Passed |
| [Execution Notes](04-test-execution/execution-notes.md) | Recorded for Executed Sessions |
| [Functional Test Execution Report](04-test-execution/functional-test-results.xlsx) | 14/14 Passed |
| [Defect Log](05-defect-management/defect-log.xlsx) | 3 Findings - Pending Triage |
| [Exploratory Test Report](06-exploratory-testing/exploratory-test-report.md) | Session Completed |
| [Finding Details](05-defect-management/finding-details.md) | Documented |
| [Defect Management Process](05-defect-management/defect-management-process.md) | Prepared |
| [Defect Report Template](05-defect-management/defect-report-template.md) | Prepared |
| [Requirement Traceability Matrix](07-traceability/RTM.xlsx) | Prepared - 45/45 Mapped |
| [Coverage Assessment](07-traceability/coverage-assessment.md) | Completed |
| [Test Summary Report](08-test-reporting/test-summary-report.md) | Completed |
| [Execution Dashboard](08-test-reporting/execution-dashboard.md) | Completed |
| [Test Closure Report](08-test-reporting/test-closure-report.md) | Completed - Residual Risks Documented |

## Testing Scope

| Module | Priority | Status |
|---|---|---|
| Authentication | High | 12/12 Passed |
| PIM - Employee Management | High | 6/20 Passed - Partial Coverage |
| Admin and User Management | High | 1/16 Passed - Partial Coverage |
| Leave Management | Medium | 1/15 Passed - Partial Coverage |
| Employee Directory | Medium | 1/7 Passed - Partial Coverage |
| Dashboard and Navigation | Medium | 1/5 Passed - Partial Coverage |

## Testing Approaches Covered in Design and Execution

- Smoke Testing
- Functional Testing
- Regression Testing
- Sanity Testing
- Negative Testing
- Boundary Value Analysis
- Equivalence Partitioning
- Exploratory Testing
- UI and Usability Testing
- Role-Based Functional Testing

## Project Structure

| Directory | Purpose |
|---|---|
| 01-requirements | Application overview and requirements |
| 02-test-planning | Test plan, strategy and risk analysis |
| 03-test-design | Test scenarios, test cases and test data |
| 04-test-execution | Test execution results |
| 05-defect-management | Defect reports and evidence |
| 06-exploratory-testing | Exploratory testing sessions |
| 07-traceability | Requirement Traceability Matrix |
| 08-test-reporting | Test summary and release recommendation |

## Tools and Technologies

- Microsoft Excel
- Markdown
- Git
- GitHub
- GitHub Issues
- Windows PowerShell
- Web Browsers

## Project Roadmap

- [x] Repository initialization
- [x] Project directory structure
- [x] Application selection
- [x] Application exploration
- [x] Candidate requirement analysis
- [ ] Requirement validation
- [x] Test planning and risk assessment
- [x] Test scenario design
- [x] Detailed test case design
- [x] Test data preparation and smoke suite
- [x] Smoke test execution
- [x] Selected functional test execution
- [ ] Remaining regression test execution
- [x] Defect management setup and initial findings
- [ ] Finding validation and triage
- [x] Exploratory testing
- [x] Requirement traceability
- [x] Final test summary and release recommendation
- [x] Portfolio finalization

## Testing Principles

- Risk-based testing and business-critical coverage
- Traceable requirements and test cases
- Reproducible defect reports
- Evidence-driven test execution
- Meaningful Git commits and pull requests
- Transparent reporting of limitations and results

## Disclaimer

This is an independent QA portfolio project created for
educational and professional demonstration purposes.

Requirements are derived from observed application behaviour
unless explicitly supported by official documentation.

Testing is limited to authorized, non-disruptive activities
within the public demo environment.

All reported defects and execution results will be based on
actual observations.

## Author

**Rajat Patil**

QA Engineer | Manual Testing | Test Automation | API Testing

GitHub: https://github.com/rajatautomationlab

## License

This project is licensed under the MIT License.
