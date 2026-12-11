# Newbie Task – Change 1: Trade events (2026-12-11)

Source: https://nemodao.github.io/lytpg_newbie/ (tab 4). Generated 2026-12-11.
If the code of Stories 1–9 already exists, build only this list. In the story files every edit is marked inline as `★N` (the same number as below), right where the edit is.

## Change 1: Trade events · 2026-12-11

### What

- Newbie gets 2 more one-time events: **first demo trade** and **first real trade** (the moment the position is opened)
- Source: `bo_customer_event` type 2 FIRST_DEMO_DEAL and type 40 FIRST_DEAL, same table as the 3 existing events

## Change Story 1: Alter Table · point_task_newbie · point_task_newbie_log

### Task 1

- Table **“point_task_newbie”**: add 4 columns right after `ftd_point` + new table comment
- Existing rows get `0` for the 2 switches (event off) and `0` for the 2 coin amounts. The coin amount has no business default: the Admin API (Story 6) rejects `0`, so the admin must type it before saving the task
- Column descriptions: 01-data.md → 2.1 (new rows in green)

```sql
ALTER TABLE `point_task_newbie`
  ADD COLUMN `first_trade_demo_enabled` tinyint NOT NULL DEFAULT '0' COMMENT '模拟账户首次交易任务开关（默认关）' AFTER `ftd_point`,
  ADD COLUMN `first_trade_demo_point`   bigint  NOT NULL DEFAULT '0' COMMENT '模拟账户首次交易奖励积分（后台必填，≥1）' AFTER `first_trade_demo_enabled`,
  ADD COLUMN `first_trade_real_enabled` tinyint NOT NULL DEFAULT '0' COMMENT '真实账户首次交易任务开关（默认关）' AFTER `first_trade_demo_point`,
  ADD COLUMN `first_trade_real_point`   bigint  NOT NULL DEFAULT '0' COMMENT '真实账户首次交易奖励积分（后台必填，≥1）' AFTER `first_trade_real_enabled`,
  COMMENT = '新手任务配置（注册/模拟首单/KYC/首次入金/真实首单 合并为一条）';
```

### Task 2

- Table **“point_task_newbie_log”**: only the COMMENT of 3 columns changes. Keep each column type exactly as in your database: `event_type` stays `varchar(16)` (the longest new value, `first_trade_demo` / `first_trade_real`, has exactly 16 characters)
- Column descriptions: 01-data.md → 2.2

```sql
-- only the COMMENT changes; keep NOT NULL / DEFAULT / type as they are in your table
ALTER TABLE `point_task_newbie_log`
  MODIFY COLUMN `event_type` varchar(16) NOT NULL
    COMMENT '事件：signup / first_trade_demo / kyc / ftd / first_trade_real（小写）',
  MODIFY COLUMN `event_time` datetime(3) NOT NULL
    COMMENT '事件发生时间(UTC)：bo_customer_event.event_time（1 注册 / 2 模拟首单 / 20 开户=KYC审核通过 / 30 首次入金 / 40 真实首单）',
  MODIFY COLUMN `duplicate_client_id` bigint unsigned DEFAULT NULL
    COMMENT '重复时先注册的客户ID（注册/模拟首单：邮箱/手机号重复；KYC/首次入金/真实首单：证件号重复）';
```

### Note

- Run once on each environment (UAT, PRD), before deploying the code of Change Story 2
- No new index, no new table. `bo_customer_event` already has the event types 2 and 40 (01-data.md → 2.3)

## Change Story 2: Edit existing Stories · ★ list

| ★ | Story | Where | Change | File |
|---|---|---|---|---|
| ★1 | Story 6 · Task 1 (NB1) | Step 0 · Request | 2 new request fields: `firstTradeDemoEnabled`, `firstTradeRealEnabled` (int 0 / 1) | `story-06-admin-api.md` |
| ★2 | Story 6 · Task 1 (NB1) | Step 0 · Request | 2 new request fields: `firstTradeDemoPoint`, `firstTradeRealPoint` (long) | `story-06-admin-api.md` |
| ★3 | Story 6 · Task 1 (NB1) | Step 2 · note | Declare the 4 new fields as Long in the DTO, like the others: the 2 new switches (now "the 5 switches") and the 2 new coin amounts (part of "every number field") | `story-06-admin-api.md` |
| ★4 | Story 6 · Task 1 (NB1) | Step 2 · rules | Validate the 2 new switches: required, 0 or 1 (right after the 3 existing switches) | `story-06-admin-api.md` |
| ★5 | Story 6 · Task 1 (NB1) | Step 2 · rules | Validate the 2 new coin amounts: required, whole number, 1 … 2147483647 (right after the 3 existing coin amounts) | `story-06-admin-api.md` |
| ★6 | Story 6 · Task 1 (NB1) | Step 5 · Insert | Insert the 4 new columns | `story-06-admin-api.md` |
| ★7 | Story 6 · Task 1 (NB1) | Step 9.1 | "At least 1 event on" also counts the 2 new switches | `story-06-admin-api.md` |
| ★8 | Story 6 · Task 1 (NB1) | Step 9.2 | `ERROR_NEWBIE_NO_EVENT_ENABLED` only when all 5 switches = 0 | `story-06-admin-api.md` |
| ★9 | Story 6 · Task 1 (NB1) | Step 11 · UPDATE | Update the 4 new columns | `story-06-admin-api.md` |
| ★10 | Story 6 · Task 2 (NB2) | Step 3 · queryStep3b | Also read the 2 new switches | `story-06-admin-api.md` |
| ★11 | Story 6 · Task 2 (NB2) | Step 5.1 | "At least 1 event on" also counts the 2 new switches | `story-06-admin-api.md` |
| ★12 | Story 6 · Task 2 (NB2) | Step 5.2 | `ERROR_NEWBIE_NO_EVENT_ENABLED` only when all 5 switches = 0 | `story-06-admin-api.md` |
| ★13 | Story 6 · Task 3 (NB3) | Step 3 · response | Return the 4 new columns (camelCase) | `story-06-admin-api.md` |
| ★14 | Story 6 · Task 4 (NB4) | Step 0 · Request | `eventType` filter accepts the 2 new values | `story-06-admin-api.md` |
| ★15 | Story 6 · Task 4 (NB4) | Step 1 · rules | `ERROR_FIELD_INVALID_VALUE`: allowed list has 5 values | `story-06-admin-api.md` |
| ★16 | Story 6 · Task 5 (B1) | Step 1 · queryStep5 | Also read the 4 new columns | `story-06-admin-api.md` |
| ★17 | Story 6 · Task 5 (B1) | Step 2 · response | Return the 4 new fields in the newbie item of tasks[] | `story-06-admin-api.md` |
| ★18 | Story 7 | Step 3 · Query 1 | Also read the 4 new columns: switch + coin of the 2 new events | `story-07-scheduled-engine.md` |
| ★19 | Story 7 | Step 4 · goal | Outside this SQL: the id cursor on `bo_customer_event` and the endpoint `/init/newbieTask/replay` must also read event types 2 and 40 | `story-07-scheduled-engine.md` |
| ★20 | Story 7 | Step 4 · Query 2 · branch (d) | New branch `first_trade_demo`: event type 2, switch `first_trade_demo_enabled`, coin `first_trade_demo_point` | `story-07-scheduled-engine.md` |
| ★21 | Story 7 | Step 4 · Query 2 · branch (e) | New branch `first_trade_real`: event type 40, switch `first_trade_real_enabled`, coin `first_trade_real_point` | `story-07-scheduled-engine.md` |
| ★22 | Story 7 | Step 4 · Query 2 · dup_phone_block_id | Mobile phone check also runs for `first_trade_demo` | `story-07-scheduled-engine.md` |
| ★23 | Story 7 | Step 4 · Query 2 · dup_email_block_id | Email check also runs for `first_trade_demo` | `story-07-scheduled-engine.md` |
| ★24 | Story 7 | Step 4 · Query 2 · dup_id_block_id | ID number check also runs for `first_trade_real` | `story-07-scheduled-engine.md` |
| ★25 | Story 7 | Step 4 · Query 2 · dup_reason | DUPLICATE_MOBILE_PHONE / DUPLICATE_EMAIL also for `first_trade_demo`; DUPLICATE_ID also for `first_trade_real` | `story-07-scheduled-engine.md` |
| ★26 | Story 7 | Step 4 · Query 2 · duplicate_client_id | `first_trade_demo` takes the phone / email block row, like signup | `story-07-scheduled-engine.md` |
| ★27 | Story 9 · Task 1 (NB9) | Step 3 · queryStep3 | Also read the 4 new columns | `story-09-client-side-api.md` |
| ★28 | Story 9 · Task 1 (NB9) | Step 4 · queryStep4 · e | Read event types 2 and 40 too | `story-09-client-side-api.md` |
| ★29 | Story 9 · Task 1 (NB9) | Step 4 · queryStep4 · ev | 2 new rows `first_trade_demo` / `first_trade_real` (no fallback when the event is missing) | `story-09-client-side-api.md` |
| ★30 | Story 9 · Task 1 (NB9) | Step 4 · queryStep4 · status | Log with `reason_code` EVENT_DISABLED → hidden instead of `not_eligible`; applies to all 5 events (also signup / kyc / ftd) | `story-09-client-side-api.md` |
| ★31 | Story 9 · Task 1 (NB9) | Step 4 · queryStep4 · ORDER BY | Order of the 5 cards: signup, `first_trade_demo`, kyc, ftd, `first_trade_real` | `story-09-client-side-api.md` |
| ★32 | Story 9 · Task 1 (NB9) | Step 4 · closed lists | `eventType`: 2 new values `first_trade_demo`, `first_trade_real` (5 in total) | `story-09-client-side-api.md` |
| ★33 | Story 9 · Task 1 (NB9) | Step 5 · build | tasks[] order: signup, `first_trade_demo`, kyc, ftd, `first_trade_real` (also applies to Task 2) | `story-09-client-side-api.md` |
| ★34 | Story 9 · Task 1 (NB9) | Step 5 · response | New item `eventType` = `first_trade_demo`, 2nd in tasks[] | `story-09-client-side-api.md` |
| ★35 | Story 9 · Task 1 (NB9) | Step 5 · response | New item `eventType` = `first_trade_real`, last in tasks[] | `story-09-client-side-api.md` |
| ★36 | Story 9 · Task 2 (NB9G) | Step 3 · queryStep3 | Also read the 4 new columns | `story-09-client-side-api.md` |
| ★37 | Story 9 · Task 2 (NB9G) | Step 4 · queryStep4 | 2 new rows `first_trade_demo` / `first_trade_real` + ORDER BY the 5 cards (same order as Task 1) | `story-09-client-side-api.md` |
