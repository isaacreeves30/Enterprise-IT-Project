# Lab 001 - Infrastructure Validation

**Date:** 12/31/2026

**Status:** Initial validation completed

## Objective

Validate an existing Windows Server environment and
identify potential infrastructure issues using PowerShell.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | VirtualBox |
| Operating System | Windows Server 2025 |
| Hostname | DC01 |
| Domain | ad.example.com |
| IP Address | 192.168.10.10 |
| Workstation | DESKTOP-123 |
| Host RAM | 8 GB |

## PowerShell Commands Used

### Verify Server Hostname

```powershell
hostname
```

Retrieves the name of the server.

### Verify Active Directory Domain

```powershell
Get-ADDomain
```

Retrieves configuration and structural information
about the Active Directory domain.

### Verify Installed Server Roles

```powershell
Get-WindowsFeature | Where-Object Installed
```

Lists installed Windows Server roles and features.

### Verify Network Configuration

```powershell
Get-NetIPConfiguration
```

Retrieves the server's network settings.

### Verify Domain Computers

```powershell
Get-ADComputer -Filter *
```

Retrieves computer objects registered in Active Directory.

### Verify Infrastructure Services

```powershell
Get-Service NTDS,DNS,DHCPServer
```

Checks the status of Active Directory, DNS, and DHCP.

### Domain Controller Diagnostics

```powershell
dcdiag /q
```

Performs domain controller diagnostics and displays errors.

## Results

- Confirmed the domain controller hostname.
- Verified Active Directory domain configuration.
- Verified installed Windows Server roles and features.
- Reviewed network configuration.
- Identified registered Active Directory computer objects.
- Confirmed that AD DS, DNS, and DHCP services were running.

## Troubleshooting

### Issue 1 - PowerShell Parameter Error

The -Installed parameter was not supported by
Get-WindowsFeature.

Resolved the issue using the PowerShell pipeline
and Where-Object filtering.

**Status:** Resolved

### Issue 2 - Domain Controller Diagnostic Errors

The SystemLog diagnostic test identified:

- Previous unexpected shutdown.
- Unclean system reboot.
- DHCP Users security group lookup or creation error.
- DHCP Administrators security group lookup or creation error.

The DHCP service is running. Additional investigation
is required to determine the root cause.

**Status:** Investigation pending

## Skills Demonstrated

- Windows Server administration
- Active Directory administration
- PowerShell fundamentals
- Infrastructure validation
- Network configuration analysis
- Service monitoring
- Domain controller diagnostics
- Technical troubleshooting

## Next Steps

- Investigate DHCP security groups.
- Verify DHCP authorization.
- Review DHCP scopes.
- Validate DNS functionality.
- Test workstation connectivity.
- Begin Active Directory user administration.
