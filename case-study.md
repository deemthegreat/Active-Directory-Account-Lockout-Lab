# Active Directory Password Recovery & GLPI Incident Management

**Completed simulated Tier 1 incident • MINI-INC-001 / GLPI #39 • December 4, 2026**

> Scope: This is the forgotten-password case. The account was not locked out. The existing Windows lab was reused; the screenshots are authentic lab captures, not production customer data.

## Starting topology and inherited infrastructure

![Original physical topology reconstructed from the earlier lab](assets/media/starting-topology.png)

The lab initially used Spectrum → TP-Link → Airlink (192.168.10.1) → Cisco SG220 (192.168.10.2). T480 (.50) served as the console; Fedora (.10) provided NFS; Ubuntu (.11) hosted GLPI; Debian (.12) remained an existing endpoint; pve1 (.13) hosted the guests. The earlier deployment introduced isolated vmbr3 (10.203.0.1/24), VM 301 P3-DC01 (.10) with Windows Server 2025 and AD DS/DNS/SMB, and VM 302 P3-PC01 (.20) with Windows 11 Enterprise. The server used Fedora NFS and the client local-lvm. Controlled NAT and filtering kept the guest LAN separate from physical management networks. Historical deployment fixed disabled AMD-V and a drive-map group targeting problem (empty SIDs); the Finance mapping was already working before this incident. See [the infrastructure build runbook](infrastructure-runbook.md) for the earlier commands, ISO setup and onboarding configuration.

## 01 | The service desk receives an incident

The starting point was an already functioning enterprise Windows lab and a separate GLPI service desk. On December 4, 2026, the technician opened Assistance → Tickets → Add. Existing categories were inspected instead of creating new ones. Account & Access Support was selected; the request source was Phone. A single employee was affected, so the urgency was Medium, impact Low and GLPI calculated Low priority. Administrator Lab was initially a default requester and assignee; the technician removed the administrator from the requester field and left the ticket unassigned for the separate assignment step. The requester was Morgan Alex, a simulated Finance employee. The ticket was created as #39 with external ID MINI-INC-001, assigned to Administrator Lab and Tier 1 Support, and placed in Processing (assigned). The initial technician follow-up documented the intended investigation.

![GLPI category list: Account & Access Support](assets/media/screenshot-01.png)

*Figure 01. GLPI category list: Account & Access Support.*

![GLPI category list: Network Support and related categories](assets/media/screenshot-02.png)

*Figure 02. GLPI category list: Network Support and related categories.*

![GLPI category list: Server & Service Support and Windows Support](assets/media/screenshot-03.png)

*Figure 03. GLPI category list: Server & Service Support and Windows Support.*

![New incident defaults: Phone source, medium urgency and impact](assets/media/screenshot-04.png)

*Figure 04. New incident defaults: Phone source, medium urgency and impact.*

![GLPI actors, items and service-level fields](assets/media/screenshot-05.png)

*Figure 05. GLPI actors, items and service-level fields.*

![Completed incident form before submission; duplicate administrator requester identified](assets/media/screenshot-06.png)

*Figure 06. Completed incident form before submission; duplicate administrator requester identified.*

![GLPI #39 assigned to Administrator Lab and Tier 1 Support; initial follow-up](assets/media/screenshot-07.png)

*Figure 07. GLPI #39 assigned to Administrator Lab and Tier 1 Support; initial follow-up.*

## 02 | Reproduce the failure and investigate

On P3-PC01, a single intentionally incorrect password reproduced the sign-in failure. The requester recorded a simulated identity verification via GLPI self-service; this was an exercise, not verification of a real person. On P3-DC01, elevated PowerShell showed amorgan enabled, not locked out, password not expired, and BadPwdCount=1. LastBadPasswordAttempt was 10:46:56 AM on December 4. Domain Users and GG-Finance were intact. Domain policy specified a seven-character minimum, complexity enabled, 24 remembered passwords, 42-day maximum age, five failed attempts to lock out, and 15-minute lockout and observation windows. DNS, Netlogon and NTDS were running. These findings distinguish the simulated forgotten-password incident from an actual account lockout. The scenario supplied the forgotten-password cause; a single failed attempt alone would not establish that cause in a real incident.

![Controlled incorrect password attempt on P3-PC01](assets/media/screenshot-08.png)

*Figure 08. Controlled incorrect password attempt on P3-PC01.*

![Requester self-service view with simulated identity verification](assets/media/screenshot-09.png)

*Figure 09. Requester self-service view with simulated identity verification.*

![AD account investigation: enabled, unlocked, unexpired, one bad password](assets/media/screenshot-10.png)

*Figure 10. AD account investigation: enabled, unlocked, unexpired, one bad password.*

![Group membership and domain policy investigation](assets/media/screenshot-11.png)

*Figure 11. Group membership and domain policy investigation.*

![Domain policy and DC service health: DNS, Netlogon and NTDS running](assets/media/screenshot-12.png)

*Figure 12. Domain policy and DC service health: DNS, Netlogon and NTDS running.*

## 03 | Recover the password using the graphical AD console

The technician chose the real Active Directory Users and Computers GUI rather than executing a password-reset script. Server Manager → Tools → Active Directory Users and Computers → p3.test → P3-Corporate → Finance → Alex Morgan → Reset Password. The dialog explicitly reported Unlocked, so Unlock the user’s account was left unchecked. A temporary password was entered twice, masked in the screenshot, and the mandatory password-change option was selected. AD DS confirmed the reset. The Account tab showed the mandatory change option and that the account remained enabled; the Member Of tab confirmed Domain Users and GG-Finance remained unchanged. No plaintext credential is shown in these figures. The screenshots establish a password reset, not a separate account-unlock operation.

![ADUC Finance OU: Alex Morgan selected, Reset Password action](assets/media/screenshot-13.png)

*Figure 13. ADUC Finance OU: Alex Morgan selected, Reset Password action.*

![ADUC reset dialog: account unlocked; mandatory change selected](assets/media/screenshot-14.png)

*Figure 14. ADUC reset dialog: account unlocked; mandatory change selected.*

![Temporary password entered with masking; unlock unchecked](assets/media/screenshot-15.png)

*Figure 15. Temporary password entered with masking; unlock unchecked.*

![AD DS confirms password changed](assets/media/screenshot-16.png)

*Figure 16. AD DS confirms password changed.*

![Account options: enabled, password expiration enforced, reversible encryption off](assets/media/screenshot-17.png)

*Figure 17. Account options: enabled, password expiration enforced, reversible encryption off.*

![Account options: user permitted to change password](assets/media/screenshot-18.png)

*Figure 18. Account options: user permitted to change password.*

![Mandatory password change at next logon verified](assets/media/screenshot-19.png)

*Figure 19. Mandatory password change at next logon verified.*

![Membership retained: Domain Users and GG-Finance](assets/media/screenshot-20.png)

*Figure 20. Membership retained: Domain Users and GG-Finance.*

## 04 | Restore access and verify the employee’s resources

At the P3-PC01 sign-in screen, the employee used the temporary password and Windows required a password change before signing in. Windows confirmed the change. File Explorer and Notepad showed Finance F: and the contents of Document-1.txt, demonstrating restored departmental access. The final DC query returned Enabled=True, LockedOut=False, PasswordExpired=False, PasswordLastSet=12/4/2026 11:01:45 AM and BadPwdCount=0. The group memberships had been preserved. The screenshot confirms read access to the Finance document; this incident did not independently retest all other departments or write/delete permissions.

![Workstation requires password change before sign-in](assets/media/screenshot-21.png)

*Figure 21. Workstation requires password change before sign-in.*

![Windows confirms employee password changed](assets/media/screenshot-22.png)

*Figure 22. Windows confirms employee password changed.*

![Finance F: and Document-1.txt accessible; six items shown](assets/media/screenshot-23.png)

*Figure 23. Finance F: and Document-1.txt accessible; six items shown.*

![Final AD check: enabled, unlocked, unexpired, bad password count zero](assets/media/screenshot-24.png)

*Figure 24. Final AD check: enabled, unlocked, unexpired, bad password count zero.*

## 05 | Document the solution and close the ticket

The technician recorded the diagnostic findings, GUI password reset, mandatory password change and successful Finance access. GLPI solution identified the forgotten domain password as the root cause. Morgan Alex approved the solution from self-service and GLPI showed Closed. Opening time shown: December 4 at 10:42:00; resolution: 16:04:28; closure: 16:04:42. The apparent clock offset was not independently verified; no 30-minute SLA achievement is claimed. No changes were needed to router, switch, virtual networking, domain policy or GLPI automation for this incident.

![GLPI technician view: solution accepted and ticket closed](assets/media/screenshot-25.png)

*Figure 25. GLPI technician view: solution accepted and ticket closed.*

![GLPI requester view: Solution Approved](assets/media/screenshot-26.png)

*Figure 26. GLPI requester view: Solution Approved.*

## 06 | Follow-up evidence and all reuploaded screenshots

The following ten figures are exact reuploads of previously submitted source files. They are retained because the complete screenshot collection was requested. The final three figures are additional December 6 requester-view screenshots of the already closed ticket; they do not establish a new incident.

![Reuploaded original screenshot 25: GLPI technician view: solution accepted and ticket closed](assets/media/screenshot-27.png)

*Figure 27. Reuploaded original screenshot 25: GLPI technician view: solution accepted and ticket closed.*

![Reuploaded original screenshot 26: GLPI requester view: Solution Approved](assets/media/screenshot-28.png)

*Figure 28. Reuploaded original screenshot 26: GLPI requester view: Solution Approved.*

![Reuploaded original screenshot 21: Workstation requires password change before sign-in](assets/media/screenshot-29.png)

*Figure 29. Reuploaded original screenshot 21: Workstation requires password change before sign-in.*

![Reuploaded original screenshot 22: Windows confirms employee password changed](assets/media/screenshot-30.png)

*Figure 30. Reuploaded original screenshot 22: Windows confirms employee password changed.*

![Reuploaded original screenshot 23: Finance F: and Document-1.txt accessible; six items shown](assets/media/screenshot-31.png)

*Figure 31. Reuploaded original screenshot 23: Finance F: and Document-1.txt accessible; six items shown.*

![Reuploaded original screenshot 20: Membership retained: Domain Users and GG-Finance](assets/media/screenshot-32.png)

*Figure 32. Reuploaded original screenshot 20: Membership retained: Domain Users and GG-Finance.*

![Reuploaded original screenshot 19: Mandatory password change at next logon verified](assets/media/screenshot-33.png)

*Figure 33. Reuploaded original screenshot 19: Mandatory password change at next logon verified.*

![Reuploaded original screenshot 18: Account options: user permitted to change password](assets/media/screenshot-34.png)

*Figure 34. Reuploaded original screenshot 18: Account options: user permitted to change password.*

![Reuploaded original screenshot 17: Account options: enabled, password expiration enforced, reversible encryption off](assets/media/screenshot-35.png)

*Figure 35. Reuploaded original screenshot 17: Account options: enabled, password expiration enforced, reversible encryption off.*

![Reuploaded original screenshot 16: AD DS confirms password changed](assets/media/screenshot-36.png)

*Figure 36. Reuploaded original screenshot 16: AD DS confirms password changed.*

![December 6 follow-up: requester sees intake, identity verification and diagnostic notes](assets/media/screenshot-37.png)

*Figure 37. December 6 follow-up: requester sees intake, identity verification and diagnostic notes.*

![December 6 follow-up: requester sees remediation and accepted solution](assets/media/screenshot-38.png)

*Figure 38. December 6 follow-up: requester sees remediation and accepted solution.*

![December 6 follow-up: requester sees accepted solution and Solution Approved](assets/media/screenshot-39.png)

*Figure 39. December 6 follow-up: requester sees accepted solution and Solution Approved.*

## Final topology and outcome

![Final documented topology](assets/media/final-topology.png)

Physical and virtual network topology remained unchanged throughout the ticket. GLPI recorded the incident lifecycle while ADUC and the Windows workstation handled actual recovery. The verified result is a closed ticket, approved solution, restored authentication and departmental file read access, with existing security groups intact.

[Technical incident runbook](runbook.md) · [Evidence index](evidence-index.csv) · [Resume bullets](resume-bullets.txt)
