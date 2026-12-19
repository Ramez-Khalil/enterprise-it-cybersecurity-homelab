# IT Infrastructure & Security HomeLab

I built a segmented Fortinet network and a Windows Server domain on my own hardware. I then connected three test accounts to Microsoft Entra ID and enrolled a Windows 11 VM in Intune.

The [hybrid identity case study](docs/hybrid-identity-intune.md) follows a user from a local password change to Microsoft 365 sign-in. It also compares Outlook access from managed and unmanaged devices.

## Verified project work

| Area | What was built and tested | Status |
| --- | --- | --- |
| **Fortinet network segmentation** | FortiGate 60F and FortiLink-managed FortiSwitch 108F-POE; test-device and storage VLANs, DHCP, outbound NAT, and a limited storage-management policy. Cross-VLAN traffic was blocked before the relevant allow policy and worked afterward. | Allow and deny tests passed |
| **Windows Active Directory** | Configured AD DS and DNS on Windows Server 2025, created department OUs and five security groups, and joined a Windows 11 client. | Domain sign-in verified |
| **Hybrid identity and Intune** | Synchronized a pilot OU, enrolled a Windows 11 VM through Autopilot and rotated its local administrator password with Windows LAPS. | [Three synced users and one compliant device](docs/hybrid-identity-intune.md#cloud-test-results) |
| **Microsoft Sentinel** | Ingested Entra sign-in and audit logs. Tested a five-event threshold and used a separate synthetic rule to verify incident creation. | [One test alert and one incident](docs/hybrid-identity-intune.md#testing-the-sentinel-detection) |
| **Policy and access controls** | Applied a 15-minute workstation lock and delegated password resets to Help Desk. | [Standard user reset denied](docs/hybrid-identity-intune.md#who-can-reset-a-password) |
| **Department drive mapping** | I verified that Operations, HR, Finance and IT users could open their own mapped `S:` drive. Windows denied each attempt to read a different department’s share. | [All four tests passed](docs/hybrid-identity-intune.md#following-an-operations-sign-in-from-failure-to-a-working-drive) |
| **Network/DNS troubleshooting** | Resolved a stale client DNS configuration and an AD client's incorrect DNS resolver; validated resolution after the fixes. | Two documented cases |
| **Linux SSH security test** | On an owned Ubuntu target, tested an intentionally weak SSH credential, changed the password and SSH settings, enabled fail2ban, and reran the same test. No password was recovered on retest; fail2ban recorded a ban. | Attack → harden → detect → retest completed, October 11, 2026 |
| **NAS and storage** | Deployed Synology DSM on the storage VLAN and checked disk health before creating a storage pool. | DSM reachable. SMART checks flagged the disks. |
| **Virtualization** | Used separate host-only and NAT adapters for the Windows domain lab. | Resolved a black screen by changing the graphics controller. |

## Lab architecture

```mermaid
flowchart TD
  Internet --> HomeRouter[Household router]
  HomeRouter --> MoCA[MoCA connection]
  MoCA --> FortiGate[FortiGate firewall / DHCP / NAT]
  FortiGate --> FortiSwitch[FortiLink-managed FortiSwitch]
  FortiSwitch --> TestVLAN[Test-device VLAN]
  FortiSwitch --> StorageVLAN[Storage VLAN / Synology NAS]
  FortiSwitch --> Host[VirtualBox host]
  Host --> DC[Windows Server / AD DS / DNS]
  Host --> Client[Windows 11 domain client]
  DC <-->|Host-only AD traffic| Client
  DC -->|Pilot OU sync| Entra[Microsoft Entra ID]
  Host --> Pilot[Windows 11 Autopilot VM]
  Pilot -->|Join| Entra
  Pilot -->|Enrollment| Intune[Microsoft Intune]
  Entra -->|Sign-in and audit logs| Sentinel[Microsoft Sentinel]
```

The workstation reaches the domain controller over a VirtualBox host-only network. That traffic stays on the host, so the FortiGate tests cover the physical lab VLANs.

## Department drive mapping

![Finance S: drive in Windows File Explorer](evidence/gpo-finance-mapped-drive.png)

The October screenshot shows the Finance mapping. In December, I checked the network path and effective permissions for all four departments. The [test matrix](docs/hybrid-identity-intune.md#following-an-operations-sign-in-from-failure-to-a-working-drive) lists each successful mapping and the cross-department read that Windows denied.

## Documentation and evidence

- [Hybrid identity, Intune and Zero Trust lab](docs/hybrid-identity-intune.md) — synchronization, endpoint management, Conditional Access and Sentinel.
- [SSH hardening and retest](docs/ssh-hardening-and-retest.md) — authentication logs, service recovery and the fail2ban result.
- [Active Directory](docs/active-directory.md) — domain build, role-based access, verification, and remaining tasks.
- [Networking](docs/networking.md) — Fortinet VLAN, DHCP, NAT, and firewall policy scope.
- [Troubleshooting](docs/troubleshooting.md) — two DNS incidents and the diagnosis/fix methodology.
- [Virtualization](docs/virtualization.md) — design and VM verification.
- [PowerShell system inventory](https://github.com/Ramez-Khalil/enterprise-it-cybersecurity-homelab/tree/d2c6eb4086389dd5f4f8daecdf54ad1c9068b055/labs/powershell-system-inventory) — Windows version, CPU, usable RAM and disk space exported to CSV, with a synthetic example.
- [Architecture](docs/architecture.md) — why physical networking and AD virtualization are separated.
- [Cybersecurity lab](docs/cybersecurity-lab.md) — authorization boundaries and defensive testing.
- [Architecture diagrams](diagrams/network-topology.md) and [AD diagram](diagrams/active-directory-structure.md) — conceptual topology and directory relationships.

## Current follow-ups

- **Network isolation** — The Ubuntu target was reachable from the main lab subnet. Restricting access to the test VLAN remains open.
- **Switching** — The Aruba and Cisco switches are racked. Multi-vendor trunking remains untested.
- **Storage** — I deferred the storage pool until healthy disks are available.
- **Fortinet evidence** — The [policy test](docs/networking.md#firewall-policy-work-and-validation) documents the before-and-after results. Traffic-log screenshots are still pending.
