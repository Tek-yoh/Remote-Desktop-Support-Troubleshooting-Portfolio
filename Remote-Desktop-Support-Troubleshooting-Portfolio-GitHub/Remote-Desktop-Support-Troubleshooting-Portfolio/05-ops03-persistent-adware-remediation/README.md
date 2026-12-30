# Mission 5 — DSKTP-Ops03 Persistent Adware Remediation

## Scenario
A critical-priority ticket described adware symptoms returning within an hour after a suspicious process had been stopped. The task was to identify the persistence mechanisms, remove the malicious components, and avoid disrupting legitimate Windows security processes and services.

- **System:** `DSKTP-Ops03`
- **Stakeholder / ticket context:** Ticket context from Marcus Webb, IT Infrastructure
- **Environment:** Simulated Remote Desktop training lab; not a production system.

## Work performed
- Reviewed the ticket and Marcus’s initial message before taking action.
- Recognized `svchost32.exe` as suspicious and distinguished it from the legitimate Windows Defender process `MsMpEng.exe`; did not terminate Windows Defender.
- Ended the malicious `svchost32.exe` process.
- Deleted the malicious installer from Downloads without deleting the legitimate neighboring file, then emptied the Recycle Bin.
- Disabled the startup entry responsible for relaunching the infection, while preserving Windows Security.
- Reviewed the follow-up message describing a second persistence mechanism.
- Stopped `WinDiagHelperSvc` and set its startup type to Disabled, while preserving BITS.

## Outcome and evidence notes
The Phase 3 stop-process task (1/1) and Phase 4 remediation tasks (5/5) were shown complete. The final ticket screen displayed Ticket Resolved, and the overall mastery dashboard later showed all five missions Done. The captured Phase 5 checklist still showed the disconnect task unchecked; this evidence detail is retained rather than assumed complete.

## Skills practiced
RDP, Windows process identification, malware persistence investigation, Downloads/Recycle Bin cleanup, startup persistence control, Windows Services, protecting legitimate security processes and services.

## Screenshots
- `screenshots/01-critical-ticket-brief.webp` — Critical ticket brief describing the recurring adware symptoms.
- `screenshots/02-investigation-email.webp` — Marcus’s email explaining suspicious process name and warning not to stop Windows Defender.
- `screenshots/03-task-manager-process-review.webp` — Task Manager showing MsMpEng.exe, svchost32.exe, and explorer.exe; the suspicious process is distinguished from Defender.
- `screenshots/04-phase-3-and-4-remediation-checklist.webp` — Checklist showing the targeted process stop and five persistence-removal steps completed.
- `screenshots/05-ticket-resolved.webp` — Ticket Resolved confirmation for DSKTP-Ops03.
- `screenshots/06-overall-mastery-five-of-five.webp` — Overall mastery dashboard showing all five Remote Desktop missions marked Done.

## Scope and representation
This is a hands-on training simulation. The stakeholder names and devices are scenario data, not real clients or production endpoints. Actions documented here describe work completed within the lab only.
