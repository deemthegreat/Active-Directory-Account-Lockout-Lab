# Active Directory Password Recovery & GLPI Incident Management

**Completed Tier 1 help desk simulation | MINI-INC-001 | GLPI #39**

A practical enterprise-style incident in a Proxmox-hosted Windows Server 2025 / Windows 11 lab. The GLPI service desk managed the incident separately from technical remediation in Active Directory. The scenario was a forgotten password, not an account lockout.

![Closed ticket and approved solution](assets/media/screenshot-25.png)

## Results

| Verification | Result |
|---|---|
| Account locked before reset | No |
| Authentication | Failed → successful |
| Bad password count | 1 → 0 |
| Mandatory password change | Enforced and completed |
| Finance F: document access | Restored |
| Security groups | Preserved |
| GLPI ticket | Closed; requester approved |

## Documentation

- [Illustrated case study](case-study.md) — all 39 screenshot submissions, including 10 exact reuploads, plus starting and ending topology diagrams.
- [Incident runbook](runbook.md) — actual ticket commands and GUI steps.
- [Infrastructure runbook](infrastructure-runbook.md) — inherited physical network, storage, virtualization, AD and onboarding setup.
- [Evidence index](evidence-index.csv) — original filenames, source SHA-256 values and duplicate mapping.
- [Resume bullets](resume-bullets.txt)
- [Publication review](review-checklist.md)

## Architecture

![Lab topology](assets/media/final-topology.png)

All technical work was performed in a simulated environment. The existing GLPI service and Windows lab remained separate. No new topology or domain policy change was required. The 30-minute simulated resolution target is not claimed as an achieved SLA.
