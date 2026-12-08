# ServiceNow — Identity and Access Support Tickets

## Overview

I used ServiceNow to simulate Tier 1 service desk workflows alongside my [Active Directory Domain Services portfolio](https://github.com/DigiBanham/Active-Directory-DS-Portfolio). The exercises demonstrate incident intake, prioritization, authentication troubleshooting, least-privilege escalation and account provisioning using Active Directory Users and Computers (ADUC).

All cases are simulated, with caller identity verification assumed under organizational policy. ServiceNow and AD DS are managed separately; automated integration is outside the scope of this lab.

## Ticket summary

| Record | Scenario | Process | Priority | Outcome |
| --- | --- | --- | --- | --- |
| `INC0010001` | Domain account lockout | Incident | P4 – Low | Resolved; successful sign-in recorded |
| `INC0010004` | Delegated password-reset access | Access request logged as an incident | P4 – Low | In Progress; escalated to Tier 2 |
| `INC0010005` | New employee domain account | Service request logged as an incident | P3 – Moderate | Fulfillment and successful sign-in recorded |

## INC0010001 — Domain account lockout

**Intake:** A caller reported being locked out after repeated unsuccessful sign-in attempts. I recorded the phone contact, classified the incident under Access & Password / Password Reset and assigned a technician. Low impact and medium urgency resulted in P4 priority.

![ServiceNow incident showing classification, priority, assignment and Resolved state](../Screenshots/01a-Creating-ServiceNow-Ticket.png)

*Figure 1 — Incident classification and prioritization.*

**Investigation:** The caller reported forgetting the domain password. I located the account `aburtt` in ADUC and observed a `badPwdCount` value of 10. This attribute is maintained separately on each domain controller and does not establish the current lockout state or the configured lockout threshold.

![ADUC Attribute Editor showing badPwdCount of 10](../Screenshots/T1b-Investigate-Incident-Cause.png)

*Figure 2 — Failed-password count observed during investigation.*

**Remediation:** I reset the password with the account-unlock and mandatory password-change options selected. The reset dialog reported that the account was already unlocked on the domain controller at the time of capture.

![ADUC password reset dialog showing unlock and password-change options](../Screenshots/T1c-Unlock-Account.png)

*Figure 3 — Password recovery options selected; account status reported as unlocked.*

**Verification:** I recorded the diagnostic findings, remediation and user confirmation of successful authentication after changing the password. The ServiceNow record shows the incident as Resolved.

![ServiceNow work notes and updated resolution notes documenting restored account access](../Screenshots/T1e-Document-Solution-and-Resolution.png)

*Figure 4 — Documented investigation, remediation and reported restoration of access.*

## INC0010004 — Delegated password-reset access

**Intake:** A help desk technician requested password-reset access for users in the IT organizational unit (OU). I classified the email request under Service Requests / Access Request, with low impact, medium urgency and P4 priority. The ticket was assigned to a simulated Tier 2 technician and remains In Progress.

![ServiceNow access request showing priority, technician assignment and In Progress state](../Screenshots/T2a-HelpDeskTechnician-PermissionIssue-png.png)

*Figure 5 — Access request classified and routed for review.*

**Investigation:** Using the Help Desk account on the Windows client, I reproduced an access-denied error when attempting to reset an IT OU user's password. This result is consistent with the existing [HR-scoped password-reset delegation](https://github.com/DigiBanham/Active-Directory-DS-Portfolio/blob/main/Documentation/09-Delegated-Administration-and-RSAT.md).

![ADUC access-denied error for an IT OU password reset under the Help Desk account](../Screenshots/T2b-HelpDeskTechnician-PermissionIssue-png.png)

*Figure 6 — Password reset denied outside the delegated scope.*

**Escalation:** I documented the reproduced error and escalated the request to Tier 2 for authorization review. No permissions were modified. Approval and final fulfillment have not been verified.

![ServiceNow work notes documenting access-denied findings and escalation without permission changes](../Screenshots/T2c-HelpDeskTechnician-PermissionIssue-png.png)

*Figure 7 — Technical findings and least-privilege escalation rationale.*

## INC0010005 — New employee domain account

**Intake:** I recorded a new employee's domain-account request in ServiceNow with P3 priority.

**Fulfillment:** After checking that the requested account did not already exist, I created the employee's account in the Sales OU using ADUC and configured a temporary password requiring a change at first sign-in.

![ADUC new-user wizard summary showing Sales OU placement and mandatory password change](../Screenshots/T3b-Created-New-DomainAccount.png)

*Figure 8 — Account configuration before completing the creation wizard.*

**Verification:** I documented the provisioning actions and employee confirmation of successful authentication after changing the temporary password. The activity history also records a correction of the resolution code to `Resolved – Permanent Fix Applied`.

![ServiceNow onboarding work notes and corrected resolution code](../Screenshots/T3c-Notes-and-Resolution.png)

*Figure 9 — Recorded provisioning outcome and resolution classification.*

## Outcome and scope

These exercises demonstrate incident handling, account recovery, secure escalation and account provisioning within a simulated service desk. Authentication outcomes are recorded in the ticket work notes; direct client sign-in evidence and formal ticket closure are not independently captured.

The access and onboarding requests were logged as Incident records rather than through a dedicated Service Catalog workflow. Request approvals, catalog fulfillment and assignment-group routing remain opportunities for further practice.

## References

- [ServiceNow — Incident management process](https://www.servicenow.com/docs/r/it-service-management/incident-management/incident-management-process.html)
- [ServiceNow — Resolve and close an incident](https://www.servicenow.com/docs/r/it-service-management/incident-management/resolve-and-close-an-incident.html)
- [ServiceNow — Create a catalog request](https://www.servicenow.com/docs/r/it-service-management/service-operations-workspace/create-catalog-request-sow.html)
- [Microsoft Learn — Bad-Pwd-Count attribute](https://learn.microsoft.com/en-us/windows/win32/adschema/a-badpwdcount)
