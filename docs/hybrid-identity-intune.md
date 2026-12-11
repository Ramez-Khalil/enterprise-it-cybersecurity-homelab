# Hybrid identity, Intune and Zero Trust lab

**Local draft for technical and portfolio review · December 10–11, 2026**  
Can an employee use the same identity on premises and in Microsoft 365, while access to Microsoft 365 depends on the device they use? This pilot is designed to answer that question with three fictional employees and one managed Windows VM. The first stage uncovered a workstation trust failure during sign-in. After the four department access tests passed, the pilot OU was synchronized to Entra and the three resulting cloud accounts were verified.

```mermaid
flowchart LR
  WS["Existing Windows workstation"] -->|Domain sign-in, Group Policy and department shares| DC["Existing Windows Server domain controller"]
  DC -->|OU-filtered directory sync, three users verified| E["Dedicated Microsoft Entra tenant"]
  VM["New NAT-only Windows pilot VM"] -. "User-driven Autopilot and Entra join" .-> E
  E -->|Scoped MDM enrollment and check-in| I["Intune compliance, apps and LAPS"]
  I -. "Compliance signal" .-> CA["Conditional Access for Microsoft 365"]
  E -. "Sign-in and audit logs" .-> S["Microsoft Sentinel"]
```

The workstation and domain controller already support domain sign-in. The dotted connections show the flows that still need an end-to-end test. The pilot VM has EFI Secure Boot and a virtual TPM. Windows 11 Enterprise Evaluation reached its first country or region screen. A VM snapshot preserved this starting point before sign-in or enrollment. The guest reported Windows build 10.0.26300.9457.

## Following an Operations sign-in from failure to a working drive

In October, the Finance department drive appeared in File Explorer. For the December regression, the success criterion was stricter. Each employee needed to sign in, identify the server path behind S:, and open the department folder.

![Historical Finance department mapped drive](../evidence/finance-mapped-drive-detail.png)

The Operations user reached a Windows trust error before the desktop opened. On the domain controller, the workstation computer object was enabled in its expected OU. The employee account was enabled and unlocked. A read of the live Group Policy preferences also found all four department paths and their corresponding security groups.

![The trust error displayed during the Operations sign-in](../evidence/workstation-domain-trust-error.png)

![Four S drive policy items with department paths and group targets, with internal identifiers redacted](../evidence/department-drive-map-policy.png)

On a later sign-in, the Operations employee reached the desktop. The client reported the expected identity and logon server. `net use S:` showed the Operations share with status OK. Listing that drive succeeded. Listing the Finance folder from the same session returned Access Denied. The user policy report named Department Drive Maps.

![Operations drive opens and Finance access is denied in the same signed-in session](../evidence/operations-drive-access-test.png)

This retest changed the diagnosis. The Operations mapping and access rules worked end to end in that session. The earlier sign-in error remains unexplained. No GPO edit, domain rejoin or trust repair took place between the recorded failure and success. A successful session establishes the access result for that user at that time.

The four-user regression finished with the following observed results. Each employee signed in on the same workstation. In each session, the user policy report listed Department Drive Maps.

| Employee role | S: destination opened | Cross-department read attempted | Result |
|---|---|---|---|
| Operations | Operations | Finance | Access denied |
| HR | HR | Finance | Access denied |
| Finance | Finance | HR | Access denied |
| IT | IT | HR | Access denied |

To repeat the drive check, sign in as the test employee and run these commands in that session. The mapping shows the share behind S:, the directory listing tests read access, and the policy report identifies the applied user GPO.

```powershell
whoami
net use S:
Get-ChildItem S:\ -ErrorAction Stop
gpresult /scope user /r
```

Then try listing the other department shown in the table using its UNC path. Record the Windows error. An empty folder can still be readable, so an empty listing alone cannot establish an access denial.

## Who can reset a password?

The HR session provided a second client check. The employee opened the HR drive, and Finance enumeration returned Access Denied. That same session made it possible to test whether someone outside Help Desk could reset another employee’s password.

The lab already had a successful Help Desk test. For the negative case, a new disabled user was placed in the HR OU. The operator checked the inherited reset right and the acting user's group membership first. A single attempt against the disposable account returned `E_ACCESSDENIED` (`0x80070005`). A separate directory read confirmed the target stayed disabled and its password-set timestamp was empty.

![Standard HR user receives Access Denied on the disabled test target](../evidence/standard-user-reset-denied.png)

This result covers an ordinary employee attempting a reset. Testing what a delegated technician can do outside the assigned OU is a separate case.

## Cloud baseline

The tenant had 25 Business Premium trial seats, with one assigned. The assigned account showed Entra ID P1 and Intune Plan 1 enabled. Intune reported an active account with Microsoft Intune as the MDM authority and zero enrolled devices. This establishes the starting point for the enrollment test. Security Defaults was enabled when recovery-account setup began.

Two cloud-only emergency accounts each reached Security info from a fresh browser session. The first sign-in log recorded single-factor authentication. Each account then registered a separate authenticator entry and received a direct Global Administrator assignment at organization scope. The two entries share one physical phone, so loss of that device would affect both accounts. One recovery user reached the Entra admin center as Global Administrator. An initial portal event showed a single-factor requirement. Fifteen seconds later, a second event recorded a successful OATH verification code. Privileged MFA for the other account remains owner-reported and awaits log verification.

Four cloud security groups were created for enrollment users, Autopilot devices, LAPS help desk access and Conditional Access testing. Each group started empty with directory role assignment disabled.

## Preparing the Windows enrollment pilot

Automatic MDM enrollment was scoped to one pilot user group. The Windows Information Protection user scope remained set to None. A separate pilot device group received a user-driven Autopilot profile for Microsoft Entra join. The profile assigns a standard user account, shows the license terms and privacy settings, and leaves pre-provisioning and automatic conversion of targeted devices off.

![Autopilot OOBE settings showing user-driven Entra join and a standard user account](../evidence/autopilot-oobe-settings.png)

The pilot Enrollment Status Page appeared at priority 1 alongside the built-in default. It targets the same device group and shows setup progress with a 60-minute timeout. Setup can proceed without waiting for every app and profile. The portal confirmed both group assignments. On the registered device, the Autopilot profile moved from Pending to Assigned in about five minutes. During the first user enrollment, the Enrollment Status Page showed device preparation working, followed by the first managed check-in at 06:52 PST. A standard administrative unit contained the pilot device as its only member and now scopes the LAPS reader assignment to that device.

Intune reported successful Win32 uploads for Google Chrome 159.0.8154.59 and 7-Zip 26.06. Chrome uses a native 64-bit file-version detection rule that accepts the packaged version or later. Both packages were later assigned as Required to the pilot device group. After enrollment, Alex opened Chrome from its desktop shortcut and 7-Zip File Manager from its installed Program Files folder. Both windows launched successfully.

![Intune shows successful uploads for Chrome and 7-Zip and lists Chrome as unassigned](../evidence/intune-app-upload-results.png)

![7-Zip File Manager running on the enrolled pilot](../evidence/7zip-launch.png)

## Conditional Access in report-only mode

Routine evidence review used a dedicated cloud account with one directory role, Reports Reader. After registering an authenticator, the account opened both an employee sign-in event and a directory role-assignment audit event. The employee sign-in showed which authentication method accepted the password. The audit event showed when the directory change succeeded.

When preparing this account for Conditional Access, the bulk license form showed one selected service. A separate readback showed that all 53 services had actually been assigned. The individual user editor corrected the assignment. Entra then reported one active service out of 53, Microsoft Entra ID P1.

I kept Security Defaults enabled during testing. For a tenant created in December 2026, that baseline includes blocking device code flow. The replacement policies cover that flow as well as MFA and legacy authentication. The Office 365 compliance requirement applies only to the pilot group. [Microsoft Entra Security Defaults](https://learn.microsoft.com/en-us/entra/fundamentals/security-defaults)

Three policies target the pilot user group and exclude the emergency accounts’ group. One requires MFA across all resources. Another blocks Exchange ActiveSync and other legacy clients across all resources. The third requires a compliant device for the Office 365 suite. Each policy was saved in report-only mode with Security Defaults enabled.

A What If check used a recovery user, a Windows browser and Exchange Online. All three policies appeared under “Policies that will not apply” with “Users and groups” as the reason. The account was outside the included group and inside the excluded group, so the simulation could not isolate either condition.

Entra What If evaluated a pilot employee for Office 365 Exchange Online on Windows. Across the two simulations, only the client type changed. All three policies remained in Report-only mode.

| Simulated client | Applicable policies | Other results |
|---|---|---|
| Browser | CA-01 (require MFA) and CA-03 (require a compliant device) | CA-02 did not apply. Entra gave “Client app” as the reason. |
| Other clients | CA-01 (require MFA), CA-02 (block access) and CA-03 (require a compliant device) | All three policies applied in the simulation. |

The enrollment also produced a real sign-in event. At 06:45:05 Pacific, the Microsoft Authentication Broker signed the pilot employee in successfully. The MFA policy reported “User action required.” The Office 365 device policy and the legacy client block both reported “Not applied.” The Outlook comparison below used the same user and application in both browser sessions.

![Entra report-only results for the three policies during enrollment](../evidence/enrollment-report-only-results.jpg)

At 09:45:28 Pacific, the same employee opened Outlook using Chrome Guest on the unmanaged host. Entra reported Managed and Compliant both set to No. The compliant-device policy reported Failure and MFA reported User action required. The sign-in itself succeeded while the policies were in report-only mode. The managed Edge result and this host result establish the difference in policy evaluation.

At 09:17:32 Pacific, Alex opened Outlook on the pilot VM in Chrome. The VM was compliant in Intune, but Chrome's Entra sign-in showed Managed and Compliant both set to No. The compliant-device policy reported Failure in report-only mode, and Outlook opened. The retry with Alex's Edge work profile generated a successful Outlook sign-in at 09:29:07. Entra showed Managed and Compliant both set to Yes, and the device ID matched the enrolled pilot. The compliant-device and MFA policies both reported Success. This comparison shows how browser device claims affect the policy evaluation.

## Following a password change from AD to Microsoft 365

The lab owner reset a pilot employee’s password on the domain controller. At 07:30:20 Pacific, Connect recorded a successful password hash synchronization for that employee in event 657. At 07:36:14, the employee signed in to My Apps. Entra’s authentication details identified the method as Password Hash Sync and the result as “Correct password.” Together the two records trace the new credential from the directory that owns it to the service that accepted it.

I verified the account lifecycle from local AD through Microsoft Entra. Connect exported one update when the account was disabled. At 07:48:45, My Apps rejected a fresh sign-in with error 50057 and the reason “The user account is disabled.” After the account was re-enabled in AD, Connect exported one update at 07:53:33. At 07:56:54, Entra logged a fresh My Apps sign-in with Password Hash Sync and “Correct password.” The employee reached the dashboard, and the account remains enabled.

## Checking the managed local administrator

The device’s first compliance evaluation passed seven settings. Defender and real-time protection were both active. The separate check for current security intelligence failed while Windows was updating.

![Eight Intune compliance settings, including the failed Defender security intelligence check](../evidence/pilot-compliance-first-evaluation.jpg)

Intune reported successful delivery of the Windows LAPS policy under the device’s system account. The protected password page showed the first rotation at 06:55:16 Pacific on December 11 and the next rotation scheduled for January 10.

![Initial LAPS rotation and the next scheduled rotation, with the password concealed](../evidence/laps-backup-timestamps.jpg)

The help desk pilot retrieved the credential privately. At 08:18:08 Pacific, the Entra audit log recorded a successful “Recover device local administrator password” event. The actor matched the help desk account, and the target matched the enrolled device. Intune completed the subsequent rotation at 08:20:46. Two seconds later the backed-up password showed the new rotation time. The screenshots preserve the timestamps without exposing either password.

![Entra audit activity for the help desk retrieval](../evidence/laps-recovery-audit.jpg)

![Updated LAPS backup time after the help desk retrieval and manual rotation](../evidence/laps-after-rotation.jpg)

Alex then signed in to a separate Chrome Guest session. As the device’s registered owner, he could open its properties. His device menu omitted local administrator password recovery. Opening Casey’s recovery link directly showed the correct device heading and a loading indicator for more than a minute. No credential or reveal control appeared. This verifies the observed portal behavior. The page did not report a server error code.

## Planned cloud tests

| Component | Planned scope and evidence | Current result |
|---|---|---|
| Identity | Inspect staged exports. Compare fresh sign-ins after a password change, disablement and restoration. | Connect exported exactly three new users with zero errors. Each cloud account showed on-premises synchronization and a Business Premium license. My Apps accepted the new password, rejected the disabled account and reopened after the account was restored. |
| Enrollment | User-driven Autopilot, standard user, Entra join and Intune check-in | The pilot VM registered with the assigned Autopilot profile, joined Entra and enrolled in Intune. Alex reached the Windows desktop and launched both required apps. |
| Endpoint management | Check compliance by setting, launch both apps, and verify LAPS access and rotation. | The device overview showed Compliant at the 09:10 Pacific check-in after the Defender update. Chrome and 7-Zip launched. LAPS backup, scoped help desk retrieval and rotation passed. The standard user saw no recovery control or password. A server-side denial remains unverified. |
| Conditional Access | Pilot-only managed allow and unmanaged deny | Entra verified both report-only outcomes. After enforcement, Outlook opened in managed Edge and Microsoft displayed the access block on the unmanaged host. Matching post-cutover audit events remain pending. |
| Detection | Five invalid-password events for one account in ten minutes, a below-threshold control, a matching alert and an incident. | The first nonempty workspace query returned one interactive sign-in and four audit events. In a separate synthetic test, four recent invalid-password events produced no match and five produced one. Live alert and incident validation remain open. [KQL draft](../evidence/repeated-failed-password-signins.kql) |

## Enforcing the pilot policies

After the report-only comparison, the lab owner approved replacing Security Defaults with three tenant-wide policies. They require MFA, block legacy authentication, and block device-code sign-ins. The emergency access group is excluded. At 10:11:06 Pacific, the Microsoft 365 compliant-device policy was verified as On for the pilot group. An authenticated emergency administrator session could still open the policy inventory.

The unmanaged host displayed Microsoft's access block. Its troubleshooting panel identified One Outlook Web, error 53000 and an unregistered device. I searched both Entra sign-in views by the exact request ID. Neither returned the event. On the managed pilot, Alex signed out of Outlook and reached his mailbox again in Edge. The 10:16:00 Pacific Entra event matched the enrolled device, reported both Managed and Compliant as Yes, and showed that the tenant MFA policy succeeded. Its Conditional Access details listed only the baseline MFA policy. A separate 10:18 managed Outlook token event labeled the device-policy result Report-only Success.

![Unmanaged Outlook browser diagnostic and error code 53000](../evidence/outlook-host-error-code.png)

![Unmanaged Outlook browser diagnostic showing the device is unregistered](../evidence/outlook-host-device-state.png)

![Outlook tab title after signing in again on the managed pilot](../evidence/outlook-managed-after-enforcement.png)

![Device claims in the managed Outlook sign-in record after cutover](../evidence/outlook-managed-audit-device.jpg)

[Sanitized enforced Conditional Access policies](../evidence/conditional-access-enforced-policies.json) · [Sanitized report-only pilot policies](../evidence/conditional-access-report-only-pilot-policies.json)

A post-cutover One Outlook Web request to Microsoft People Cards Service failed with error 53000. Entra recorded the compliant-device requirement as Failure and the request as unmanaged and noncompliant. This proves the active policy blocked that request. The browser version differed from the host test's earlier Chrome version, so I did not attribute this event to the host's Exchange Online session.

![Entra audit showing a compliant-device policy failure after cutover](../evidence/outlook-subresource-ca-failure.jpg)

## Policy artifacts

I preserved the [native Windows LAPS policy export](../evidence/intune-laps-native-export-sanitized.json) and [Intune configuration readback](../evidence/intune-pilot-configuration-readback.json). The readback records selected settings and assignments for the pilot. The compliance policy menus did not expose a native JSON export.

## Testing the Sentinel detection

The workspace received both streams from Entra. An initial query counted four audit events and one interactive sign-in. The separate counts matter because the detection reads only the interactive sign-in table.

![Sentinel query results for the two Entra log streams](../evidence/sentinel-live-ingestion.png)

The scheduled rule runs every five minutes and looks back ten minutes. It counts error 50126 for each user. Jordan’s disabled-account rejection produced a different error, 50057, and falls outside this rule. A controlled KQL test returned no match for four recent invalid-password events and one match for five. The deployed rule creates a low-severity alert per matching account and groups repeat alerts for the same account within one hour. A live incident still requires independent verification.

![KQL test showing the four-event control and the five-event match](../evidence/sentinel-threshold-test.png)

At 10:23 Pacific, Sentinel counted 141 audit events and 64 interactive sign-ins over the previous 24 hours. One sign-in had error 50126. The workspace showed zero alerts and zero incidents at that checkpoint.

I then tested the alert-to-incident path with a separate rule and five labeled synthetic records. At 10:43:33 Pacific, Sentinel created one low-severity incident with one linked alert. I disabled the test rule after the incident appeared. This verifies Sentinel incident creation. The original rule's threshold remains verified through the separate KQL test, and its live Entra alert remains unverified.

![Sentinel results showing the synthetic test incident and its single low-severity alert](../evidence/sentinel-synthetic-incident.jpg)

[Sanitized incident and disabled-rule readback](../evidence/sentinel-synthetic-incident-readback.json)

## Troubleshooting and limitations

The first AD locator DNS query timed out after startup. A retry returned the correct target and port. A separate lookup then exposed two addresses for the DC, including its NAT address. The NAT adapter had DNS client registration disabled. The origin of the second record and its relevance to sign-in are still under investigation.

With both guests shut down, the lab owner approved a baseline snapshot for each. After the DC restarted, Windows Server Backup wrote its system state to a separate virtual disk. A query against that disk’s catalog identified the backup version and listed System State as recoverable. After clean shutdown and disk detachment, the 13.99 GiB backup was copied to separate physical storage. SHA-256 hashes matched on both copies. The owner later reached the recovery-mode desktop with the existing credential. After the DC restarted normally, DNS, LDAP, global catalog readiness and writable directory services checks passed. Recovery of directory data from backup remains untested. The lab owner performed the guest sign-in checks and captured the trust error. The evidence also includes the VM inventory and server-side policy results.

![Windows Server Backup catalog listing System State as a recovery option](../evidence/system-state-catalog.png)

A separate, unassigned BitLocker evaluation policy requires health attestation. The lab has no encryption or attestation result for the VM. Microsoft lists TPM-dependent BitLocker configuration among the unsupported Intune configurations for Windows virtual machines. [Microsoft Intune VM guidance](https://learn.microsoft.com/en-us/intune/solutions/windows-virtual-machines)

The owner completed a Duo challenge for Recovery 01 and reached Entra. The reviewed logs confirmed successful portal access and an MFA token claim. They did not identify a fresh OATH step for that challenge.

Azure Free spending protection was verified. The workspace's Sentinel offer ends January 11, 2027 at 3:59:59 p.m. Pacific. The Azure credit balance and exact expiration were unavailable in the verified billing view. Azure cleanup and Microsoft 365 recurring billing are tracked separately.
