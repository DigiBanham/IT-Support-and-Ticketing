# ServiceNow — DHCP Network Connectivity Tickets

## Overview

These two incidents report the same symptom: an employee on `CLIENT1` cannot reach internal network resources. The scope of each report led to a different investigation. The first points to a shared infrastructure failure on the DHCP server; the second is isolated to one workstation that has no valid DHCP-assigned IPv4 configuration.

I recorded the incidents in ServiceNow and performed the technical work in my Windows homelab. `DC1` (Windows Server 2025) provides AD DS, DNS, DHCP and RRAS/NAT for the `172.16.0.0/24` internal network, and `CLIENT1` runs Windows 11 Enterprise. The DHCP scope and network design are documented in my [Windows Server Infrastructure Lab](https://github.com/DigiBanham/Windows-Server-Infrastructure-Lab/blob/main/Documentation/04-DHCP-Server-Configuration.md).

All cases are simulated. Each fault was introduced on purpose before the ticket was worked, and employee conversations and confirmations are simulated.

## Ticket summary

| Record | Scenario | Fault introduced | Scope | Remediation | Outcome |
| --- | --- | --- | --- | --- | --- |
| `INC0010006` | DHCP Server service stopped | DHCP Server service stopped on `DC1`; client lease released | Shared infrastructure | Started the DHCP Server service | DHCP service restored; client lease renewal confirmed |
| `INC0010007` | Workstation APIPA address | IPv4 lease released on `CLIENT1` | Single workstation | Renewed the DHCP lease remotely | Valid lease, gateway reachability and DNS resolution verified |

Both incidents were recorded with low impact, medium urgency and P4 priority under Network / Connectivity, with `CLIENT1` as the configuration item.

## Expected client configuration

The `172.16.0.0` scope on `DC1` defines the configuration a healthy client should receive. I used it as the baseline for both tickets.

| Setting | Expected value | Source |
| --- | --- | --- |
| Address pool | `172.16.0.100`–`172.16.0.200` | Scope range |
| Subnet mask | `255.255.255.0` | Scope |
| Default gateway | `172.16.0.1` | Option 3 (Router) |
| DNS server | `172.16.0.1` | Option 6 (DNS Servers) |
| DNS domain name | `juancloudsolutions.com` | Option 15 |
| Lease duration | 8 days (`691200` seconds) | Option 51 |

## INC0010006 — DHCP Server service stopped

**Lab setup:** Before opening the ticket, I confirmed that `CLIENT1` held an active lease for `172.16.0.100` with `Get-DhcpServerv4Lease`. I then stopped the DHCP Server service on `DC1` and released the workstation's IPv4 lease with `ipconfig /release`, so `CLIENT1` could not obtain a new address while the server was down.

**Intake:** An employee emailed that internal resources were unreachable after starting the workstation, although it had worked the previous day. I recorded the incident with `CLIENT1` as the configuration item.

![ServiceNow incident INC0010006 showing email channel, Network / Connectivity classification, CLIENT1 configuration item and P4 priority](../Screenshots/T4a-No-Network-Connectivity1.png)

*Figure 1 — Incident intake and classification for the server-side scenario.*

**Scope assessment:** I identified the employee's workstation from the asset record. Simulated reports of additional connectivity incidents suggested a shared infrastructure problem rather than a single faulty device, so I started with the DHCP server instead of the workstation.

**Investigation:** On `DC1`, both `Get-DhcpServerv4Lease` and `Get-DhcpServerv4Scope` failed with Win32 error 1753, which indicates that no RPC endpoint was available to answer the request. Checking the service directly showed that `DHCPServer` was stopped.

```powershell
Get-DhcpServerv4Lease -ScopeId 172.16.0.0
Get-DhcpServerv4Scope
Get-Service DHCPServer
```

![PowerShell on DC1 showing DHCP scope and lease queries failing with error 1753 and the DHCPServer service in a Stopped state](../Screenshots/T4c-DHCP-Investigation.png)

*Figure 2 — DHCP cmdlets fail and the DHCP Server service is stopped.*

A stopped DHCP Server service cannot issue new leases or renew existing ones. Clients that still hold an unexpired lease can keep using their address for a time, but any client that needs a new lease, such as `CLIENT1` after its lease was released, is left without a valid IPv4 configuration.

**Remediation and verification:** I started the service and repeated the queries. The scope returned as Active with the expected range and 8-day lease duration, and the lease for `CLIENT1` (`172.16.0.100`) was listed again.

```powershell
net start dhcpserver
Get-DhcpServerv4Scope
Get-DhcpServerv4Lease -ScopeId 172.16.0.0
```

![PowerShell on DC1 showing the DHCP Server service started successfully, the 172.16.0.0 scope Active and the CLIENT1 lease listed](../Screenshots/T4d-DCHP-Fixed.png)

*Figure 3 — DHCP service restored; scope and lease information available again.*

As a follow-up check, I ran `ipconfig /renew` on `CLIENT1` remotely. The workstation received `172.16.0.100` with the expected subnet mask and default gateway, confirming that clients could again obtain leases from `DC1`.

```powershell
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { ipconfig /renew }
```

![Test-WSMan response from CLIENT1 and a remote ipconfig /renew returning 172.16.0.100, subnet mask 255.255.255.0 and default gateway 172.16.0.1](../Screenshots/T4e-CheckingClientV4Lease.png)

*Figure 4 — CLIENT1 renews its lease from the restored DHCP service.*

**Documentation and closure:** I recorded the investigation in the work notes, resolved the incident with the code `Resolved – Permanent Fix Applied` and later moved it to Closed. The employee's confirmation of restored access was simulated.

![ServiceNow activity for INC0010006 showing work notes, resolution notes, the Resolved state and the later Closed state](../Screenshots/T4f-TicketResolution.png)

*Figure 5 — Work notes, resolution and closure for the server-side incident.*

## INC0010007 — Workstation APIPA address

**Lab setup:** I first tried to stop the DHCP Client service on `CLIENT1`, but it could not be stopped from a domain administrator account. Instead, I released the workstation's IPv4 lease with `ipconfig /release` to simulate a device without a valid DHCP-assigned address.

**Intake:** An employee called to report that internal resources were unreachable after bringing her work laptop from home that morning. Her coworkers were not affected. I recorded the incident and assigned it to myself.

![ServiceNow incident INC0010007 showing phone channel, Network / Connectivity classification, CLIENT1 configuration item and a description noting coworkers are unaffected](../Screenshots/T5a-No-Network-Connectivity2.png)

*Figure 6 — Incident intake; the description indicates an isolated issue.*

**Scope assessment:** Because coworkers on the same network were working normally, a shared DHCP or network failure was unlikely, so I prioritized endpoint troubleshooting. I walked the employee through basic checks, including cable, Wi-Fi, airplane mode and the corporate network connection. These were simulated conversations; the lab workstation uses a virtual Ethernet adapter.

**Remote access check:** From `DC1`, I confirmed that `CLIENT1` was reachable for PowerShell Remoting before working on it remotely.

```powershell
Test-WSMan -ComputerName CLIENT1
Test-NetConnection CLIENT1 -Port 5985
```

Both tests succeeded, but `Test-NetConnection` connected to `CLIENT1` over its IPv6 link-local address (`fe80::`) rather than an IPv4 address. Link-local addresses work only on the local network segment and need no DHCP server, which is why remote management remained available even though the workstation's IPv4 configuration was not.

![Test-WSMan response from CLIENT1 and Test-NetConnection to port 5985 succeeding over an IPv6 link-local address](../Screenshots/T5b-TestingNetworkConnectivity.png)

*Figure 7 — WinRM reachable over IPv6 link-local despite the IPv4 problem.*

**Investigation:** I collected the workstation's IP configuration, adapter status and DHCP Client service status in one remote session.

```powershell
Invoke-Command -ComputerName CLIENT1 -ScriptBlock {
    ipconfig /all
    Get-NetAdapter
    Get-Service Dhcp
}
```

| Check | Observed result |
| --- | --- |
| IPv4 address | `169.254.104.236` (APIPA) |
| Subnet mask | `255.255.0.0` |
| Default gateway | None |
| DNS servers | `fec0:0:0:ffff::1`, `::2`, `::3` |
| Adapter status | Up, 1 Gbps |
| DHCP enabled | Yes |
| DHCP Client service | Running |

A `169.254.0.0/16` address means Windows assigned itself an Automatic Private IP Addressing (APIPA) address because it did not obtain a lease from a DHCP server. With no gateway and no DNS server from DHCP, the client falls back to the deprecated IPv6 site-local DNS addresses `fec0:0:0:ffff::1–3`, which do not resolve names on this network. Because the adapter was up, DHCP was enabled and the DHCP Client service was running, a disabled adapter, a static configuration or a stopped client service could be ruled out.

![Remote ipconfig /all on CLIENT1 showing an APIPA IPv4 address, no default gateway, fec0 DNS servers, DHCP enabled, adapter Up and DHCP Client service Running](../Screenshots/T5c-Investigating-Client-Network.png)

*Figure 8 — APIPA address with an operational adapter and a running DHCP Client service.*

**Expected configuration:** Using the workstation's last known address from the asset record, I identified the matching scope on `DC1` and reviewed its options to establish the baseline shown in [Expected client configuration](#expected-client-configuration).

```powershell
Get-DhcpServerv4Scope
Get-DhcpServerv4OptionValue -ScopeId 172.16.0.0
```

![Get-DhcpServerv4Scope showing the active 172.16.0.0 scope and Get-DhcpServerv4OptionValue showing router, lease, DNS domain name and DNS server options](../Screenshots/T5d-ExpectedDHCPScope-Configs.png)

*Figure 9 — DHCP scope and options used as the expected baseline.*

**Remediation:** I requested a new lease remotely and then reviewed the full configuration.

```powershell
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { ipconfig /renew }
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { ipconfig /all }
```

| Setting | Before | After |
| --- | --- | --- |
| IPv4 address | `169.254.104.236` | `172.16.0.100` |
| Subnet mask | `255.255.0.0` | `255.255.255.0` |
| Default gateway | None | `172.16.0.1` |
| DHCP server | None | `172.16.0.1` |
| DNS servers | `fec0:0:0:ffff::1–3` | `172.16.0.1` |
| Lease | None | 8 days (obtained Dec 10, expires Dec 18) |

Every value matched the scope baseline, including the 8-day lease duration.

![Remote ipconfig /renew and ipconfig /all on CLIENT1 showing 172.16.0.100, subnet mask 255.255.255.0, gateway, DHCP server and DNS server 172.16.0.1 and an eight-day lease](../Screenshots/T5e1-DHCP-Resolution-Results.png)

*Figure 10 — Valid DHCP configuration restored and matched to the scope.*

**Verification:** I confirmed IPv4 reachability to the default gateway from `CLIENT1`.

```powershell
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { ping 172.16.0.1 }
```

![Remote ping from CLIENT1 to 172.16.0.1 with four replies and 0% packet loss](../Screenshots/T5e2-IPv4ConnectivityTest.png)

*Figure 11 — IPv4 connectivity to the default gateway restored.*

I then checked the client's DNS server assignment and tested internal and external name resolution remotely.

```powershell
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { Get-DnsClientServerAddress }
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { Resolve-DnsName DC1 }
Invoke-Command -ComputerName CLIENT1 -ScriptBlock { Resolve-DnsName microsoft.com }
```

The Ethernet adapter now uses `172.16.0.1` for IPv4 DNS. `DC1` resolved to `172.16.0.1` from the domain zone, and `microsoft.com` returned A and AAAA records, confirming internal and external name resolution through `DC1`.

![Remote Get-DnsClientServerAddress showing 172.16.0.1 on the Ethernet adapter, and Resolve-DnsName returning records for DC1 and microsoft.com](../Screenshots/T5f-Verify-DNS-Functionality.png)

*Figure 12 — DNS server assignment and internal and external name resolution verified.*

**Documentation and closure:** I recorded the findings in the work notes and resolved the incident with the code `Resolved – Permanent Fix Applied`, then moved it to Closed. The workstation's IPv4 configuration was restored and verified against the DHCP scope, with gateway reachability and DNS resolution confirmed. The employee's confirmation of restored access was simulated.

![ServiceNow activity for INC0010007 showing work notes, resolution notes, the Resolved state and the later Closed state](../Screenshots/T5g-TicketResolution.png)

*Figure 13 — Work notes, resolution and closure for the workstation incident.*

## Outcome and scope

Together, the tickets show how the scope of a report shapes troubleshooting. A possible multi-user outage led to a server-side check that found a stopped service. A single-user report led to remote endpoint diagnostics, a comparison against the DHCP scope and a verified lease renewal. Both incidents were resolved and closed in ServiceNow.

Both faults were introduced deliberately. The root cause in `INC0010007` was simulated by releasing the lease, so the investigation demonstrates diagnosis and recovery of an APIPA condition rather than discovery of an organic fault.

## References

- [Microsoft Learn — Troubleshooting guide for DHCP](https://learn.microsoft.com/en-us/windows-server/troubleshoot/troubleshoot-dhcp-issue)
- [Microsoft Support — How to use automatic TCP/IP addressing without a DHCP server](https://support.microsoft.com/kb/220874)
- [Microsoft Learn — Get-DhcpServerv4Scope](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4scope)
- [Microsoft Learn — Get-DhcpServerv4OptionValue](https://learn.microsoft.com/en-us/powershell/module/dhcpserver/get-dhcpserverv4optionvalue)
- [Microsoft Learn — Test-NetConnection](https://learn.microsoft.com/en-us/powershell/module/nettcpip/test-netconnection)
- [Microsoft Learn — ipconfig](https://learn.microsoft.com/en-us/windows-server/administration/windows-commands/ipconfig)
- [Microsoft Learn — IPv6 link-local and site-local addresses](https://learn.microsoft.com/en-us/windows/win32/winsock/link-local-and-site-local-addresses-2)
