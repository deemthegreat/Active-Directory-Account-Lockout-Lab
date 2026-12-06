# Technical runbook — forgotten domain password

**GLPI #39 | MINI-INC-001 | Completed simulated incident**

## 0. Build or verify the prerequisites

For a clean rebuild use the [historical infrastructure and onboarding runbook](infrastructure-runbook.md), which preserves the original physical checks, switch and router observations, Fedora NFS export, Proxmox bridge, firewall/NAT, Windows ISOs, VM deployment, AD DS installation, OUs/groups, SMB/NTFS and GPO configuration, domain join and drive-mapping repair. Do not repeat one-time setup on the existing working lab. No new router/switch/Fedora/Ubuntu changes were part of ticket #39. Ubuntu GLPI already existed and was used manually; no AD-to-GLPI integration was needed.

- Keep Fedora and the physical LAN online. From T480 PowerShell, connect to Proxmox:

```powershell
ssh root@192.168.10.13
```

- On pve1, verify guest status. Only start stopped guests, DC first; wait for AD services before starting the workstation. These were the instructed readiness steps; the provided screenshots do not include the VM status output.

```bash
qm status 301
qm status 302
# Only if stopped:
qm start 301
# After DC is ready, only if stopped:
qm start 302
```

- Open the Proxmox web UI at https://192.168.10.13:8006. VM 301 is P3-DC01, VM 302 is P3-PC01. Use the existing administrator credentials; never store them in this repository.

## 1. Create and assign the incident in GLPI

- Sign in to the existing Ubuntu-hosted GLPI portal as Administrator Lab. Assistance → Tickets → Add.
- Title: Employee unable to sign in - Forgotten domain password.
- Description: simulated employee Alex Morgan, Finance, username amorgan, domain p3.test, workstation P3-PC01; cannot sign in or reach departmental resources; request authorized recovery.
- Type Incident; Category Account & Access Support; Status New; Request Source Phone; Urgency Medium; Impact Low; calculated Priority Low; External ID MINI-INC-001.
- In Actors → Requester select Morgan Alex; remove Administrator Lab from requester. Clear Assigned To initially; leave existing SLA/OLA configuration untouched. Click + Add.
- Open actual ticket #39; assign Administrator Lab and Tier 1 Support; set Processing (assigned); Save. Add an initial follow-up describing the planned identity verification and investigation.
- Target 30 minutes only as a simulation; do not claim a configured SLA or achieved time.

## 2. Reproduce and investigate

- Proxmox → 302 → Console. Save work and sign out. Select Alex Morgan or Other user, enter P3\amorgan and one intentionally incorrect password. Stop after the single attempt to avoid triggering lockout. Capture the incorrect-password message.
- In GLPI, document the simulated verification and authorization. The actual requester-view screenshot shows this follow-up by Morgan Alex. Real-world technician verification must use an approved procedure and cannot rely solely on a user’s own statement.
- Proxmox → 301 → Console; sign in as P3\Administrator and open elevated PowerShell. Run the read-only diagnostics that were used:

```powershell
Import-Module ActiveDirectory
Get-ADUser -Identity amorgan -Properties * |
    Select-Object Name,SamAccountName,UserPrincipalName,Enabled,LockedOut,
        PasswordExpired,PasswordLastSet,PasswordNeverExpires,BadPwdCount,
        LastBadPasswordAttempt,LastLogonDate,DistinguishedName | Format-List
Get-ADPrincipalGroupMembership -Identity amorgan |
    Select-Object Name,GroupScope,GroupCategory | Format-Table -AutoSize
Get-ADDefaultDomainPasswordPolicy |
    Format-List MinPasswordLength,ComplexityEnabled,PasswordHistoryCount,
        MaxPasswordAge,LockoutThreshold,LockoutDuration,LockoutObservationWindow
Get-Service NTDS,DNS,Netlogon | Format-Table Name,Status -AutoSize
```

Observed: Enabled True, LockedOut False, PasswordExpired False, BadPwdCount 1, Finance OU, Domain Users and GG-Finance; default policy threshold 5, duration/observation 15 min; three services Running. Record findings in GLPI while Processing (assigned). This is a forgotten-password scenario, not a lockout. No security-log event investigation was evidenced for this ticket.

## 3. Reset through ADUC (actual executed approach)

- On P3-DC01: Server Manager → Tools → Active Directory Users and Computers. Expand p3.test → P3-Corporate → Finance.
- Right-click Alex Morgan → Reset Password. Enter a unique temporary password twice; keep User must change password at next logon checked. Leave Unlock the user's account unchecked because the dialog says Unlocked. Click OK; confirm AD DS success.
- Right-click Alex Morgan → Properties → Account. Verify mandatory change checked, account disabled and password never expires unchecked. Verify Member Of contains Domain Users and GG-Finance; do not edit memberships. Capture evidence without plaintext secrets.
- No PowerShell password-reset command was executed as part of the documented GUI method. Do not put temporary or permanent passwords in GLPI or source control.

## 4. Employee sign-in and resource checks

- Proxmox → 302 → Console. Sign in as P3\amorgan with the temporary password. Acknowledge the mandatory-change prompt. Enter the temporary and a different new password twice; complete change and sign-in.
- File Explorer → This PC → Finance (F:) → Document-1.txt. Open it and verify the expected text. The actual capture shows six items and the document content. Do not edit the document merely to test a password reset.
- On P3-DC01 use this final read-only verification:

```powershell
Get-ADUser -Identity amorgan -Properties `
Enabled,LockedOut,PasswordExpired,PasswordLastSet,BadPwdCount |
Format-List Name,Enabled,LockedOut,PasswordExpired,PasswordLastSet,BadPwdCount
```

Observed: Alex Morgan; Enabled True; LockedOut False; PasswordExpired False; PasswordLastSet 12/4/2026 11:01:45 AM; BadPwdCount 0. Compare against the pre-reset results. Group membership was verified in ADUC before sign-in; no change was performed to it.

## 5. Record and close

- GLPI → ticket #39 as Administrator Lab. Add technician follow-up describing actual diagnostics, GUI reset, mandatory password change, restored sign-in and F: read access. Do not include credentials.
- Answer dropdown → Add a solution. Root cause: forgotten domain password (simulated). Resolution: authorized GUI password reset and required change at logon. Validation: successful sign-in and Finance document access; group memberships preserved. Save and verify solution.
- Sign in as existing Morgan Alex requester; open ticket #39 and approve the solution. The final screenshots show Solution Approved and Closed. Capture both views.
- Do not claim the SLA target was achieved: opening/resolution timestamps differ by 5h 22m 28s and time-zone handling was not independently verified. The technical resolution and closure are confirmed. No new lockout ticket is represented as complete.

[Illustrated case study and all screenshots](case-study.md) · [Evidence index](evidence-index.csv)
