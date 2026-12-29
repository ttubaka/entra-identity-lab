# Identity lifecycle and access control lab (Microsoft Entra ID)

*All users, approvals and data are fictional. Built on a personal trial tenant.*

## Problem
Peachtree Logistics Co. (fictional) has Finance, HR and IT staff. It needs access based on role, MFA for users, clean handling of new hires, transfers and departures, and a way to catch access that should not be there.

## Design

| Department | Groups | Admin role | Why |
|---|---|---|---|
| Finance | SG-Finance, SG-AllStaff | None | Needs Finance and company-wide resources. No admin duties. |
| HR | SG-HR, SG-AllStaff | None | Sensitive employee records are limited to HR staff. |
| IT helpdesk | SG-IT, SG-AllStaff | Helpdesk Administrator (one user) | Resets passwords for regular users without Global Administrator. |

```mermaid
flowchart LR
  Hire[Joiner] --> Groups[Role-based security groups]
  Move[Mover] --> Groups
  Groups --> Review[Access review]
  Leave[Leaver] --> Disabled[Account disabled, access removed]
  SignIn[User sign-in] --> CA[Conditional Access: MFA, no legacy auth]
```

## What I built
- **Users, groups and roles:** test users in three departments, four security groups and one limited admin role.
- **Emergency access:** a separate Global Administrator account, excluded from the Conditional Access policies.
- **CA01-Require-MFA-AllUsers:** tested in report-only mode, then enforced and confirmed in the sign-in logs.
- **CA02-Block-Legacy-Auth:** configured and enabled.
- **Joiner, mover, leaver:** one user taken through all three events (PL-IAM-001 to 003).
- **Access review:** caught an HR user in the Finance group (PL-IAM-004).

## Access tickets

### PL-IAM-001: New hire onboarding, Alex Rivera

| Field | Details |
|---|---|
| Type | Joiner |
| Priority | Medium |
| Status | ✅ Resolved |
| Opened / Resolved | 12/27/2026 |
| Requested and approved by | Nkela Yangani, Finance Manager (simulated) |
| Assigned to | Timothe Tubaka, IT |

**Request:** Alex Rivera is joining Finance as a Financial Analyst and needs standard access.

- [x] Created account `arivera` with job title, department and manager
- [x] Added to `SG-Finance` and `SG-AllStaff`
- [x] Assigned Microsoft Entra ID P2 license
- [x] Changed temporary password at first sign-in
- [x] Registered Microsoft Authenticator
- [x] Confirmed `CA01` showed Success in the sign-in log

**Resolution:** Account active with department access only, no admin role, and MFA enforced.

### PL-IAM-002: Department transfer, Alex Rivera

| Field | Details |
|---|---|
| Type | Mover |
| Priority | Medium |
| Status | ✅ Resolved |
| Opened / Resolved | 12/27/2026 |
| Requested and approved by | Sara Kaku, HR Manager (simulated) |
| Assigned to | Timothe Tubaka, IT |

**Request:** Alex Rivera is moving from Finance to HR as an HR Specialist.

- [x] Updated job title, department and manager
- [x] Removed `SG-Finance` before adding new access
- [x] Added `SG-HR` and kept `SG-AllStaff`
- [x] Revoked active sessions
- [x] Signed in again with MFA
- [x] Reviewed the audit log for the changes

**Resolution:** HR and company-wide access only. Removing old access first prevented privilege creep.

### PL-IAM-003: Offboarding, Alex Rivera

| Field | Details |
|---|---|
| Type | Leaver |
| Priority | High |
| Status | ✅ Resolved |
| Opened / Resolved | 12/27/2026 |
| Requested and approved by | Sara Kaku, HR Manager (simulated) |
| Assigned to | Timothe Tubaka, IT |

**Request:** Alex Rivera has resigned. Remove all access.

- [x] Disabled the account
- [x] Revoked active sessions
- [x] Removed `SG-HR` and `SG-AllStaff`
- [x] Confirmed no admin roles were assigned
- [x] Removed the Microsoft Entra ID P2 license
- [x] Tested sign-in and confirmed it was refused
- [x] Reviewed the sign-in and audit logs

**Resolution:** Sign-in attempts after offboarding were recorded as Failure with error code 50057 (user account is disabled). The account was disabled, not deleted, so its records remain available.

### PL-IAM-004: Access review, SG-Finance

| Field | Details |
|---|---|
| Type | Access review (AR01-SG-Finance) |
| Priority | Medium |
| Status | ✅ Resolved (result applied) |
| Opened / Resolved | 12/27/2026 |
| Reviewer | Timothe Tubaka, IT |

**Request:** Confirm that every member of `SG-Finance` still needs access. I added one HR user on purpose to test the control.

| User | Recommendation | Decision | Reason |
|---|---|---|---|
| Nkela Yangani | Approve | Approved | Current Finance employee |
| Dikando Kaluku | Deny (inactive) | Approved | Current Finance employee |
| Julia Mpo | Deny (inactive) | Denied | Works in HR, no business need for Finance access |

- [x] Created a one-time review with justification required
- [x] Recorded a decision for all 3 members
- [x] Stopped the review and applied the results
- [x] Confirmed Julia Mpo no longer appears in `SG-Finance`

**Note:** I overrode an "inactive user" recommendation for one current Finance employee. This was a lab test account, and the role still required access.

## What broke and how I fixed it
**Problem:** New policy was greyed out in Conditional Access.
**Cause:** The tenant had no Entra ID P1 or P2 license.
**Fix:** Started a P2 trial, assigned licenses and signed in again.

## What I would do next
- Test `CA02` against a legacy sign-in attempt.
- Use dynamic groups so department changes update access automatically.
- Schedule recurring access reviews with group owners as reviewers.
- Require phishing-resistant MFA for administrators.

## Evidence
Redacted screenshots are in the [evidence](evidence/) folder.
