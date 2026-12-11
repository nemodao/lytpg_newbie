# HSB Loyalty – Newbie Task: overview for the developer / AI

Source: https://nemodao.github.io/lytpg_newbie/ · Generated 2026-12-11.
Give the AI this file + `01-data.md` + the ONE story file you are working on.

**Change 1 (2026-12-11): 2 new events, first demo trade and first real trade.** If the code of Stories 1–9 already exists, build only
what `02-change-1-trade-events.md` lists (ALTER + the ★ edits). In the story files an edit is marked inline as `★N` at the place of the edit.

## 1. What the Newbie Task is
- A one-time reward pack for new clients of HSB Loyalty (the same backend serves HSB and MiTrade). It walks the client through
  **Signup → First demo trade → KYC approved → First deposit (FTD) → First real trade**. Each step gives a configured amount of coin.
- Coin goes into the SAME wallet as the Trading and Check-in tasks (tables `point_lot`, `point_ledger`, `point_client_coin_snapshot`)
  and is spent through the existing redemption (TADA). No separate reward system.
- Configuration lives at program → bundle → Newbie task (one row per task in `point_task_newbie`). An admin screen in Smart CRM edits it.
- Events come from the BO table `bo_customer_event` (1 REGISTER = signup, 2 FIRST_DEMO_DEAL = first demo trade, 20 OPEN_ACCOUNT = KYC approved,
  30 FIRST_DEPOSIT = FTD, 40 FIRST_DEAL = first real trade; a trade counts when the position is opened, no volume / holding-time condition).
  The client group, deleted flag, ID number, email and mobile phone come from `crm_customer_base`.
- Every processed event writes one row in `point_task_newbie_log` (credited or not, with the reason).

## 2. Stories (build in this order)
| Story | What | Name | File |
|---|---|---|---|
| Story 1 | Create Table | `point_task_newbie` | `story-01-create-table.md` |
| Story 2 | Create Table | `point_task_newbie_log` | `story-02-create-table.md` |
| Story 3 | Add Index (suggested) | `bo_customer_event` | `story-03-add-index-suggested.md` |
| Story 4 | Removed (2026-11-27) | `PointLedgerTypeEnum` | — (do not build) |
| Story 5 | Update Existing Queries | `coin_first_earned + daily nudge T0 + recent activity` | `story-05-update-existing-queries.md` |
| Story 6 | Admin API | `Newbie task config` | `story-06-admin-api.md` |
| Story 7 | Scheduled Engine | `newbieTaskCalculation` | `story-07-scheduled-engine.md` |
| Story 8 | Removed (2026-11-27) | `newbieTaskClawbackDeleted` | — (do not build) |
| Story 9 | Client-side API | `Newbie task page` | `story-09-client-side-api.md` |

Dependencies: Stories 1–2 (tables) before everything. Story 3 (indexes) is only a suggestion. Story 5 changes existing queries so Newbie coin
does not trigger existing messages. Story 6 (admin APIs) writes the config the engine reads. Story 7 (engine) writes the log, lots, ledger
and balance. Story 9 (app APIs) reads config + log + events. Stories 4 and 8 were removed: there is NO clawback anywhere.

## 3. How to read this brief
- **SQL is the specification. Copy it as written.** It was executed on MySQL 8 against the real schema and checked row by row.
  Do not rewrite it, merge conditions or "optimise" it: several rewrites that look harmless change the result
  (examples: using `UNIX_TIMESTAMP()` / `FROM_UNIXTIME()`; checking the email before the phone; dropping the
  "latest live CRM row" condition; adding `id_type` to the ID-number key).
- Every step has **Goal** (what it does) and often **Why** (the reason; keep the behaviour). Read the words, not only the SQL:
  transactions, locks, retries, schedules and alerts are written in the step text.
- Steps are numbered. A step with sub-steps `N.1 / N.2` is a branch: each sub-step starts with **IF**. "Next → step X" gives the flow.
  "Scope" notes say which steps run inside a loop or one transaction.
- Notation:
  - `{{now_utc}}`, `{{scan_from}}`, `{{client_id}}`… = variables set by an earlier step (the step that sets them says so).
  - `request.x` = field of the API request; `response.x` = field of the response.
  - `Query 1`, `queryStep4`… = result of the query of that step; later steps read its columns as `query2.status`, `queryStep3.task_id`…
  - "Insert new row" boxes list EVERY column of the insert with its value (`= Incremental unique ID` = auto increment).
  - "Copied from the existing code: X" = the same SQL as that existing mapper/method; reuse it.
- All datetimes in the DB are UTC. `tz_minutes` (e.g. 420 = GMT+7) is used only where the step says so (display, expiry day).

## 4. Key business rules (already decided)
- Each event (signup / first_trade_demo / kyc / ftd / first_trade_real) gives coin at most once per client, across all Newbie tasks and campaigns.
- The first real trade can ALSO earn Trading task coin per lot. This is intended: do not block one with the other.
- Duplicate checks (no coin, logged with a reason):
  - Source: `newcomer_identity_block` (written by the account-closure project when a closure is approved; `enabled` = 1 only).
    Accounts closed before go-live are not in it → not checked (accepted).
  - Signup and first demo trade: mobile phone (prefix + number, digits only) found → `DUPLICATE_MOBILE_PHONE`; else email found → `DUPLICATE_EMAIL`.
  - KYC / FTD / first real trade: ID number found (`id_number` only, `id_type` ignored, empty `id_type` still checked) → `DUPLICATE_ID`.
  - Same rules for every partner (HSB and MiTrade). There is no "re-registration after account closure" exception.
- Coin already credited is NEVER taken back (no clawback, no ledger type 7, no log status 2).
- A deleted client (`crm_customer_base.deleted = 1`) gets no coin; nothing is taken back when an account is deleted.
- Blacklist (`client_promotion_blacklist`) and a per-event switch off → no coin, logged with a reason.
- Coin validity: `point_expiration_window` days, ending 23:59:59 of that day in the task timezone.

## 5. Out of scope for the backend
- Admin screen (Smart CRM front-end) and app / webview screens: built by the front-end teams from the same APIs.
- Push / email notifications for Newbie coin.
