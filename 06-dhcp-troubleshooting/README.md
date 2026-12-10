# DHCP Troubleshooting

## Objective
Troubleshoot a client network connectivity issue caused by incorrect IPv4 configuration.

## Lab Environment
- Windows Server 2022
- Windows 11 client (`EMPLOYEE-PC`)
- VirtualBox Host-only Network
- Server IP: `192.168.56.10`

## Problem
The Windows 11 client was manually configured with an incorrect IPv4 address outside the network's subnet.

## Troubleshooting Steps
- Used `ipconfig /all` to inspect the client's network configuration.
- Identified an incorrect manually assigned IPv4 address: `192.168.99.50`.
- Confirmed DHCP was disabled on the client.
- Tested connectivity to the server using `ping 192.168.56.10`.
- Changed the client's IPv4 assignment back to Automatic (DHCP).
- Ran `ipconfig /release` and `ipconfig /renew`.
- Tested connectivity to the server again.

## Resolution
Restored automatic IPv4 configuration so the client could obtain an address from the VirtualBox Host-only DHCP service.

## Skills Demonstrated
- IPv4 configuration
- DHCP client troubleshooting
- Using `ipconfig /all`
- Releasing and renewing IP addresses
- Network connectivity testing

## Important Note
The IP address was assigned by VirtualBox Host-only DHCP, not by the Windows Server DHCP role. A DHCP scope was not configured or tested on Windows Server.

## Outcome
Identified and corrected an incorrect client IPv4 configuration, then restored automatic IP assignment and tested connectivity.
