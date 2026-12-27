# Handoff — LiveCall Program

**Last updated:** 2026-12-27, after code `v0.6.0` / specs `v0.4.0`.
**Read this first.** It is the resume point: what exists, what is open, what
to do next. History lives in [`LAPS.md`](LAPS.md), numbers in
[`METRICS.md`](METRICS.md), the operating contract in
[`PROCESS.md`](PROCESS.md).

---

## Current state

| | |
|---|---|
| **Platform** | LiveCall — multi-tenant 1:1 video calls, embeddable as an `<iframe>`, Cloudflare free tier only ($0.00/month) |
| **Code repo** | `livecall-cf/livecall-cf-embedded` — `main` at `v0.6.0` (`d1f24d2`), production deploy green |
| **Specs repo** | `livecall-cf/livecall-cf-specs` — `main` at `v0.4.0` (`7012062`) |
| **Open PRs** | 0 (both repos) |
| **Open incidents** | 0 — OPS-INC-001 closed and verified 2026-12-27 |
| **Health** | 68/68 tests, typecheck clean, build green, integrity gate 29 passes under `--strict` |

**What the platform does:** a tenant's server signs one HMAC request to create
a session and its two participants; each gets a short-lived `participant_token`
and an `embed_url`; the tenant embeds that URL in an iframe; on Join the widget
exchanges the token for a RealtimeKit participant token and the browser talks
to the media network directly. The platform brokers rooms, credentials, and
tenant policy — never media.

**Public surfaces:** `/` (landing page, SSR, real serving origin in every
snippet, no infrastructure disclosure) · `/docs/embed` (embed guide,
prerendered from `docs/embed.md` — the single canonical contract) ·
`/embed/{room_slug}` (the widget).

---

## Standing decisions (do not re-litigate without an ADR)

| Decision | Where it lives |
|---|---|
| Cloudflare free tier only — $0.00/month is an architectural constraint, not a budget target | ADR-0001, mission |
| RealtimeKit is the media plane; the Worker is never in the media path | ADR-0002 |
| Occupancy is lease-derived, never counted; 1:1 cap is a conditional SQL INSERT | ADR-0003 |
| Tenant identity comes only from a verified HMAC signature | ADR-0004 |
| Tokens carry capability grants, not role claims | ADR-0005 |
| Participant credentials ride in the URL fragment | ADR-0006 |
| Tenant secrets are AES-256-GCM encrypted at rest under `MASTER_KEY` | ADR-0007 |
| The RealtimeKit SDK is lazy-loaded from vendor, never bundled | ADR-0008 |
| D1 for state and rate limiting; KV for cache only | ADR-0009 |
| GHW is the normative git workflow | ADR-0010 |
| SECv1 is the normative secret-management standard | ADR-0011 |
| Specs live in a dedicated repo, separate from code | ADR-0012 |
| Housekeeping runs as scheduled CI, not a Workers cron | ADR-0013 |
| `MASTER_KEY` is **not** CI-provisioned (deviation D2, reaffirmed by Org Owner 2026-12-27) | `docs/secret-management.md` |
| Public surfaces carry tenant guidance only — no internal information (NFR-014) | specs `05-requirements/` |
| No Workers cron triggers; deployed config states an explicit empty `triggers.crons` | FR-014, OPS-INC-001 |
| Enterprise forks deploy independent instances; identifiers are config-only (FR-019) | `docs/enterprise-forks.md` |

---

## Open threads

Ordered by readiness, not importance. Each has a home in the specs'
implementation plan.

| # | Thread | Specs ref | State |
|---|---|---|---|
| 1 | **Scheduled weekly secret-inventory re-run** — the integrity gate runs on every push/PR; the *scheduled* re-run that catches classification drift does not exist yet | M9 (tail) | Gate live; schedule outstanding |
| 2 | **Hostile-parent-page proof** — the embed has not been proven safe against a hostile parent page. `test:live` needs `--disable-web-security`, so it proves media, not browser security policy. Needs a human, a real browser, a real third-party origin | M10 | Not started; the Docker stack is the vehicle |
| 3 | **Real-device media proof** — media unverified between two real devices on real networks (NAT traversal beyond synthetic cameras) | M11 | Not started; needs hardware |
| 4 | **Specs-repo CI** — mirror the auto-PR and main-PR-source workflows into `livecall-cf-specs` so bot-opened PRs there stop hitting the `action_required` gate | M12 | Not started |
| 5 | **First external tenant integration** — onboard a real tenant end-to-end (provision → signed mint → framed call), validating the embed contract against a real client | M13 | Not started; depends on 1 and 2 for risk acceptance |
| 6 | **`rotate-master-key.mjs`** — contract recorded, explicitly **not scheduled** (Org Owner direction 2026-12-27: document for future implementation) | M16, `10-script-helpers/` | Proposed only |
| 7 | **Spec/code drift audit** — no `AUDIT drift` run has compared the declared specs against the code repo since the bootstrap | `11-implementation-plan/` | Not run |

---

## Environment notes (this workspace)

Things that will bite a fresh session, each learned the hard way:

- **The volume pins file modes.** `chmod` on files under `/workspace/.credentials/`
  is a silent no-op (stays `700`); `600` is unachievable there. `700` still
  grants owner-only access, so the integrity gate reports it as an
  informational note, not a breach (deviation D4).
- **The volume spawns dangling AppleDouble sidecars.** `._*` entries appear in
  directory listings but cannot be stat'd or unlinked. Astro's route walker
  calls `statSync` on each entry and dies on them. Sweep with Node
  (`readdirSync` + `unlinkSync`) **and** flush each directory
  (`touch .lc-flush && rm`) — busybox `find`/`ls` do not see the phantoms, so
  a shell sweep misses them. The build's clean step strips real sidecars from
  `dist/` (52 stripped on the last build).
- **`astro dev` cannot run on this host.** workerd is a glibc binary; this
  host is Alpine/musl (`fcntl64: symbol not found`). Use the Docker stack
  (glibc `node:22-bookworm-slim`) for runtime verification, or CI.
- **Bot-opened PRs get CI held.** The auto-PR workflow opens PRs as
  `github-actions[bot]`, and GitHub holds the initial `pull_request` run
  `action_required` on private repos. Workaround: an empty-commit push
  re-triggers it as the human actor (the empty commit vanishes in the squash).
- **`gh` CLI noise.** `gh pr create` sometimes prints `event listen` preview
  noise and exits non-zero *after* creating the PR — verify with
  `gh pr list --head <branch>` before concluding it failed.
- **Busybox tooling.** `grep` has no `--include`; `ls` has no `--time-style`.
  Use the Grep tool or plain `grep -rn` with a path.
- **Docker ports publish to the daemon's namespace**, not this container's —
  verify stack health with `docker exec`, not `curl localhost` from the shell.
- **Secrets handling.** `unset GH_TOKEN` before `gh` commands (it may hold
  stale credentials); SSH remotes only; extract secrets with
  `export NAME=$(sed|cat …)` and never print them.

---

## Next action

Nothing is blocked. The highest-value next step is **thread 1** (scheduled
weekly secret-inventory re-run) — it is small, it closes the last piece of
M9, and it makes classification drift self-detecting rather than dependent on
someone remembering to run the gate.

If the Org Owner wants risk retired instead of plumbing, **thread 2**
(hostile-parent-page proof) is the one gap that needs a human in a real
browser, and it is the difference between "media works" and "the embed is safe
to frame on someone else's page."

To resume any thread: read `PROCESS.md` for the pipeline, `LAPS.md` for what
shipped, then open the specs milestone it maps to.
