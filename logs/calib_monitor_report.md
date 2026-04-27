# Klaus Calibration Monitor Report — 2026-12-06

**STALLED: data-mirror last push 2026-08-16T11:26:01Z — 112 days / 2676h stale. systemd: failed.**

---

## Abort Conditions Met (both)

| Check | Required | Actual | Result |
|---|---|---|---|
| SNAPSHOT.md age | < 6h | 112 days (last: 2026-08-16T11:26:01Z) | **ABORT** |
| systemd status | `active` | `failed` | **ABORT** |

Pipeline sections 1–5 not executed. No new calibration data or shadow files available.
All shadow/<date>/stwa_pricer_eval_s50.jsonl and band_struct_lite.jsonl missing for last 6 days (2026-11-30 through 2026-12-06) — consistent with system stopped 2026-07-24/26.

---

## Carried Alert Status (from prior committed state 2026-12-05)

### S4 ACTIVE — DISPERSION EDGE DECAYING (pre-registered alert, 133 days unresolved)

- Last confirmed `disp_ratio7 = 0.781` on 2026-07-26 — **below 1.10 threshold**.
- Threshold: ratio < 1.10 → alert fires. 0.781 is well below.
- This alert cannot be cleared or updated without new resolved pricer/band data.
- **System has produced zero new data since owner-manual shutdown 2026-07-24.**

---

## Pipeline Sections — All Skipped

### Section 1 — Settled Lane (Brier/ECE/rho)
SKIPPED — no pricer_eval_s50 data for any day in the 7-day window.

### Section 2 — Proxy Lane (p_cal vs market mid)
SKIPPED — no today_pricer_full.jsonl.

### Section 3 — Dispersion Gauge
SKIPPED — no band_struct_lite.jsonl data. Last known value: **disp_ratio7 = 0.781** (2026-07-26). **S4 ALERT ACTIVE.**

### Section 4 — Isotonic Staleness
SKIPPED — no live pricer calibration rows to compare against config/stwa_isotonic_candidate.json.

### Section 5 — State
Written. See state JSON.

---

## State Diff vs Prior (2026-12-05)

No change. All metrics null, stall streak extends to day 134.

| Metric | 2026-12-05 | 2026-12-06 | Transition |
|---|---|---|---|
| brier7 | null | null | — |
| ece7 | null | null | — |
| rho7 | null | null | — |
| disp_ratio7 | null (last: 0.781 on 2026-07-26) | null | — |
| S4 alert | ACTIVE | ACTIVE | no change |
| Stall streak | day 133+ | day 134+ | +1 day |

---

## ALERTS

### S4 — DISPERSION EDGE DECAYING (pre-registered, carried)
- disp_ratio7 last confirmed 0.781 < threshold 1.10
- 133 days since last confirmed value (2026-07-26 → 2026-12-06)
- Cannot clear: no new resolved data
- **The edge variable this bot was built on was confirmed compressing. This is not smoothed over.**

---

## Recommendations (monitor only — no config edits)

1. VPS restart (SSH 45.85.251.173) is required before any new data can be monitored.
2. Once VPS is active, data-mirror sync must resume before pipeline can execute.
3. When new data flows: immediately evaluate whether disp_ratio7 has recovered above 1.10 or is still suppressed. If still below 1.10 after 7 resolved days, the band edge may be structurally gone.
4. Owner-manual shutdown was deliberate (2026-07-24). No automatic restart should occur here.
