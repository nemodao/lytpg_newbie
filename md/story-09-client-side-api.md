# Story 9: Client-side API · Newbie task page

Part of the HSB Loyalty Newbie Task brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables) first.
Source: https://nemodao.github.io/lytpg_newbie/ (tab 3 Canvas). Generated 2026-12-11.

## Task 1 · Client-side API: POST /app/point/newbieTask/get (NB9)

### Step 0

**What this API does**
- Returns the Newbie task page of the logged-in client: the campaign and the status of the 5 tasks (Signup, First demo trade, KYC, First deposit, First real trade). The app only reads `status`, it never calculates
- Shared by HSB and MiTrade: the same API and sign-in. The task is chosen by the client's own client group (`crm_customer_base.group_code`), like check-in and trading
- Page hidden (`newbieTask = false`) when: no enabled Newbie task for the client's program, campaign not started, more than 7 days after the end, or the client is blacklisted
- Not logged in: the app calls Task 2 (guest API) instead. Same response shape, so one adapter in the app

**Request (POST, JSON). Same envelope and sign-in as the other app APIs (header `authorization`, `x-auth-key`)**

- 1- `request.clientId`: long, required. The logged-in client (must match the token; checked by the platform as for every app API)
- 2- `request.timestamp`: long, required. Unix seconds (platform rule)
- 3- `request.currentTime`: long, optional. Test only (UAT): pretend the current time, Unix seconds. Ignored on PRD. Same as `tradingTask/get`

Next → step 1

### Step 1

Goal: set {{now_utc}} = `request.currentTime` when sent (UAT only), otherwise the server time, in UTC, cut to whole seconds

Reuse getNow of `tradingTask/get` (946684800 … 4102444800). Do NOT copy getNow of check-in (it has no upper bound)

PRD (`CompanyUtils.companyId = 41913`, same check as trading): `request.currentTime` is ignored BEFORE any check, so a wrong value on PRD is not an error

Next → step 1.1, step 1.2

#### Step 1.1

IF the time is valid

→ go to step 2

Next → step 2

#### Step 1.2

IF not PRD and `request.currentTime` is out of range

→ return `INVALID_CURRENT_TIME` (same as tradingTask/get)

*(this path ends here)*

### Step 2

Goal: queryStep2 = the client (not deleted)

```sql
-- queryStep2: the client (same SQL as CrmCustomerBaseMapper.getByClientId used by tradingTask/get)
-- event times are NOT read here: they come from bo_customer_event in queryStep4
-- create_date is only the fallback time of signup (queryStep4)
SELECT client_id, group_code, create_date
FROM crm_customer_base
WHERE client_id = request.clientId
  AND deleted = 0
ORDER BY id DESC
LIMIT 1
```

Next → step 2.1, step 2.2

#### Step 2.1

IF queryStep2 returns 1 row

→ go to step 3

Next → step 3

#### Step 2.2

IF queryStep2 returns 0 rows (unknown or deleted client)

→ return `ERROR_CLIENT_ID_NOT_EXIST`

*(this path ends here)*

### Step 3

Goal: queryStep3 = the Newbie task to show to this client

Why: the client group decides the program, so HSB and MiTrade clients each get their own campaign

```sql
-- queryStep3: the Newbie task to show (at most 1 enabled Newbie task per program)
SELECT
   d.id                                       AS task_id,
   d.tz_minutes,
   d.period_from,                                            -- UTC
   d.period_to,                                              -- UTC
   GREATEST(d.period_from, d.enabled_time)    AS event_from, -- earliest event time this task counts (same as the engine)
   d.signup_enabled, d.signup_point,
   d.kyc_enabled,    d.kyc_point,
   d.ftd_enabled,    d.ftd_point,
   d.first_trade_demo_enabled, d.first_trade_demo_point,  -- ★27
   d.first_trade_real_enabled, d.first_trade_real_point,  -- ★27
   d.point_expiration_window,
   d.terms_file_code
FROM promo_client_group AS a
  INNER JOIN point_program      AS b ON b.id = a.promo_config_id
  INNER JOIN point_task_bundle  AS c ON c.program_id = b.id
  INNER JOIN point_task_newbie  AS d ON d.task_bundle_id = c.id AND d.program_id = b.id
WHERE
   a.client_group = queryStep2.group_code                          -- a value passed as a parameter: do NOT join crm_customer_base here (different collation)
   AND a.client_group <> ''                                  -- blank group (dirty data) never matches; like trading: blank group_code → no task
   AND a.promo_table = 'point_program'
   AND a.enabled = 1 AND b.enabled = 1 AND c.enabled = 1 AND d.enabled = 1
   AND {{now_utc}} >= d.period_from                       -- not shown before the campaign starts
   AND DATE({{now_utc}} + INTERVAL d.tz_minutes MINUTE)
       <= DATE(d.period_to + INTERVAL d.tz_minutes MINUTE) + INTERVAL 7 DAY   -- shown until 7 days after the end (task time zone), then hidden
   AND NOT EXISTS (                                          -- client blacklisted for the program (or program + bundle) → whole page hidden
        SELECT 1 FROM client_promotion_blacklist AS bl
        WHERE bl.enabled = 1
          AND bl.promo_table = 'point_program'
          AND bl.client_id = request.clientId
          AND bl.promo_config_id = d.program_id
          AND (bl.point_task_bundle_id IS NULL OR bl.point_task_bundle_id = d.task_bundle_id))
ORDER BY d.id ASC
LIMIT 1
```

Next → step 3.1, step 3.2

#### Step 3.1

IF queryStep3 returns 1 row

→ go to step 4

Next → step 4

#### Step 3.2

IF queryStep3 returns 0 rows

→ return `response.newbieTask` = false

*(this path ends here)*

### Step 4

Goal: queryStep4 = the status of each of the 5 tasks for this client

Why: one place decides the status, with the same source and rules as the engine (events from `bo_customer_event`, event time vs `event_from` / `period_to`, rewarded once across all campaigns)

```sql
-- queryStep4: status of each of the 5 tasks for this client. First matching WHEN wins
WITH e AS (                                                                               -- the client's events (same source as the engine, Story 7 Query 2)
   SELECT event_type,
          CAST('1970-01-01 00:00:00' AS DATETIME(3)) + INTERVAL event_time * 1000 MICROSECOND AS event_time   -- epoch ms → datetime(3) UTC
   FROM bo_customer_event
   WHERE client_id = request.clientId
     AND event_type IN (1, 2, 20, 30, 40)                                                 -- 1 REGISTER, 2 FIRST_DEMO_DEAL, 20 OPEN_ACCOUNT = KYC approved, 30 FIRST_DEPOSIT, 40 FIRST_DEAL  -- ★28
     AND event_time > 0                                                                   -- event_time <= 0 = no event
),
ev AS (
   SELECT 'signup' AS event_type, queryStep3.signup_enabled AS event_enabled, queryStep3.signup_point AS point_config,
          COALESCE((SELECT e.event_time FROM e WHERE e.event_type = 1),
                   CAST(queryStep2.create_date AS DATETIME(3))) AS event_time             -- no REGISTER event (client older than the event table) → CRM registration time
   UNION ALL
   SELECT 'kyc', queryStep3.kyc_enabled, queryStep3.kyc_point,
          (SELECT e.event_time FROM e WHERE e.event_type = 20)                            -- NULL = KYC not approved yet
   UNION ALL
   SELECT 'ftd', queryStep3.ftd_enabled, queryStep3.ftd_point,
          (SELECT e.event_time FROM e WHERE e.event_type = 30)                            -- NULL = no deposit yet
   UNION ALL  -- ★29
   SELECT 'first_trade_demo', queryStep3.first_trade_demo_enabled, queryStep3.first_trade_demo_point,  -- ★29
          (SELECT e.event_time FROM e WHERE e.event_type = 2)                             -- NULL = no demo trade yet (no fallback)  -- ★29
   UNION ALL  -- ★29
   SELECT 'first_trade_real', queryStep3.first_trade_real_enabled, queryStep3.first_trade_real_point,  -- ★29
          (SELECT e.event_time FROM e WHERE e.event_type = 40)                            -- NULL = no real trade yet (no fallback)  -- ★29
)
SELECT
   ev.event_type,
   ev.point_config,
   l.point_earned,
   l.issue_time,                                                                          -- UTC
   l.point_expiration_time,                                                               -- UTC
   CASE
      WHEN l.status = 1                            THEN 'done'          -- coin credited by this task
      WHEN l.reason_code = 'EVENT_DISABLED'        THEN 'hidden'        -- processed while the event was off → card hidden (all 5 events)  -- ★30
      WHEN l.status = 0                            THEN 'not_eligible'  -- processed without coin (duplicate email / phone / ID, blacklist)
      -- a card that already has a log stays visible even if the admin switches the event off later (except EVENT_DISABLED logs: hidden above)
      WHEN ev.event_enabled = 0                    THEN 'hidden'        -- event switched off in the task, no log yet
      WHEN EXISTS (SELECT 1 FROM point_task_newbie_log AS o
                   WHERE o.client_id = request.clientId
                     AND o.event_type = ev.event_type
                     AND o.status = 1)             THEN 'hidden'        -- already rewarded by an earlier campaign
      WHEN ev.event_time IS NULL                   THEN CASE WHEN {{now_utc}} < queryStep3.period_to
                                                             THEN 'todo'          -- not done yet, campaign running
                                                             ELSE 'expired' END   -- not done, campaign ended
      WHEN ev.event_time < queryStep3.event_from   THEN 'hidden'        -- done before the campaign started (or while the task was off)
      WHEN ev.event_time >= queryStep3.period_to   THEN 'expired'       -- done after the campaign ended
      ELSE 'processing'                                                 -- done in the campaign, not processed yet: usually < 1 minute, at the latest the next daily run
   END AS status
FROM ev
  LEFT JOIN point_task_newbie_log AS l
         ON l.client_id = request.clientId
        AND l.task_id = queryStep3.task_id
        AND l.event_type = ev.event_type                 -- UNIQUE KEY uk_client_task_event → at most 1 row
ORDER BY FIELD(ev.event_type, 'signup', 'first_trade_demo', 'kyc', 'ftd', 'first_trade_real')  -- ★31
```

**Closed lists (lower-case). `tasks[].eventType`: **★32** signup / first_trade_demo / kyc / ftd / first_trade_real. `tasks[].status` (what the app shows: wireframe `docs/mock_app.html`):**

- 1- `todo`: not done yet → coin to earn + action button. A logged-in client is never signup = todo (no REGISTER event → the CRM create_date is used); only the guest API returns signup = todo
- 2- `processing`: done, the engine has not processed it yet: usually < 1 minute, at the latest the next daily run (event written more than 2 hours late)
- 3- `done`: coin credited → point earned, issue date, expiry
- 4- `not_eligible`: processed without coin (duplicate email / mobile phone at signup / first demo trade, duplicate ID at KYC / FTD / first real trade, blacklist) → dimmed card
- 5- `expired`: not done and the campaign has ended → dimmed card (shown up to 7 days after the end)
- 6- `hidden`: never sent to the app: event switched off (no log yet, or processed while off: log reason EVENT_DISABLED), done before the campaign, or rewarded by an earlier campaign

Next → step 4.1, step 4.2

#### Step 4.1

IF at least 1 row of queryStep4 has status ≠ `hidden`

→ go to step 5

Next → step 5

#### Step 4.2

IF all rows are `hidden`

→ return `response.newbieTask` = false

*(this path ends here)*

### Step 5

Goal: build the response from queryStep3 and queryStep4

`response.tasks` = rows of queryStep4 with status ≠ `hidden`, always in the order **★33** signup, first_trade_demo, kyc, ftd, first_trade_real; `response.tasks[].point` (whole number) = `point_earned` when status is done, else `point_config`

`response.tasks[].issueTime`, `response.tasks[].pointExpirationTime` = from the log only when status = done, otherwise null

`response.totalPoint` = SUM of `response.tasks[].point`; `response.earnedPoint` = SUM of point where status = done

`response.program.ended` = ({{now_utc}} ≥ `queryStep3.period_to`); `response.program.termsUrl` = config `point.file.view.link_pre` + `queryStep3.terms_file_code`, NULL when no file

`response.serverTime` = {{now_utc}} (the time used for the statuses). On PRD it equals the envelope timestamp; on UAT with `request.currentTime` it is the simulated time → the app uses serverTime

Every datetime: ISO 8601 UTC with "Z", cut to whole seconds (no .SSS; same helper as tradingTask/get: toIso)

`response.program.periodTo` is an OPEN end (running while serverTime < periodTo): the end date to display = local date (tzMinutes) of periodTo − 1 second

`response.tasks[].pointExpirationTime` = `point_task_newbie_log.point_expiration_time` = the expiry of the lot of that coin (the engine copies it), so it matches coin/listAvailable

**Envelope and datetime exactly like `tradingTask/get`: `{success, code, message, result, timestamp}`; every datetime = ISO 8601 UTC with "Z", read it with `program.tzMinutes`. `result` below. `newbieTask = false` → no other field, the app hides the page**

```json
{
  "newbieTask": true,
  "serverTime": "2027-01-06T03:15:00Z",
  "program": {
    "taskId": 4101, "periodFrom": "2026-12-31T17:00:00Z", "periodTo": "2027-06-30T17:00:00Z",
    "tzMinutes": 420, "pointExpirationWindow": 180, "ended": false,
    "termsUrl": "https://{file view host}/…a1b2c3d4e5"
  },
  "totalPoint": 16000,
  "earnedPoint": 3000,
  "tasks": [
    {"eventType": "signup", "status": "done", "point": 3000,
     "issueTime": "2027-01-05T03:31:00Z", "pointExpirationTime": "2027-07-04T16:59:59Z"},
    {"eventType": "first_trade_demo", "status": "todo", "point": 1000, "issueTime": null, "pointExpirationTime": null},  // ★34
    {"eventType": "kyc", "status": "processing", "point": 3000, "issueTime": null, "pointExpirationTime": null},
    {"eventType": "ftd", "status": "todo", "point": 4000, "issueTime": null, "pointExpirationTime": null},
    {"eventType": "first_trade_real", "status": "todo", "point": 5000, "issueTime": null, "pointExpirationTime": null}  // ★35
  ]
}
```

*(this path ends here)*

## Task 2 · Client-side API: POST /app/point/guest/newbieTask/get (NB9G)

### Step 0

**What this API does**
- Same page as Task 1 for a visitor who is not logged in: the campaign of the given client group, every task `todo` (or `expired` after the end)
- No personal data, no blacklist check, no log read
- Same response shape as Task 1, so the webview uses one adapter (it already does this for trading: token → Task 1, no token → Task 2)
- The caller must send its own client group: the API never guesses the brand

**Request (POST, JSON). No token (header `x-auth-key` only), like `guest/tradingTask/get`**

- 1- `request.clientGroup`: string, REQUIRED, no default. Each brand fills its own value: the HSB Loyalty webview sends the constant `direct_client`; MiTrade calls the API from its own app and sends `mitrade_client`. A wrong value simply finds no task (the caller's responsibility)
- 2- `request.timestamp`: long, required. Unix seconds (platform rule)
- 3- `request.currentTime`: long, optional. Test only (UAT), same as Task 1

Next → step 1

### Step 1

Goal: set {{now_utc}} = `request.currentTime` when sent (UAT only), otherwise the server time, in UTC, cut to whole seconds

Reuse getNow of `tradingTask/get` (946684800 … 4102444800). Do NOT copy getNow of check-in (it has no upper bound)

PRD (`CompanyUtils.companyId = 41913`, same check as trading): `request.currentTime` is ignored BEFORE any check, so a wrong value on PRD is not an error

Next → step 1.1, step 1.2

#### Step 1.1

IF the time is valid

→ go to step 2

Next → step 2

#### Step 1.2

IF not PRD and `request.currentTime` is out of range

→ return `INVALID_CURRENT_TIME`

*(this path ends here)*

### Step 2

Goal: check `request.clientGroup` is sent; normalize it: trim + lower-case, then compare with = (stored client groups are lower-case)

Next → step 2.1, step 2.2

#### Step 2.1

IF `request.clientGroup` is not empty

→ go to step 3

Next → step 3

#### Step 2.2

IF `request.clientGroup` is missing or empty

→ return `ERROR_PARAMETER` (platform parameter error, code 10, success = false). A wrong but non-empty group is NOT an error: step 3.2

*(this path ends here)*

### Step 3

Goal: queryStep3 = the Newbie task of `request.clientGroup`

```sql
-- queryStep3: the Newbie task to show (at most 1 enabled Newbie task per program)
SELECT
   d.id                                       AS task_id,
   d.tz_minutes,
   d.period_from,                                            -- UTC
   d.period_to,                                              -- UTC
   GREATEST(d.period_from, d.enabled_time)    AS event_from, -- earliest event time this task counts (same as the engine)
   d.signup_enabled, d.signup_point,
   d.kyc_enabled,    d.kyc_point,
   d.ftd_enabled,    d.ftd_point,
   d.first_trade_demo_enabled, d.first_trade_demo_point,  -- ★36
   d.first_trade_real_enabled, d.first_trade_real_point,  -- ★36
   d.point_expiration_window,
   d.terms_file_code
FROM promo_client_group AS a
  INNER JOIN point_program      AS b ON b.id = a.promo_config_id
  INNER JOIN point_task_bundle  AS c ON c.program_id = b.id
  INNER JOIN point_task_newbie  AS d ON d.task_bundle_id = c.id AND d.program_id = b.id
WHERE
   a.client_group = request.clientGroup                          -- a value passed as a parameter: do NOT join crm_customer_base here (different collation)
   AND a.client_group <> ''                                  -- blank group (dirty data) never matches; like trading: blank group_code → no task
   AND a.promo_table = 'point_program'
   AND a.enabled = 1 AND b.enabled = 1 AND c.enabled = 1 AND d.enabled = 1
   AND {{now_utc}} >= d.period_from                       -- not shown before the campaign starts
   AND DATE({{now_utc}} + INTERVAL d.tz_minutes MINUTE)
       <= DATE(d.period_to + INTERVAL d.tz_minutes MINUTE) + INTERVAL 7 DAY   -- shown until 7 days after the end (task time zone), then hidden
ORDER BY d.id ASC
LIMIT 1
```

Next → step 3.1, step 3.2

#### Step 3.1

IF queryStep3 returns 1 row

→ go to step 4

Next → step 4

#### Step 3.2

IF queryStep3 returns 0 rows (also a wrong client group)

→ return `response.newbieTask` = false

*(this path ends here)*

### Step 4

Goal: queryStep4 = the status of each task (no client)

```sql
-- queryStep4 (guest): status of each task without a client. First matching WHEN wins
SELECT 'signup' AS event_type, queryStep3.signup_point AS point_config,
       CASE WHEN queryStep3.signup_enabled = 0 THEN 'hidden' WHEN {{now_utc}} < queryStep3.period_to THEN 'todo' ELSE 'expired' END AS status
UNION ALL
SELECT 'kyc', queryStep3.kyc_point,
       CASE WHEN queryStep3.kyc_enabled = 0 THEN 'hidden' WHEN {{now_utc}} < queryStep3.period_to THEN 'todo' ELSE 'expired' END
UNION ALL
SELECT 'ftd', queryStep3.ftd_point,
       CASE WHEN queryStep3.ftd_enabled = 0 THEN 'hidden' WHEN {{now_utc}} < queryStep3.period_to THEN 'todo' ELSE 'expired' END
UNION ALL  -- ★37
SELECT 'first_trade_demo', queryStep3.first_trade_demo_point,  -- ★37
       CASE WHEN queryStep3.first_trade_demo_enabled = 0 THEN 'hidden' WHEN {{now_utc}} < queryStep3.period_to THEN 'todo' ELSE 'expired' END  -- ★37
UNION ALL  -- ★37
SELECT 'first_trade_real', queryStep3.first_trade_real_point,  -- ★37
       CASE WHEN queryStep3.first_trade_real_enabled = 0 THEN 'hidden' WHEN {{now_utc}} < queryStep3.period_to THEN 'todo' ELSE 'expired' END  -- ★37
ORDER BY FIELD(event_type, 'signup', 'first_trade_demo', 'kyc', 'ftd', 'first_trade_real')  -- ★37
```

Next → step 4.1, step 4.2

#### Step 4.1

IF at least 1 row has status ≠ `hidden`

→ go to step 5

Next → step 5

#### Step 4.2

IF all rows are `hidden`

→ return `response.newbieTask` = false

*(this path ends here)*

### Step 5

Goal: build the response exactly as Task 1 step 5

`response.tasks[].point` = `point_config`; `response.earnedPoint` = 0; `response.tasks[].issueTime` / `response.tasks[].pointExpirationTime` = null

*(this path ends here)*
