# Mission 4 — DSKTP-Sales07 Four-Ticket Support Call

## Scenario
A medium-priority batch ticket grouped four separate issues on one Sales workstation: frozen Excel, a missing shared drive, slow startup, and an overdue security update. The request cautioned against touching the wrong process or disabling Windows Security.

- **System:** `DSKTP-Sales07`
- **Stakeholder / ticket context:** Owen Brooks, Sales Operations Manager
- **Environment:** Simulated Remote Desktop training lab; not a production system.

## Work performed
- Connected to `DSKTP-Sales07` using Remote Desktop and read the full ticket before acting.
- Ended the frozen `EXCEL.EXE` process without ending the other process.
- Remapped the Sales shared drive.
- Disabled the bloated `OneDrive Sync Helper Pro` startup app to address slow boot, while leaving Windows Security enabled.
- Installed the pending Security & Quality Rollup.
- Reconnected after the restart and verified Windows Update displayed “You’re up to date.”

## Outcome and evidence notes
The phase checklist showed the frozen Excel task (1/1), drive/startup tasks (2/2), and update/reconnect tasks (2/2) complete. The lab displayed a Ticket Resolved confirmation for DSKTP-Sales07.

## Skills practiced
RDP, process management, file-share mapping, startup app configuration, safe handling of endpoint security controls, patch installation, post-restart verification.

## Screenshots
- `screenshots/01-ticket-brief.webp` — Ticket brief listing the four Sales workstation issues.
- `screenshots/02-phase-progress-and-excel-task.webp` — Progress checklist showing connection, ticket review, and frozen Excel process task complete.
- `screenshots/03-startup-app-settings.webp` — Startup Apps settings; OneDrive Sync Helper Pro disabled and Windows Security left enabled.
- `screenshots/04-pending-security-quality-rollup.webp` — Windows Update prompt for the pending Security & Quality Rollup.
- `screenshots/05-update-and-reconnect-checklist.webp` — Checklist showing the update installation and reconnect steps complete.
- `screenshots/06-windows-update-current.webp` — Windows Update status showing “You’re up to date.”
- `screenshots/07-ticket-resolved.webp` — Ticket Resolved confirmation for the four-issue Sales support call.

## Scope and representation
This is a hands-on training simulation. The stakeholder names and devices are scenario data, not real clients or production endpoints. Actions documented here describe work completed within the lab only.
