# Mission 3 — DSKTP-FINANCE02 Disk Cleanup and Security Update

## Scenario
A mandatory security rollup had failed to install for three days because the Finance workstation did not have enough free disk space. The request emphasized recovering space without deleting Finance team files.

- **System:** `DSKTP-FINANCE02`
- **Stakeholder / ticket context:** Alicia Kim, Finance workstation user; context and follow-up from Marcus Webb, IT Infrastructure
- **Environment:** Simulated Remote Desktop training lab; not a production system.

## Work performed
- Connected to `DSKTP-FINANCE02` using Remote Desktop.
- Read the three pieces of ticket context, including the warning about what not to delete and the additional location to inspect.
- Deleted an old VM snapshot from the Backups location.
- Deleted an archived video export from Exports.
- Deleted a stale benchmark cache under Alicia’s profile.
- Emptied the Recycle Bin to reclaim the deleted space.
- Confirmed at least 20 GB of free space while preserving the Acme contract draft.
- Installed the pending security update and reconnected after the machine restarted.

## Outcome and evidence notes
The phase checklist showed Phases 1–4 complete (1/1, 3/3, 5/5, and 2/2 respectively). The lab displayed a Ticket Resolved confirmation for DSKTP-FINANCE02.

## Skills practiced
RDP, storage investigation, safe file cleanup, profile-specific cache cleanup, Recycle Bin management, Windows Update, restart/reconnect verification, data preservation.

## Screenshots
- `screenshots/01-ticket-brief.webp` — Ticket brief identifying disk space as the cause of the failed security update.
- `screenshots/02-rdp-connection-prompt.webp` — Remote Desktop connection prompt.
- `screenshots/03-finance-workstation-desktop.webp` — Connected to DSKTP-FINANCE02 as Alicia Kim.
- `screenshots/04-cleanup-checklist.webp` — Checklist of cleanup locations, free-space requirement, and preservation instruction.
- `screenshots/05-update-install-and-reconnect-checklist.webp` — Checklist showing update installation and reconnect after restart complete.
- `screenshots/06-ticket-resolved.webp` — Ticket Resolved confirmation for the Finance security-update issue.

## Scope and representation
This is a hands-on training simulation. The stakeholder names and devices are scenario data, not real clients or production endpoints. Actions documented here describe work completed within the lab only.
