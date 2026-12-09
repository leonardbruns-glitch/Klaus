# PnL Ledger — 2026-12-09 UTC

**STALL ABORT** (run #8 consecutive): `snapshot_ts=2026-08-16T11:26:01Z` (+115d stale, threshold 6h); `systemd=failed` (intentional shutdown 2026-07-24, undisturbed).

---

## Abort Detail

| Field | Value |
|---|---|
| Data mirror age | 115 days (last: 2026-08-16T11:26:01Z) |
| System status | `failed` / `unknown` — intentional shutdown per EVOLVE commit ddbcecdd1 (2026-07-26) |
| Service last active | 2026-07-24T10:09:19 UTC |
| Consecutive stall runs | 8 |
| Last known capital | $88.750373 (CLOB-exact as of 2026-08-16) |
| Open positions | 0 |

## Context

The 2026-07-26 EVOLVE commit documents the deliberate shutdown: certainty-taker class killed (WR 0.9528 < BE 0.9651 on n=127, pooled n=469); BAND_LIVE=False set 2026-07-06; daily/liveness timers disabled; loop set WEEKLY-ONLY. The system has had 0 fires and $0.00 realized PnL since 2026-07-24. This is not a crash — it is an authorized stop pending user action to restart or terminate.

No P&L explain, compounding scoreboard, rebate estimate, or kill-switch proximity can be computed without live data. No pipeline sections run.

## Action Required

The data mirror has not refreshed since 2026-08-16 (115 days). Either the VPS is offline or the `klaus_data_mirror.timer` systemd unit has never been restarted since the July shutdown. **User must SSH to VPS to assess state.**

Previous runs have flagged this every day since at least 2026-12-02 (run #1 in this stall sequence per prior_state). No pipeline will produce output until the service is restored and data-mirror refreshes within the last 6 hours.
