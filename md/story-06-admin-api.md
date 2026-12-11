# Story 6: Admin API · Newbie task config

Part of the HSB Loyalty Newbie Task brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables) first.
Source: https://nemodao.github.io/lytpg_newbie/ (tab 3 Canvas). Generated 2026-12-11.

## Task 1 · Admin API: POST /admin/newbieTask/save (NB1)

### Step 0

**What this API does**
- Creates a Newbie task (no `request.id`) or edits one (`request.id` has a value). Screen: Smart CRM → Program Configuration → Task Bundles → Newbie task → tab Config
- A new task is always saved disabled. The admin turns it on with Task 2 (NB2), so the rule "1 enabled Newbie task per program" is always checked
- New values apply only to events the engine processes after the save. Coin already credited keeps its amount and expiry (locked in the log row)
- T&C: the admin uploads a PDF in the form (CRM upload API); only its file code is stored in `terms_file_code`, never a URL. The URL is built when the task is read (Task 3 / NB3, app API) from the config of the current environment
- Permission: `point:newbieTask:save`
- Transaction: isolation `READ COMMITTED` (same as check-in / trading code). Every read after the program lock is a locking read (`FOR UPDATE`), so it sees the latest committed data even if the whole method is one transaction

**Request (POST, JSON). Datetime = GMT+7 `yyyy-MM-dd HH:mm:ss`; DB stores UTC, backend converts (QC3)**

- 1- `request.id`: long, only when editing. Empty = create a new task
- 2- `request.updateDateTs`: long, required when editing = `response.updateDateTs` of Task 3 (NB3) that the admin opened
- 3- `request.taskBundleId`: long, required. Bundle of the task (the program comes from the bundle)
- 4- `request.taskName`: string, required
- 5- `request.taskDescription`: string, optional
- 6- `request.tzMinutes`: int, required. Task time zone, e.g. 420 = GMT+7 (used for the coin expiry day)
- 7- `request.periodFrom`, `request.periodTo`: datetime GMT+7, required. Campaign period [from, to)
- 8- `request.signupEnabled`, `request.kycEnabled`, `request.ftdEnabled`: int 0 / 1, required. Switch of each event
- **★1** 9- `request.firstTradeDemoEnabled`, `request.firstTradeRealEnabled`: int 0 / 1, required. Switch of the first demo trade / first real trade event
- 10- `request.signupPoint`, `request.kycPoint`, `request.ftdPoint`: long, required. Coin of each event
- **★2** 11- `request.firstTradeDemoPoint`, `request.firstTradeRealPoint`: long, required. Coin of the first demo trade / first real trade event
- 12- `request.pointExpirationWindow`: int, required. Coin validity in days
- 13- `request.termsFileCode`: string, optional. File code of the T&C PDF, returned by the CRM upload API `/crm/file/upload` (`result.fileCode`). Never a URL. Empty = no T&C file

Next → step 1

### Step 1

Goal: normalize the request (QC13): trim every string; empty `request.taskDescription` or `request.termsFileCode` → NULL; ignore `request.enabled` if sent

Next → step 2

### Step 2

Goal: validate each field

> **Important, before you code this step**
> Characters = Unicode code points, same as MySQL `varchar` (Java: `codePointCount`, not `String.length()`). 1 emoji = 1 character
> Whole numbers: declare every number field as `Long` in the DTO (also tzMinutes, pointExpirationWindow and **★3** the 5 switches), so a too-big value still reaches the range rule. `420.0` → `ERROR_FIELD_NOT_WHOLE_NUMBER`; the string `"420"` is accepted as 420
> Type errors are caught while reading the JSON, BEFORE every rule below, and only that 1 error is returned (the first bad field of the body): a decimal in a whole-number field → `ERROR_FIELD_NOT_WHOLE_NUMBER`; text in a number field, or an invalid datetime → `ERROR_FIELD_INVALID_FORMAT`
> Datetime: parse strictly (not lenient). `2027-02-30 00:00:00` or `2027-01-01 24:00:00` → `ERROR_FIELD_INVALID_FORMAT` (never roll over to another day)

**Check in this order. Stop at the first failed rule. A line with several fields: finish every check of the 1st field, then the 2nd field, then the 3rd**

- 1- `request.id`
  - when sent: ≥ 1 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1}`
- 2- `request.taskBundleId`
  - required → `ERROR_FIELD_REQUIRED`
- 3- `request.taskName`
  - required → `ERROR_FIELD_REQUIRED`
  - max 128 characters → `ERROR_FIELD_TOO_LONG` `{max: 128}`
- 4- `request.taskDescription`
  - max 512 characters → `ERROR_FIELD_TOO_LONG` `{max: 512}`
- 5- `request.tzMinutes`
  - required → `ERROR_FIELD_REQUIRED`
  - whole number → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - −720 … 840 → `ERROR_FIELD_OUT_OF_RANGE` `{min: -720, max: 840}`
  - multiple of 15 → `ERROR_TZ_MINUTES_NOT_MULTIPLE_OF_15`
- 6- `request.periodFrom`, `request.periodTo`
  - required → `ERROR_FIELD_REQUIRED`
  - format `yyyy-MM-dd HH:mm:ss` → `ERROR_FIELD_INVALID_FORMAT`
- 7- `request.periodTo`
  - after `request.periodFrom` → `ERROR_PARTICIPATE_PERIOD_INVALID`
- 8- `request.signupEnabled`, `request.kycEnabled`, `request.ftdEnabled`
  - required → `ERROR_FIELD_REQUIRED`
  - 0 or 1 → `ERROR_FIELD_INVALID_VALUE` `{allowed: [0, 1]}`
- **★4** 9- `request.firstTradeDemoEnabled`, `request.firstTradeRealEnabled`
  - required → `ERROR_FIELD_REQUIRED`
  - 0 or 1 → `ERROR_FIELD_INVALID_VALUE` `{allowed: [0, 1]}`
- 10- `request.signupPoint`, `request.kycPoint`, `request.ftdPoint`
  - required (also when the event is off) → `ERROR_FIELD_REQUIRED`
  - whole number → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - 1 … 2147483647 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1, max: 2147483647}`
- **★5** 11- `request.firstTradeDemoPoint`, `request.firstTradeRealPoint`
  - required (also when the event is off) → `ERROR_FIELD_REQUIRED`
  - whole number → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - 1 … 2147483647 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1, max: 2147483647}`
- 12- `request.pointExpirationWindow`
  - required → `ERROR_FIELD_REQUIRED`
  - whole number → `ERROR_FIELD_NOT_WHOLE_NUMBER`
  - 1 … 7300 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1, max: 7300}`
- 13- `request.termsFileCode`
  - when sent: max 255 characters → `ERROR_FIELD_TOO_LONG` `{max: 255}`
  - when sent: not a URL (contains no `://`) → `ERROR_FIELD_INVALID_FORMAT`
- 14- `request.updateDateTs`
  - required when `request.id` has a value → `ERROR_FIELD_REQUIRED`

Next → step 2.1, step 2.2

#### Step 2.1

IF all rules pass

→ go to step 3

Next → step 3

#### Step 2.2

IF a rule fails

→ return `ERROR_INVALID_FIELDS` with this 1 error in `result.errors` (`[{field, code, params}]`)

*(this path ends here)*

### Step 3

Goal: decide create or edit

Next → step 3.1, step 3.2

#### Step 3.1

IF `request.id` is empty (create)

→ go to step 4

Next → step 4

#### Step 3.2

IF `request.id` has a value (edit)

→ go to step 6

Next → step 6

### Step 4

Goal: queryStep4 = the bundle chosen by the admin

```sql
-- queryStep4: the bundle chosen by the admin
SELECT program_id
FROM point_task_bundle
WHERE id = request.taskBundleId
```

Next → step 4.1, step 4.2

#### Step 4.1

IF queryStep4 returns 1 row

→ go to step 5

Next → step 5

#### Step 4.2

IF queryStep4 returns 0 rows

→ return `ERROR_BUNDLE_NOT_EXIST` `{bundleId: request.taskBundleId}`

*(this path ends here)*

### Step 5

Goal: open the transaction, lock the program row, insert the task (disabled), COMMIT

Return `response.id` = new task id, `response.enabled` = 0

```sql
-- queryStep5: lock the program row (QC11). First statement of the transaction
SELECT id, update_date
FROM point_program
WHERE id = queryStep4.program_id
FOR UPDATE
```

**Insert new row (using data from request + queryStep4)**

```text
1- id = Incremental unique ID
2- program_id = queryStep4.program_id
3- task_bundle_id = request.taskBundleId
4- task_name = request.taskName
5- task_description = request.taskDescription -- NULL when empty
6- enabled = 0 -- a new task is always off; enable it with Task 2 (NB2)
7- enabled_time = NULL -- written by Task 2 (NB2) when enabled
8- tz_minutes = request.tzMinutes
9- period_from = request.periodFrom -- GMT+7 → UTC
10- period_to = request.periodTo -- GMT+7 → UTC
11- signup_enabled = request.signupEnabled
12- signup_point = request.signupPoint
13- kyc_enabled = request.kycEnabled
14- kyc_point = request.kycPoint
15- ftd_enabled = request.ftdEnabled
16- ftd_point = request.ftdPoint
17- first_trade_demo_enabled = request.firstTradeDemoEnabled  // ★6
18- first_trade_demo_point = request.firstTradeDemoPoint  // ★6
19- first_trade_real_enabled = request.firstTradeRealEnabled  // ★6
20- first_trade_real_point = request.firstTradeRealPoint  // ★6
21- point_expiration_window = request.pointExpirationWindow
22- terms_file_code = request.termsFileCode -- file code of the T&C PDF; NULL when empty = no T&C file
23- create_date = UTC_TIMESTAMP()
24- create_user = {{current_user}} -- CRM user of this request (QC4)
25- update_date = UTC_TIMESTAMP()
26- update_user = {{current_user}}
```

*(this path ends here)*

### Step 6

Goal: queryStep6 = the task being edited

```sql
-- queryStep6: the task being edited
SELECT *
FROM point_task_newbie
WHERE id = request.id
```

Next → step 6.1, step 6.2

#### Step 6.1

IF queryStep6 returns 1 row

→ go to step 7

Next → step 7

#### Step 6.2

IF queryStep6 returns 0 rows

→ return `ERROR_NEWBIE_TASK_NOT_EXIST` `{taskId: request.id}`

*(this path ends here)*

### Step 7

Goal: check the bundle is not changed

Why: the log rows, lots and ledger rows of the task already carry its program and bundle

Next → step 7.1, step 7.2

#### Step 7.1

IF `request.taskBundleId` = `queryStep6.task_bundle_id`

→ go to step 8

Next → step 8

#### Step 7.2

IF `request.taskBundleId` ≠ `queryStep6.task_bundle_id`

→ return `ERROR_INVALID_FIELDS`, error: field = `taskBundleId`, code = `ERROR_NEWBIE_TASK_BUNDLE_IMMUTABLE`

*(this path ends here)*

### Step 8

Goal: open the transaction (steps 8–11 run inside it), lock the program row, read the task again

Why: if 2 admins save the same task at the same time, the second one gets an error instead of overwriting

```sql
-- queryStep8a: lock the program row (QC11). First statement of the transaction
SELECT id, update_date
FROM point_program
WHERE id = queryStep6.program_id
FOR UPDATE

-- queryStep8b: read the task again after the lock (locking read → latest committed values)
SELECT update_user, update_date, tz_minutes, enabled
FROM point_task_newbie
WHERE id = request.id
FOR UPDATE
```

Next → step 8.1, step 8.2

#### Step 8.1

IF `request.updateDateTs` = `queryStep8b.update_date` (in milliseconds, UTC)

→ go to step 9

Next → step 9

#### Step 8.2

IF `request.updateDateTs` ≠ `queryStep8b.update_date`

→ ROLLBACK, return `ERROR_RECORD_CHANGED` `{user: queryStep8b.update_user, time: queryStep8b.update_date (GMT+7)}`

*(this path ends here)*

### Step 9

Goal: check the task keeps at least 1 event on while it is enabled

Why: an enabled task with all events off logs EVENT_DISABLED for every new client; those clients never get coin from this task, even if an event is turned on later

Next → step 9.1, step 9.2

#### Step 9.1

IF `queryStep8b.enabled = 0`, or at least one of `request.signupEnabled`, `request.kycEnabled`, `request.ftdEnabled`**★7** , `request.firstTradeDemoEnabled`, `request.firstTradeRealEnabled` = 1

→ go to step 10

Next → step 10

#### Step 9.2

IF `queryStep8b.enabled = 1` and `request.signupEnabled` = `request.kycEnabled` = `request.ftdEnabled`**★8**  = `request.firstTradeDemoEnabled` = `request.firstTradeRealEnabled` = 0

→ ROLLBACK, return `ERROR_NEWBIE_NO_EVENT_ENABLED`

*(this path ends here)*

### Step 10

Goal: queryStep10 = does the task already have log rows

Why: once the task has data, the time zone cannot change (same rule as check-in and trading)

```sql
-- queryStep10: does the task already have log rows (any status, also EVENT_DISABLED)
-- uses index idx_task_event_time (task_id, event_type, event_time) of point_task_newbie_log
SELECT EXISTS (SELECT 1 FROM point_task_newbie_log WHERE task_id = request.id) AS has_data
```

Next → step 10.1, step 10.2

#### Step 10.1

IF `queryStep10.has_data = 0`, or `request.tzMinutes` = `queryStep8b.tz_minutes`

→ go to step 11

Next → step 11

#### Step 10.2

IF `queryStep10.has_data = 1` and `request.tzMinutes` ≠ `queryStep8b.tz_minutes`

→ ROLLBACK, return `ERROR_INVALID_FIELDS`, error: field = `tzMinutes`, code = `ERROR_TASK_FIELD_LOCKED`, params = `{field: tzMinutes}`

*(this path ends here)*

### Step 11

Goal: update the task, COMMIT

Return `response.id` = `request.id`

```sql
UPDATE point_task_newbie
SET
   task_name               = request.taskName,
   task_description        = request.taskDescription,        -- NULL when empty
   tz_minutes              = request.tzMinutes,
   period_from             = request.periodFrom,             -- GMT+7 → UTC
   period_to               = request.periodTo,               -- GMT+7 → UTC
   signup_enabled          = request.signupEnabled,
   signup_point            = request.signupPoint,
   kyc_enabled             = request.kycEnabled,
   kyc_point               = request.kycPoint,
   ftd_enabled             = request.ftdEnabled,
   ftd_point               = request.ftdPoint,
   first_trade_demo_enabled = request.firstTradeDemoEnabled,  -- ★9
   first_trade_demo_point   = request.firstTradeDemoPoint,  -- ★9
   first_trade_real_enabled = request.firstTradeRealEnabled,  -- ★9
   first_trade_real_point   = request.firstTradeRealPoint,  -- ★9
   point_expiration_window = request.pointExpirationWindow,
   terms_file_code         = request.termsFileCode,          -- NULL = the T&C file was removed
   update_date             = UTC_TIMESTAMP(),
   update_user             = {{current_user}}
WHERE
   id = request.id
-- NOT changed here: enabled, enabled_time (only Task 2 / NB2), program_id, task_bundle_id (step 7)
-- Write every column in SET, also NULL values (do not skip null fields), so the admin can clear task_description
```

*(this path ends here)*

## Task 2 · Admin API: POST /admin/newbieTask/enable (NB2)

### Step 0

**What this API does**
- Turns a Newbie task on or off. Screen: the switch on the Newbie task card of the bundle board
- Each program has at most 1 enabled Newbie task (blocked here, whatever the state of the bundle / program)
- A task with all events off cannot be enabled (and Task 1 / NB1 cannot turn them all off while the task is enabled)
- Turning on writes `enabled_time` = now. The engine counts only events at or after `enabled_time`: events that happened while the task was off are never credited
- Turning off: clients keep the coin already credited. The engine also stops crediting late events of this task (events before `period_to` not processed yet), so turn an old campaign off only after it has finished
- Permission: `point:newbieTask:enable`
- Transaction: isolation `READ COMMITTED` (same as check-in / trading code). Every read after the program lock is a locking read (`FOR UPDATE`), so it sees the latest committed data even if the whole method is one transaction
- Response: `response.enabled` = the state after the call

**Request (POST, JSON)**

- 1- `request.id`: long, required. The task
- 2- `request.enabled`: int, required. 1 = turn on, 0 = turn off

Next → step 1

### Step 1

Goal: validate the request: `request.id` required, ≥ 1 (`ERROR_FIELD_OUT_OF_RANGE` `{min: 1}`); `request.enabled` required, 0 or 1

Next → step 1.1, step 1.2

#### Step 1.1

IF valid

→ go to step 2

Next → step 2

#### Step 1.2

IF not valid

→ return `ERROR_INVALID_FIELDS` with this 1 error in `result.errors` (`[{field, code, params}]`)

*(this path ends here)*

### Step 2

Goal: queryStep2a = the task

```sql
-- queryStep2a: the task (before opening the transaction, only to find its program)
SELECT program_id
FROM point_task_newbie
WHERE id = request.id
```

Next → step 2.1, step 2.2

#### Step 2.1

IF queryStep2a returns 1 row

→ go to step 3

Next → step 3

#### Step 2.2

IF queryStep2a returns 0 rows

→ return `ERROR_NEWBIE_TASK_NOT_EXIST` `{taskId: request.id}`

*(this path ends here)*

> **Scope:** From here to the end:  ONE transaction

### Step 3

Goal: open the transaction, lock the program row, read the task again

Why: 2 admins turning on 2 tasks of the same program at the same time → only one passes step 6

```sql
-- queryStep3a: lock the program row (QC11). First statement of the transaction
SELECT id, update_date
FROM point_program
WHERE id = queryStep2a.program_id
FOR UPDATE

-- queryStep3b: read the task again after the lock (locking read → latest committed values)
SELECT enabled, signup_enabled, kyc_enabled, ftd_enabled,
       first_trade_demo_enabled, first_trade_real_enabled  -- ★10
FROM point_task_newbie
WHERE id = request.id
FOR UPDATE
```

Next → step 3.1, step 3.2

#### Step 3.1

IF `queryStep3b.enabled` ≠ `request.enabled`

→ go to step 4

Next → step 4

#### Step 3.2

IF `queryStep3b.enabled` = `request.enabled` (already in that state)

→ COMMIT, return `response.enabled` = `request.enabled`, nothing written (QC15). `enabled_time` is NOT changed

*(this path ends here)*

### Step 4

Goal: decide turn on or turn off

Next → step 4.1, step 4.2

#### Step 4.1

IF `request.enabled` = 1 (turn on)

→ go to step 5

Next → step 5

#### Step 4.2

IF `request.enabled` = 0 (turn off)

→ go to step 8

Next → step 8

### Step 5

Goal: check the task has at least 1 event on

Why: an enabled task with all events off logs EVENT_DISABLED for every new client; those clients never get coin from this task, even if an event is turned on later

Next → step 5.1, step 5.2

#### Step 5.1

IF at least one of `queryStep3b.signup_enabled`, `queryStep3b.kyc_enabled`, `queryStep3b.ftd_enabled`**★11** , `queryStep3b.first_trade_demo_enabled`, `queryStep3b.first_trade_real_enabled` = 1

→ go to step 6

Next → step 6

#### Step 5.2

IF all **★12** five = 0

→ ROLLBACK, return `ERROR_NEWBIE_NO_EVENT_ENABLED`

*(this path ends here)*

### Step 6

Goal: queryStep6 = another enabled Newbie task of the same program

```sql
-- queryStep6: another Newbie task of the same program that is enabled
-- the state of its bundle / program and its period are NOT considered
SELECT
   d.id                AS other_task_id,
   d.task_name         AS other_task_name,
   b.id                AS bundle_id,
   b.task_bundle_name  AS bundle_name,
   b.enabled           AS bundle_enabled
FROM point_task_newbie AS d
INNER JOIN point_task_bundle AS b ON b.id = d.task_bundle_id
WHERE
   d.program_id = queryStep2a.program_id
   AND d.id <> request.id
   AND d.enabled = 1
LIMIT 1
FOR UPDATE OF d -- locking read of the task rows only (not the bundle): sees a task another admin enabled just before
```

Next → step 6.1, step 6.2

#### Step 6.1

IF queryStep6 returns 0 rows

→ go to step 7

Next → step 7

#### Step 6.2

IF queryStep6 returns 1 row

→ ROLLBACK, return `ERROR_TASK_ALREADY_ENABLED`

`{taskType: newbie, otherTaskId, otherTaskName, bundleId, bundleName, bundleEnabled}` from queryStep6

*(this path ends here)*

### Step 7

Goal: turn the task on and write `enabled_time`, COMMIT

Return `response.enabled` = 1

```sql
UPDATE point_task_newbie
SET
   enabled      = 1,
   enabled_time = UTC_TIMESTAMP(),        -- the engine counts only events at or after this time
   update_date  = UTC_TIMESTAMP(),
   update_user  = {{current_user}}
WHERE
   id = request.id
```

*(this path ends here)*

### Step 8

Goal: turn the task off, COMMIT

Return `response.enabled` = 0

```sql
UPDATE point_task_newbie
SET
   enabled     = 0,                       -- enabled_time is NOT changed
   update_date = UTC_TIMESTAMP(),
   update_user = {{current_user}}
WHERE
   id = request.id
```

*(this path ends here)*

## Task 3 · Admin API: GET /admin/newbieTask/get (NB3)

### Step 0

**What this API does**
- Returns 1 Newbie task to open the Newbie task modal (View / Edit)
- `response.hasData` = the task already has log rows → FE locks the field Time zone (Task 1 / NB1 step 10 blocks it on save)
- Request (GET): `request.id` (long, required)

Next → step 1

### Step 1

Goal: validate the request: `request.id` required, ≥ 1 (`ERROR_FIELD_OUT_OF_RANGE` `{min: 1}`)

Next → step 1.1, step 1.2

#### Step 1.1

IF valid

→ go to step 2

Next → step 2

#### Step 1.2

IF not valid

→ return `ERROR_INVALID_FIELDS` with this 1 error in `result.errors` (`[{field, code, params}]`)

*(this path ends here)*

### Step 2

Goal: queryStep2 = the task

```sql
-- queryStep2: the task
SELECT *
FROM point_task_newbie
WHERE id = request.id
```

Next → step 2.1, step 2.2

#### Step 2.1

IF queryStep2 returns 1 row

→ go to step 3

Next → step 3

#### Step 2.2

IF queryStep2 returns 0 rows

→ return `ERROR_NEWBIE_TASK_NOT_EXIST` `{taskId: request.id}`

*(this path ends here)*

### Step 3

Goal: queryStep3 = does the task already have log rows, then return the task

`response` = every column of queryStep2 (camelCase, datetime GMT+7) + `response.hasData` + `response.updateDateTs` (`update_date` in milliseconds, UTC)

`response.termsUrl` = config `point.file.view.link_pre` + `terms_file_code` (same as the gift image); NULL when there is no T&C file

```sql
-- queryStep3: does the task already have log rows (any status, also EVENT_DISABLED)
-- uses index idx_task_event_time (task_id, event_type, event_time) of point_task_newbie_log
SELECT EXISTS (SELECT 1 FROM point_task_newbie_log WHERE task_id = request.id) AS has_data
```

**Response (datetime GMT+7)**

```json
{
  "id": 4101, "programId": 1201, "taskBundleId": 3301, "taskName": "HSB Newbie 2027",
  "taskDescription": null, "enabled": 1, "enabledTime": "2027-01-05 10:00:00", "tzMinutes": 420,
  "periodFrom": "2027-01-01 00:00:00", "periodTo": "2027-07-01 00:00:00",
  "signupEnabled": 1, "signupPoint": 3000, "kycEnabled": 1, "kycPoint": 3000,
  "ftdEnabled": 1, "ftdPoint": 4000,
  "firstTradeDemoEnabled": 1, "firstTradeDemoPoint": 1000, "firstTradeRealEnabled": 1, "firstTradeRealPoint": 5000,  // ★13
  "pointExpirationWindow": 180,
  "termsFileCode": "a1b2c3d4e5", "termsUrl": "https://{file view host}/…a1b2c3d4e5",
  "hasData": true,
  "createUser": "admin01", "createDate": "2026-12-20 09:00:00",
  "updateUser": "admin01", "updateDate": "2027-01-05 10:00:00", "updateDateTs": 1799118000000
}
```

*(this path ends here)*

## Task 4 · Admin API: GET /admin/newbieTask/log/list (NB4)

### Step 0

**What this API does**
- Lists the log rows of 1 Newbie task: one row per client per event (signup / first_trade_demo / kyc / ftd / first_trade_real), credited or not, with the reason. Screen: Newbie task modal → tab Log
- Used by operations to answer "why did this client not get coin"
- FE: normal view loads 20 rows per page; the Export button loads pages of 100 rows
- Permission: `point:newbieTask:export`, checked only when `request.pageSize` ≥ 100 (export)

**Request (GET, query string)**

- 1- `request.taskId`: long, required
- 2- `request.clientId`: long, optional, exact match
- **★14** 3- `request.eventType`: optional: signup / first_trade_demo / kyc / ftd / first_trade_real
- 4- `request.status`: optional: 0 = not credited, 1 = credited
- 5- `request.eventTime_begin`, `request.eventTime_end`: optional, datetime GMT+7 `yyyy-MM-dd HH:mm:ss`, both included
- 6- `request.pageNo`, `request.pageSize`: optional, default 1 and 10; pageSize max 100

Next → step 1

### Step 1

Goal: validate the request

> **Important, before you code this step**
> Error `field` = the query parameter name (e.g. `eventTime_begin`). Type errors (text in a number, invalid datetime) are caught while reading the request, before the rules below: same codes as Task 1 / NB1
> Datetime parsed strictly, like Task 1 / NB1

**Check in this order. Stop at the first failed rule**

- 1- `request.taskId`
  - required → `ERROR_FIELD_REQUIRED`
  - ≥ 1 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1}`
- 2- `request.clientId`
  - when sent: ≥ 1 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1}`
- **★15** 3- `request.eventType`
  - when sent: signup / first_trade_demo / kyc / ftd / first_trade_real, case-insensitive, saved lower-case (QC13) → `ERROR_FIELD_INVALID_VALUE` `{allowed: [signup, first_trade_demo, kyc, ftd, first_trade_real]}`
- 4- `request.status`
  - when sent: 0 / 1 → `ERROR_FIELD_INVALID_VALUE` `{allowed: [0, 1]}`
- 5- `request.eventTime_begin`, `request.eventTime_end`
  - when sent: format `yyyy-MM-dd HH:mm:ss` → `ERROR_FIELD_INVALID_FORMAT`
- 6- `request.pageNo`
  - ≥ 1 → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1}`
- 7- `request.pageSize`
  - 1 … 100 (never clamped) → `ERROR_FIELD_OUT_OF_RANGE` `{min: 1, max: 100}`

Next → step 1.1, step 1.2

#### Step 1.1

IF valid

→ go to step 2

Next → step 2

#### Step 1.2

IF not valid

→ return `ERROR_INVALID_FIELDS` with this 1 error in `result.errors` (`[{field, code, params}]`)

*(this path ends here)*

### Step 2

Goal: check the export permission

Why: pages of 100 rows are used only by the Export button

Next → step 2.1, step 2.2

#### Step 2.1

IF `request.pageSize` < 100, or the CRM user has `point:newbieTask:export`

→ go to step 3

Next → step 3

#### Step 2.2

IF `request.pageSize` ≥ 100 and the CRM user does not have `point:newbieTask:export`

→ return `ERROR_NO_PERMISSION`

Same mechanism as check-in / trading export: `@ExportLog(permissionCode = "point:newbieTask:export")`; a successful export also writes a row to `sys_log`

*(this path ends here)*

### Step 3

Goal: check the time range

Next → step 3.1, step 3.2

#### Step 3.1

IF one of them is empty, or `request.eventTime_begin` ≤ `request.eventTime_end`

→ go to step 4

Next → step 4

#### Step 3.2

IF `request.eventTime_begin` > `request.eventTime_end`

→ return `ERROR_DATE_RANGE_INVALID` `{begin, end}`

*(this path ends here)*

### Step 4

Goal: queryStep4 = the task

```sql
-- queryStep4: the task
SELECT id
FROM point_task_newbie
WHERE id = request.taskId
```

Next → step 4.1, step 4.2

#### Step 4.1

IF queryStep4 returns 1 row

→ go to step 5

Next → step 5

#### Step 4.2

IF queryStep4 returns 0 rows

→ return `ERROR_NEWBIE_TASK_NOT_EXIST` `{taskId: request.taskId}`

*(this path ends here)*

### Step 5

Goal: queryStep5 = the log rows, then return `response.records` + `response.total` (QC5)

```sql
-- queryStep5: log rows of the task (uses index idx_task_event_time)
-- every datetime below is converted UTC → GMT+7 in the response
SELECT
   l.id,
   l.client_id,
   l.event_type,                 -- signup / first_trade_demo / kyc / ftd / first_trade_real
   l.event_time,
   l.status,                     -- 0 not credited, 1 credited
   l.reason_code,                -- why not credited
   l.point_config,               -- coin configured when the event was processed
   l.point_earned,               -- coin credited (0 when not credited)
   l.point_expiration_time,
   l.issue_time,
   l.duplicate_client_id,        -- closed account that owned the phone / email (signup, first_trade_demo) or ID number (kyc / ftd / first_trade_real); can be NULL
   l.create_date
FROM point_task_newbie_log AS l
WHERE
   l.task_id = request.taskId
   AND (request.clientId IS NULL        OR l.client_id = request.clientId)
   AND (request.eventType IS NULL       OR l.event_type = request.eventType)
   AND (request.status IS NULL          OR l.status = request.status)
   AND (request.eventTime_begin IS NULL OR l.event_time >= request.eventTime_begin)   -- GMT+7 → UTC
   AND (request.eventTime_end IS NULL   OR l.event_time < request.eventTime_end + INTERVAL 1 SECOND)   -- GMT+7 → UTC; event_time has milliseconds
ORDER BY l.id DESC
LIMIT {{offset}}, request.pageSize
-- response.total = COUNT(*) with the same WHERE
```

**Response (datetime GMT+7 yyyy-MM-dd HH:mm:ss, milliseconds dropped). Can be null: reasonCode (when status = 1), pointExpirationTime / issueTime (when not credited), duplicateClientId**

```json
{
  "total": 1,
  "records": [{
    "id": 90011, "clientId": 7200902, "eventType": "kyc", "eventTime": "2027-01-07 11:00:00",
    "status": 0, "reasonCode": "EVENT_DISABLED", "pointConfig": 3000, "pointEarned": 0,
    "pointExpirationTime": null, "issueTime": null, "duplicateClientId": null,
    "createDate": "2027-01-07 11:01:00"
  }]
}
```

**Values of `reason_code` (FE translates them in the column Reason)**

- 1- `status = 0`, `EVENT_DISABLED`: the switch of this event was off in the task when the engine processed it → no coin
- 2- `status = 0`, `CLIENT_BLACKLISTED`: the client was blacklisted for the program (or program + bundle) when the engine processed it → no coin
- 3- `status = 0`, `DUPLICATE_MOBILE_PHONE`: signup / first_trade_demo only: the client's mobile phone belongs to a closed account (`newcomer_identity_block`, `duplicate_client_id`) → no coin
- 4- `status = 0`, `DUPLICATE_EMAIL`: signup / first_trade_demo only: the client's email belongs to a closed account (phone checked first) → no coin
- 5- `status = 0`, `DUPLICATE_ID`: kyc / ftd / first_trade_real only: the client's ID number belongs to a closed account → no coin
- 6- `status = 1`, `NULL`: coin credited

*(this path ends here)*

## Task 5 · Admin API (change): GET /admin/bundle/list (B1)

### Step 0

**What this change does**
- The existing API `GET /admin/bundle/list?programId=` (B1) draws the bundle board. Today each bundle lists its check-in and trading tasks
- Add the Newbie tasks of the program, as a 3rd task type `taskType = newbie`, with the fields the Newbie task card needs
- Nothing else in B1 changes

Next → step 1

### Step 1

Goal: queryStep5 = the Newbie tasks of the program

```sql
-- queryStep5 (NEW, after queryStep4 of trading): Newbie tasks of the program
SELECT
   n.id, n.task_bundle_id, n.task_name, n.enabled, n.tz_minutes,
   n.period_from, n.period_to,                  -- UTC → GMT+7 in the response
   n.signup_enabled, n.signup_point,
   n.kyc_enabled, n.kyc_point,
   n.ftd_enabled, n.ftd_point,
   n.first_trade_demo_enabled, n.first_trade_demo_point,  -- ★16
   n.first_trade_real_enabled, n.first_trade_real_point,  -- ★16
   n.point_expiration_window
FROM point_task_newbie AS n
WHERE n.program_id = request.programId
ORDER BY n.enabled DESC, n.id
```

Next → step 2

### Step 2

Goal: attach each row of queryStep5 to the bundle with `id = queryStep5.task_bundle_id`, with `taskType = newbie`

Enabled tasks first, like check-in and trading

**New item in response[].tasks[]**

```json
{
  "taskId": 4101, "taskType": "newbie", "taskName": "HSB Newbie 2027", "enabled": 1, "tzMinutes": 420,
  "periodFrom": "2027-01-01 00:00:00", "periodTo": "2027-07-01 00:00:00",
  "signupEnabled": 1, "signupPoint": 3000, "kycEnabled": 1, "kycPoint": 3000,
  "ftdEnabled": 1, "ftdPoint": 4000,
  "firstTradeDemoEnabled": 1, "firstTradeDemoPoint": 1000, "firstTradeRealEnabled": 1, "firstTradeRealPoint": 5000,  // ★17
  "pointExpirationWindow": 180
}
```

*(this path ends here)*
