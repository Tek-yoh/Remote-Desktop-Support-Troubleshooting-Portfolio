# Mission 2 — Sofia’s Laptop Onboarding and Network Access

## Scenario
A new hybrid employee’s laptop was ready, but onboarding was incomplete: the network account was locked, the department share was not mapped, and the VPN client needed to be connected for remote work.

- **System:** `LT-SALVAREZ02`
- **Stakeholder / ticket context:** Sofia Alvarez; ticket context from Dana Ruiz, Office Manager, and Marcus Webb, IT Infrastructure
- **Environment:** Simulated Remote Desktop training lab; not a production system.

## Work performed
- Connected to `LT-SALVAREZ02` using Remote Desktop.
- Read both messages before changing the configuration.
- Unlocked Sofia’s network account after repeated incorrect-password attempts had caused the lockout.
- Connected the VPN client.
- Mapped the correct Sales department share: `\\corp-fs01\Sales`.
- Avoided the retired `Sales-OLD` share identified in the warning.

## Outcome and evidence notes
The lab displayed a Ticket Resolved confirmation. The objectives screenshot showed Phase 1 (1/1), Phase 2 (2/2), and Phase 3 (3/3) complete (6/7 overall at that point); the final portfolio dashboard later marked the mission Done.

## Skills practiced
RDP, Windows account unlock, VPN client connectivity, network share mapping, reading support communications, validating the correct share path.

## Screenshots
- `screenshots/01-ticket-brief.webp` — Ticket description for Sofia’s onboarding issue.
- `screenshots/02-rdp-connection-prompt.webp` — Remote Desktop connection prompt.
- `screenshots/03-remote-windows-desktop.webp` — Successful remote desktop session on LT-SALVAREZ02.
- `screenshots/04-objectives-phase-1-and-2.webp` — Checklist showing connection and investigation objectives.
- `screenshots/05-onboarding-email-and-share-path.webp` — Email confirming the account lockout, correct Sales share, and VPN requirement.
- `screenshots/06-phase-3-connected-checklist.webp` — Checklist showing account unlock, VPN connection, and correct share mapping complete.
- `screenshots/07-ticket-resolved.webp` — Ticket Resolved confirmation for Sofia’s laptop onboarding.

## Scope and representation
This is a hands-on training simulation. The stakeholder names and devices are scenario data, not real clients or production endpoints. Actions documented here describe work completed within the lab only.
