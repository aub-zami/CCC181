# Week 6 Queries & Verification

## 1. Staff Dashboard 3-Table JOIN & Scalar Subquery (`WAITING_LIST`)
- **Requirement:** FR-03, FR-06, FR-07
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

---

## 2. Live Queue Position Window Function (`POSITION`)
- **Requirement:** FR-04, FR-08
- **Design:** Uses a CTE (`WITH line AS (...)`) with `ROW_NUMBER() OVER (PARTITION BY service_id ORDER BY created_at, id)` and `COUNT(*) OVER (PARTITION BY service_id)` so rankings are computed per service before filtering by `:ticket_id`.
- **Verification:** Tested on `/queue/<id>` and `/queue/<id>/status.json` with waiting tickets in *PE Uniform Sizing & Payment*; positions updated dynamically (`1 of 4`, `2 of 4`) without full-page reloads.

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

---

## 3. Staff Analytics & Reports (`/staff/reports`)
- **Requirement:** FR-09, FR-10
- **Daily Summary (`DAILY_SUMMARY`):** Aggregates daily throughput (`joined`, `served`, `no_show`, `left_queue`, and `served_pct`) in `'Asia/Manila'` local time using a CTE and `COUNT(*) FILTER (WHERE ...)`.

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

- **Today's Service Volume (`SERVICES_TODAY`):** Uses a `LEFT JOIN` with the `'Asia/Manila'` date filter inside the `ON` clause so PE uniform services with `0` tickets today are preserved instead of dropped.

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

- **Custom Persona Query (`SERVICE_DROPOFF_RATE`):** Answers Staff persona Maria Claria's question on no-show and early-leave rates per service using `LEFT JOIN`, `GROUP BY`, `FILTER`, and `NULLIF` division protection:
  - *PE Uniform Claiming / Pickup:* `2` total tickets (`0` served, `0` no-show, `1` left) $\rightarrow$ `50.0%` drop-off rate.
  - *PE Uniform Sizing & Payment:* `9` total tickets (`3` served, `0` no-show, `1` left) $\rightarrow$ `11.1%` drop-off rate.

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

---

## 4. Hand-Checked Verification (Expected vs. Actual)

| Query | Expected (by hand) | Actual | Match? |
| :--- | :--- | :--- | :--- |
| Daily summary (`2026-12-02`) | `joined 5, served 2, no-show 0, left 1, 40.0%` | `joined 5, served 2, no-show 0, left 1, 40.0%` | Yes |
| Today by service (`2026-12-02`) | `PE Uniform Sizing & Payment 4, PE Uniform Claiming / Pickup 1` | `PE Uniform Sizing & Payment 4, PE Uniform Claiming / Pickup 1` | Yes |
| Drop-off rate by service (all-time) | `Claiming / Pickup: 2 total, 0 served, 0 no-show, 1 left (50.0%); Sizing & Payment: 9 total, 3 served, 0 no-show, 1 left (11.1%)` | `Claiming / Pickup: 2 total, 0 served, 0 no-show, 1 left (50.0%); Sizing & Payment: 9 total, 3 served, 0 no-show, 1 left (11.1%)` | Yes |