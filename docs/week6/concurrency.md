# Week 6 Concurrency & Transactions (`FOR UPDATE SKIP LOCKED`)

## 1. Two-Terminal `psql` Test (`service_id = 2`: PE Uniform Sizing & Payment)

Before starting the test, `service_id = 2` had 6 waiting tickets (`3, 4, 5, 6, 8, 9`) in `tickets`.

### Test A: `FOR UPDATE` 
Both terminals ran the same transaction on `service_id = 2`:

```sql
BEGIN;
SELECT id FROM tickets WHERE service_id = 2 AND status = 'waiting'
ORDER BY created_at, id LIMIT 1 FOR UPDATE;
```

**What happened:**
- **Terminal 1** immediately returned ticket `id = 3` and held an exclusive row lock on it.
- **Terminal 2** froze/waited with no output because ticket `3` was locked by Terminal 1.
- Only after typing `COMMIT;` in **Terminal 1** did **Terminal 2** unblock and return `id = 3`.

**Copied Terminal Output:**
```text
-- Terminal 1
uniqueue=# BEGIN;
BEGIN
uniqueue=*# SELECT id FROM tickets WHERE service_id = 2 AND status = 'waiting'
uniqueue-*# ORDER BY created_at, id LIMIT 1 FOR UPDATE;
 id
----
  3
(1 row)

uniqueue=*# COMMIT;
COMMIT

-- Terminal 2 (waited until Terminal 1 committed)
uniqueue=# BEGIN;
BEGIN
uniqueue=*# SELECT id FROM tickets WHERE service_id = 2 AND status = 'waiting'
uniqueue-*# ORDER BY created_at, id LIMIT 1 FOR UPDATE;
 id
----
  3
(1 row)

uniqueue=*# COMMIT;
COMMIT
```

---

### Test B: `FOR UPDATE SKIP LOCKED` 
Both terminals ran the same query with `SKIP LOCKED` appended:

```sql
BEGIN;
SELECT id FROM tickets WHERE service_id = 2 AND status = 'waiting'
ORDER BY created_at, id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

**What happened:**
- **Terminal 1** locked and returned ticket `id = 3`.
- While Terminal 1 was still uncommitted, **Terminal 2** did **not** wait—it skipped the locked row (`3`) and immediately returned the next oldest waiting ticket, `id = 4`.
- Both terminals then ran `COMMIT;` to release their locks.

**Copied Terminal Output:**
```text
-- Terminal 1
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

-- Terminal 2 (returned immediately without waiting)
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

---

## 2. Race Conditions in UniQueue

In a busy campus PE uniform distribution queue, two concurrent race conditions can corrupt the line if handled only in Python:

1. **Two PE staff pressing "Call next" at the exact same moment (Multi-counter service)**
   - **The race:** Without locking, Staff Counter 1 and Staff Counter 2 both read the oldest waiting ticket (`#3`) before either commits `status = 'called'`. Both counters call the same student, while ticket `#4` gets ignored until the next click.
   - **Protection — Row lock (`FOR UPDATE SKIP LOCKED`):** `queries.call_next(service_id)` wraps the lookup and status update in a short SQLAlchemy transaction using `.with_for_update(skip_locked=True)`. PostgreSQL locks `#3` for Counter 1 and hands `#4` directly to Counter 2, releasing locks immediately on `db.session.commit()`.

2. **Double-clicking "Join Queue" or submitting duplicate student records on slow campus Wi-Fi**
   - **The race:** If a student taps the submit button twice in rapid succession, two simultaneous `POST` requests can both pass an application-level "does this student already exist?" check before either inserts a row, resulting in duplicate user rows or duplicate active tickets for the same person.
   - **Protection — `UNIQUE` constraint:** A database-level `UNIQUE` constraint (such as `UNIQUE (student_id)` on `users`, and/or a partial unique index on active tickets per user and service) guarantees PostgreSQL rejects the second concurrent `INSERT` with an `IntegrityError` instead of silently storing duplicate records.

Using **both**—a row lock (`FOR UPDATE SKIP LOCKED`) for competing updates to existing queue rows, and a `UNIQUE` constraint for competing inserts—protects UniQueue across both staff and student workflows.