# Mission 1 — SRVR-1066 Build Server Unresponsive

## Scenario
The development team’s overnight build server stopped responding around 2 a.m. The overnight build queue backed up, no one was on-site, and the next scheduled build was approaching.

- **System:** `SRVR-1066`
- **Stakeholder / ticket context:** Priya Patel, Engineering Manager; additional context from Marcus Webb, IT Infrastructure
- **Environment:** Simulated Remote Desktop training lab; not a production system.

## Work performed
- Connected to the server using Remote Desktop.
- Reviewed the manager’s email and the incident context before making changes.
- Identified the hung `BuildAgentWorker.exe` process, which was consuming approximately 97% CPU, and ended that process.
- Cleared the stale `build.lock` file so the build queue could resume.
- Restarted the Print Spooler service and changed its startup type to Automatic.
- Unlocked the `svc-reportgen` service account.
- Mapped the report generator output share as drive `Z:`.

## Outcome and evidence notes
The lab displayed a Ticket Resolved confirmation for SRVR-1066. A progress screenshot captured 9/10 objectives before the final resolution screen; the final portfolio dashboard later marked the mission Done.

## Skills practiced
RDP, Task Manager, Windows process troubleshooting, file/lock-file cleanup, Windows Services, service-account troubleshooting, network share mapping, service startup configuration.

## Screenshots
- `screenshots/01-ticket-brief-and-mail-context.webp` — Ticket context and manager email describing the server outage and CPU spike.
- `screenshots/02-phase-3-remediation-checklist.webp` — Phase 3 checklist showing remediation tasks.
- `screenshots/03-task-manager-services.webp` — Task Manager Services view showing Print Spooler running and startup type before the final Automatic change.
- `screenshots/04-objectives-progress-9-of-10.webp` — Progress screenshot after the core fixes; 9/10 objectives visible.
- `screenshots/05-ticket-resolved.webp` — Ticket Resolved confirmation for the build server incident.

## Scope and representation
This is a hands-on training simulation. The stakeholder names and devices are scenario data, not real clients or production endpoints. Actions documented here describe work completed within the lab only.
