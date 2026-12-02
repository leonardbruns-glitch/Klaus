# Calib Monitor Report — 2026-12-02

**STALL — ABORT (both triggers active)**

> STALLED: data-mirror last push 2026-08-16T11:26:01Z — 2592h stale (108 days), threshold 6h.
> STALLED: klaus systemd status = `failed/unknown`, required `active`.

## Abort Conditions

| Check | Value | Threshold | Status |
|---|---|---|---|
| Snapshot age | 2592h (108 days) | 6h | **FAIL** |
| systemd status | failed/unknown | active | **FAIL** |

No new data has arrived since 2026-08-16. The VPS service has been dead since at least 2026-07-23 (day 1 of systemd-failed chain). No calibration analysis is possible.

## Continuity from Prior Reports

Last committed calib state (2026-08-24): all metrics null (stall carried).
Last confirmed metrics (2026-07-26): brier7=0.055, disp_ratio=0.781.

**The dispersion ratio (0.781) was already below the 1.10 alert threshold at last measurement.** That alert has been active and unresolved for 129+ days. The edge variable is not compressing — it was already compressed at last reading and the system has not been live to generate new data.

## Sections 1–5: Skipped (no new data)

No pricer_eval_s50, band_struct_lite, or shadow files for any date in the past 108 days. All five pipeline sections require resolved market data that does not exist.

## ALERTS (pre-registered)

| # | Alert | Status |
|---|---|---|
| S1 | 7d Brier > 0.15 | Cannot evaluate — no settled data |
| S2 | ECE > 0.05 | Cannot evaluate — no settled data |
| S3 | rank-rho < +0.15 | Cannot evaluate — no settled data |
| S4 | Dispersion ratio 7d median < 1.10 | **ACTIVE** (last confirmed: 0.781, day 23+ of S4) |

**S4 remains the operative finding.** The system has been offline for 108 days since S4 first fired. Edge compression cannot be evaluated with new data until the VPS is restored and data-mirror resumes pushing.

## Recommendation

No recommendation on calibration parameters is possible without data. The only actionable item is VPS restoration. Once data-mirror resumes, the first priority is confirming whether disp_ratio has recovered past 1.10 before resuming live trading.

---
*Report-only. No code or config edits made.*
