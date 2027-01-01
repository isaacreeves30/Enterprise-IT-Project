Lab Part 1: - Infrastructure Validation
Date: 12/31/26
Objective: Validate an existing Windows Server environment and confirm that core enterprise infrastructure roles and services are operational using PowerShell.
Enviornment: - Hypervisor: VirtualBox
- Operating System: Windows Server 2025
- Hostname: DC01
- Domain: ad.example.com
- IP Address: 192.168.10.10
- Registered Workstation: DESKTOP-123
Commands used: 
hostname (pulls name from server)
Get-ADDomain ( retrieves detailed configuration and structural information about an Active Directory (AD) domain)
Get-WindowsFeature | Where-Object Installed ( lists only the roles and features currently installed on a Windows Server.)
Get-NetIPConfiguration (retrieves your computer's network settings)
Get-ADComputer -Filter * (Gets every computer object in Active Directory)
Get-Service NTDS,DNS,DHCPServer (check the running status of the three core Windows Server infrastructure services—Active Directory, DNS, and DHCP)

Results
- Confirmed the domain controller hostname.
- Verified Active Directory domain configuration.
- Verified installed Windows Server roles and features.
- Reviewed server network configuration.
- Identified registered Active Directory computer objects.
- Confirmed that Active Directory, DNS, and DHCP services were running.

Troubleshooting
Initially attempted to use the -Installed parameter with Get-WindowsFeature. PowerShell returned a ParameterBindingException because the parameter was unsupported.

Resolved the issue by piping the command output to Where-Object Installed.

Next Steps
- Perform additional domain controller diagnostics.
- Validate DNS resolution and DHCP configuration.
- Review existing organizational units and security groups.
- Begin employee provisioning and PowerShell automation.
