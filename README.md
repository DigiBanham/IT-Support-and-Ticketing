# IT Support and Ticketing Lab

A hands-on service desk portfolio demonstrating Tier 1 incident handling, authentication troubleshooting, account provisioning, least-privilege escalation and DHCP network troubleshooting using ServiceNow, Active Directory Domain Services (AD DS) and Windows Server.

I manage simulated support records in ServiceNow and perform the associated technical tasks in my existing Windows homelab. The two environments are managed separately; no automated integration or production support experience is claimed.

## Project at a glance

| Metric | Lab result |
| --- | ---: |
| Documented support scenarios | 5 |
| Incidents recorded as Resolved or Closed | 3 |
| Access requests escalated to Tier 2 (In Progress) | 1 |
| Onboarding requests with fulfillment recorded | 1 |
| Documentation modules | 2 |
| Screenshots embedded / retained | 22 / 24 |

All scenarios use ServiceNow Incident records; the access and onboarding requests have not yet been implemented through a dedicated Service Catalog workflow.

## Explore by technical competency

| Scenario | Skills demonstrated | Recorded outcome |
| --- | --- | --- |
| [INC0010001 — Domain account lockout](Documentation/01-ServiceNow-Identity-and-Access-Tickets.md#inc0010001--domain-account-lockout) | Intake, priority assessment, ADUC authentication diagnostics, password recovery, work and resolution notes | Resolved; successful sign-in recorded |
| [INC0010004 — Delegated password-reset access](Documentation/01-ServiceNow-Identity-and-Access-Tickets.md#inc0010004--delegated-password-reset-access) | Permission-denied reproduction, OU-scoped delegation, authorization review, Tier 2 escalation | In Progress; no permissions modified |
| [INC0010005 — New employee domain account](Documentation/01-ServiceNow-Identity-and-Access-Tickets.md#inc0010005--new-employee-domain-account) | Duplicate-account check, departmental OU placement, temporary password, mandatory password change | Fulfillment and successful sign-in recorded |
| [INC0010006 — DHCP Server service stopped](Documentation/02-DHCP-Network-Connectivity-Tickets.md#inc0010006--dhcp-server-service-stopped) | Scope assessment, DHCP server diagnostics, service recovery, client lease renewal | Closed; DHCP service and client lease restored |
| [INC0010007 — Workstation APIPA address](Documentation/02-DHCP-Network-Connectivity-Tickets.md#inc0010007--workstation-apipa-address) | PowerShell Remoting, APIPA diagnosis, DHCP scope baseline, lease renewal, gateway and DNS verification | Closed; IPv4 configuration, connectivity and DNS verified |

[Identity and access tickets](Documentation/01-ServiceNow-Identity-and-Access-Tickets.md) · [DHCP network connectivity tickets](Documentation/02-DHCP-Network-Connectivity-Tickets.md) · [Screenshot evidence](Screenshots/)

## Implementation highlights

- Recorded, classified, prioritized and assigned simulated support tickets in ServiceNow.
- Investigated failed domain authentication using ADUC and documented password recovery and reported restoration of access.
- Reproduced a password-reset denial outside the Help Desk account's delegated OU scope and escalated for authorization review without modifying permissions.
- Provisioned a new Sales OU domain account with a mandatory password change at first sign-in and recorded the fulfillment outcome.
- Traced a multi-user connectivity report to a stopped DHCP Server service, restored it and confirmed a client lease renewal.
- Diagnosed a workstation APIPA address over PowerShell Remoting, renewed its DHCP lease and verified the result against the DHCP scope, default gateway and DNS resolution.
- Documented diagnostic findings, remediation, escalation decisions and user-reported authentication outcomes.

## Environment and related projects

| Component | Role |
| --- | --- |
| ServiceNow | Simulated service desk records and ticket lifecycle |
| Windows Server 2025 / AD DS | Directory, account administration and delegated access |
| Windows Server 2025 / DHCP and DNS | Client IPv4 addressing and name resolution for network troubleshooting |
| PowerShell Remoting (WinRM) | Remote endpoint diagnostics and DHCP lease renewal |
| Windows 11 / ADUC / RSAT | Client-side administrative and troubleshooting exercises |
| Oracle VirtualBox | Shared Windows lab environment |

- [Active Directory Domain Services Portfolio](https://github.com/DigiBanham/Active-Directory-DS-Portfolio) — identity administration, account security and delegated administration.
- [Windows Server Infrastructure Lab](https://github.com/DigiBanham/Windows-Server-Infrastructure-Lab) — virtualization, DNS, DHCP, routing and network troubleshooting.

## Scope and current learning

All cases are simulated, and faults in the network scenarios were introduced deliberately. Caller identity verification is assumed under organizational policy. For the identity tickets, authentication outcomes are recorded in the work notes; direct sign-in evidence and formal closure are not independently captured. No access approval or fulfillment is claimed for the escalated permission request.

**Currently learning / in progress:** Service Catalog request fulfillment, request approvals, assignment-group routing, customer-facing updates, SLA awareness, formal closure verification for the identity tickets and additional ticket-based Windows endpoint troubleshooting. Future exercises will apply these workflows to additional technical support scenarios.
