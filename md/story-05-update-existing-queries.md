# Story 5: Update Existing Queries · coin_first_earned + daily nudge T0 + recent activity

Part of the HSB Loyalty Newbie Task brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables) first.
Source: https://nemodao.github.io/lytpg_newbie/ (tab 3 Canvas). Generated 2026-11-27.

### Task 1

- `NotifyLedgerCursorMapper.listEarnRows`: add to the WHERE
- `AND NOT EXISTS (SELECT 1 FROM point_lot pl WHERE pl.id = l.lot_id AND pl.task_log_table = 'point_task_newbie_log')`
- → Newbie coin never triggers the message **coin_first_earned**

### Task 2

- `NotifyCoinFirstEarnedEvent`: replace `minEarnIdByClients` with a new query
- Per client: `MIN(l.id)` of `point_ledger l` with `l.type = 1 AND l.point_amount > 0` and the same NOT EXISTS as Task 1
- → the first coin NOT from Newbie triggers **coin_first_earned**
- Do not change `point_client_coin_snapshot.first_earn_ledger_id`

### Task 3

- `NotifyMetricsMapper.lifetimeClientIds` (used only by `NotifyDailyNudgeEvent`): change to
- Clients with at least one `point_ledger` row `type = 1 AND point_amount > 0` and the same NOT EXISTS as Task 1
- → a client with only Newbie coin still gets the daily nudge **T0 “first coin guidance”**

### Task 4

- `PointLedgerMapper.listRecentEarn` (app card “recent activity”, `/app/point/activity`): add to the WHERE the same NOT EXISTS as Task 1
- `AND NOT EXISTS (SELECT 1 FROM point_lot pl WHERE pl.id = g.lot_id AND pl.task_log_table = 'point_task_newbie_log')`
- → Newbie coin is never shown in the recent-activity card (only earned coin from the other tasks, as today)
