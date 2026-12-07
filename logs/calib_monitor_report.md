# Klaus Calibration Monitor Report — 2026-12-07

**STALLED: data-mirror last push 2026-08-16T11:26:01Z — 113 days / 2700h stale. systemd: failed.**

---

## Abort Conditions Met (both)

| Check | Required | Actual | Result |
|---|---|---|---|
| SNAPSHOT.md age | < 6h | 113 days (last: 2026-08-16T11:26:01Z) | **ABORT** |
| systemd status | `active` | `failed` | **ABORT** |

Pipeline sections 1–5 not executed. No new calibration data or shadow files available.
All shadow/<date>/stwa_pricer_eval_s50.jsonl and band_struct_lite.jsonl missing for last 6 days (2026-12-01 through 2026-12-07) — consistent with system stopped 2026-07-24.

---

## Carried Alert Status (from prior committed state 2026-12-06)

### S4 ACTIVE — DISPERSION EDGE DECAYING (pre-registered alert, 134 days unresolved)

- Last confirmed `disp_ratio7 = 0.781` on 2026-07-26 — **below 1.10 threshold**.
- Threshold: ratio < 1.10 → alert fires. 0.781 is well below.
- This alert cannot be cleared or updated without new resolved pricer/band data.
- **System has produced zero new data since owner-manual shutdown 2026-07-24.**

---

## Pipeline Sections — All Skipped

| Section | Status | Reason |
|---|---|---|
| 1. Settled Lane (Brier/ECE/rho) | SKIPPED | No resolved pricer rows since system halt |
| 2. Proxy Lane (p_cal vs mid divergence) | SKIPPED | No today shadow files |
| 3. Dispersion Gauge | SKIPPED | No resolved band/pricer data |
| 4. Isotonic Staleness | SKIPPED | Cannot diff configs without network-available checkout |
| 5. State Update | WRITTEN | Stall carried forward |

---

## ALERTS

### [S4 ACTIVE] Dispersion ratio below 1.10 threshold — 134 days unresolved
- Last measured value: 0.781 (2026-07-26)
- Threshold: < 1.10 = edge decaying
- **The dispersion premium the band harvests was compressing as of last measurement. The edge is decaying. This is not smoothed over.**
- Cannot confirm improvement or further decay without system restart and new data.

### [S1–S3 DORMANT] Brier/ECE/rho — no new data
- Last measured: brier7 ≈ 0.055, ECE ≈ 0.0, rho ≈ positive (2026-07-26)
- These were below alert thresholds at system halt. No update possible.

---

## Stall Streak Summary

| Metric | Value |
|---|---|
| Days since last live data | 136 (since 2026-07-24 shutdown) |
| Days since last SNAPSHOT update | 113 (since 2026-08-16) |
| Consecutive stall reports | Day 135 (this report) |
| Prior stall dates on record | 2026-07-25, 2026-07-26, 2026-08-24, 2026-12-02, 2026-12-03, 2026-12-04, 2026-12-05, 2026-12-06 |

---

## Context

The owner executed a manual shutdown on 2026-07-24 (documented in state_log.md / EVOLVE weekly commit). The `stwa_engine.py` band/weather-maker path was the live production system. The dispersion alert (S4) was confirmed active on last measurement day 2026-07-26 and has not been resolved. No code edits made by this monitor (report-only per standing instructions).

**Recommended action (not implemented here):** SSH to VPS, restart Klaus systemd service, verify data-mirror timer resumes, then allow 1–2 days of resolved data accumulation before next meaningful calibration read.
