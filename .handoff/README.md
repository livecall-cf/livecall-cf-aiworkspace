# Handoff

Durable working state for the LiveCall program. This folder survives context
loss: anything a future session needs to resume work without re-deriving it
lives here. It is **workspace-level** (root scaffolding repo), not part of
either product repo — the code repo ships software, the specs repo ships
normative truth, and this folder ships *memory*.

## Files

| File | Purpose |
|---|---|
| [`HANDOFF.md`](HANDOFF.md) | The live handoff: current state, open threads, next actions, standing decisions |
| [`LAPS.md`](LAPS.md) | Lap register — one row per shipped increment (the unit of release) |
| [`METRICS.md`](METRICS.md) | Program metrics — verification tiers, gate results, incident/audit trail |
| [`PROCESS.md`](PROCESS.md) | The declared mission process (VibeLeading → AESEv2 → GHW → SECv1) |

## Rules

- **Append, don't rewrite.** History is the point. Superseded entries stay
  with a pointer to what replaced them (same principle as the specs' ADR
  rule).
- **No secrets, ever.** This folder is inside the workspace root repo, which
  is public-facing scaffolding. SECv1 zero-exposure applies in full: no
  secret values, no credential-bearing command lines, no account identifiers
  used for secret management. Names, classes, and locations only.
- **No session transcripts.** Session history is sensitive working material;
  intent MAY be distilled into a lap record, verbatim content MUST NOT be
  copied here.
- **Update on ship.** Every release updates `HANDOFF.md` (current state) and
  appends to `LAPS.md` and `METRICS.md`. A lap that ships without a handoff
  entry is an unfinished lap.
