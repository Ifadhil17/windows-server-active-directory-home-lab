# DNS Troubleshooting

## Objective
Troubleshoot a DNS resolution issue on a Windows 11 domain client.

## Lab Environment
- Windows Server 2022 (DNS Server)
- Windows 11 client (`EMPLOYEE-PC`)
- Active Directory domain: `company.local`
- Server IP: `192.168.56.10`

## Problem
The client could not correctly resolve the domain name `company.local` using its configured DNS server.

## Troubleshooting Steps
- Checked the client's IP configuration using `ipconfig /all`.
- Identified that the client was using an incorrect DNS server.
- Tested DNS resolution directly against the Windows Server using `nslookup company.local 192.168.56.10`.
- Confirmed that the server could resolve the domain name.
- Changed the client's preferred DNS server to `192.168.56.10`.
- Flushed the DNS cache using `ipconfig /flushdns`.

## Resolution
Corrected the client's DNS server configuration to point to the Windows Server.

## Skills Demonstrated
- DNS troubleshooting
- Using `ipconfig` and `nslookup`
- Identifying DNS configuration issues
- Configuring client DNS settings
- Testing name resolution

## Outcome
Identified and corrected an incorrect DNS server configuration. The Windows Server DNS service was able to resolve the domain when queried directly. Final client-side resolution should be verified after the DNS change.
