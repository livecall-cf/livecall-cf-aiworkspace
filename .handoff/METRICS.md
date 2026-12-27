# Program Metrics

Verification and health signal for the LiveCall program. Append-only where
noted; current-state tables are overwritten in place with the date stamped.

## Verification tiers (NFR-009)

| Tier | Command | Proves | Cadence |
|---|---|---|---|
| Offline security | `npm test` | Security invariants (68 tests, node:test) | Every push/PR |
| Control plane | `npm run smoke` | Signing, replay, origin refusal, 1:1 cap vs a live Worker | Every deploy |
| Landing surface | deploy smoke step | `GET /` → 200, real origin, no placeholder, no infrastructure disclosure | Every deploy |
| Media | `npm run test:live` | Two live peers: same meeting, remote tracks, inbound RTP, ICE, mute, hangup | Before claiming a lap done (manual) |
| Real browser | Docker stack + `docs/manual-test.md` | Browser security policy under real Permissions-Policy and cross-origin referrer | Manual (M10) |
| Secret management | `scripts/secrets-integrity.sh --strict` | Names/classification/structure only — ignore coverage, template parity, masked scans, exposure patterns, production mapping, permissions | Every push/PR + first in deploy |

## Current state — 2026-12-27 (post v0.6.0 / specs v0.4.0)

| Measure | Value |
|---|---|
| Offline tests | 68 / 68 pass |
| Typecheck | clean (`tsc --noEmit`, 0 errors) |
| `astro check` | 0 errors, 0 warnings, 1 pre-existing hint (`embed-widget.ts` unused `startHeartbeat`) |
| Build | green (glibc + musl; Node prerender for `/docs/embed`) |
| Integrity gate | 29 passes, 0 warnings, 0 breaches under `--strict` |
| Per-request CPU | 6–7 ms observed on SSR landing route (budget 10 ms) |
| Production deploy | success on `d1f24d2` (v0.6.0) |
| Scheduled sweep | live on `main`, daily 06:42 UTC + manual dispatch |
| Orphan meetings | 0 active (24 deactivated on first dispatch, 2026-12-27) |
| Cron triggers | none — explicit empty `triggers.crons` enforced by every deploy |
| Open PRs | 0 (both repos) |

## Release history

| Version | Date | Repo | Nature |
|---|---|---|---|
| `v0.1.0` | 2026-10-02 | specs | Bootstrap specification set |
| `v0.2.0` | 2026-12-26 | specs | M8 delivery record |
| `v0.3.0` | 2026-12-27 | specs | OPS-INC-001, M16 proposal, NFR-014, enterprise forks |
| `v0.4.0` | 2026-12-27 | code + specs | Lockstep: code v0.4.0 (SECv1 wiring) / specs v0.4.0 |
| `v0.5.0` | 2026-12-27 | code | Landing page, templates, scheduled sweep, ghost-cron fix |
| `v0.6.0` | 2026-12-27 | code + specs | Docs/public-surface/styling release; specs v0.4.0 |

Note: code `v0.4.0` and specs `v0.4.0` are independent version lines that
happened to land on the same number; they are not the same artifact.

## Incidents and audits

| ID | Date | Subject | Status |
|---|---|---|---|
| OPS-INC-001 | 2026-12-26 → 27 | Ghost cron trigger: v0.1.0 reaper survived config removal platform-side, firing hourly into a missing `scheduled()` handler (~24 errored invocations/day, ~3 months) | **Closed (verified)** — fix deployed 07:50 UTC 2026-12-27; 08:17 fire produced no event; newest scheduled event on record is the pre-fix 07:17:12 error |
| SPECv1 AUDIT | 2026-12-26 | Integrity/reliability/consistency of the bootstrap spec set | No integrity or reliability failures at bootstrap |

Incident register (normative): `livecall-cf-specs/09-housekeeping/incidents.md`.
Secret-exposure incidents would use the `SEC-INC-###` series — none open.

## Drift caught by the gates (evidence the gates work)

| Date | Caught by | Finding | Resolution |
|---|---|---|---|
| 2026-12-26 | `secrets-integrity.sh` (first run) | KV namespace + D1 database ids hardcoded as literals in 3 scripts (SM-007 identifier hygiene) | `scripts/wrangler-ids.mjs` derives identifiers from `wrangler.jsonc`; uuid scan rule added |
| 2026-12-27 | Docker build | `docs/embed.astro` imports `docs/embed.md` but the build stage never copied `docs/` — image build broken since the ONE SOURCE refactor | `COPY docs ./docs` (code PR #17) |
| 2026-12-27 | Org Owner review | Hostpage `index.html` opened with 29 shell-style `#` comment lines — invalid HTML, rendered as a text wall | Converted to a proper `<!-- -->` comment (code PR #18) |
| 2026-12-27 | Deploy smoke (new) | Landing smoke asserted once, seconds after `wrangler deploy` — hit the pre-deploy version mid-propagation and failed | Two-phase smoke: retry through propagation, then assert firmly (code PR #19) |
| 2026-12-27 | Org Owner review | `/docs/embed` linked the widget's `/embed.css` (`overflow: hidden`) — the guide page could not scroll | Self-contained document styling (code PR #27) |

## Standing metrics worth watching

- **Per-request CPU on the SSR landing route** — 6–7 ms of a 10 ms budget. The
  heaviest route in the system; watch it if the page grows.
- **D1 row growth** (`api_nonces`, `rate_limit`, `audit_log`) — pruned on
  demand only; at free-tier rates, "decades away" per the 2026-10 assessment.
- **Orphan meeting count** — bounded by the daily sweep + grace window; the
  sweep's refusal rules are what make scheduled application safe.
- **Spec/code drift** — the next `AUDIT drift` run compares declared specs
  against the code repo; nothing has run since the bootstrap.
