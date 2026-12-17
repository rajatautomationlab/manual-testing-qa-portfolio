# Defect Management Process

## Workflow

1. Record observations and relevant reproduction details.
2. Review prerequisites, test data, environment and supported expectations.
3. Classify as potential defect, enhancement, requirement clarification or environment issue.
4. Confirm only when reproducible behaviour conflicts with a supported expectation.
5. Assign provisional severity and priority using the master test plan.
6. Track review and resolution; link GitHub issues if created for portfolio tracking.
7. Retest only when a relevant fix is available; record evidence before closure.

## Status and ownership

Current findings use Needs review or Needs validation. Confirmed, Closed, Rejected and Deferred require documented justification. There is no assigned developer or product owner in this independent portfolio. Do not imply vendor acknowledgement, fix or release approval.

## Severity and priority

Follow the [master test plan](../02-test-planning/test-plan.md). Severity reflects user/business impact; priority reflects urgency. Initial ratings can change after triage.

## Evidence and metrics

Use risk-based evidence capture, redact personal information and credentials, and distinguish observed facts from inferred expectations. Track exploratory findings separately from scripted test outcomes. Never increase failed-test counts without an executed scripted case and a supported expected result.
