# Windows Active Directory — Identity & Access Management Lab

I tested how group membership controls access to department shares and who can reset another user's password in a Windows Server 2025 lab.

## Purpose and environment

A Windows Server 2025 domain controller provides AD DS and DNS for a Windows 11 Pro domain-joined workstation in VirtualBox. The VMs communicate over a host-only virtual network. This kept the domain exercises separate from the physical Fortinet lab; **domain traffic does not pass through the FortiGate**.

The lab uses a custom department-based OU structure for users, computers, groups, and service accounts. Four *fictional* users and five security groups were created for IT, Human Resources, Finance, Operations, and help desk delegation.

## Work completed

- Installed and validated AD DS/DNS services, including healthy domain-controller service checks.
- Joined a Windows 11 Pro workstation to the domain and placed the computer object in the intended Workstations OU.
- Verified interactive domain sign-in with `whoami`.
- Configured a **Workstation Baseline** GPO with a 15-minute inactivity lock. Verified application from the client with `gpresult /scope computer /r` and the resulting `InactivityTimeoutSecs = 900` registry value.
- Delegated password-reset and force-change-at-next-logon rights to a help desk group for lab user OUs. Confirmed a test user's password reset and forced change at sign-in.
- Configured an SMB department share with group-based NTFS permissions, removing broad access and restricting department directories by security group.
- Tested **four** fictional department users. Users could access their own departmental folders; cross-department access checks were denied.

## Department drive mapping

I configured four Group Policy Drive Maps entries. The [Finance screenshot](../README.md#department-drive-mapping) shows one mapped drive. On December 11, I checked the path behind `S:` for each department and opened the mapped share. Windows denied Operations and HR access to Finance, and denied Finance and IT access to HR. The [test matrix](hybrid-identity-intune.md#following-an-operations-sign-in-from-failure-to-a-working-drive) records the four checks.

## Troubleshooting

- A computer-scope `gpresult` check initially returned Access Denied until run elevated.
- One security group was misnamed and corrected.
- A workstation DNS resolver initially pointed to a non-domain DNS server. Changing it to the domain controller and flushing the cache resolved the domain lookup problem. See [troubleshooting](troubleshooting.md).

## What remains

A standard HR user received [Access Denied](hybrid-identity-intune.md#who-can-reset-a-password) when attempting a password reset. The delegated technician's rights outside the assigned OU and cleanup of stale DNS forwarders remain open.
