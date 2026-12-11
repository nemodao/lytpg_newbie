# Newbie Task – data model

Source: https://nemodao.github.io/lytpg_newbie/ (tab 2). Generated 2026-12-11.
Datetime columns are UTC. Column comments in the DDL are in Chinese (same as the existing tables).

2 new tables. 3 existing tables are read only: the BO event table `bo_customer_event` (event source, section 2.3), the identity block table `newcomer_identity_block` (duplicate-check source, section 2.4) and the CRM client table `crm_customer_base` (client group, deleted, ID number, email, mobile phone). The end of the tab suggests indexes.

| # | Table | Used for | One row is |
|---|---|---|---|
| 1 | `point_task_newbie` | Configuration (edited by admin) | The Newbie Task of 1 program |
| 2 | `point_task_newbie_log` | Processing result of each event | 1 client × 1 task × 1 event |

### 2.1 `point_task_newbie`: configuration

- Each row = the Newbie task of 1 program, covering all 5 tasks (Signup, First demo trade, KYC, First deposit, First real trade).
- Relation: program → task bundle → task (like other tasks).
- Each program has at most 1 `enabled = 1` row (like Trading).

| Column | Type, default | Meaning |
|---|---|---|
| `id` | bigint, PK | Task ID |
| `program_id` | bigint | Program containing the task (`point_program.id`).<br>A client belongs to the program when `crm_customer_base.group_code` exists in `promo_client_group` with `promo_table` = 'point_program', `promo_config_id` = `program_id`, `enabled` = 1. |
| `task_bundle_id` | bigint | Bundle containing the task (`point_task_bundle.id`).<br>A `client_promotion_blacklist` row with `point_task_bundle_id` = this bundle blocks the task. |
| `task_name` | varchar(128) | Internal name, visible to admin only |
| `task_description` | varchar(512) | Internal description, visible to admin only |
| `enabled` | tinyint, 0 | Master switch.<br>`enabled` = 1: engine processes the task.<br>`enabled` = 0: engine does not process the task and writes no log. |
| `enabled_time` | datetime, NULL | Last time `enabled` changed from 0 to 1 (UTC).<br>Written by: admin API, on every change and on create with `enabled` = 1. Not entered by admin.<br>Constraint: `enabled` = 1 requires a value (`chk_enabled_time`).<br>Engine: only counts events with time ≥ `enabled_time` → events during a `enabled` = 0 period get no retroactive credit. |
| `tz_minutes` | int, 420 | Task timezone (420 = GMT+7).<br>Used for: admin entering / viewing times; computing the coin expiry date. |
| `period_from` | datetime, required | Program start (UTC), inclusive.<br>Events before this point are not counted. |
| `period_to` | datetime, required | Program end (UTC), exclusive. Must be > `period_from`.<br>Events from this point onward are not counted. |
| `signup_enabled` | tinyint, 0 | Switch for the Signup task.<br>= 0: signup event logs `EVENT_DISABLED`, no credit.<br>Turned back to 1: no retroactive credit. |
| `signup_point` | bigint, 3000 | Coin credited on completing Signup. Integer ≥ 1 (admin API rejects 0; to turn the event off, use its own switch).<br>Edits: apply only to events processed after the edit. |
| `kyc_enabled` | tinyint, 0 | Switch for the KYC approved task.<br>= 0: kyc event logs `EVENT_DISABLED`, no credit.<br>Turned back to 1: no retroactive credit. |
| `kyc_point` | bigint, 3000 | Coin credited on KYC approval. Integer ≥ 1 (admin API rejects 0; to turn the event off, use its own switch).<br>Edits: apply only to events processed after the edit. |
| `ftd_enabled` | tinyint, 0 | Switch for the First deposit task.<br>= 0: ftd event logs `EVENT_DISABLED`, no credit.<br>Turned back to 1: no retroactive credit. |
| `ftd_point` | bigint, 4000 | Coin credited on first deposit. Integer ≥ 1 (admin API rejects 0; to turn the event off, use its own switch).<br>Edits: apply only to events processed after the edit. |
| `first_trade_demo_enabled` | tinyint, 0 | Switch for the First demo trade task.<br>= 0: first_trade_demo event logs `EVENT_DISABLED`, no credit.<br>Turned back to 1: no retroactive credit. |
| `first_trade_demo_point` | bigint, 0 | Coin credited when the client opens the first demo position. Integer ≥ 1, the admin must type it (admin API rejects 0; default 0 only lets the column be added to a table that already has rows).<br>Edits: apply only to events processed after the edit. |
| `first_trade_real_enabled` | tinyint, 0 | Switch for the First real trade task.<br>= 0: first_trade_real event logs `EVENT_DISABLED`, no credit.<br>Turned back to 1: no retroactive credit. |
| `first_trade_real_point` | bigint, 0 | Coin credited when the client opens the first real position. Integer ≥ 1, the admin must type it (admin API rejects 0; default 0 only lets the column be added to a table that already has rows).<br>Edits: apply only to events processed after the edit. |
| `point_expiration_window` | int, 180 | Coin expiry in days (N).<br>`point_lot.point_expiration_time` = 23:59:59 (`tz_minutes` time) of (credit date + N), like Trading. |
| `create_date` | datetime | Config creation time |
| `create_user` | varchar(64) | Created by |
| `update_date` | datetime | Last edit time |
| `update_user` | varchar(64) | Last edited by |

DDL point_task_newbie

```sql
CREATE TABLE `point_task_newbie` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `program_id` bigint unsigned NOT NULL COMMENT '积分计划ID (point_program.id)',
  `task_bundle_id` bigint unsigned NOT NULL COMMENT '任务包ID (point_task_bundle.id)',
  `task_name` varchar(128) NOT NULL COMMENT '内部任务名称',
  `task_description` varchar(512) DEFAULT NULL COMMENT '内部任务描述',
  `enabled` tinyint NOT NULL DEFAULT '0' COMMENT '总开关：1-启用，0-禁用（新建默认禁用）。禁用时引擎不处理该任务',
  `enabled_time` datetime DEFAULT NULL COMMENT '最近一次开启总开关的时间(UTC)，由后台接口在每次开启时写入；引擎只计算此时间之后发生的事件',
  `tz_minutes` int NOT NULL DEFAULT '420' COMMENT '活动时区(UTC偏移分钟)，后台录入与展示用，如420=GMT+7',
  `period_from` datetime NOT NULL COMMENT '活动开始时间(UTC，包含)',
  `period_to` datetime NOT NULL COMMENT '活动结束时间(UTC，不包含)，必须大于 period_from',
  `signup_enabled` tinyint NOT NULL DEFAULT '0' COMMENT '注册任务开关（默认关）',
  `signup_point` bigint NOT NULL DEFAULT '3000' COMMENT '注册任务奖励积分',
  `kyc_enabled` tinyint NOT NULL DEFAULT '0' COMMENT 'KYC任务开关（默认关）',
  `kyc_point` bigint NOT NULL DEFAULT '3000' COMMENT 'KYC任务奖励积分',
  `ftd_enabled` tinyint NOT NULL DEFAULT '0' COMMENT '首次入金任务开关（默认关）',
  `ftd_point` bigint NOT NULL DEFAULT '4000' COMMENT '首次入金任务奖励积分',
  `first_trade_demo_enabled` tinyint NOT NULL DEFAULT '0' COMMENT '模拟账户首次交易任务开关（默认关）',
  `first_trade_demo_point` bigint NOT NULL DEFAULT '0' COMMENT '模拟账户首次交易奖励积分（后台必填，≥1）',
  `first_trade_real_enabled` tinyint NOT NULL DEFAULT '0' COMMENT '真实账户首次交易任务开关（默认关）',
  `first_trade_real_point` bigint NOT NULL DEFAULT '0' COMMENT '真实账户首次交易奖励积分（后台必填，≥1）',
  `point_expiration_window` int NOT NULL DEFAULT '180' COMMENT '积分有效期(天)',
  `terms_file_code` varchar(255) DEFAULT NULL COMMENT '活动条款 T&C PDF 的文件编码（/crm/file/upload 返回的 fileCode，不存 URL）；为空=无条款文件',
  `create_date` datetime DEFAULT CURRENT_TIMESTAMP,
  `create_user` varchar(64) DEFAULT NULL,
  `update_date` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  `update_user` varchar(64) DEFAULT NULL,
  PRIMARY KEY (`id`),
  KEY `idx_program_enabled` (`program_id`,`enabled`),
  KEY `idx_period` (`period_from`,`period_to`),
  CONSTRAINT `chk_enabled_time` CHECK (`enabled` = 0 OR `enabled_time` IS NOT NULL)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='新手任务配置（注册/模拟首单/KYC/首次入金/真实首单 合并为一条）';
```

### 2.2 `point_task_newbie_log`: result of each event

- One row = 1 client × 1 task × 1 event. Tells: coin credited or not / why not credited.
- Prevents double credit within 1 task: UNIQUE `(client_id, task_id, event_type)`.
- No double credit across tasks: the engine checks whether `(client_id, event_type)` already has `status` = 1 in another task.
- Events with a time outside [`period_from`, `period_to`): no log row is created.
- There is no config edit history table. Each log row stores the config at processing time: `point_config`, `point_expiration_window`.

| Column | Type | Meaning |
|---|---|---|
| `id` | bigint, PK | Log row ID. The coin lot points back to this row |
| `program_id` | bigint | Task's program at processing time (copied from config) |
| `task_bundle_id` | bigint | Task's bundle at processing time (copied from config) |
| `task_id` | bigint | Newbie task that processed the event (`point_task_newbie.id`) |
| `client_id` | bigint | Client (`crm_customer_base.client_id`) |
| `event_type` | varchar(16) | `signup` / `first_trade_demo` / `kyc` / `ftd` / `first_trade_real`, lowercase (longest value 16 characters, fits the column) |
| `event_time` | datetime(3) | When the event happened (UTC).<br>Taken from `bo_customer_event.event_time` (epoch milliseconds, converted to datetime(3) UTC).<br>Used to check whether the event falls in [`period_from`, `period_to`). |
| `status` | tinyint | 1 = coin credited<br>0 = not credited (see `reason_code`) |
| `reason_code` | varchar(32) | Why not credited (code table below).<br>Empty when credited normally. |
| `point_config` | bigint | Coin configured for this event at processing time.<br>Locked: later config edits do not change it. |
| `point_earned` | bigint | Coin actually credited to the wallet (0 if not credited) |
| `point_expiration_window` | int | Coin expiry days per config at processing time, locked |
| `point_expiration_time` | datetime | Time the coin lot expires (UTC); NULL if not credited |
| `issue_time` | datetime | Start time of the run that credited the coin (UTC); NULL if not credited |
| `lot_id` | bigint | Coin lot in `point_lot` created for this row (at most 1 lot).<br>NULL if not credited. |
| `duplicate_client_id` | bigint unsigned | The closed account that used this mobile phone / email (signup, first_trade_demo events) or ID number (kyc / ftd / first_trade_real events) = `newcomer_identity_block.client_id` of the matching block row.<br>Set whenever the engine finds a duplicate, even when `reason_code` is another code (`EVENT_DISABLED`, `CLIENT_BLACKLISTED`).<br>NULL when there is no duplicate, or when the block row has no `client_id` (that column is for tracing only and allows NULL). |
| `create_date` | datetime | Time the engine processed the event and created the row |
| `update_date` | datetime | When the row was last changed (e.g. when `lot_id` is set) |

#### reason_code table

| Code | status | When |
|---|---|---|
| (empty) | 1 | Normal coin credit |
| `CLIENT_BLACKLISTED` | 0 | At processing time, the client has a `client_promotion_blacklist` row with `enabled` = 1 blocking the task's program or bundle.<br>Unblocked later: no retroactive credit (like Trading). |
| `EVENT_DISABLED` | 0 | At processing time, the event's own switch (`signup_enabled` / `first_trade_demo_enabled` / `kyc_enabled` / `ftd_enabled` / `first_trade_real_enabled`) = 0.<br>Turned back to 1: no retroactive credit. |
| `DUPLICATE_MOBILE_PHONE` | 0 | Signup and first_trade_demo events only. `mobile_phone_prefix` + `mobile_phone` (digits only) is in `newcomer_identity_block` (`unique_type` = 0, `enabled` = 1). Checked before the email. |
| `DUPLICATE_EMAIL` | 0 | Signup and first_trade_demo events only, mobile phone not a duplicate. `email` (trimmed, lower case) is in `newcomer_identity_block` (`unique_type` = 1, `enabled` = 1). |
| `DUPLICATE_ID` | 0 | kyc / ftd / first_trade_real events only. `id_number` (trimmed, upper case) is in `newcomer_identity_block` (`unique_type` = 2, `enabled` = 1). `id_type` is not compared. |

#### Example

**Task configuration:**

| Column (point_task_newbie) | Value |
|---|---|
| `id` | 5 |
| `program_id` | 2 |
| `signup_point` | 3000 |
| `kyc_point` | 3000 |
| `ftd_point` | 4000 |
| `first_trade_demo_point` | 1000 |
| `first_trade_real_point` | 5000 |
| `point_expiration_window` | 180 |

**Sequence of events:**

1. Client 7200011 signs up, opens the first demo position, gets KYC approved, makes the first deposit, then opens the first real position → 5 rows with `status` = 1.
2. Client 7200011 closes the account (after go-live on PRD). The account-closure project writes 7200011's mobile phone, email and ID number into `newcomer_identity_block`. Later they re-register as client 7200012 with a new mobile phone and the same email → Signup: `DUPLICATE_EMAIL`, not credited.
3. Client 7200013 registers with a new email and phone → 3000 Signup coin credited.
4. Client 7200013 gets KYC approved with the same `id_number` as 7200011 → KYC: `DUPLICATE_ID`, not credited. The Signup coin already credited to 7200013 is kept (no clawback).
5. Client 7200012 opens the first demo position → First demo trade checks the mobile phone / email like Signup: the email is still a duplicate → `DUPLICATE_EMAIL`, not credited.
6. Client 7200013 opens the first real position → First real trade checks the ID number like KYC: still a duplicate → `DUPLICATE_ID`, no Newbie credit. This trade still earns Trading Task coin per lot as usual.

**Result in `point_task_newbie_log`:**

| client_id | event_type | status | reason_code | point_config | point_earned | duplicate_client_id |
|---|---|---|---|---|---|---|
| 7200011 | signup | 1 |  | 3000 | 3000 |  |
| 7200011 | first_trade_demo | 1 |  | 1000 | 1000 |  |
| 7200011 | kyc | 1 |  | 3000 | 3000 |  |
| 7200011 | ftd | 1 |  | 4000 | 4000 |  |
| 7200011 | first_trade_real | 1 |  | 5000 | 5000 |  |
| 7200012 | signup | 0 | DUPLICATE_EMAIL | 3000 | 0 | 7200011 |
| 7200013 | signup | 1 |  | 3000 | 3000 |  |
| 7200013 | kyc | 0 | DUPLICATE_ID | 3000 | 0 | 7200011 |
| 7200012 | first_trade_demo | 0 | DUPLICATE_EMAIL | 1000 | 0 | 7200011 |
| 7200013 | first_trade_real | 0 | DUPLICATE_ID | 5000 | 0 | 7200011 |

DDL point_task_newbie_log

```sql
CREATE TABLE `point_task_newbie_log` (
  `id` bigint unsigned NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `program_id` bigint unsigned NOT NULL COMMENT '积分计划ID',
  `task_bundle_id` bigint unsigned NOT NULL COMMENT '任务包ID',
  `task_id` bigint unsigned NOT NULL COMMENT '新手任务ID (point_task_newbie.id)',
  `client_id` bigint unsigned NOT NULL COMMENT '客户ID',
  `event_type` varchar(16) NOT NULL COMMENT '事件：signup / first_trade_demo / kyc / ftd / first_trade_real（小写）',
  `event_time` datetime(3) NOT NULL COMMENT '事件发生时间(UTC)：bo_customer_event.event_time（1 注册 / 2 模拟首单 / 20 开户=KYC审核通过 / 30 首次入金 / 40 真实首单）',
  `status` tinyint NOT NULL COMMENT '1-已发放，0-未发放（见 reason_code）',
  `reason_code` varchar(32) DEFAULT NULL COMMENT '未发放原因',
  `point_config` bigint NOT NULL DEFAULT '0' COMMENT '处理时配置的奖励积分（锁定）',
  `point_earned` bigint NOT NULL DEFAULT '0' COMMENT '实际发放积分（未发放为0）',
  `point_expiration_window` int NOT NULL DEFAULT '0' COMMENT '处理时配置的有效期天数（锁定）',
  `point_expiration_time` datetime DEFAULT NULL COMMENT '积分批次过期时间(UTC)，未发放为NULL',
  `issue_time` datetime DEFAULT NULL COMMENT '发放时间(UTC)',
  `lot_id` bigint DEFAULT NULL COMMENT 'point_lot.id（每条日志最多一个批次）',
  `duplicate_client_id` bigint unsigned DEFAULT NULL COMMENT '重复时先注册的客户ID（注册/模拟首单：邮箱/手机号重复；KYC/首次入金/真实首单：证件号重复）',
  `create_date` datetime DEFAULT CURRENT_TIMESTAMP,
  `update_date` datetime DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_client_task_event` (`client_id`,`task_id`,`event_type`),
  KEY `idx_client_event_status` (`client_id`,`event_type`,`status`),
  KEY `idx_task_event_time` (`task_id`,`event_type`,`event_time`),
  KEY `idx_status_reason` (`status`,`reason_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci COMMENT='新手任务事件处理日志（每客户每任务每事件一条）';
```

### 2.3 `bo_customer_event`: event source (BO table, read only)

- Existing BO table, in the same DB `mt5_crm` as `crm_customer_base` (also on PRD). BO writes rows with a job that runs every minute (`create_date` is always at second :06): usually less than 1 minute late, rarely up to about 4.5 hours late (UAT check 2026-12-11, all 5 events). Rows written more than 2 hours late are handled by the daily Job (Story 7). UNIQUE key (`client_id`, `event_type`) → at most 1 row per client per event type. Confirmed by Eva on 2026-11-26, including 20 OPEN_ACCOUNT = when KYC is approved, for both HSB and MiTrade clients.
- `event_time`: epoch milliseconds, UTC. `event_time` ≤ 0 = treated as no event.
- Newbie uses only 5 event types; every other type is ignored (including 10 KYC_SUBMIT: only the submission, not yet approved).
- The first demo / real trade is read only from this table, with no fallback to `crm_customer_base.first_demo_trade_time` / `first_real_trade_time`: UAT check 2026-12-11, since 2026 the event table matches CRM 100% (202 / 202 demo trades, 151 / 151 real trades) and is even more complete than CRM.

| event_type | Name in enum CustomerEvent | Newbie |
|---|---|---|
| 1 | REGISTER | signup |
| 2 | FIRST_DEMO_DEAL | first_trade_demo (when the first demo position is opened) |
| 20 | OPEN_ACCOUNT | kyc (when KYC is approved) |
| 30 | FIRST_DEPOSIT | ftd |
| 40 | FIRST_DEAL | first_trade_real (when the first real position is opened) |
| 10, 50, 51, 60, 61 | KYC_SUBMIT, FIRST_WITHDRAWAL, WITHDRAWAL_GT3000, STOPOUT_DEAL, LAST_STOPOUT_DEAL | Not used |

DDL bo_customer_event (existing)

```sql
-- BO table (already exists, read only): same DB mt5_crm as crm_customer_base
CREATE TABLE `bo_customer_event` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `client_id` bigint NOT NULL DEFAULT '0',
  `event_type` int NOT NULL DEFAULT '0',
  `event_time` bigint NOT NULL DEFAULT '0',
  `create_date` datetime NOT NULL,
  PRIMARY KEY (`id`) USING BTREE,
  UNIQUE KEY `client_id` (`client_id`,`event_type`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb3 ROW_FORMAT=DYNAMIC COMMENT='BO用户事件表';
```

### 2.4 `newcomer_identity_block`: blocked identities (read only)

- Table of the account-closure project (that project creates and writes it; Newbie only reads). One row = 1 mobile phone, 1 email or 1 ID number of an account whose closure was approved.
- Written from the day the feature goes live on PRD; accounts closed before that are not loaded (Eva confirmed 2026-12-03, Nemo accepted).
- UNIQUE (`unique_type`, `unique_key`) → each lookup finds at most 1 row. Only rows with `enabled` = 1 block; ops turn a row off (`enabled` = 0) to unblock.

| Column | Type, default | Meaning |
|---|---|---|
| `id` | bigint, PK | Block row ID |
| `unique_type` | tinyint | 0 = mobile phone, 1 = email, 2 = ID number |
| `unique_key` | varchar(64) | Normalised value.<br>Mobile phone: prefix + number, digits only (e.g. `6281234567890`).<br>Email: leading / trailing spaces removed, lower case.<br>ID number: `id_number` with leading / trailing spaces removed, upper case, without the ID type. |
| `client_id` | bigint, NULL | The closed account that owned this value. For tracing only; the engine writes it into `point_task_newbie_log.duplicate_client_id`. |
| `enabled` | tinyint, 1 | 1 = blocking, 0 = turned off (not blocking) |
| `create_date` | datetime | When the block row was written |

DDL newcomer_identity_block (existing, UAT 2026-12-03)

```sql
CREATE TABLE `newcomer_identity_block` (
  `id` bigint NOT NULL AUTO_INCREMENT,
  `unique_type` tinyint NOT NULL COMMENT '0-phone 1-email 2-id',
  `unique_key` varchar(64) NOT NULL,
  `client_id` bigint DEFAULT NULL COMMENT '原客户ID，仅追溯用',
  `enabled` tinyint NOT NULL DEFAULT '1' COMMENT '是否启用：0-禁用 1-启用',
  `create_date` datetime NOT NULL DEFAULT CURRENT_TIMESTAMP,
  PRIMARY KEY (`id`),
  UNIQUE KEY `uk_type_key` (`unique_type`,`unique_key`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COLLATE=utf8mb4_0900_ai_ci;
```

### 2.5 Index suggestions (suggestion only)

The engine finds events by `event_type` + `event_time` (event table); these 2 columns have no index yet. The event table is small, so this index is optional. The duplicate checks look `newcomer_identity_block` up through its existing UNIQUE key; no extra index is needed. Without the index the logic is still correct, only slower on PRD. The backend decides whether to add it.

```sql
-- Suggestion only (backend to evaluate):
ALTER TABLE `bo_customer_event` ADD INDEX `idx_event_type_time` (`event_type`, `event_time`);
```

### 2.6 Existing tables used by the stories (already exist, no schema change)

| Table | Columns read / written | By |
|---|---|---|
| `crm_customer_base` (read) | `id`, `client_id`, `group_code`, `deleted`, `create_date`, `id_number`, `email`, `mobile_phone`, `mobile_phone_prefix` | Story 7 (client group, deleted, duplicate checks), Story 9 |
| `bo_customer_event` (read) | `client_id`, `event_type`, `event_time` | Story 7, Story 9 (section 2.3) |
| `newcomer_identity_block` (read) | `id`, `unique_type`, `unique_key`, `client_id`, `enabled` | Story 7 duplicate checks (section 2.4) |
| `point_program`, `point_task_bundle`, `promo_client_group` (read) | switches, client group of the program | Story 6, 7, 9 |
| `client_promotion_blacklist` (read) | `client_id`, `enabled`, `promo_table`, `promo_config_id`, `point_task_bundle_id` | Story 7, 9 |
| `point_lot`, `point_ledger` (insert) | every column is listed in the "Insert new row" boxes of Story 7 | Story 7 |
| `point_client_coin_snapshot` (upsert) | same SQL as `PointClientCoinSnapshotMapper.applyEarn` | Story 7 |

`crm_customer_base` has one row per `client_id` in practice, but the database does not enforce it: Story 7 and 9 always read the latest
live row (`MAX(id)` with `deleted = 0`). `email` and `mobile_phone` already have indexes on PRD.
