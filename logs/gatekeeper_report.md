# STALL x9 — 2026-12-14 09:11 UTC — VPS systemd: failed/unknown (day 143); data mirror 120d stale (2026-08-16T11:26:01Z). ABORT.

---

## Abort Status

| Condition | Value | Threshold | Result |
|---|---|---|---|
| SNAPSHOT age | 120 days (last: 2026-08-16T11:26:01Z) | < 6 hours | **ABORT** |
| VPS systemd | failed/unknown | active | **ABORT** |

Both abort conditions met. No new gate data can accumulate while the bot is dead and the data mirror is frozen.

---

## Gate Ledger

| Gate | n | +48h | WR | ROI | CI95 | Status | ETA |
|---|---|---|---|---|---|---|---|
| G1 BAND_YES (d0/d1/d2 × off0/1/2 × price) | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G2 BAND_NO + PAIR_FAV legs | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G3 FILLED-vs-FIRED divergence | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G4 BASKET EXIT (all_green cash-out) | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G5 THERMO upper-tail maker-NO | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G6 M1-beta lockout [0.2,0.5)C | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G7 SUM_POSTED 0.70–0.85 slice | 0 | 0 | — | — | — | COLLECTING | ∞ (bot dead) |
| G8 SNIPER_CROSSING post-cut (**REJECTED**) | 88 | 0 | 0.9528 | −$5.52 sim | KILL-LOCKED | **REJECTED** | Formalized 2026-07-26 |

**Shadow data availability:** No gate shadow files (band_struct_lite.jsonl, thermo_maker.jsonl, basket_exit_shadow.jsonl, metar_lockout.jsonl) found in any date folder. Last gate-relevant shadow data predates bot shutdown 2026-07-24. Net new observations since prior run (2026-12-12): **0 across all gates.**

---

## State Transitions vs Prior Run (2026-12-12)

None. All gates unchanged — zero new fires, zero new resolutions, system dead. G8 remains REJECTED (unchanged since 2026-07-26 formalization).

---

## Stall Context

- **Bot stopped:** 2026-07-24T10:09Z (owner-directed; liveness + daily timers disabled; `systemd: failed` since ~2026-07-26)
- **Last data-mirror snapshot:** 2026-08-16T11:26:01Z (120 days ago as of this run)
- **Last gate-shadow data:** No band_struct / thermo_maker / basket_exit / metar_lockout files ever existed on data-mirror. These paths were never populated before shutdown.
- **Capital:** $88.750373 (last verified; $21.50 loop-earned + $67.25 owner-manual on-chain; zero trades since 2026-07-24)
- **Stall streak:** 9 consecutive gatekeeper runs returned ABORT with 0 new observations.

---

## PROPOSED ACTIONS (human review)

**No gates newly hit READY or REJECTED.** No flag or parameter changes proposed.

The only actionable state change is structural, not a gate verdict:

> **STALL RESOLUTION requires owner action:** SSH to VPS → restart `klaus` service → verify data-mirror is pushing fresh snapshots. Until systemd shows `active`, every gate is frozen at n=0 and this validator cannot function. Gate collection cannot begin retroactively — only live fires from the moment the bot is restored will count.
