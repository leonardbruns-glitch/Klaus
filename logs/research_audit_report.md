# STALL x12 — 2026-12-14 10:23 UTC — VPS systemd: failed/unknown (day 143); data mirror 120d stale (2026-08-16T11:26:01Z). ABORT.

---

## Abort Conditions

| Condition | Value | Threshold | Result |
|---|---|---|---|
| SNAPSHOT age | 120 days (last: 2026-08-16T11:26:01Z) | < 6 hours | **ABORT** |
| VPS systemd | failed/unknown | active | **ABORT** |

Both abort conditions met. Full analysis (sections 1–7) not executed — no live data exists to analyze.

---

## State Carried from Specialist Reports (all within 36h, no new data)

| Metric | Last Confirmed Value | Source |
|---|---|---|
| Capital | $88.750373 (unchanged since 2026-08-16) | pnl_ledger 2026-12-13 |
| Trades since shutdown | 0 | pnl_ledger 2026-12-13 |
| Stall streak (gatekeeper) | 9 consecutive ABORT runs | gatekeeper 2026-12-14 |
| Stall streak (calib) | day 137 (S3 alert active) | calib_monitor 2026-12-09 |
| Dispersion ratio (last real) | 0.781 (threshold ≥ 1.10) | calib_monitor 2026-12-09 |
| G8 SNIPER_CROSSING | REJECTED (WR 0.9528 < BE 0.9651, n=127) | gatekeeper 2026-12-14 |
| All other gates (G1–G7) | n=0 COLLECTING (bot dead, ∞ ETA) | gatekeeper 2026-12-14 |
| Exec fills / NO-share / cash velocity | N/A — no fires | exec_audit 2026-12-14 |
| Last owner action | Directed shutdown 2026-07-24; daily+liveness timers disabled | EVOLVE commit ddbcecdd1 |

---

## PROPOSED ACTIONS (human review)

**No strategy changes possible or appropriate.** System is dead. No gate verdicts, no calibration moves, no experiments can execute.

**Single required action**: SSH to VPS → `sudo systemctl restart klaus` → confirm data-mirror timer pushing fresh snapshots. Until systemd shows `active` and a fresh SNAPSHOT arrives, every scheduled routine fires ABORT indefinitely.

**Secondary (once system is live)**:
1. Confirm dispersion ratio ≥ 1.10 on 7d resolved data before resuming band trading. Last confirmed 0.781 — the band edge's load-bearing assumption is unverified for 143 days.
2. Promote `stwa_isotonic_candidate.json` after Brier/ECE pass on fresh 7d window.
3. Decide whether to disable these timers (11+ consecutive ABORT runs with no owner action suggests the system may be permanently retired).

---

*Generated: 2026-12-14 10:23 UTC | Stall day 143 | Last real data: 2026-07-26 | Full analysis: SKIPPED (abort conditions met)*
