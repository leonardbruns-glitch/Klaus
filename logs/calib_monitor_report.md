# Klaus Calibration Monitor Report — 2026-12-09

**STATUS: STALL (day 137) — Abort conditions both active**

---

## Abort Conditions

| Check | Result |
|---|---|
| SNAPSHOT.md age | `2026-08-16T11:26:01Z` — **115 days old** (threshold: 6h) → ABORT |
| `system_status.txt` | `failed / unknown` — not `active` → ABORT |

No new data loaded. Pipeline sections 1–5 cannot execute. All findings below are **carried** from last confirmed data (2026-07-26).

---

## Section 1 — Settled Lane (STALL: no new data)

Last confirmed values (2026-07-26):
- **Brier 7d**: 0.055 (below 0.15 alert threshold — was OK)
- **ECE 7d**: ~0 (below 0.05 alert threshold — was OK)
- **Rank-rho (p_cal vs outcome)**: not separately logged in prior state

No update possible. System has been down since ~2026-07-24.

---

## Section 2 — Proxy Lane (STALL: no new data)

Today's p_cal vs market mid divergence: **not computable** — no live pricer rows available.

---

## Section 3 — Dispersion Gauge ⚠️ ALERT CARRIED (pre-registered)

**This is the most important section.**

Last confirmed 7d median implied/realized width ratio: **0.781** (measured 2026-07-26).

Alert threshold: ratio < 1.10.
**0.781 < 1.10 → S3 ALERT ACTIVE, day 137 unresolved.**

The dispersion premium the band harvests is confirmed compressed below viability threshold. The edge variable underpinning the weather-band strategy **has been in decay for 137+ days with no fresh measurement to confirm recovery**.

Regional breakdown: not updatable (no new resolved market-days).
Trend: flat (system down — cannot observe movement in either direction).

---

## Section 4 — Isotonic Staleness ⚠️ NOTE CARRIED

Candidate refit (`config/stwa_isotonic_candidate.json`) incorporates ~3392 live observations (refit dated 2026-07-23). Max absolute shift vs deployed: **0.168** at `p_raw=1.0`; **+0.055** at `p_raw=0.95` — material upward shift at the high tail.

Promotion to deployed (`config/stwa_isotonic.json`) has been blocked since system shutdown on ~2026-07-24. This is now **139+ days** since candidate was written without being promoted.

Recommendation (carry): promote candidate once system is restored and Brier/ECE verified on a fresh 7d window post-restart.

---

## Section 5 — State Diff

| Field | 2026-12-08 (prior) | 2026-12-09 (today) | Transition |
|---|---|---|---|
| `brier7` | null | null | no change (stall) |
| `ece7` | null | null | no change (stall) |
| `rho7` | null | null | no change (stall) |
| `disp_ratio7` | null | null | no change (stall) |
| Stall streak | day 136 | **day 137** | +1 day |
| S3 alert (disp_ratio < 1.10) | ACTIVE | **ACTIVE** | carried |
| S4 isotonic note | ACTIVE | **ACTIVE** | carried |

---

## ALERTS

### S3 — DISPERSION RATIO BELOW THRESHOLD (PRE-REGISTERED) — ACTIVE DAY 137
**Last confirmed ratio: 0.781 (threshold: 1.10).** The band's load-bearing edge variable has been below viability for 137 consecutive monitoring days. No measurement exists to confirm recovery. System must be restored and ratio confirmed ≥ 1.10 before resuming live band trading.

*This is not a stale carry of a marginal alert. The last real measurement was definitively below threshold. Absent evidence of recovery, the edge is decaying — plainly.*

---

## Recommendations (monitor-only; no code edits)

1. **Priority 1**: Restore `klaus.service` on the VPS. The system has been down since ~2026-07-24. 137 monitoring days of null data means no visibility on dispersion, calibration, or bankroll.
2. **Priority 2**: Once system is live and 7d of resolved data accumulates, re-run this monitor with `disp_ratio7` confirmation. If ratio still < 1.10, the band should remain halted.
3. **Priority 3**: Promote `stwa_isotonic_candidate.json` once a fresh calibration run passes (Brier < 0.15, ECE < 0.05).

---

*Generated: 2026-12-09 UTC | Stall streak day 137 | Last real data: 2026-07-26 | No pipeline sections executed*
