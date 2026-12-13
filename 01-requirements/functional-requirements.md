# Functional Requirements Specification

## 1. Document Information

- Project: Manual Testing QA Portfolio
- Application: OrangeHRM
- Document Version: 1.0
- Author: Rajat Patil
- Status: Draft - Pending Validation
- Requirement Source: Application exploration

## 2. Purpose

Define candidate functional requirements for selected OrangeHRM
modules to support test design, execution and traceability.

These are independently derived testing requirements and are
not official product specifications.

All requirements require validation during detailed testing.

## 3. Authentication

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| REQ_AUTH_001 | Allow login with valid credentials | High |
| REQ_AUTH_002 | Reject invalid credentials | High |
| REQ_AUTH_003 | Validate mandatory username | High |
| REQ_AUTH_004 | Validate mandatory password | High |
| REQ_AUTH_005 | Mask password input | Medium |
| REQ_AUTH_006 | Allow authenticated users to logout | High |
| REQ_AUTH_007 | Restrict authenticated pages after logout | High |
| REQ_AUTH_008 | Provide password reset workflow | Medium |

## 4. Personnel Information Management

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| REQ_PIM_001 | Display employee list | High |
| REQ_PIM_002 | Allow creation of employee records | High |
| REQ_PIM_003 | Validate mandatory employee fields | High |
| REQ_PIM_004 | Assign or accept an employee ID | High |
| REQ_PIM_005 | Validate duplicate employee IDs | High |
| REQ_PIM_006 | Search employees by name | High |
| REQ_PIM_007 | Search employees by employee ID | High |
| REQ_PIM_008 | Reset employee search filters | Medium |
| REQ_PIM_009 | Display employee personal details | High |
| REQ_PIM_010 | Allow editing of employee details | High |
| REQ_PIM_011 | Validate employee field input | Medium |
| REQ_PIM_012 | Allow authorized employee deletion | High |

## 5. Admin and User Management

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| REQ_ADM_001 | Display system user list | High |
| REQ_ADM_002 | Allow authorized user creation | High |
| REQ_ADM_003 | Validate mandatory user fields | High |
| REQ_ADM_004 | Validate duplicate usernames | High |
| REQ_ADM_005 | Allow assignment of available user roles | High |
| REQ_ADM_006 | Allow configuration of user status | High |
| REQ_ADM_007 | Validate password confirmation | High |
| REQ_ADM_008 | Search users using available filters | Medium |
| REQ_ADM_009 | Allow authorized user updates | High |
| REQ_ADM_010 | Enforce role-based module access | High |

## 6. Leave Management

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| REQ_LEAVE_001 | Display leave records | High |
| REQ_LEAVE_002 | Filter leave records by date | Medium |
| REQ_LEAVE_003 | Filter leave records by status | Medium |
| REQ_LEAVE_004 | Allow eligible users to request leave | High |
| REQ_LEAVE_005 | Validate mandatory leave fields | High |
| REQ_LEAVE_006 | Validate leave date ranges | High |
| REQ_LEAVE_007 | Validate available leave entitlement | High |
| REQ_LEAVE_008 | Allow authorized leave approval or rejection | High |

## 7. Employee Directory

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| REQ_DIR_001 | Display employee directory | Medium |
| REQ_DIR_002 | Search employees by name | Medium |
| REQ_DIR_003 | Filter employees using available criteria | Medium |
| REQ_DIR_004 | Reset directory search filters | Medium |

## 8. Dashboard and Navigation

| Requirement ID | Functional Requirement | Priority |
|---|---|---|
| REQ_DASH_001 | Display dashboard after successful login | High |
| REQ_DASH_002 | Allow navigation to permitted modules | High |
| REQ_DASH_003 | Display available dashboard widgets | Medium |

## 9. Requirement Summary

| Module | Requirement Count |
|---|---:|
| Authentication | 8 |
| PIM | 12 |
| Admin | 10 |
| Leave Management | 8 |
| Employee Directory | 4 |
| Dashboard | 3 |
| Total | 45 |

## 10. Requirement Validation Status

All 45 requirements are candidate requirements.

Application exploration has been completed, but individual
requirements have not yet been formally validated.

Unsupported workflows will be marked as blocked, revised
or removed with documented justification.

## 11. Traceability

Each requirement will be mapped to one or more test cases
through the Requirement Traceability Matrix.
