# Klaus Calibration Monitor Report — 2026-12-04

**STALLED: data-mirror last push 2026-08-16T11:26:01Z — 110 days / 2628h stale. systemd: failed.**

---

## Abort Conditions Met (both)

| Check | Required | Actual | Result |
|---|---|---|---|
| SNAPSHOT.md age | < 6h | 110 days (2026-08-16T11:26:01Z) | **ABORT** |
| systemd status | `active` | `failed` | **ABORT** |

Pipeline sections 1–5 not executed. No new calibration data or shadow files available (all shadow/<date>/stwa_pricer_eval_s50.jsonl and band_struct_lite.jsonl missing for last 6 days, consistent with system stopped 2026-07-26).

---

## Carried Alert Status (from prior committed state 2026-12-03)

### S4 ACTIVE — DISPERSION EDGE DECAYING (pre-registered alert, 131 days unresolved)

- Last confirmed `disp_ratio7 = 0.781` on 2026-07-26 — **below 1.10 threshold**.
- Alert is pre-registered. The dispersion premium the band harvests was confirmed compressing as of last live data. This is a live alert that cannot be cleared without new resolved data.
- No new data to update or clear this alert today.

---

## State Diff vs Prior (2026-12-03)

No change. All fields null, stall streak extends to day 132 (from last confirmed calib data 2026-07-26 through 2026-12-04).

| Metric | 2026-12-03 | 2026-12-04 | Transition |
|---|---|---|---|
| brier7 | null | null | — |
| ece7 | null | null | — |
| rho7 | null | null | — |
| disp_ratio7 | null (last: 0.781 on 2026-07-26) | null | — |
| S4 alert | ACTIVE | ACTIVE | no change |
| Stall streak | day 131+ | day 132+ | +1 day |

---

## Recommendations (report-only, no code edits)

1. The dispersion edge alert (S4) has been unresolved for 131+ days. The band harvesting strategy cannot be declared viable until disp_ratio returns above 1.10 on fresh resolved data.
2. VPS must be restarted and systemd service re-enabled before any pipeline can run.
3. Once live, shadow data will start accumulating; allow 7+ days of resolved market-days before the settled lane (Brier/ECE) has decision-grade n (≥100 post-sampling).

---

*Report generated 2026-12-04. REPORT-ONLY: no config or strategy code modified.*
