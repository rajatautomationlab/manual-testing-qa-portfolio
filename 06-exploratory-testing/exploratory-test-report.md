# Exploratory Test Report - OrangeHRM

## Session details

- Session ID: EXP_001
- Date: 2026-12-17
- Tester: Rajat Patil
- Environment: OrangeHRM public demo
- Duration: 5-10 minutes (tester-reported)
- Browser: Chrome; version not rechecked during this session
- Charter: Explore navigation, search, input validation, readability and persistence without modifying shared records.

## Areas explored

| Area | Observation |
|---|---|
| Search and filters | Collapsed sidebar search usability concern |
| Form validations | No issues reported |
| Navigation | Initially no issues marked; additional logo redirect concern reported |
| UI and usability | Sub-navigation label readability concern |
| Data persistence | No issues reported |

## Findings

| ID | Finding | Classification | Triage |
|---|---|---|---|
| BUG_001 | Search requires sidebar expansion | Usability / enhancement candidate | Needs review |
| BUG_002 | Sub-navigation labels difficult to read at reduced zoom | Potential UI readability defect | Needs validation |
| BUG_003 | Logo reportedly redirects away from authenticated application | Requirement clarification | Needs review |

See the [defect register](../05-defect-management/defect-log.xlsx) and [finding details](../05-defect-management/finding-details.md) for reproduction steps, proposed expectations and evidence references.

## Assessment and limitations

Three findings were reported, with zero confirmed defects. The public demo has no accessible official requirements or assigned product owner for triage. Screenshot review does not establish runtime reproduction, exact zoom, contrast measurements or the destination and session state after clicking the logo. No defect fix or retest has occurred.

Formal execution is unchanged: 22 of 75 scripted cases executed, all 22 reported passed; 53 remain Not Run. Exploratory observations are separate from scripted execution counts. No additional issues were reported in form validation or persistence within the explored scope.
