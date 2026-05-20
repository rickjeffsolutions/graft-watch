# CHANGELOG

All notable changes to GraftWatch will be documented here.

---

## [2.4.1] - 2026-04-30

- Fixed a race condition in the ischemic countdown sync that was causing coordinators to see stale ETAs after a GPS handoff event (#1337). This was a bad one and I'm sorry it made it to prod.
- Adjusted perfusion telemetry polling interval — the previous 15s window was too aggressive for flaky cellular connections during long transports and was flooding the alert queue with false positives.
- Minor fixes.

---

## [2.4.0] - 2026-03-11

- Immutable audit log entries now include the transport team member ID at each handoff checkpoint, not just the org-level identifier. Transplant centers kept asking for this and they were right to (#892).
- Added temperature excursion alerts with configurable thresholds per organ type — kidneys and livers have different tolerances and the old one-size-fits-all threshold was basically useless.
- Reworked the coordinator dashboard to surface ETA deviation warnings earlier in the viability window instead of when it's already marginal. The old timing was too conservative in the wrong direction.
- Performance improvements.

---

## [2.3.2] - 2025-12-03

- Patched an edge case where overlapping procurement org jurisdictions would cause duplicate chain-of-custody entries on shared transport legs (#441). Log integrity was never actually at risk but it looked terrible in the audit view.
- Improved GPS track reconciliation when transport switches between ground and air legs — the coordinate gap was occasionally breaking the continuous-path assumption in the timeline reconstructor.

---

## [2.3.0] - 2025-09-18

- Initial release of the perfusion machine telemetry integration (Organ Care System and LifePort connector support). This took forever but it's finally in. Read the updated setup docs before you deploy — there are new env vars.
- Chain-of-custody log export now supports the UNOS-compatible format that a few procurement orgs have been requesting. CSV is still there, it's not going anywhere.
- Rewrote the alert routing layer to support multiple on-call coordinators per case. The old single-recipient model was always a liability and a couple of close calls in the field made it a priority.
- Minor fixes.