# windows-server-active-directory-home-lab

# Windows Server 2022 – Active Directory Home Lab

## Project Overview

This project involved building and configuring a small business IT environment using Oracle VirtualBox, Windows Server 2022 and Windows 11.

The purpose of this home lab was to develop practical, hands-on experience with Windows Server administration, Active Directory, user management, file permissions and basic IT support troubleshooting.

I also created troubleshooting scenarios to simulate common problems an IT support technician may encounter in a workplace.

## Lab Environment

| Component | Configuration |
|---|---|
| Virtualisation | Oracle VirtualBox |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 |
| Domain Name | company.local |
| Domain NetBIOS | COMPANY |
| Server IP | 192.168.56.10 |
| Client Computer | EMPLOYEE-PC |
| Network | VirtualBox Host-Only Network |

## Skills and Tasks Completed

### 1. Active Directory Domain Services

- Installed Active Directory Domain Services (AD DS).
- Created a new domain named `company.local`.
- Promoted Windows Server 2022 to a domain controller.
- Created an organisational unit (OU) named Employees.
- Joined a Windows 11 client computer to the domain.

### 2. User and Group Management

- Created domain user accounts.
- Created a security group named IT Support.
- Added users to the appropriate security groups.
- Tested domain user logins on the Windows 11 client.

### 3. Shared Folders and Permissions

- Created shared folders for HR and IT departments.
- Configured folder sharing permissions.
- Configured NTFS permissions.
- Tested user access to shared folders.
- Verified that users had different levels of access depending on their permissions and group membership.

### 4. Account Lockout Policy

- Configured an account lockout policy using Group Policy.
- Set the account lockout threshold to five failed login attempts.
- Set the lockout duration to 15 minutes.
- Tested account lockout and account unlocking.

### 5. DNS Troubleshooting

**Scenario:** An employee could not resolve the company domain name.

**Investigation:**
- Tested DNS resolution using `nslookup`.
- Checked network configuration using `ipconfig /all`.
- Confirmed that the client could resolve the domain when querying the Windows Server DNS address directly.
- Identified an incorrect DNS server configuration on the client.

**Resolution:**
- Corrected the client's preferred DNS server to `192.168.56.10`.
- Flushed the DNS resolver cache.
- Confirmed that the Windows Server DNS service responded successfully to a direct query; final client-side resolution after the DNS change was not recorded.

### 6. DHCP / IP Configuration Troubleshooting

**Scenario:** An employee could not connect to the company server.

**Investigation:**
- Inspected the client's IP configuration using `ipconfig /all`.
- Identified an incorrectly configured manual IP address (`192.168.99.50`).
- Confirmed that the client was not obtaining its IP address automatically.

**Resolution:**
- Changed the client's IP assignment to Automatic (DHCP).
- Released and renewed the IP address using Command Prompt.
- Tested connectivity to the Windows Server.

**Note:** IP addresses were assigned using VirtualBox Host-Only DHCP during this exercise. The Windows Server DHCP role was installed, but a DHCP scope was not configured.

## Troubleshooting Commands Used

| Command | Purpose |
|---|---|
| `ipconfig` | View IP configuration |
| `ipconfig /all` | View detailed network configuration |
| `ipconfig /release` | Release the current DHCP lease |
| `ipconfig /renew` | Request an IP address |
| `ipconfig /flushdns` | Clear the DNS cache |
| `ping` | Test network connectivity |
| `nslookup` | Test DNS name resolution |
| `gpupdate /force` | Refresh Group Policy |
| `gpresult /r` | View applied Group Policy information |

## Technologies Used

- Windows Server 2022
- Windows 11
- Active Directory Domain Services
- Group Policy Management
- DNS
- DHCP (VirtualBox Host-Only DHCP)
- NTFS Permissions
- Oracle VirtualBox

## Project Outcome

Through this project, I gained practical experience creating and managing a small Windows domain environment.

I developed a better understanding of Active Directory administration, user and group management, file permissions, DNS resolution, DHCP client configuration and basic network troubleshooting.

I also practised investigating technical issues, identifying likely causes, applying fixes and verifying that services were working correctly.

This project represents my practical learning and development towards an entry-level IT Support / Help Desk role.

---

**Project Type:** Personal Home Lab  
**Status:** Core lab exercises completed; further improvements planned.
