# The Declared Mission Process

How a new mission moves through this workspace. Declared by the Org Owner
2026-12-27; this file is the operating contract for every mission after it.

## The pipeline

```
VibeLeading (mission-script)          <- the WHAT, sharpened
        │
        ▼
AESEv2 pipeline                       <- WHAT → blueprint (stages 100-700)
        │  bounded by Cloudflare free tier; terminal codes STAGE-999 / BURNOUT-000
        ▼
Specifications (livecall-cf-specs)     <- normative truth: FRs, ADRs, schemas
        │  specs-first: the requirement lands before the code
        ▼
Implementation (livecall-cf-embedded)  <- the how, on a topic branch
        │  GHW: feature/* → PR → development; CI green before merge
        ▼
Release                                <- every LAP is a version
        │  release PR development → main (MERGE COMMIT), annotated SemVer tag
        ▼
Handoff update (.handoff/)             <- lap record + metrics + current state
```

## The four standards, and what each binds

| Standard | Binds | Non-negotiables |
|---|---|---|
| **VibeLeading / mission-script** | The intent | Frequency stated first (Stealth/Precision or High-Velocity/Market-Capture); six fields complete (Name, Frequency, Outcome, Constraints, Acceptance, Verification); constraints stated *before* work starts; climb the Prompt Ladder when the Vibe drifts |
| **AESEv2** | The blueprint | Astro on Cloudflare Workers; free-tier bounds ($0.00/month, ≤10 ms CPU, D1 100k writes/day, KV 1k writes/day, R2 10 GB); no paid infrastructure; terminal codes only — `STAGE-999: SUCCESS_DELIVERY` or `BURNOUT-000: FREE_TIER_OVERFLOW` |
| **GHW** | The git flow | Topic branches off `development`; PR into `development`; release PR into `main` with a **merge commit, never squash**; annotated SemVer tags; **no rebase**, ever; SSH remotes only |
| **SECv1** | The secrets | Zero exposure (no value in chat, logs, commits, artifacts, durable docs); extraction into variables with trap-armed unset; stdin-only writes; CI provisions production secrets; integrity gate in the health gate |

## Lap = version

A **lap** is one shipped increment, and every lap ships as a version:

1. Mission Script written (six fields, Frequency stated) — recorded in the
   lap entry.
2. Specs amended first (FR/ADR/schema), PR'd and merged into `development`.
3. Code implemented on a topic branch, CI green, PR merged into `development`.
4. Release: PR `development` → `main`, **merge commit**, annotated tag on
   `main`. Specs release in lockstep (same cadence, own tag).
5. Handoff updated: lap row, metrics, current state.

A lap is not complete until the tag exists and the handoff records it.

## Frequency drives the trade-off

- **Stealth/Precision** — anything touching money, code, customers, or
  compliance. Correctness over speed; the agent refuses rather than guesses.
  Every verification tier runs; nothing ships on a green suite alone.
- **High-Velocity/Market-Capture** — research, drafting, exploration. Breadth
  over rough edges; faster laps, cheaper verification.

The Frequency is stated in the Mission Script and carried into the lap record.
It changes how the agent weighs speed against fidelity — it does not waive
SECv1 or GHW, which bind at either frequency.

## Autonomous mode

Ship without waiting for per-step approval, within these rails:

- Topic branch → PR → merge is the unit of work; direct commits to `main` or
  `development` happen only on explicit Org Owner instruction (and the agent
  notes the bypass).
- CI green is a precondition for merge, never skipped to save time.
- Release PRs use merge commits; the ancestry check (`main` descends from
  `development`) runs before tagging.
- Anything that would expose a secret, exceed a free-tier quota, or cross a
  product boundary stops and reports rather than proceeding.
- Decisions that change normative levels (MUST ↔ SHOULD ↔ MAY) or product
  shape are surfaced to the Org Owner, not taken autonomously.

## Where the Mission Script lives

`livecall-cf-specs/12-mission-scripts/MS-<nnn>-<slug>.md` — the normative
intent record (folder contract: `12-mission-scripts/README.md`). The lap
register in `.handoff/LAPS.md` and the mission script MUST agree on lap
identity: a script references its lap, a lap references its script.

## What this process does NOT do

- It does not let AESEv2's terminal codes override a shipped system: a
  `BURNOUT-000` on a new feature means the feature stops, not that existing
  behavior changes.
- It does not treat the specs as optional: a lap with code and no spec entry
  is drift, and the next `AUDIT` will say so.
- It does not substitute the handoff file for the specs: the specs are
  normative, the handoff is memory. Where they disagree, the specs win and
  the handoff gets corrected.
