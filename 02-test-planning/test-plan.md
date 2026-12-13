# Master Test Plan - OrangeHRM

## 1. Document Control

| Parameter | Details |
|---|---|
| Document ID | TP_OHRM_001 |
| Version | 1.0 |
| Author | Rajat Patil |
| Project | Manual Testing QA Portfolio |
| Application | OrangeHRM |
| Status | Draft - Planned Testing |
| Environment | Public Demo |

## 2. Introduction

This test plan defines the scope, objectives, resources,
approach, deliverables and acceptance criteria for manual
functional testing of selected OrangeHRM modules.

The project demonstrates practical Software Testing Life
Cycle activities through an independent QA portfolio.

## 3. Test Objectives

- Validate critical business workflows.
- Verify functional correctness and data validations.
- Identify reproducible functional defects.
- Evaluate navigation and usability.
- Validate available role-based functionality.
- Establish requirement-to-test-case traceability.
- Provide evidence-based quality assessment.

## 4. References

- [Application Overview](../01-requirements/application-overview.md)
- [Functional Requirements](../01-requirements/functional-requirements.md)
- [Business Rules](../01-requirements/business-rules.md)

## 5. Application Under Test

- Application: OrangeHRM
- Domain: Human Resource Management
- Type: Web Application
- Environment: Public Demo
- URL: https://opensource-demo.orangehrmlive.com/

## 6. Scope

### 6.1 In Scope

| Module | Requirements | Planned Test Cases | Priority |
|---|---:|---:|---|
| Authentication | 8 | 12 | High |
| PIM - Employee Management | 12 | 20 | High |
| Admin and User Management | 10 | 16 | High |
| Leave Management | 8 | 15 | Medium |
| Employee Directory | 4 | 7 | Medium |
| Dashboard and Navigation | 3 | 5 | Medium |
| Total | 45 | 75 | |

Test case counts represent planning targets and may change
during detailed test design.

### 6.2 Out of Scope

- Performance and load testing.
- Penetration testing.
- Backend and database verification.
- Source code testing.
- Production environment testing.
- Third-party integration testing.
- Native mobile application testing.

## 7. Testing Approach

Testing will follow a risk-based approach.

Business-critical workflows will receive higher priority,
followed by supporting functionality and usability checks.

### 7.1 Testing Types

| Testing Type | Objective |
|---|---|
| Smoke Testing | Verify critical application functionality |
| Functional Testing | Validate candidate functional requirements |
| Regression Testing | Verify existing functionality after relevant changes |
| Sanity Testing | Perform focused checks after specific changes or fixes |
| Negative Testing | Validate invalid inputs and error handling |
| Exploratory Testing | Identify unexpected functional and usability issues |
| UI Testing | Verify interface behaviour and consistency |
| Role-Based Testing | Validate available user permissions |
| Compatibility Testing | Verify selected desktop browser behaviour |

Regression and sanity testing after fixes depend on the
availability of identifiable application changes.

### 7.2 Test Design Techniques

- Equivalence Partitioning.
- Boundary Value Analysis.
- Decision Table Testing.
- State Transition Testing.
- Use Case Testing.
- Error Guessing.
- Risk-Based Testing.

## 8. Test Environment

| Component | Planned Configuration |
|---|---|
| Operating System | Windows |
| Primary Browser | Google Chrome |
| Secondary Browser | Microsoft Edge |
| Application Environment | Shared Public Demo |
| Test Execution | Manual |
| Test Documentation | Microsoft Excel and Markdown |
| Defect Tracking | GitHub Issues |
| Version Control | Git and GitHub |

Actual browser versions and execution dates will be
recorded during test execution.

## 9. Test Data Management

- Use synthetic employee information.
- Generate unique test identifiers.
- Include valid, invalid and boundary-value datasets.
- Avoid modification of existing shared records.
- Remove only self-created records when permitted.
- Redact credentials and personal information from evidence.
- Record dependencies between test datasets.

## 10. Entry Criteria

Formal test execution may begin when:

- Application is accessible.
- Required test credentials are available.
- Candidate requirements have been reviewed.
- Test scenarios and test cases have been prepared.
- Required test data is available.
- Test environment limitations are understood.

## 11. Exit Criteria

The following are proposed portfolio quality targets:

- All high-priority test cases have been attempted.
- All planned test cases have a documented final status.
- All failed and blocked cases have documented reasons.
- All confirmed defects have supporting evidence.
- No unresolved critical defects for a positive release recommendation.
- At least 95 percent of executed tests pass for a positive
  release recommendation.
- Requirement traceability has been completed.
- Final test summary report has been prepared.

Unmet criteria will be documented in the final assessment.
The criteria do not represent official OrangeHRM release gates.

## 12. Suspension and Resumption Criteria

### Suspension Criteria

- Application becomes unavailable.
- Required credentials stop working.
- Shared environment resets invalidate test data.
- A critical defect prevents further execution.

### Resumption Criteria

- Application access is restored.
- Required test data is recreated.
- Blocking conditions are resolved or documented.
- Affected test cases are identified for re-execution.

## 13. Defect Management

Confirmed defects will be documented in GitHub Issues
and maintained in the defect log.

Each defect report will include:

- Unique defect ID.
- Defect title.
- Application module.
- Environment details.
- Preconditions.
- Steps to reproduce.
- Expected result.
- Actual result.
- Severity and priority.
- Supporting evidence.
- Current status.

### Defect Severity

| Severity | Description |
|---|---|
| S1 - Critical | Critical workflow unavailable without workaround |
| S2 - Major | Significant functional failure |
| S3 - Minor | Limited functional impact or workaround available |
| S4 - Low | Cosmetic or minor usability issue |

### Defect Priority

| Priority | Description |
|---|---|
| P1 - High | Requires immediate attention |
| P2 - Medium | Requires planned resolution |
| P3 - Low | Can be addressed later |

### Proposed Defect Lifecycle

New -> Triaged -> Open -> In Progress -> Fixed ->
Retest -> Closed / Reopened

Additional dispositions:

- Duplicate
- Deferred
- Rejected
- Cannot Reproduce

As this is an independent portfolio, developer-side
statuses will only be used when supported by evidence.

## 14. Test Execution Status

| Status | Definition |
|---|---|
| Pass | Actual result matches supported expected result |
| Fail | Actual result differs from supported expected result |
| Blocked | Execution cannot proceed due to a dependency |
| Not Run | Test case has not been executed |
| Not Applicable | Test case is outside the available configuration |

## 15. Test Metrics

- Total test cases designed.
- Total test cases executed.
- Passed test cases.
- Failed test cases.
- Blocked test cases.
- Not executed test cases.
- Not applicable test cases.
- Defects by severity.
- Defects by priority.
- Requirement design coverage.
- Requirement execution coverage.

### Metric Formulas

Execution Rate =
(Executed Test Cases / Applicable Planned Test Cases) x 100

Pass Rate =
(Passed Test Cases / Executed Test Cases) x 100

Fail Rate =
(Failed Test Cases / Executed Test Cases) x 100

Requirement Design Coverage =
(Requirements Mapped to Test Cases / In-Scope Requirements) x 100

Requirement Execution Coverage =
(Requirements with All Applicable Tests Executed /
Applicable In-Scope Requirements) x 100

Executed test cases are those with a Pass or Fail result.

Blocked and Not Applicable cases are reported separately.

Metrics with a zero denominator will be reported as N/A.

## 16. Roles and Responsibilities

| Role | Responsibility |
|---|---|
| QA Engineer | Planning, design, execution and reporting |
| QA Reviewer | Self-review of documentation and coverage |
| Developer | Not assigned in this independent portfolio |
| Product Owner | Not assigned; requirement assumptions documented |

## 17. Test Deliverables

- Application overview.
- Functional requirements.
- Business rules and assumptions.
- Master test plan.
- Test strategy.
- Risk assessment matrix.
- Test scenarios.
- Detailed test cases.
- Test data.
- Test execution reports.
- Defect log and evidence.
- Exploratory testing report.
- Requirement Traceability Matrix.
- Final test summary.
- Quality assessment and release recommendation.

## 18. Planned Schedule

| Phase | Activity | Status |
|---|---|---|
| Phase 1 | Project foundation | Completed |
| Phase 2 | Initial application exploration | Completed |
| Phase 3 | Requirement analysis and planning | In Progress |
| Phase 4 | Test scenario and test case design | Planned |
| Phase 5 | Test execution | Planned |
| Phase 6 | Defect and exploratory testing | Planned |
| Phase 7 | Traceability and reporting | Planned |
| Phase 8 | Portfolio review and closure | Planned |

## 19. Risks and Dependencies

- Shared environment instability.
- Periodic test data resets.
- Limited user permissions.
- Unavailable official internal requirements.
- No backend or database access.
- Limited control over application changes.
- No dedicated development team for defect resolution.

Detailed risk analysis will be maintained separately.

## 20. Reporting and Release Recommendation

The final report will summarize:

- Testing scope.
- Execution results.
- Requirement coverage.
- Confirmed defects.
- Blocked workflows.
- Outstanding risks.
- Environment limitations.
- Quality assessment.
- Conditional release recommendation.

Any release recommendation represents a portfolio-level
assessment and not an official product release approval.

## 21. Approval and Review

Prepared by: Rajat Patil

Review method: Independent self-review.

Status: Draft - Subject to refinement during testing.
