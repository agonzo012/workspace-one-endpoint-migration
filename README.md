# Workspace ONE Endpoint Migration

## What This Is

A migration plan for moving ~350 endpoints from legacy management to
Microsoft SCCM and VMware Workspace ONE UEM (now Omnissa Workspace ONE UEM),
built from live Microsoft Intune lab work and mapped to Workspace ONE concepts.

**Honest framing:** a study and a plan, not production Workspace ONE
administration. No live tenant was used — Omnissa lists no free self-serve
trial — so no console work is claimed. What is real: the Intune lab work, the
SCCM imaging work, and the plan below.

## The Scenario

Desktop Computing Consultant (Endpoint Migration), Princeton IT Services, New
York City, fully onsite, Contract (5 days/week). ~350 desktops, laptops, and
mobile devices: SCCM imaging/deployment, un-enrolling and re-enrolling laptops
into Workspace ONE, iPhone backup/restoration via iTunes. Preferred: rollouts
of 300+ endpoints.

## What I Bring (verified, not claimed)

- **Intune, live trial tenant:** Win32 app packaging ("7-Zip 25.00 (x64)",
  Required to All devices), update ring, Autopilot profile, ESP, and a
  "Require BitLocker and PIN" compliance policy (Nov 29, 2026)
- **SCCM + imaging, from real work:** imaging via USB; SCCM for Windows 11
  detection/readiness and user-profile checks (Port Authority of NY & NJ)
- **iPhone enrollment via Intune** (Port Authority)
- **PowerShell:** remediation detection/remediation scripts, compliance reporting
- **Active Directory:** account, group, and OU administration

## Intune → Workspace ONE Map

The concepts are the same; only the names change.

- Intune device configuration profiles → Workspace ONE Profiles (restrictions, Wi-Fi, VPN, certificates)
- Intune compliance policies → Workspace ONE Compliance Policies (notify, block access, wipe)
- Intune dynamic groups / filters → Workspace ONE Smart Groups (OS, model, ownership, tags)
- Intune Win32 apps (.intunewin) → Workspace ONE Win32 apps (Apps & Books, Intelligent Hub)
- Intune Autopilot → Workspace ONE Drop Ship Provisioning / Dell ProDeploy (Apple DEP for iOS/macOS)
- Intune Company Portal enrollment → Workspace ONE Intelligent Hub enrollment
- Intune update rings → Workspace ONE Windows Updates (update profiles, peer distribution)
- Intune Proactive Remediations → Sensors + Freestyle Orchestrator (Sensors collect state; Freestyle acts on it)
- Intune Enrollment Status Page → no direct equivalent (status in console and Hub)
- Entra ID / Conditional Access → Omnissa Access (identity, SSO, conditional access)
- Intune device actions → Workspace ONE device actions (Enterprise Wipe, Device Wipe, Lock)
- SCCM co-management → Workspace ONE AirLift (migrates SCCM collections, apps, policies — the tool for this migration)

## Screenshots (from the live Intune tenant)

No Workspace ONE tenant exists to screenshot, so these are the live Intune
console captures the map is grounded in (Nov 29, 2026; every page verified
non-blank).

- [intune-7zip-win32-app.pdf](screenshots/intune-7zip-win32-app.pdf) — "7-Zip 25.00 (x64)" Win32 app.
- [intune-update-ring-pilot.pdf](screenshots/intune-update-ring-pilot.pdf) — "Lab Update Ring - Pilot".
- [intune-autopilot-profile.pdf](screenshots/intune-autopilot-profile.pdf) — "Lab Autopilot User driven Entra join".
- [intune-esp-properties.pdf](screenshots/intune-esp-properties.pdf) — "Lab ESP - Show progress" settings.

## Migration Plan

| Phase | What happens | Outcome |
|---|---|---|
| 0 — Discovery | SCCM collection for the ~350 devices; inventory apps, legacy policies, iPhones. | Device, app, and policy lists before anything migrates. |
| 1 — Foundation | Organization groups, least-privilege roles, Smart Groups, Apple Business Manager (DEP/VPP), certificates. | Console ready before the first enrollment. |
| 2 — AirLift | Connect Workspace ONE to SCCM; map collections to Smart Groups; migrate the ten most-used apps, prove one installs. | Scope agreed, proven by a test install. |
| 3 — Pilot (25) | 25 mixed devices: un-enroll from legacy MDM, enroll via the Hub, verify each. | 25 migrated and compliant, issues fixed. |
| 4 — Rollout (waves of 50–75) | One team or floor at a time; compliance report and go/no-go after each wave. | All ~350 enrolled and compliant, or named on a straggler list. |
| 5 — iPhones | Back up via iTunes first, restore, enroll (DEP where available). | Every iPhone backed up, restored, enrolled, verified. |
| 6 — Handover | Console monitoring, runbooks from the pilot and rollout; legacy MDM off only when nothing depends on it. | Done, documented, handed over. |

## Risks

- **App compatibility** — pilot the ten most-used apps first; SCCM stays the fallback deployer until each is proven.
- **Stragglers** — named list after every wave, owner and date each.
- **iPhone restore failures** — verify the backup before un-enrolling; never migrate a phone without a confirmed backup.
- **Profile conflicts** — un-enroll fully before enrolling; verify one device per profile set in the pilot.
- **Scope creep** — the plan migrates devices; anything else goes on a separate list.

## Sources

Omnissa Tech Zone evaluation guide (https://techzone.omnissa.com/resource/evaluation-guide-managing-apps-and-devices-workspace-one-cloud); Omnissa docs (docs.omnissa.com); live Intune lab work in this portfolio's intune-device-management repo.

## Outcome

A complete, honest migration plan for a 350-device SCCM + Workspace ONE endpoint migration, grounded in live Intune lab work and real SCCM/imaging experience.
