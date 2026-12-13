# Risk Assessment Matrix - OrangeHRM

## 1. Document Information

- Document ID: RA_OHRM_001
- Version: 1.0
- Author: Rajat Patil
- Status: Initial Assessment
- Risk Owner: Portfolio QA Engineer

## 2. Objective

Identify and prioritize product and project risks to
support effective test planning and execution.

Risk ratings are initial qualitative estimates and
will be reviewed as testing progresses.

## 3. Risk Scoring Model

Risk Score = Likelihood x Impact

### Likelihood Scale

| Score | Description |
|---|---|
| 1 | Rare |
| 2 | Unlikely |
| 3 | Possible |
| 4 | Likely |
| 5 | Almost Certain |

### Impact Scale

| Score | Description |
|---|---|
| 1 | Negligible |
| 2 | Minor |
| 3 | Moderate |
| 4 | Major |
| 5 | Severe |

### Risk Classification

| Score | Risk Level |
|---|---|
| 1-4 | Low |
| 5-9 | Medium |
| 10-15 | High |
| 16-25 | Critical |

## 4. Product Risks

| Risk ID | Risk Description | Related Requirement | Likelihood | Impact | Score | Level | Mitigation |
|---|---|---|---:|---:|---:|---|---|
| RISK_001 | Critical authentication failure | REQ_AUTH_001 | 3 | 5 | 15 | High | Execute authentication smoke tests first |
| RISK_002 | Unauthorized module access | REQ_ADM_010 | 4 | 5 | 20 | Critical | Validate available role-based access |
| RISK_003 | Employee data integrity failure | REQ_PIM_010 | 4 | 4 | 16 | Critical | Verify data persistence after updates |
| RISK_004 | Duplicate employee or user records | REQ_PIM_005, REQ_ADM_004 | 3 | 4 | 12 | High | Execute duplicate identifier validations |
| RISK_005 | Leave entitlement calculation issues | REQ_LEAVE_007 | 3 | 4 | 12 | High | Validate available entitlement scenarios |
| RISK_006 | Search and filtering inaccuracies | REQ_PIM_006, REQ_ADM_008, REQ_DIR_003 | 3 | 3 | 9 | Medium | Compare search criteria and returned records |
| RISK_007 | Invalid input accepted | REQ_PIM_011 | 3 | 4 | 12 | High | Execute negative and boundary tests |
| RISK_008 | Browser compatibility issues | REQ_DASH_002 | 2 | 3 | 6 | Medium | Repeat selected workflows across two browsers |

## 5. Project and Environment Risks

| Risk ID | Risk Description | Likelihood | Impact | Score | Level | Mitigation |
|---|---|---:|---:|---:|---|---|
| RISK_009 | Shared environment data reset | 5 | 4 | 20 | Critical | Use reproducible synthetic datasets |
| RISK_010 | Limited role-based testing access | 4 | 3 | 12 | High | Document unavailable roles and blocked tests |
| RISK_011 | Unverified business requirements | 5 | 4 | 20 | Critical | Separate assumptions from verified expectations |
| RISK_012 | Application unavailability | 3 | 4 | 12 | High | Apply suspension and resumption criteria |

## 6. Risk Summary

| Risk Level | Initial Count |
|---|---:|
| Critical | 4 |
| High | 6 |
| Medium | 2 |
| Low | 0 |
| Total | 12 |

These are identified risks, not confirmed software defects.

## 7. Risk Response Strategy

| Risk Level | Response |
|---|---|
| Critical | Prioritize testing or address dependency before proceeding |
| High | Provide targeted test coverage and monitor closely |
| Medium | Cover during planned functional or compatibility testing |
| Low | Address based on available time and business relevance |

## 8. Risk Review Process

- Review risk ratings during test design.
- Reassess risks after smoke testing.
- Update risks when defects or blockers are identified.
- Record evidence supporting any change in risk rating.
- Document residual risks in the final test summary.

## 9. Risk Tracking Status

All risks currently have an Identified status.

Mitigation effectiveness and residual risk will be
evaluated during test execution.

No risk is considered closed without supporting evidence.

## 10. Limitations

Likelihood and impact ratings represent independent
portfolio-level estimates.

They are not based on production incident statistics,
official OrangeHRM risk assessments or historical
product defect data.
