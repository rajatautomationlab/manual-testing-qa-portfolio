# Exploratory Finding Details

Session: EXP_001 | Date: 2026-12-17 | Environment: OrangeHRM public demo

All severities (S3 - Minor) and priorities (P2 - Medium) are provisional. Expected behaviours below are proposed, not official requirements. Browser version and exact reproduction frequency were not recorded for this session.

## BUG_001 - Search requires sidebar expansion

- Classification: Usability / enhancement candidate
- Status: Needs review
- Preconditions: Authenticated session; navigation sidebar available.
- Steps: Collapse the sidebar; click the search icon; attempt to search menus.
- Reported actual: User must expand the sidebar to search.
- Proposed expectation: Clicking the search icon reveals a search field or expands the sidebar.
- Impact: Extra interaction to access menu search; workaround available.
- Evidence: https://prnt.sc/peV5kOO8T7nG
- Validation: Screenshot shows the collapsed sidebar and search icon; verify click behaviour and intended design before confirmation.

## BUG_002 - Sub-navigation labels difficult to read at reduced zoom

- Classification: Potential UI readability defect
- Status: Needs validation
- Preconditions: Authenticated session; Admin module available.
- Steps: Open Admin; reduce browser zoom; inspect the top sub-navigation labels.
- Reported actual: Light-grey labels on a light background are difficult to read when zoomed out.
- Proposed expectation: Labels remain distinguishable at supported zoom levels.
- Impact: Reduced legibility and possible extra zoom adjustments.
- Evidence: https://prnt.sc/E_2slZgFRKxD
- Validation: Screenshot shows faint labels; record exact zoom, viewport, display settings and measure actual foreground/background contrast before making an accessibility compliance claim.

## BUG_003 - Logo reportedly redirects away from authenticated application

- Classification: Requirement clarification
- Status: Needs review
- Preconditions: Authenticated session; top-left OrangeHRM logo visible.
- Steps: Open Admin; click the logo; observe destination, tab behaviour and session state.
- Reported actual: Redirects to OrangeHRM landing page.
- Proposed expectation: Navigate to the authenticated dashboard or clearly indicate the external destination.
- Impact: Potential interruption to the user's workflow; session loss not established.
- Evidence: https://prnt.sc/-1jrILQsmung
- Validation: Screenshot identifies the logo, not the destination. Confirm intended link behaviour and record the resulting URL, tab and session before classifying as a defect.

## Evidence policy

Original tester-provided screenshot links are referenced for traceability. They may expire or expose shared demo user information; do not republish unredacted images. Prefer redacted local evidence if additional proof is required. No GitHub issue, developer assignment, fix or retest is claimed.
