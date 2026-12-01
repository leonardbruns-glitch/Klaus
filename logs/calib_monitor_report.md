# Calib Monitor Report — 2026-12-01

**STALL — ABORT: snapshot 2026-08-16T11:26:01Z (>6h stale); systemd: failed/unknown (not active). No analysis performed.**

## Abort Reason

Two abort conditions both triggered:

1. **SNAPSHOT.md age**: timestamp `2026-08-16T11:26:01Z` is approximately 107 days old. Threshold is 6 hours.
2. **systemd status**: `system_status.txt` reads `failed / unknown` — the string `"klaus systemd: active"` is absent.

The VPS system appears to have been down since at least 2026-07-24 (last active timestamp per status file). Shadow data files for all 6 days checked are empty (0 rows). No pricer_eval, band_struct_lite, or today_pricer_full data available.

## Prior State (carried from last committed run)

Per the last commit on this branch (`799295d21 Calib monitor 2026-07-26`):
- brier7 = 0.0548 (within threshold)
- disp_ratio = 0.781 → **ALERT: below 1.10 (edge decaying)**
- System was already in STALL on day 23 at that point

## Status

No new analysis possible. Data pipeline is dark. VPS restart required before any calibration monitoring can resume.

No logs/calib_monitor_state.json written (would carry stale data).
