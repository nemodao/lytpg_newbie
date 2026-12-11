# Story 7: Scheduled Engine · newbieTaskCalculation

Part of the HSB Loyalty Newbie Task brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables) first.
Source: https://nemodao.github.io/lytpg_newbie/ (tab 3 Canvas). Generated 2026-12-11.

## Task 1 · Scheduled Engine: newbieTaskCalculation

### Step 0

**What this engine does**
- Gives Newbie coin to new clients for 5 one-time events: Signup (account created), first demo trade, KYC (KYC approved), FTD (first deposit), first real trade
- Reads the events from `bo_customer_event` (1 REGISTER, 2 FIRST_DEMO_DEAL, 20 OPEN_ACCOUNT = KYC approved, 30 FIRST_DEPOSIT, 40 FIRST_DEAL; a trade counts at the moment the position is opened), only for clients whose latest live row in `crm_customer_base` is in the client group of a program that has an enabled Newbie task
- Each event gets coin at most once per client, across all Newbie tasks. Coin amount and validity come from the task config
- Writes 1 row in `point_task_newbie_log` per event (credited or not, with the reason). For a credited event: also a lot, a ledger row and the client's balance
- Anti-abuse: Signup gets no coin when its mobile phone or email is in `newcomer_identity_block` (identities of closed accounts); First demo trade checks the mobile phone / email like Signup; KYC / FTD / first real trade get no coin when the ID number is there. Coin already credited is never taken back
- First real trade: the same trade can also earn Trading task coin. This is intended (Nemo 2026-12-11): do not block one with the other

Next → step 1

### Step 1

Goal: start a run of this engine (2 schedules: 1.1 and 1.2) and set {{now_utc}} = start time of this run, in UTC, cut to whole seconds (no milliseconds)

Why: every step below uses the same {{now_utc}}, also for `create_date` / `update_date`

The MySQL session time_zone is UTC, so `NOW()` inside SQL copied from existing code (step 11) is UTC too

Next → step 1.1, step 1.2

#### Step 1.1

Every 1 minute: {{scan_from}} = {{now_utc}} − 2 hours

Why: credit new events within about 1 minute

Next → step 2

#### Step 1.2

Daily at 00:20:30 GMT+7 (17:20:30 UTC): {{scan_from}} = `'2000-01-01 00:00:00'`

Why: safety net for events the 1-minute run missed (each task's own `event_from` still applies)

Next → step 2

### Step 2

Goal: check the lock of this engine

Why: only one run at a time, so the same client is never processed twice in parallel

Next → step 2.1, step 2.2

#### Step 2.1

IF NO, not locked

Next → step 3

#### Step 2.2

IF YES, locked by a previous run

Next → step 2.3

#### Step 2.3

1-minute run: cancel this run (the next one starts in 1 minute)

Daily run: do NOT cancel. Try again every 1 minute, up to 30 times.

Still locked after 30 tries → cancel + Telegram alert

*(this path ends here)*

### Step 3

Goal: Query 1 = the Newbie tasks to process in this run

```sql
SELECT
   d.id                        AS task_id,
   d.program_id,
   d.task_bundle_id,
   a.client_group,                                  -- client group of the program (1 program = 1 client_group)
   d.tz_minutes,                                    -- task timezone in minutes from UTC (420 = GMT+7), used for the coin expiry day
   d.period_from,                                   -- campaign start (UTC, included)
   d.period_to,                                     -- campaign end (UTC, excluded)
   GREATEST(d.period_from, d.enabled_time)
                               AS event_from,       -- earliest event time this task counts (UTC)
                                                    -- enabled_time = last time enabled changed 0 → 1 (written by Admin API)
                                                    -- → events that happened while enabled = 0 are never counted
   d.signup_enabled,  d.signup_point,               -- per-event switch (1 = on, 0 = off) + coin of the event
   d.kyc_enabled,     d.kyc_point,
   d.ftd_enabled,     d.ftd_point,
   d.first_trade_demo_enabled, d.first_trade_demo_point,   -- first demo trade (bo_customer_event type 2)  -- ★18
   d.first_trade_real_enabled, d.first_trade_real_point,   -- first real trade (bo_customer_event type 40)  -- ★18
   d.point_expiration_window                        -- coin validity, in days

FROM promo_client_group AS a
  INNER JOIN point_program     AS b ON a.promo_config_id = b.id
  INNER JOIN point_task_bundle AS c ON b.id = c.program_id
  INNER JOIN point_task_newbie AS d ON c.id = d.task_bundle_id
                                   AND d.program_id = b.id

WHERE
   a.promo_table = 'point_program'                  -- client groups attached to a program (hardcode this value)
   AND a.enabled = 1                                -- client group row is active
   AND b.enabled = 1                                -- program switch
   AND c.enabled = 1                                -- bundle switch
   AND d.enabled = 1                                -- Newbie task master switch
   AND {{now_utc}} >= d.period_from                 -- campaign has started
   AND DATE({{now_utc}} + INTERVAL d.tz_minutes MINUTE)
       <= DATE(d.period_to + INTERVAL d.tz_minutes MINUTE) + INTERVAL 7 DAY
                                                    -- keep running until the 7th day after the end day (task timezone),
                                                    -- so the daily run gets 7 full passes after period_to,
                                                    -- to still credit events that happened before period_to
                                                    -- but were not processed yet (e.g. engine was stopped)

-- ASSUMPTION: one program has at most ONE Newbie task with enabled = 1 (Admin API blocks a second one),
--             and one client_group belongs to at most one program (no duplicate rows in promo_client_group).
--             → each client matches at most one row of Query 1.
--             If this is broken, step 6 hits the UNIQUE key for that client only (step 12.2: only that client is rolled back).
```

Next → step 4

### Step 4

Goal: Query 2 = the events (signup / first_trade_demo / kyc / ftd / first_trade_real) to process for each task in Query 1, one row per event, with `status`, `reason_code`, `point_earned` already decided

**★19** Outside this SQL: your id cursor on `bo_customer_event` and the endpoint `/init/newbieTask/replay` must also read event types 2 and 40 (today only 1 / 20 / 30)

```sql
WITH query2_event AS (

   -- Events come from bo_customer_event (BO table, same DB mt5_crm; UNIQUE (client_id, event_type) → at most 1 row per client per event).
   -- Only 5 event types are used: 1 REGISTER = signup, 20 OPEN_ACCOUNT = KYC approved, 30 FIRST_DEPOSIT = ftd,
   --   2 FIRST_DEMO_DEAL = first_trade_demo, 40 FIRST_DEAL = first_trade_real (no volume / holding-time condition).
   -- Every other type is ignored (10 KYC_SUBMIT is only the submission, not the approval).
   -- crm_customer_base is still joined for the client group, deleted, the ID number, the email and the mobile phone.

   -- ========================================================================
   -- (a) signup: bo_customer_event.event_type = 1 (REGISTER)
   -- ========================================================================
   --     event_time: bigint, epoch milliseconds UTC
   --     compare in epoch ms on the raw column, so the index (event_type, event_time) can be used
   --     TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', x) DIV 1000 = epoch ms of a UTC datetime x
   --     do NOT use UNIX_TIMESTAMP() / FROM_UNIXTIME(): their result follows the DB session time_zone
   --     event_time <= 0 (no event) is always excluded, because the lower bound is always > 0
   SELECT
       query1.program_id, query1.task_bundle_id, query1.task_id, query1.tz_minutes, query1.point_expiration_window,
       c.client_id,
       c.id_number,                                 -- ID number: duplicate check of kyc / ftd / first_trade_real
       c.email,                                     -- email + mobile phone: duplicate check of signup / first_trade_demo
       c.mobile_phone,
       c.mobile_phone_prefix,
       c.create_date,                               -- CRM registration time, used to know who registered first (duplicate check)
       'signup'                                  AS event_type,
       CAST('1970-01-01 00:00:00' AS DATETIME(3))
         + INTERVAL e.event_time * 1000 MICROSECOND
                                                    AS event_time,     -- epoch ms → datetime(3) UTC
       query1.signup_enabled                  AS event_enabled,
       query1.signup_point                    AS point_config
   FROM bo_customer_event AS e
     INNER JOIN crm_customer_base AS c
             ON c.client_id = e.client_id
            AND c.deleted = 0                       -- deleted = 1: account deleted → never credited
            AND c.id = (SELECT MAX(c2.id) FROM crm_customer_base AS c2          -- only the latest live CRM row of the client
                        WHERE c2.client_id = c.client_id AND c2.deleted = 0)   -- (same row as CrmCustomerBaseMapper.getByClientId / the app API)
                                                    -- 2 live rows would give 2 rows per event → duplicate log / double coin
     INNER JOIN query1 ON c.group_code = query1.client_group   -- client belongs to the program of this task
   WHERE
       e.event_type = 1                              -- REGISTER
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', GREATEST(query1.event_from, {{scan_from}})) DIV 1000
       AND e.event_time <  TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', query1.period_to) DIV 1000
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', {{scan_from}}) DIV 1000   -- same bound as a constant: lets MySQL read the index (event_type, event_time) first

   UNION ALL

   -- ========================================================================
   -- (b) kyc: bo_customer_event.event_type = 20 (OPEN_ACCOUNT = KYC approved)
   -- ========================================================================
   SELECT
       query1.program_id, query1.task_bundle_id, query1.task_id, query1.tz_minutes, query1.point_expiration_window,
       c.client_id,
       c.id_number,                                 -- ID number: duplicate check of kyc / ftd / first_trade_real
       c.email,                                     -- email + mobile phone: duplicate check of signup / first_trade_demo
       c.mobile_phone,
       c.mobile_phone_prefix,
       c.create_date,                               -- CRM registration time, used to know who registered first (duplicate check)
       'kyc'                                     AS event_type,
       CAST('1970-01-01 00:00:00' AS DATETIME(3))
         + INTERVAL e.event_time * 1000 MICROSECOND
                                                    AS event_time,     -- epoch ms → datetime(3) UTC
       query1.kyc_enabled                     AS event_enabled,
       query1.kyc_point                       AS point_config
   FROM bo_customer_event AS e
     INNER JOIN crm_customer_base AS c
             ON c.client_id = e.client_id
            AND c.deleted = 0                       -- deleted = 1: account deleted → never credited
            AND c.id = (SELECT MAX(c2.id) FROM crm_customer_base AS c2          -- only the latest live CRM row of the client
                        WHERE c2.client_id = c.client_id AND c2.deleted = 0)   -- (same row as CrmCustomerBaseMapper.getByClientId / the app API)
                                                    -- 2 live rows would give 2 rows per event → duplicate log / double coin
     INNER JOIN query1 ON c.group_code = query1.client_group   -- client belongs to the program of this task
   WHERE
       e.event_type = 20                             -- OPEN_ACCOUNT = KYC approved
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', GREATEST(query1.event_from, {{scan_from}})) DIV 1000
       AND e.event_time <  TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', query1.period_to) DIV 1000
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', {{scan_from}}) DIV 1000   -- same bound as a constant: lets MySQL read the index (event_type, event_time) first

   UNION ALL

   -- ========================================================================
   -- (c) ftd: bo_customer_event.event_type = 30 (FIRST_DEPOSIT)
   -- ========================================================================
   SELECT
       query1.program_id, query1.task_bundle_id, query1.task_id, query1.tz_minutes, query1.point_expiration_window,
       c.client_id,
       c.id_number,                                 -- ID number: duplicate check of kyc / ftd / first_trade_real
       c.email,                                     -- email + mobile phone: duplicate check of signup / first_trade_demo
       c.mobile_phone,
       c.mobile_phone_prefix,
       c.create_date,                               -- CRM registration time, used to know who registered first (duplicate check)
       'ftd'                                     AS event_type,
       CAST('1970-01-01 00:00:00' AS DATETIME(3))
         + INTERVAL e.event_time * 1000 MICROSECOND
                                                    AS event_time,     -- epoch ms → datetime(3) UTC
       query1.ftd_enabled                     AS event_enabled,
       query1.ftd_point                       AS point_config
   FROM bo_customer_event AS e
     INNER JOIN crm_customer_base AS c
             ON c.client_id = e.client_id
            AND c.deleted = 0                       -- deleted = 1: account deleted → never credited
            AND c.id = (SELECT MAX(c2.id) FROM crm_customer_base AS c2          -- only the latest live CRM row of the client
                        WHERE c2.client_id = c.client_id AND c2.deleted = 0)   -- (same row as CrmCustomerBaseMapper.getByClientId / the app API)
                                                    -- 2 live rows would give 2 rows per event → duplicate log / double coin
     INNER JOIN query1 ON c.group_code = query1.client_group   -- client belongs to the program of this task
   WHERE
       e.event_type = 30                             -- FIRST_DEPOSIT
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', GREATEST(query1.event_from, {{scan_from}})) DIV 1000
       AND e.event_time <  TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', query1.period_to) DIV 1000
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', {{scan_from}}) DIV 1000   -- same bound as a constant: lets MySQL read the index (event_type, event_time) first

   UNION ALL  -- ★20

   -- ========================================================================  -- ★20
   -- (d) first_trade_demo: bo_customer_event.event_type = 2 (FIRST_DEMO_DEAL)  -- ★20
   -- ========================================================================  -- ★20
   --     first demo trade, counted at the moment the position is opened  -- ★20
   SELECT  -- ★20
       query1.program_id, query1.task_bundle_id, query1.task_id, query1.tz_minutes, query1.point_expiration_window,  -- ★20
       c.client_id,  -- ★20
       c.id_number,                                 -- ID number: duplicate check of kyc / ftd / first_trade_real  -- ★20
       c.email,                                     -- email + mobile phone: duplicate check of signup / first_trade_demo  -- ★20
       c.mobile_phone,  -- ★20
       c.mobile_phone_prefix,  -- ★20
       c.create_date,                               -- CRM registration time, used to know who registered first (duplicate check)  -- ★20
       'first_trade_demo'                        AS event_type,  -- ★20
       CAST('1970-01-01 00:00:00' AS DATETIME(3))  -- ★20
         + INTERVAL e.event_time * 1000 MICROSECOND  -- ★20
                                                    AS event_time,     -- epoch ms → datetime(3) UTC  -- ★20
       query1.first_trade_demo_enabled        AS event_enabled,  -- ★20
       query1.first_trade_demo_point          AS point_config  -- ★20
   FROM bo_customer_event AS e  -- ★20
     INNER JOIN crm_customer_base AS c  -- ★20
             ON c.client_id = e.client_id  -- ★20
            AND c.deleted = 0                       -- deleted = 1: account deleted → never credited  -- ★20
            AND c.id = (SELECT MAX(c2.id) FROM crm_customer_base AS c2          -- only the latest live CRM row of the client  -- ★20
                        WHERE c2.client_id = c.client_id AND c2.deleted = 0)   -- (same row as CrmCustomerBaseMapper.getByClientId / the app API)  -- ★20
                                                    -- 2 live rows would give 2 rows per event → duplicate log / double coin  -- ★20
     INNER JOIN query1 ON c.group_code = query1.client_group   -- client belongs to the program of this task  -- ★20
   WHERE  -- ★20
       e.event_type = 2                              -- FIRST_DEMO_DEAL  -- ★20
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', GREATEST(query1.event_from, {{scan_from}})) DIV 1000  -- ★20
       AND e.event_time <  TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', query1.period_to) DIV 1000  -- ★20
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', {{scan_from}}) DIV 1000   -- same bound as a constant: lets MySQL read the index (event_type, event_time) first  -- ★20

   UNION ALL  -- ★21

   -- ========================================================================  -- ★21
   -- (e) first_trade_real: bo_customer_event.event_type = 40 (FIRST_DEAL)  -- ★21
   -- ========================================================================  -- ★21
   --     first real trade, counted at the moment the position is opened  -- ★21
   SELECT  -- ★21
       query1.program_id, query1.task_bundle_id, query1.task_id, query1.tz_minutes, query1.point_expiration_window,  -- ★21
       c.client_id,  -- ★21
       c.id_number,                                 -- ID number: duplicate check of kyc / ftd / first_trade_real  -- ★21
       c.email,                                     -- email + mobile phone: duplicate check of signup / first_trade_demo  -- ★21
       c.mobile_phone,  -- ★21
       c.mobile_phone_prefix,  -- ★21
       c.create_date,                               -- CRM registration time, used to know who registered first (duplicate check)  -- ★21
       'first_trade_real'                        AS event_type,  -- ★21
       CAST('1970-01-01 00:00:00' AS DATETIME(3))  -- ★21
         + INTERVAL e.event_time * 1000 MICROSECOND  -- ★21
                                                    AS event_time,     -- epoch ms → datetime(3) UTC  -- ★21
       query1.first_trade_real_enabled        AS event_enabled,  -- ★21
       query1.first_trade_real_point          AS point_config  -- ★21
   FROM bo_customer_event AS e  -- ★21
     INNER JOIN crm_customer_base AS c  -- ★21
             ON c.client_id = e.client_id  -- ★21
            AND c.deleted = 0                       -- deleted = 1: account deleted → never credited  -- ★21
            AND c.id = (SELECT MAX(c2.id) FROM crm_customer_base AS c2          -- only the latest live CRM row of the client  -- ★21
                        WHERE c2.client_id = c.client_id AND c2.deleted = 0)   -- (same row as CrmCustomerBaseMapper.getByClientId / the app API)  -- ★21
                                                    -- 2 live rows would give 2 rows per event → duplicate log / double coin  -- ★21
     INNER JOIN query1 ON c.group_code = query1.client_group   -- client belongs to the program of this task  -- ★21
   WHERE  -- ★21
       e.event_type = 40                             -- FIRST_DEAL  -- ★21
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', GREATEST(query1.event_from, {{scan_from}})) DIV 1000  -- ★21
       AND e.event_time <  TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', query1.period_to) DIV 1000  -- ★21
       AND e.event_time >= TIMESTAMPDIFF(MICROSECOND, '1970-01-01 00:00:00', {{scan_from}}) DIV 1000   -- same bound as a constant: lets MySQL read the index (event_type, event_time) first  -- ★21
),


-- ============================================================================
-- query2_check: keep only events not processed yet, and add the check columns (blacklist + 3 duplicate lookups)
-- ============================================================================
query2_check AS (
   SELECT
       query2_event.*,

       -- is_blacklisted: 1 = an active blacklist row blocks this client
       --                 for the whole program (point_task_bundle_id IS NULL) or for this bundle
       CASE WHEN EXISTS (
               SELECT 1
               FROM client_promotion_blacklist AS bl
               WHERE bl.enabled = 1
                 AND bl.promo_table = 'point_program'
                 AND bl.client_id = query2_event.client_id
                 AND bl.promo_config_id = query2_event.program_id
                 AND (bl.point_task_bundle_id IS NULL OR bl.point_task_bundle_id = query2_event.task_bundle_id)
           ) THEN 1 ELSE 0 END                      AS is_blacklisted,

       -- 3 duplicate checks: look the client's email / mobile phone / ID number up in newcomer_identity_block
       --   newcomer_identity_block is written by the account-closure project (not by this service, read only here):
       --   when a closure is approved, the closed account's phone, email and ID number are stored there.
       --   Accounts closed before this feature went live are NOT in the table → not checked (accepted, Nemo 2026-12-03).
       --   Only rows with enabled = 1 block. UNIQUE (unique_type, unique_key) → at most 1 row per lookup.
       --   Each check returns the id of the matching block row, NULL = not a duplicate.
       --   An empty key (no phone / no email / no ID number) is never a duplicate.

       -- dup_phone_block_id (signup / first_trade_demo only): unique_type = 0, unique_key = prefix + number, digits only
       --   example: prefix '+62', number '812-3456-7890' → '6281234567890'
       (   SELECT b.id
           FROM newcomer_identity_block AS b
           WHERE query2_event.event_type IN ('signup', 'first_trade_demo')  -- ★22
             AND REGEXP_REPLACE(CONCAT(IFNULL(query2_event.mobile_phone_prefix, ''), IFNULL(query2_event.mobile_phone, '')), '[^0-9]', '') <> ''
             AND b.unique_type = 0
             AND b.unique_key = REGEXP_REPLACE(CONCAT(IFNULL(query2_event.mobile_phone_prefix, ''), IFNULL(query2_event.mobile_phone, '')), '[^0-9]', '')
             AND b.enabled = 1
       )                                            AS dup_phone_block_id,

       -- dup_email_block_id (signup / first_trade_demo only): unique_type = 1, unique_key = email trimmed, lower case
       --   second_email is NOT used
       (   SELECT b.id
           FROM newcomer_identity_block AS b
           WHERE query2_event.event_type IN ('signup', 'first_trade_demo')  -- ★23
             AND TRIM(IFNULL(query2_event.email, '')) <> ''
             AND b.unique_type = 1
             AND b.unique_key = LOWER(TRIM(query2_event.email))
             AND b.enabled = 1
       )                                            AS dup_email_block_id,

       -- dup_id_block_id (kyc / ftd / first_trade_real only): unique_type = 2, unique_key = id_number trimmed, upper case
       --   id_type is NOT part of the key and an empty id_type does NOT skip the check
       --   (id_type is often empty in real data: 66 / 521 KYC clients on UAT, 2026-12-03)
       (   SELECT b.id
           FROM newcomer_identity_block AS b
           WHERE query2_event.event_type IN ('kyc', 'ftd', 'first_trade_real')  -- ★24
             AND TRIM(IFNULL(query2_event.id_number, '')) <> ''
             AND b.unique_type = 2
             AND b.unique_key = UPPER(TRIM(query2_event.id_number))
             AND b.enabled = 1
       )                                            AS dup_id_block_id

   FROM query2_event
   WHERE
       -- not processed yet in this task (any status): UNIQUE (client_id, task_id, event_type) in the log
       NOT EXISTS (
           SELECT 1 FROM point_task_newbie_log AS l
           WHERE l.client_id = query2_event.client_id
             AND l.task_id = query2_event.task_id
             AND l.event_type = query2_event.event_type
       )
       -- not rewarded yet for this event in ANY Newbie task (earlier campaigns included)
       -- status 1 = credited
       AND NOT EXISTS (
           SELECT 1 FROM point_task_newbie_log AS l2
           WHERE l2.client_id = query2_event.client_id
             AND l2.event_type = query2_event.event_type
             AND l2.status = 1
       )
),


-- ============================================================================
-- query2_dup: one duplicate reason + duplicate_client_id per event
-- ============================================================================
query2_dup AS (
   SELECT
       query2_check.*,
       -- dup_reason: signup / first_trade_demo check the phone first, then the email; kyc / ftd / first_trade_real check the ID number
       --   NULL = not a duplicate
       CASE
           WHEN query2_check.event_type IN ('signup', 'first_trade_demo')     AND query2_check.dup_phone_block_id IS NOT NULL THEN 'DUPLICATE_MOBILE_PHONE'  -- ★25
           WHEN query2_check.event_type IN ('signup', 'first_trade_demo')     AND query2_check.dup_email_block_id IS NOT NULL THEN 'DUPLICATE_EMAIL'  -- ★25
           WHEN query2_check.event_type IN ('kyc', 'ftd', 'first_trade_real') AND query2_check.dup_id_block_id IS NOT NULL    THEN 'DUPLICATE_ID'  -- ★25
           ELSE NULL
       END                                          AS dup_reason,
       -- duplicate_client_id: the closed account that owned the phone / email / ID number
       --   = newcomer_identity_block.client_id of the matching row (trace only; can be NULL even when dup_reason is set)
       (   SELECT b.client_id
           FROM newcomer_identity_block AS b
           WHERE b.id = CASE WHEN query2_check.event_type IN ('signup', 'first_trade_demo')  -- ★26
                             THEN COALESCE(query2_check.dup_phone_block_id, query2_check.dup_email_block_id)
                             ELSE query2_check.dup_id_block_id END
       )                                            AS duplicate_client_id
   FROM query2_check
)


-- ============================================================================
-- FINAL = Query 2: decide the result of each event. Checks in this order, first match wins.
-- Later steps read these rows as query2.xxx
-- Rows with status = 0 are still logged (step 6), so they are never evaluated again.
-- ============================================================================
SELECT
   query2_dup.*,
   CASE
       WHEN query2_dup.event_enabled = 0                   THEN 0   -- per-event switch off → not credited
       WHEN query2_dup.is_blacklisted = 1                  THEN 0   -- blacklisted → not credited
       WHEN query2_dup.dup_reason IS NOT NULL              THEN 0   -- duplicate (phone / email for signup / first_trade_demo, ID number for kyc / ftd / first_trade_real) → not credited
       ELSE 1                                                       -- passed all checks → credited
   END AS status,
   CASE
       WHEN query2_dup.event_enabled = 0                   THEN 'EVENT_DISABLED'
       WHEN query2_dup.is_blacklisted = 1                  THEN 'CLIENT_BLACKLISTED'
       WHEN query2_dup.dup_reason IS NOT NULL              THEN query2_dup.dup_reason   -- DUPLICATE_MOBILE_PHONE / DUPLICATE_EMAIL / DUPLICATE_ID
       ELSE NULL
   END AS reason_code,
   CASE
       WHEN query2_dup.event_enabled = 0
         OR query2_dup.is_blacklisted = 1
         OR query2_dup.dup_reason IS NOT NULL              THEN 0
       ELSE query2_dup.point_config                                 -- coin of the event, taken from the task config now
   END AS point_earned

FROM query2_dup
ORDER BY query2_dup.task_id ASC, query2_dup.event_time ASC
```

Next → step 4.1, step 4.2

#### Step 4.1

IF Query 2 returns > 0 rows

→ go to step 5

Next → step 5

#### Step 4.2

IF Query 2 returns 0 rows

→ end this run

*(this path ends here)*

> **Scope:** From here to step 12:  for each client_id in Query 2,  ONE transaction PER CLIENT  (READ COMMITTED)

### Step 5

Goal: lock all available lots (`point_balance > 0`, not expired) of this {{client_id}} in `point_lot`

Why: not needed for correct numbers. It keeps the same lock order as redeem (lots → balance), and redeem / refund of this client wait until the new coin is committed

```sql
-- First statement of the transaction. Same SQL as PointLotMapper.listAvailableForUpdate (used by redeem).
SELECT *
FROM point_lot
WHERE client_id = {{client_id}}
  AND point_balance > 0
  AND (point_expiration_time IS NULL OR point_expiration_time > {{now_utc}})
ORDER BY (point_expiration_time IS NULL) ASC, point_expiration_time ASC, id ASC
FOR UPDATE
```

Next → step 6

### Step 6

Goal: insert 1 row in `point_task_newbie_log` for each row of this client in Query 2

Why: every processed event (credited or not) has a log row, so it is never processed again

> **Important, before you code this step**
> ⚠️ REQUIRED: `point_task_newbie_log` needs UNIQUE KEY `uk_client_task_event (client_id, task_id, event_type)` (in the DDL of Story 2).
> Use a plain INSERT (no INSERT IGNORE / ON DUPLICATE KEY). A duplicate-key error = error for this client → step 12.2.

**Insert new row (using data from query2)**

```text
1- id = Incremental unique ID
2- program_id = query2.program_id
3- task_bundle_id = query2.task_bundle_id
4- task_id = query2.task_id
5- client_id = query2.client_id
6- event_type = query2.event_type -- 'signup' / 'first_trade_demo' / 'kyc' / 'ftd' / 'first_trade_real'
7- event_time = query2.event_time -- UTC, datetime(3)
8- status = query2.status -- 1 = credited, 0 = not credited (reason in reason_code)
9- reason_code = query2.reason_code -- NULL when status = 1
10- point_config = query2.point_config -- coin configured for this event at processing time
11- point_earned = query2.point_earned -- 0 when status = 0
12- point_expiration_window = query2.point_expiration_window -- validity days at processing time
13- point_expiration_time = CASE WHEN query2.status = 1
     THEN DATE({{now_utc}} + INTERVAL query2.tz_minutes MINUTE)   -- day of this run, in task timezone
          + INTERVAL query2.point_expiration_window DAY           -- + validity days
          + INTERVAL '23:59:59' HOUR_SECOND                       -- end of that day (task timezone)
          - INTERVAL query2.tz_minutes MINUTE                     -- task timezone → UTC
     ELSE NULL END
14- issue_time = CASE WHEN query2.status = 1 THEN {{now_utc}} ELSE NULL END -- start time of this run, not the commit time
15- lot_id = NULL -- filled in step 10
16- duplicate_client_id = query2.duplicate_client_id -- newcomer_identity_block.client_id of the matching row; set whenever a duplicate was found, even if another reason_code won; NULL when no duplicate (or the block row has no client_id)
17- create_date = {{now_utc}}
18- update_date = {{now_utc}}
```

Next → step 7

> **Scope:** From this step  only log rows with **status = 1** (credited)  get a lot / ledger / balance

### Step 7

Goal: set {{credited_log_ids}} = id of the log rows inserted in step 6 with `status = 1`

Next → step 7.1, step 7.2

#### Step 7.1

IF {{credited_log_ids}} is not empty

→ go to step 8

Next → step 8

#### Step 7.2

IF {{credited_log_ids}} is empty

→ go to step 12

Next → step 12

### Step 8

Goal: insert 1 row in `point_lot` for each log row in {{credited_log_ids}}

> **Important, before you code this step**
> Table `point_lot` already has UNIQUE KEY `uk_task_log (task_log_table, task_log_id)` → one log row = at most one lot. No change needed.

**Insert new row (using data from the log rows in {{credited_log_ids}})**

```text
1- id = Incremental unique ID
2- task_log_table = 'point_task_newbie_log'
3- task_log_id = point_task_newbie_log.id
4- source_type = 1 -- 1 = from a task log (2 = manual adjust)
5- client_id = point_task_newbie_log.client_id
6- cash_value_per_point_unit = 0 -- Newbie does not store a cash value per coin
7- point_earned = point_task_newbie_log.point_earned
8- point_balance = point_task_newbie_log.point_earned -- new lot: balance = earned
9- point_expiration_time = point_task_newbie_log.point_expiration_time -- already computed in step 6
10- exp_earned = 0 -- Newbie gives no EXP
11- diamond_earned = 0
12- diamond_balance = 0
13- diamond_expiration_time = NULL
14- create_date = {{now_utc}}
15- create_user = 'system'
16- update_date = {{now_utc}}
17- update_user = 'system'
18- archive_at = NULL -- filled later by the existing lot-expiry job
```

Next → step 9

### Step 9

Goal: insert 1 row in `point_ledger` for each lot created in step 8

**Insert new row (using data from the new row just created in table point_lot)**

```text
1- id = Incremental unique ID
2- client_id = point_lot.client_id
3- lot_id = point_lot.id
4- source_type = 1 -- 1 = task
5- type = 1 -- 1 = EARN (money in, +)
6- point_amount = point_lot.point_earned
7- exp_amount = 0
8- diamond_amount = 0
9- redemption_id = NULL
10- cash_value_per_point_unit = point_lot.cash_value_per_point_unit -- = 0
11- external_system = NULL
12- external_id = NULL
13- remark = NULL
14- point_balance_before = 0 -- balance of the lot before: new lot → 0
15- point_balance_after = point_lot.point_earned -- balance of the lot after
16- diamond_balance_before = 0
17- diamond_balance_after = 0
18- create_date = {{now_utc}}
19- create_user = 'system'
```

Next → step 10

### Step 10

Goal: set `lot_id` of each credited log (step 6) to its lot (step 8) in `point_task_newbie_log`

Why: links the log to its lot (audit / coin history)

```sql
UPDATE point_task_newbie_log AS log
INNER JOIN point_lot AS lot
   ON  lot.task_log_table = 'point_task_newbie_log'
   AND lot.task_log_id    = log.id
SET
   log.lot_id      = lot.id                         -- link the credited log to its lot (one log = one lot)
   , log.update_date = {{now_utc}}
WHERE
   log.id IN ({{credited_log_ids}})                 -- only the log rows of this client credited in step 8
   AND log.lot_id IS NULL
```

Next → step 11

### Step 11

Goal: add the credited coin to this client's balance in `point_client_coin_snapshot` (upsert)

{{amount}} = SUM(`point_lot.point_earned`) of the lots created in step 8

```sql
-- Copied from the existing code: PointClientCoinSnapshotMapper.applyEarn (same SQL as Trading and Check-in).
-- Run once for this client. Skip when {{amount}} = 0 (same as PointClientCoinSnapshotServiceImpl.applyEarn).

INSERT INTO point_client_coin_snapshot
   (client_id, coin_balance, coin_lifetime, first_earn_ledger_id, create_date, update_date)
VALUES (
   {{client_id}},
   -- first time this client gets a snapshot row: compute everything from lots / ledger
   -- (the lot and ledger of step 8 / step 9 are already included)
   (SELECT COALESCE(SUM(point_balance), 0) FROM point_lot
     WHERE client_id = {{client_id}} AND point_balance > 0
       AND (point_expiration_time IS NULL OR point_expiration_time > NOW())),   -- coin_balance: coin not expired yet
   (SELECT COALESCE(SUM(point_amount), 0) FROM point_ledger
     WHERE client_id = {{client_id}} AND type = 1 AND point_amount > 0),        -- coin_lifetime: all coin ever earned (EARN)
   (SELECT MIN(id) FROM point_ledger
     WHERE client_id = {{client_id}} AND type = 1 AND point_amount > 0),        -- first_earn_ledger_id: first EARN ledger
   NOW(), NOW()
)
ON DUPLICATE KEY UPDATE
   -- client already has a snapshot row: just add the coin of this run
   coin_balance  = coin_balance  + {{amount}},
   coin_lifetime = coin_lifetime + {{amount}},
   first_earn_ledger_id = CASE WHEN first_earn_ledger_id > 0 THEN first_earn_ledger_id   -- keep the first one
                               ELSE (SELECT MIN(id) FROM point_ledger
                                     WHERE client_id = {{client_id}} AND type = 1 AND point_amount > 0) END,
   update_date = NOW()
```

Next → step 12

### Step 12

Goal: close this client's transaction

Next → step 12.1, step 12.2

#### Step 12.1

IF steps 6–11 all succeeded

→ COMMIT

Next → step 13

#### Step 12.2

IF any of steps 6–11 failed

→ ROLLBACK this client only + Telegram alert

Why: one bad client does not block the others. The next run reads this client's events again, because they still have no log row

Next → step 13

### Step 13

Goal: move to the next client in Query 2

Next → step 13.1, step 13.2

#### Step 13.1

IF Query 2 has another client

→ back to step 5 for that client

Next → step 5

#### Step 13.2

IF no more clients in Query 2

→ end this run

*(this path ends here)*
