# Klaus Calibration Monitor Report — 2026-12-03

**STALLED: data-mirror last push 2026-08-16T11:26:01Z — 109 days stale. systemd: failed/unknown.**

---

## Abort Conditions Met (both)

| Check | Required | Actual | Result |
|---|---|---|---|
| SNAPSHOT.md age | < 6h | 109 days (2026-08-16T11:26:01Z) | **ABORT** |
| systemd status | `active` | `failed / unknown` | **ABORT** |

Pipeline sections 1–5 not executed. No new calibration data available.

---

## Carried Alert Status (from prior committed state 2026-12-02)

### S4 ACTIVE — DISPERSION EDGE DECAYING (pre-registered alert, 129+ days unresolved)

Last confirmed `disp_ratio7 = 0.781` on 2026-07-26 — **below the 1.10 alert threshold**.

The dispersion premium the band harvests is compressing. This alert has been unresolved since 2026-07-26 because the system went down on 2026-07-24 and has not recovered. The edge condition that justified band quoting (true sigma ~1.3°C < implied) cannot be re-validated without live data.

**This is not a hypothetical. The last measured ratio was 0.781, 29% below the minimum threshold. If the bot were alive and trading, it would be harvesting a compressed or absent dispersion premium.**

### Stall Streak

Day **101+** without live calib data. Prior stall reports: 2026-07-25, 2026-07-26, 2026-08-24, 2026-12-02 (and all days between).

---

## Pipeline Sections — All Blocked

1. **Settled Lane**: No pricer_eval_s50 rows fetched (data-mirror stale). Last computed brier7=0.055, ece7≈0 on 2026-07-25.
2. **Proxy Lane**: No today data. Blocked.
3. **Dispersion Gauge**: Cannot compute. Last confirmed ratio = **0.781** (S4 alert ACTIVE).
4. **Isotonic Staleness**: Cannot compare. Config unchanged in repo.
5. **State**: Stall increment written (see below).

---

## ALERTS (pre-registered, active)

- **[S2 STALL]** SNAPSHOT timestamp 109 days old — data feed dead.
- **[S3 STALL]** `systemd: failed/unknown` — VPS bot has been down since 2026-07-24T10:09 UTC.
- **[S4 DISPERSION ALERT]** `disp_ratio7 = 0.781` (last confirmed 2026-07-26) < threshold 1.10. Edge is decaying. **129+ days unresolved.**

---

## Recommendations (report-only)

1. VPS needs manual recovery — `systemctl start klaus` or reboot. Bot has been dead since 2026-07-24.
2. Once system is live, disp_ratio7 must be recomputed over at minimum 7 resolved market-days before band quoting should be re-enabled (BAND_LIVE is currently False — do not change until ratio > 1.10 is re-confirmed).
3. The guarded live-refit cron on the VPS cannot have run since the system went down. Isotonic candidate/deployed comparison is stale by default.
