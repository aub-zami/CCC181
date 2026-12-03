# Week 6 Report — UniQueue

## 1. Title Details

- **App Name:** UniQueue
- **Setting:** University PE Uniform Distribution Queue (Sizing & Payment, Claiming / Pickup)
- **Full Name:** Obrenah Z. Mendoza
- **Student ID:** 2024-1117
- **Section:** CS3B
- **Date:** December 3, 2026
- **Pull Request:** https://github.com/aub-zami/CCC181/pull/7

---

## 2. Plan

Before implementing the Week 6 SQL queries and REST API, I mapped the core operational questions from UniQueue's students and PE uniform staff to specific SQL patterns (3-table `JOIN`, window function, CTE with `FILTER`, `LEFT JOIN`, scalar subquery, and a custom persona drop-off report) and designed nine `/api/v1` endpoints covering services, tickets, status transitions, and concurrent `call-next`.

- [Week 6 Plan (`docs/week6/plan.md`)](plan.md)
- [REST API Documentation (`docs/api.md`)](../api.md)

---

## 3. Queries

### Staff Dashboard 3-Table JOIN & Scalar Subquery (`WAITING_LIST`)

- **Requirements:** FR-03, FR-06
- **N+1 `SELECT` Statement Count (single `/staff` page load with `SQLALCHEMY_ECHO=1`):**
  - **Before (Week 4 ORM loop):** 8 `SELECT` statements (for 4 active tickets; 1 extra `SELECT ... FROM users` per row)
  - **After (Week 6 3-table `JOIN`):** 4 `SELECT` statements (1 `JOIN` query for the queue + 1 for services + 2 per-service counts; zero per-user N+1 queries)
- **Row-Count Check:** `SELECT count(*) FROM tickets WHERE status IN ('waiting', 'called');` returned `4`, matching the `4` rows displayed on `/staff`.

```sql
SELECT t.id,
       u.name       AS person,
       u.student_id AS student_id,
       s.name       AS service,
       t.status,
       t.created_at,
       t.created_at < now() - (
           SELECT AVG(called_at - created_at)
           FROM tickets
           WHERE called_at IS NOT NULL
       ) AS waiting_long
FROM tickets t
JOIN users u    ON u.id = t.user_id
JOIN services s ON s.id = t.service_id
WHERE t.status IN ('waiting', 'called')
  AND (CAST(:service_id AS integer) IS NULL OR t.service_id = :service_id)
ORDER BY t.created_at, t.id;
```

![Staff Dashboard](screenshots/dashboard.png)

### Live Queue Position Window Function (`POSITION`)

- **Requirements:** FR-02
- **Design:** Uses a CTE (`WITH line AS (...)`) with `ROW_NUMBER() OVER (PARTITION BY service_id ORDER BY created_at, id)` and `COUNT(*) OVER (PARTITION BY service_id)` so rankings are computed per service before filtering by `:ticket_id`, with `id` breaking timestamp ties.

```sql
WITH line AS (
    SELECT id,
           ROW_NUMBER() OVER (PARTITION BY service_id ORDER BY created_at, id) AS position,
           COUNT(*)     OVER (PARTITION BY service_id)                         AS in_line
    FROM tickets
    WHERE status = 'waiting'
)
SELECT position, in_line FROM line WHERE id = :ticket_id;
```

![My Place](screenshots/my-place.png)

### Staff Analytics & Reports (`/staff/reports`)

- **Requirements:** FR-10

**Daily Summary (`DAILY_SUMMARY`):** Aggregates daily throughput (`joined`, `served`, `no_show`, `left_queue`, and `served_pct`) in `'Asia/Manila'` local time using a CTE and `COUNT(*) FILTER (WHERE ...)`.

```sql
WITH daily AS (
    SELECT (created_at AT TIME ZONE 'Asia/Manila')::date AS day,
           COUNT(*)                                     AS joined,
           COUNT(*) FILTER (WHERE status = 'served')    AS served,
           COUNT(*) FILTER (WHERE status = 'no-show')   AS no_show,
           COUNT(*) FILTER (WHERE status = 'left')      AS left_queue
    FROM tickets
    GROUP BY 1
)
SELECT day, joined, served, no_show, left_queue,
       ROUND(100.0 * served / joined, 1) AS served_pct
FROM daily
ORDER BY day DESC
LIMIT 7;
```

**Today's Service Volume (`SERVICES_TODAY`):** Uses a `LEFT JOIN` with the `'Asia/Manila'` date filter inside the `ON` clause so PE uniform services with `0` tickets today are preserved instead of dropped.

```sql
SELECT s.name,
       COUNT(t.id) AS tickets,
       AVG(t.called_at - t.created_at) AS avg_wait
FROM services s
LEFT JOIN tickets t
       ON t.service_id = s.id
      AND (t.created_at AT TIME ZONE 'Asia/Manila')::date
          = (now() AT TIME ZONE 'Asia/Manila')::date
GROUP BY s.name
ORDER BY tickets DESC, s.name;
```

**Staff Persona Report (`SERVICE_DROPOFF_RATE`):** Answers staff persona Maria Claria's question on no-show and early-leave rates per service using `LEFT JOIN`, `GROUP BY`, `FILTER`, and `NULLIF` division protection.

```sql
SELECT s.name                                                       AS service,
       COUNT(t.id)                                                  AS total_tickets,
       COUNT(t.id) FILTER (WHERE t.status = 'served')               AS served,
       COUNT(t.id) FILTER (WHERE t.status = 'no-show')              AS no_show,
       COUNT(t.id) FILTER (WHERE t.status = 'left')                 AS left_queue,
       COALESCE(
           ROUND(
               100.0 * COUNT(t.id) FILTER (WHERE t.status IN ('no-show', 'left'))
               / NULLIF(COUNT(t.id), 0),
               1
           ),
           0.0
       )                                                            AS dropoff_pct
FROM services s
LEFT JOIN tickets t ON t.service_id = s.id
GROUP BY s.id, s.name
ORDER BY dropoff_pct DESC, s.name;
```

![Reports Page](screenshots/reports.png)

---

## 4. Correctness

Hand-checked verification comparing manually counted expected values against the Reports page output:

| Query | Expected (by hand) | Actual | Match? |
| :--- | :--- | :--- | :--- |
| Daily summary (`2026-12-02`) | `joined 5, served 2, no-show 0, left 1, 40.0%` | `joined 5, served 2, no-show 0, left 1, 40.0%` | Yes |
| Today by service (`2026-12-02`) | `PE Uniform Sizing & Payment 4, PE Uniform Claiming / Pickup 1` | `PE Uniform Sizing & Payment 4, PE Uniform Claiming / Pickup 1` | Yes |
| Drop-off rate by service (all-time) | `Claiming / Pickup: 2 total, 0 served, 0 no-show, 1 left (50.0%); Sizing & Payment: 9 total, 3 served, 0 no-show, 1 left (11.1%)` | `Claiming / Pickup: 2 total, 0 served, 0 no-show, 1 left (50.0%); Sizing & Payment: 9 total, 3 served, 0 no-show, 1 left (11.1%)` | Yes |

---

## 5. Concurrency

### Two-Terminal `psql` Test (`service_id = 2`: PE Uniform Sizing & Payment)

Before starting, `service_id = 2` had 6 waiting tickets (`3, 4, 5, 6, 8, 9`).

- **Test A (`FOR UPDATE`):** Terminal 1 immediately locked and returned ticket `id = 3`. Terminal 2 blocked with no output until Terminal 1 ran `COMMIT;`, after which Terminal 2 unblocked and also returned `id = 3`.
- **Test B (`FOR UPDATE SKIP LOCKED`):** Terminal 1 locked and returned ticket `id = 3`. While Terminal 1 was still uncommitted, Terminal 2 did not wait—it skipped the locked row and immediately returned `id = 4`.

```text
-- Test B: Terminal 1
uniqueue=# BEGIN;
BEGIN
uniqueue=*# SELECT id FROM tickets WHERE service_id = 2 AND status = 'waiting'
uniqueue-*# ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
 id
----
  3
(1 row)

uniqueue=*# COMMIT;
COMMIT

-- Test B: Terminal 2 (returned immediately without waiting)
uniqueue=# BEGIN;
BEGIN
uniqueue=*# SELECT id FROM tickets WHERE service_id = 2 AND status = 'waiting'
uniqueue-*# ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
 id
----
  4
(1 row)

uniqueue=*# COMMIT;
COMMIT
```

### Race Conditions in UniQueue

1. **Two PE staff pressing "Call next" at the exact same moment:** Without locking, two counters read the same oldest ticket (`#3`) before either commits `status = 'called'`, calling the same student twice. `queries.call_next(service_id)` prevents this with a row lock (`.with_for_update(skip_locked=True)`) inside a short transaction so Counter 1 gets `#3` and Counter 2 immediately gets `#4`.
2. **Double-clicking "Join Queue" on slow campus Wi-Fi:** Two simultaneous `POST` requests can both pass an application-level existence check before either inserts, creating duplicate student records or duplicate active tickets. Database-level `UNIQUE` constraints (e.g., `UNIQUE (student_id)` / `UNIQUE (email)` on `users`) guarantee PostgreSQL rejects the second concurrent `INSERT` with an `IntegrityError`.

Full terminal output is recorded in [`docs/week6/concurrency.md`](concurrency.md).

---

## 6. Performance

Tested on 200,000+ generated rows in `tickets` using:

```sql
EXPLAIN ANALYZE
SELECT id FROM tickets
WHERE service_id = 2 AND status = 'waiting'
ORDER BY created_at, id;
```

### Before (No Custom Indexes)

```text
 Sort  (cost=5626.31..5651.20 rows=9955 width=12) (actual time=36.020..36.939 rows=9992 loops=1)
   Sort Key: created_at, id
   Sort Method: quicksort  Memory: 749kB
   ->  Seq Scan on tickets  (cost=0.00..4965.24 rows=9955 width=12) (actual time=0.056..30.008 rows=9992 loops=1)
         Filter: ((service_id = 2) AND ((status)::text = 'waiting'::text))
         Rows Removed by Filter: 190020
 Planning Time: 0.720 ms
 Execution Time: 37.335 ms
```

### After (`ix_tickets_waiting` Partial Composite Index)

```text
 Incremental Sort  (cost=0.35..3473.48 rows=10018 width=12) (actual time=0.088..9.603 rows=9992 loops=1)
   Sort Key: created_at, id
   Presorted Key: created_at
   Full-sort Groups: 313  Sort Method: quicksort  Average Memory: 26kB  Peak Memory: 26kB
   ->  Index Scan using ix_tickets_waiting on tickets  (cost=0.29..3022.67 rows=10018 width=12) (actual time=0.068..7.367 rows=9992 loops=1)
         Index Cond: (service_id = 2)
 Planning Time: 0.258 ms
 Execution Time: 10.174 ms
```

### Comparison

Before adding the index, PostgreSQL performed a `Seq Scan` over the entire `tickets` table, discarding 190,020 rows and sorting 9,992 rows in 749 kB of memory (**37.335 ms**). After adding `ix_tickets_waiting` on `(service_id, created_at) WHERE status = 'waiting'` (alongside `ix_tickets_user_id` and `ix_tickets_created_at`) via a reviewed Alembic migration, PostgreSQL switched to an `Index Scan` followed by a lightweight `Incremental Sort` (26 kB peak memory), cutting execution time to **10.174 ms** (~3.7x faster).

---

## 7. API

All nine endpoints are registered under `/api/v1` in `api.py` with dedicated serializers (`service_json`, `ticket_json`) and a single JSON error format (`{"title", "status", "errors"}`).

| Method and path | Purpose | Success | Errors | Requirement |
| --- | --- | --- | --- | --- |
| `GET /api/v1/services` | List active PE uniform services | 200 | 405 | FR-01 |
| `POST /api/v1/services` | Create a new service counter | 201 | 400, 409, 422 | FR-07 |
| `PATCH /api/v1/services/{id}` | Update a service's name, average wait, or active status | 200 | 404, 409, 422 | FR-07 |
| `GET /api/v1/tickets` | List tickets, filtered and paged | 200 | 400 | FR-03 |
| `POST /api/v1/tickets` | Join the queue | 201 | 400, 422 | FR-01, FR-06 |
| `GET /api/v1/tickets/{id}` | Get one ticket with its live queue position | 200 | 404 | FR-02 |
| `PATCH /api/v1/tickets/{id}` | Change ticket status (call, serve, no-show, leave) | 200 | 404, 409, 422 | FR-04, FR-05 |
| `DELETE /api/v1/tickets/{id}` | Remove a ticket | 204 | 404 | FR-03 |
| `POST /api/v1/services/{id}/call-next` | Safely call the oldest waiting ticket for a service | 200 | 404, 409 | FR-03 |

![API Success Response](screenshots/api-success.png)

![API Error Response](screenshots/api-error.png)

---

## 8. Tests

All 20 requests in [`docs/week6/uniqueue.postman_collection.json`](uniqueue.postman_collection.json) (covering at least one success and one failure request for every endpoint) passed all 42/42 post-response assertions in the Postman Collection Runner:

![Postman Collection Runner Results](screenshots/postman-runner.png)

---

## 9. Reflection

- **What was hardest:** Part 9 (API testing and documentation) was the hardest part of this activity. Navigating Postman's updated desktop interface—especially dealing with Workspace vs. Local Folder quirks, runner caching, and chaining variables across 20 requests—took much longer than building the Flask endpoints themselves. Copying and matching real API responses into `docs/api.md` also required careful verification.
- **One thing I would change before building the Flutter app:** I would include the student's `name` and `student_id` in `ticket_json` and add a `GET /api/v1/services/{id}` endpoint so the Flutter staff view can render waiting students in one request, and compute ticket positions in a single window query inside `GET /api/v1/tickets` instead of calling `queue_position()` per ticket.

---

## 10. Declaration

I used Gemini as an AI assistant to help debug Postman Collection Runner issues, verify alignment with the Week 6 specification, and format the Markdown documentation (`docs/api.md`, `docs/week6/demo-plan.md`, and `docs/week6/report.md`). All SQL queries, migrations, Flask routes, Postman test runs, and screenshots were executed and verified locally on my own machine.