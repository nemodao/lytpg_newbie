# Story 3: Add Index (suggested) · bo_customer_event + crm_customer_base

Part of the HSB Loyalty Newbie Task brief. Read `00-overview.md` (context, how to read this brief) and `01-data.md` (tables) first.
Source: https://nemodao.github.io/lytpg_newbie/ (tab 3 Canvas). Generated 2026-11-27.

### Task 1

- Add index **“idx_event_type_time”** on `bo_customer_event (event_type, event_time)` (used by Story 7 Query 2; small table, so suggested only)

### Task 2

- Add functional index **“idx_clientbase_id_number”** on `TRIM(id_number)` (MySQL 8.0.13+)

### SQL

- 01-data.md → 2.4
