# Workspace ONE Endpoint Migration

## What This Is

A migration plan and study for moving ~350 endpoints from legacy management
to Microsoft SCCM and VMware Workspace ONE UEM (now Omnissa Workspace ONE
UEM). Built from live Microsoft Intune lab work, mapped to Workspace ONE
concepts, and written against Omnissa's Tech Zone evaluation guidance.

**Honest framing:** this is a study and a plan, not a record of production
Workspace ONE administration. No production Workspace ONE tenant was used —
Omnissa lists no free self-serve trial — so no live console work is claimed
here. What is real: the Intune lab work, the SCCM imaging work, and the
migration workflow below.

## The Scenario

The plan is written for this role: Desktop Computing Consultant (Endpoint
Migration), Princeton IT Services, New York City, fully onsite, Contract
(5 days/week).

- ~350 devices: desktops, laptops, and mobile devices
- From: legacy device management
- To: Microsoft System Center Configuration Manager (SCCM) + VMware
  Workspace ONE UEM
- Work: SCCM imaging/deployment, un-enrolling and re-enrolling laptops into
  Workspace ONE, iPhone backup/restoration via iTunes, then enrollment
- Preferred: experience with large-scale device rollouts (300+ endpoints)

## What I Bring (verified, not claimed)

- **Intune, hands-on in a live trial tenant** (Microsoft 365 Business
  Premium trial, alvingonzogmail.onmicrosoft.com):
  - Win32 app packaging: "7-Zip 25.00 (x64)", app ID
    a465e798-29d0-4020-ad03-3a55e5db950c, assigned Required to All devices,
    content ready (Nov 29, 2026)
  - Update ring "Lab Update Ring - Pilot", Autopilot profile "Lab Autopilot
    User driven Entra join", ESP "Lab ESP - Show progress" (Nov 29, 2026)
  - Compliance policy "Require BitLocker and PIN", assigned to All devices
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
  (Apps & Books; install/uninstall commands + detection criteria,
  delivered through the Workspace ONE Intelligent Hub)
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

There is no Workspace ONE tenant to screenshot — Omnissa offers no free
trial — so these are the live Intune console captures the mapping above is
grounded in. All taken Nov 29, 2026, in the Microsoft 365 Business Premium
trial tenant; every page verified non-blank.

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

### Phase 0 — Discovery and inventory

- Pull the SCCM collection for the ~350 in-scope devices: OS version,
  model, owner, current management state.
- Inventory apps: which apps are installed, which are in SCCM, which are
  manual installs, which are legacy-MDM pushed.
- Inventory legacy policies: the profiles, restrictions, and compliance
  rules the old MDM enforces, so each one gets a Workspace ONE equivalent.
- Count the iPhones and confirm how they were enrolled (DEP or manual).

Outcome: a device list, an app list, and a policy list — nothing migrates
until all three exist.

### Phase 1 — Workspace ONE foundation

- Organization groups: one per site or department, matching how Smart
  Groups will assign work.
- Admin roles: least privilege for the migration team.
- Smart Groups: build the assignment groups first (by OS, model, ownership,
  tag), so profiles and apps have somewhere to go.
- Apple Business Manager: DEP for iOS/macOS enrollment, VPP for app
  licensing.
- Certificates: the identity and Wi-Fi/VPN certificates devices will need.

Outcome: the console is ready to receive devices, with groups, roles, and
DEP in place before the first enrollment.

### Phase 2 — AirLift: the SCCM bridge

- Connect Workspace ONE UEM to SCCM with AirLift.
- Map SCCM collections to Workspace ONE Smart Groups.
- Migrate apps and policies from SCCM into Workspace ONE, starting with the
  ten most-used apps.
- Validate: one migrated app installs cleanly on a test device through the
  Intelligent Hub.

Outcome: SCCM and Workspace ONE agree on which devices and apps are in
scope, proven by a successful test install.

### Phase 3 — Pilot (25 devices)

- Pick 25 devices: a mix of desktops, laptops, and a few iPhones, across
  more than one team.
- Un-enroll each from the legacy MDM, enroll into Workspace ONE via the
  Intelligent Hub (staging enrollment for bulk).
- Verify on each device: profiles applied, apps installed, compliance
  policy green, user can sign in and work.
- Fix what breaks now, while it is 25 devices and not 350.

Outcome: 25 migrated devices, all compliant, with a written list of every
issue found and fixed.

### Phase 4 — Production rollout (waves of ~50–75)

- Migrate in waves, one team or floor at a time.
- Image/reimage where the plan calls for it via SCCM; enroll the rest
  in place.
- After each wave: compliance report, straggler list, and a go/no-go for
  the next wave.
- Rollback criteria agreed in advance: if a wave's compliance rate falls
  below the agreed threshold, stop, fix, and re-run — do not push forward.

Outcome: all ~350 devices enrolled in Workspace ONE and compliant, or
named on the straggler list with a reason and a next step each.

### Phase 5 — iPhone migration

- Back up each iPhone via iTunes before touching it.
- Restore, then enroll into Workspace ONE (DEP where available, otherwise
  Hub enrollment).
- Verify: profiles, apps, and compliance on each phone; confirm the user's
  data came back from the backup.

Outcome: every iPhone backed up, restored, enrolled, and verified — no
phone migrated without a backup first.

### Phase 6 — Steady state and handover

- Monitoring: Workspace ONE console Monitor dashboard + compliance reports
  as the daily check.
- Runbooks: enrollment, un-enrollment, app deployment, and iPhone
  backup/restore, written down from the pilot and rollout.
- Handover: support team briefed, straggler list closed or owned, legacy
  MDM decommissioned only after the last device is confirmed migrated.

Outcome: the migration is done, documented, and handed over — the legacy
MDM is off only when nothing still depends on it.

## Risks and Mitigations

- **App compatibility:** an app that installed under legacy management
  fails under Workspace ONE. Mitigation: pilot the ten most-used apps in
  Phase 2; keep SCCM as the fallback deployer until each app is proven.
- **Stragglers:** devices that miss their wave (offsite, broken, loaned
  out). Mitigation: a named straggler list after every wave, with an owner
  and a date each.
- **iPhone restore failures:** a backup that does not restore cleanly.
  Mitigation: verify the backup before un-enrolling anything; never
  migrate a phone without a confirmed backup.
- **Profile conflicts:** a legacy profile and a Workspace ONE profile
  fighting over the same setting. Mitigation: un-enroll fully before
  enrolling; verify one device per profile set in the pilot.
- **Scope creep:** the migration becomes a general cleanup. Mitigation:
  the plan migrates devices; anything else goes on a separate list.

## What This Is Not

- Not production Workspace ONE administration — no live tenant was used.
- Not a certification claim — no Omnissa/VMware certification is held or
  in progress.
- Not a click-by-click console guide — it is a plan and a concept map,
  written to be executed by someone with the console in front of them.

## Sources

- Omnissa Tech Zone, "Evaluation Guide: Managing apps and devices with
  Workspace ONE Cloud"
  https://techzone.omnissa.com/resource/evaluation-guide-managing-apps-and-devices-workspace-one-cloud
- Omnissa documentation, docs.omnissa.com
- Live Intune lab work (this portfolio's intune-device-management repo):
  Win32 app packaging, update rings, Autopilot, ESP, compliance policy
- Companion concept map: Intune → Workspace ONE (workspace-one-intune-map-princeton.md)

## Outcome

A complete, honest migration plan for a 350-device SCCM + Workspace ONE
endpoint migration, grounded in live Intune lab work and real SCCM/imaging
experience, labeled as a study wherever no live Workspace ONE tenant was used.
