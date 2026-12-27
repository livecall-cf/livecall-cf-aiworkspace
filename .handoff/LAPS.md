# Lap Register

One row per shipped increment. A **lap** is the unit of release: specs amended
first, code implemented, release PR merged (merge commit), annotated tag
pushed, handoff updated. Append-only — superseded rows stay with a pointer.

Laps recorded here begin at the specs-repo bootstrap (2026-12-26); earlier
work predates this register and is recorded in the code repo's
`docs/laps/` and `CHANGELOG.md`.

| Lap | Date | Mission / intent | Specs | Code | Tag | Frequency | Outcome |
|---|---|---|---|---|---|---|---|
| L0 | 2026-12-26 | Bootstrap the specification set (SPECv1 INIT) — normative truth for the platform | `livecall-cf-specs` v0.1.0 (folders 01–11) | — | specs `v0.1.0` | Stealth/Precision | 11 folders + README authored; GHW + SECv1 normative by reference |
| L1 | 2026-12-26 | M8 — wire SECv1 secret management into the code repo (sync + integrity scripts, CI gate, templates, identifier hygiene) | specs PR #1 (M8 delivery record) | code PR #12 | code `v0.4.0`, specs `v0.2.0` | Stealth/Precision | Gate caught real drift on first run (hardcoded identifiers in 3 scripts → `wrangler-ids.mjs`); CI green |
| L2 | 2026-12-26 | M14 — tenant-facing landing page (FR-018/US-13/AC-9) | specs PR #4 | code PR #16 | (with L3) | Stealth/Precision | SSR real-origin snippets; FR-018(h) infrastructure nondisclosure |
| L3 | 2026-12-27 | Ship v0.4.0 (SECv1 wiring) + docs fixes found en route (Docker build, hostpage corruption) | specs `v0.2.0` | code PRs #13, #14, #17, #18 | code `v0.4.0`, specs `v0.2.0` | Stealth/Precision | Docker build unbroken; hostpage text wall fixed; ancestry verified |
| L4 | 2026-12-27 | Docker local testing stack launched; issue templates shipped | — | code PR #15 | (with L5) | Stealth/Precision | Stack verified (health, hostpage, token liveness); tenant intake live |
| L5 | 2026-12-27 | Ship v0.5.0 (landing page, templates, scheduled sweep, ghost-cron fix) + OPS-INC-001 | specs PRs #5, #7, #8 | code PRs #19–#22 | code `v0.5.0`, specs `v0.3.0` | Stealth/Precision | Ghost cron closed (verified by :17 silence); 24 orphan meetings cleared; ADR-0013 |
| L6 | 2026-12-27 | Public-surface hygiene (NFR-014) + operator runbook + README refresh | specs PR #10 | code PRs #24, #25 | (with L7) | Stealth/Precision | Public guide tenant-only; operator knowledge homed; D2 reaffirmed |
| L7 | 2026-12-27 | Enterprise fork program (FR-019/US-14/M17) + docs-page styling fix + ship v0.6.0 | specs PR #11 | code PRs #23, #26, #27, #28 | code `v0.6.0`, specs `v0.4.0` | Stealth/Precision | Fork-capability audit clean (identifiers config-only); docs page scrollable again |
| L8 | 2026-12-27 | MS-001 admin panel — **specs-only proposal, not implemented** (first mission under the 12-mission-scripts contract) | specs PR #14 (`MS-001-admin-panel.md`) | — none | specs version bump on merge | Stealth/Precision | Intent recorded: GIS auth, D1 allowlist (panel-editable), read-only first build, free-tier-compatible. AESEv2 deferred by Org Owner. Awaiting build-lap authorization. |

## How to read a row

- **Mission / intent** — the Mission Script's Outcome field in one line, plus
  the Frequency that governed it.
- **Specs / Code** — PR numbers and the version each repo shipped. Specs
  always precede or accompany code; a lap with code and no spec entry is
  drift.
- **Tag** — the annotated SemVer tag on `main` in each repo. Specs release in
  lockstep with code.
- **Outcome** — what was actually proven, including what the work found on the
  way (drift caught, bugs fixed, incidents closed). An outcome that is only
  "it merged" is not an outcome.

## Lap entry template

```
### L<n> — <date> — <mission name>
Frequency: <Stealth/Precision | High-Velocity/Market-Capture>
Intent (Outcome field): <one line>
Specs: <PR(s), version>
Code: <PR(s), version, tag>
Gate evidence: <tests, typecheck, build, integrity, smokes>
Found en route: <drift, bugs, incidents — and what was done>
Open threads: <anything deferred, with the milestone/plan reference>
```
