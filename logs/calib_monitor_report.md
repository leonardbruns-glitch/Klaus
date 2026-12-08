# Klaus Calibration & Dispersion Monitor — 2026-12-08

**STALLED: SNAPSHOT.md 113 days old (last: 2026-08-16T11:26:01Z). systemd: failed.**

---

## Abort Conditions

| Check | Required | Actual | Result |
|---|---|---|---|
| SNAPSHOT.md age | < 6h | 113 days (2026-08-16T11:26:01Z) | **ABORT** |
| systemd status | `active` | `failed / unknown` | **ABORT** |

Both abort conditions met. Pipeline sections 1–3 not executed (no live data).  
Section 4 (isotonic staleness) executed from repo checkout — does not require live data.

---

## Stall Context

System halted 2026-07-24 (owner directive; documented in EVOLVE weekly 2026-07-26).  
All shadow/<date>/ pricer_eval_s50 and band_struct_lite files missing for 2026-12-03 through 2026-12-08.  
Consecutive stall reports: **Day 136** (this report).

Prior stall dates on record: 2026-07-25, 2026-07-26, 2026-08-24, 2026-12-02 through 2026-12-07.

---

## Section 1 — Settled Lane (Brier / ECE / rank-rho)

**SKIPPED.** No resolved pricer rows available since system halt. Last confirmed metrics (2026-07-26):

| Metric | Last Measured | Alert Threshold | Status |
|---|---|---|---|
| brier7 | 0.055 | > 0.15 | Below threshold at halt |
| ECE7 | ~0.0 | > 0.05 | Below threshold at halt |
| rank-rho | positive | < +0.15 | Above threshold at halt |

Cannot confirm improvement or further decay.

---

## Section 2 — Proxy Lane (p_cal vs market mid divergence)

**SKIPPED.** No today shadow files (stwa_pricer_eval.jsonl absent from data-mirror).

---

## Section 3 — Dispersion Gauge (edge variable)

**SKIPPED.** No resolved pricer/band rows available.

**S4 ACTIVE — CARRIED FORWARD (pre-registered alert, 135 days unresolved):**

- Last confirmed `disp_ratio7 = 0.781` on 2026-07-26.
- Alert threshold: ratio < 1.10 → edge decaying.
- **0.781 is well below 1.10. The dispersion premium the band harvests was compressing as of last measurement. The edge is decaying.** This is not smoothed over.
- Cannot confirm recovery or further decay without system restart and new resolved data.

---

## Section 4 — Isotonic Staleness

Both files readable from repo checkout.

| Field | Deployed (`stwa_isotonic.json`) | Candidate (`stwa_isotonic_candidate.json`) |
|---|---|---|
| Refit date | 2026-06-06T22:27Z | 2026-07-23T09:30Z |
| n_hist | 76,617 | 76,617 |
| n_live incorporated | 0 | 3,392 |
| live_calendar_days | 0 | 8 |
| brier_live_oos_cal | None | 0.0638 |
| near_identity_maxdev | 0.568 | 0.513 |

**Grid-by-grid diff (|diff| > 0.01):**

| p_raw | Deployed p_cal | Candidate p_cal | Δ | Material? |
|---|---|---|---|---|
| 0.25 | 0.3557 | 0.3373 | −0.018 | No |
| 0.90 | 0.3801 | 0.3919 | +0.012 | No |
| **0.95** | **0.3822** | **0.4374** | **+0.055** | **YES (>0.05)** |
| **1.00** | **0.6316** | **0.8000** | **+0.168** | **YES (>0.05)** |

**Max absolute diff: 0.1684 (at p_raw=1.00). Two grid points exceed the 0.05 materiality threshold.**

Direction: candidate pushes p_cal meaningfully higher at the extreme top of the distribution (p_raw 0.95–1.00). This reflects 3,392 live-incorporated observations from the 8 days preceding the 2026-07-24 halt. Deployed map has been frozen since 2026-06-06 (no live records incorporated).

**Note:** The auto-promote cron runs on the VPS; it has not promoted the candidate because the system is down. When the system restarts, the candidate should be reviewed for promotion — it incorporates live data and materially raises calibrated p_cal at the high tail, which could increase band quoting aggressiveness on high-confidence buckets.

---

## Section 5 — State

```json
{
  "date": "2026-12-08",
  "brier7": null,
  "ece7": null,
  "rho7": null,
  "disp_ratio7": null,
  "alerts": [
    "STALL: SNAPSHOT 113 days old (2026-08-16T11:26:01Z), threshold 6h.",
    "STALL: systemd failed/unknown, required active.",
    "S4 ACTIVE (carried): disp_ratio last confirmed 0.781 on 2026-07-26 — below 1.10 threshold, 135+ days unresolved. Edge decaying.",
    "ISOTONIC NOTE: candidate refit 2026-07-23 incorporates 3392 live obs; max diff 0.168 at p_raw=1.0, +0.055 at p_raw=0.95 — material upward shift at high tail; pending promotion blocked by system-down.",
    "Stall streak: day 136 since 2026-07-24 shutdown."
  ]
}
```

---

## ALERTS

### [S4 ACTIVE] Dispersion ratio below 1.10 — 135 days unresolved

Pre-registered alert. Last confirmed value 0.781 on 2026-07-26 (threshold: < 1.10 = edge decaying).  
**The edge is decaying. This is not softened.**  
Resolution requires: system restart → new resolved band/pricer data → 7d rolling window refill.

### [ISOTONIC NOTE] Candidate materially differs from deployed at high tail

Not a pre-registered alert, but noted per instructions.  
Candidate (refit 2026-07-23, n_live=3392) moves p_cal +0.055 at p_raw=0.95 and +0.168 at p_raw=1.00 vs deployed.  
**Direction: upward shift at high tail.** Could increase quoting aggressiveness on highest-confidence buckets when live.  
**Action (not implemented here):** On system restart, run promotion check; consider promoting candidate if OOS Brier (0.0638) is acceptable.

---

*No code or config edited. Report-only per standing instructions.*
