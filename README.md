# Workspace ONE Endpoint Migration

## What This Is

A migration plan and study for moving ~350 endpoints from legacy management
to Microsoft SCCM and VMware Workspace ONE UEM (now Omnissa Workspace ONE
UEM), built from live Microsoft Intune lab work and mapped to Workspace ONE
concepts.

**Honest framing:** this is a study and a plan, not production Workspace ONE
administration. No live tenant was used — Omnissa lists no free self-serve
trial — so no console work is claimed here. What is real: the Intune lab work,
the SCCM imaging work, and the workflow below.

## The Scenario

Written for this role: Desktop Computing Consultant (Endpoint Migration),
Princeton IT Services, New York City, fully onsite, Contract (5 days/week).
~350 desktops, laptops, and mobile devices, moving from legacy management to
SCCM + Workspace ONE UEM: SCCM imaging/deployment, un-enrolling and
re-enrolling laptops into Workspace ONE, iPhone backup/restoration via iTunes.
Preferred: large-scale rollouts of 300+ endpoints.

## What I Bring (verified, not claimed)

- **Intune, hands-on in a live trial tenant:** Win32 app packaging
  ("7-Zip 25.00 (x64)", assigned Required to All devices), update ring,
  Autopilot profile, ESP, and a "Require BitLocker and PIN" compliance policy
  (Nov 29, 2026)
- **SCCM + imaging, from real work:** imaging via USB; SCCM for Windows 11
  detection/readiness and user-profile checks (Port Authority of NY & NJ)
- **iPhone enrollment via Intune** (Port Authority)
- **PowerShell:** Win32 app packaging support, proactive remediation
  detection/remediation scripts, compliance reporting
- **Active Directory:** account, group, and OU administration

## Intune → Workspace ONE Map

The concepts are the same; only the names change.

- Intune device configuration profiles → Workspace ONE Profiles
  (per-platform payloads: restrictions, Wi-Fi, VPN, certificates)
- Intune compliance policies → Workspace ONE Compliance Policies
  (rules + actions: notify, block access, wipe)
- Intune dynamic groups / filters → Workspace ONE Smart Groups
  (assignment by OS, model, ownership, tags, organization group)
- Intune Win32 apps (.intunewin) → Workspace ONE Win32 apps
  (Apps & Books; install/uninstall commands + detection criteria, delivered
  through the Workspace ONE Intelligent Hub)
- Intune Autopilot → Workspace ONE Drop Ship Provisioning / Dell ProDeploy
  (factory provisioning; Apple DEP covers iOS/macOS the same way)
- Intune Company Portal enrollment → Workspace ONE Intelligent Hub enrollment
  (staging users, agent-based enrollment)
- Intune update rings (Windows Update for Business) → Workspace ONE
  Windows Updates (update profiles + peer distribution)
- Intune Proactive Remediations (detect/remediate scripts) → Sensors +
  Freestyle Orchestrator (Sensors collect device state; Freestyle workflows
  act on it)
- Intune Enrollment Status Page → no direct equivalent (Workspace ONE shows
  enrollment status in the console and the Hub)
- Entra ID / Conditional Access → Omnissa Access (identity, single sign-on,
  conditional access)
- Intune device actions (retire / wipe / lock) → Workspace ONE device
  actions (Enterprise Wipe, Device Wipe, Lock, and the same set)
- SCCM co-management → Workspace ONE AirLift (the bridge: migrates SCCM
  collections, apps and policies into Workspace ONE — the exact tool for
  this migration)

## Screenshots (from the live Intune tenant)

No Workspace ONE tenant exists to screenshot — Omnissa offers no free trial —
so these are the live Intune console captures the mapping is grounded in.
All taken Nov 29, 2026, in the Microsoft 365 Business Premium trial tenant;
every page verified non-blank.

- [intune-7zip-win32-app.pdf](screenshots/intune-7zip-win32-app.pdf) — "7-Zip 25.00 (x64)", the Win32
  app: publisher, version, package file, assigned Yes.
- [intune-update-ring-pilot.pdf](screenshots/intune-update-ring-pilot.pdf) — "Lab Update Ring - Pilot":
  GA channel, 0-day deferrals, active hours 8 AM–5 PM, assigned to All
  devices.
- [intune-autopilot-profile.pdf](screenshots/intune-autopilot-profile.pdf) — "Lab Autopilot User driven
  Entra join": user-driven, Entra joined, assigned to All devices.
- [intune-esp-overview.pdf](screenshots/intune-esp-overview.pdf) and
  [intune-esp-properties.pdf](screenshots/intune-esp-properties.pdf) — "Lab ESP - Show progress":
  show progress Yes, block device use No, assigned to All devices.

## Migration Plan

| Phase | What happens | Outcome |
|---|---|---|
| 0 — Discovery | Pull the SCCM collection for the ~350 devices; inventory apps, legacy policies, and iPhones. | Device, app, and policy lists — nothing migrates until all three exist. |
| 1 — Foundation | Organization groups, least-privilege admin roles, Smart Groups, Apple Business Manager (DEP/VPP), certificates. | Console ready to receive devices before the first enrollment. |
| 2 — AirLift | Connect Workspace ONE to SCCM with AirLift; map collections to Smart Groups; migrate the ten most-used apps first and prove one installs cleanly. | SCCM and Workspace ONE agree on scope, proven by a test install. |
| 3 — Pilot (25) | 25 mixed devices across teams: un-enroll from legacy MDM, enroll via the Intelligent Hub, verify profiles, apps, and compliance on each. | 25 migrated, compliant devices, with every issue found and fixed. |
| 4 — Rollout (waves of 50–75) | One team or floor at a time; SCCM imaging where the plan calls for it, enroll the rest in place; compliance report and go/no-go after each wave. | All ~350 enrolled and compliant, or named on a straggler list with a reason and next step each. |
| 5 — iPhones | Back up each iPhone via iTunes first, restore, then enroll (DEP where available). | Every iPhone backed up, restored, enrolled, and verified. |
| 6 — Handover | Monitoring via the console dashboard and compliance reports; runbooks written from the pilot and rollout; legacy MDM off only when nothing still depends on it. | Migration done, documented, and handed over. |

## Risks and Mitigations

- **App compatibility** — an app fails under Workspace ONE. Pilot the ten most-used apps first; keep SCCM as the fallback deployer until each is proven.
- **Stragglers** — devices that miss their wave. A named straggler list after every wave, with an owner and a date each.
- **iPhone restore failures** — a backup that does not restore cleanly. Verify the backup before un-enrolling anything; never migrate a phone without a confirmed backup.
- **Profile conflicts** — legacy and Workspace ONE profiles fighting over the same setting. Un-enroll fully before enrolling; verify one device per profile set in the pilot.
- **Scope creep** — the migration becomes a general cleanup. The plan migrates devices; anything else goes on a separate list.

## What This Is Not

- Not production Workspace ONE administration — no live tenant was used.
- Not a certification claim — no Omnissa/VMware certification is held or in progress.
- Not a click-by-click console guide — a plan and a concept map, written to be executed with the console in front of you.

## Sources

Omnissa Tech Zone, "Evaluation Guide: Managing apps and devices with Workspace ONE Cloud" (https://techzone.omnissa.com/resource/evaluation-guide-managing-apps-and-devices-workspace-one-cloud); Omnissa docs (docs.omnissa.com); live Intune lab work in this portfolio's intune-device-management repo. Companion concept map: workspace-one-intune-map-princeton.md.

## Outcome

A complete, honest migration plan for a 350-device SCCM + Workspace ONE endpoint migration, grounded in live Intune lab work and real SCCM/imaging experience, labeled as a study wherever no live Workspace ONE tenant was used.
