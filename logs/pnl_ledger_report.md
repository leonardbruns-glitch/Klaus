# Klaus PnL Ledger — 2026-12-11 23:37 UTC

**STALL ABORT (run #9)** — data-mirror stale 117d (snapshot_ts: 2026-08-16T11:26:01Z); `klaus systemd: failed` (service intentionally shut down 2026-07-24). No live data to attribute. No trading since 2026-07-19.

| Abort condition | Value | Threshold |
|---|---|---|
| SNAPSHOT age | 117 days | > 6h → ABORT |
| systemd status | `failed` | must be `active` → ABORT |
| Consecutive stall runs | 9 | — |
| Service down since | 2026-07-24 | — |
| Last known capital | $88.750373 | as of 2026-08-16 |

No sections 1–5 generated. This scheduled task continues to fire against an intentionally shut-down service.
