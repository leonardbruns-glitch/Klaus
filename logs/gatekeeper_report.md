STALL 2026-12-10T00:00Z — data-mirror last snapshot 2026-08-16T11:26:01Z (116 days stale, >6h abort threshold); VPS systemd status=failed (day 139); gate ledger cannot be updated — no status transitions possible.

## Abort reason

| Check | Required | Actual | Result |
|---|---|---|---|
| SNAPSHOT age | ≤ 6h | 116 days (since 2026-08-16T11:26:01Z) | **FAIL** |
| system_status | 'klaus systemd: active' | 'failed / unknown' | **FAIL** |

Both abort conditions are met. Gate analysis halted per protocol.

## Prior state (last run 2026-12-09T09:00Z)

Same STALL. No gate transitions since the updown-sniper cut on 2026-07-19; bot stopped 2026-07-24; VPS has been down continuously for 139 days. Shadow logs (band_struct_lite, exit099_live, basket_exit_shadow, thermo_maker, metar_lockout) are absent from data-mirror entirely — no accumulation for any gate since cut.

## Gate ledger (frozen — no new data)

All counts carried from last confirmed ledger (gate_ledger_latest.md, 2026-07-23). No additions, no transitions possible without live shadow logs.

| Gate | n (last known) | +24h | WR | ROI | CI95 | Status | ETA |
|---|---|---|---|---|---|---|---|
| G1 BAND_YES (days_out×offset×price, n≥100/side) | 0 | 0 | — | — | — | COLLECTING | Unknown — shadow absent |
| G2 BAND_NO + PAIR_FAV (n≥100, post 2026-06-12) | 0 | 0 | — | — | — | COLLECTING | Unknown — shadow absent |
| G3 FILLED-vs-FIRED divergence (n≥40 filled) | 0 | 0 | — | — | — | COLLECTING | Unknown |
| G4 BASKET_EXIT cash-green (n≥100 basket-days) | 0 | 0 | — | — | — | COLLECTING | Unknown — shadow absent |
| G5 THERMO upper-tail maker-NO (first 20 resolved) | 0 | 0 | — | — | — | COLLECTING | Unknown — shadow absent |
| G6 M1-beta lockout (n≥100, WR≥95%+EV keep) | 0 | 0 | — | — | — | COLLECTING | Unknown — shadow absent |
| G7 SUM-POSTED 0.70–0.85 slice (n≥100) | 0 | 0 | — | — | — | COLLECTING | Unknown — shadow absent |
| **G8 SNIPER CROSSING p≥0.995 post-cut (n≥100, kill gate)** | **88** | 0 | 95.45% | −$5.52 sim | KILL-LOCKED (n=100 point WR < BE 0.9649 unavoidable) | **REJECTED** (formalized; bot already stopped) | Closed |

**G8 note**: The only gate that reached decision territory. With n=88 and 4 losses, the pre-registered kill math is deterministic: best-case n=100 gives WR=96/100=0.9600 < BE=0.9649. REJECTED outcome is locked regardless of remaining settles. EVOLVE weekly 2026-07-26 formalized this and stopped the bot.

## State transitions vs prior run

None. STALL continues (day 3 of daily scheduling post-restart; day 139 of VPS down). No gate has moved. No new data.

## PROPOSED ACTIONS (human review)

None — no gate is newly READY or REJECTED. G8 was already REJECTED and acted on (bot stopped 2026-07-24). All other gates have zero shadow log accumulation.

**Operational note**: Resume when VPS is restored AND data-mirror resumes live snapshots. Until then, every scheduled run will ABORT here by protocol.
