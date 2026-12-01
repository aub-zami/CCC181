# Week 6 Queries & Verification

## 1. Staff Dashboard 3-Table JOIN (`WAITING_LIST`)
* **Requirement:** FR-03, FR-06
* **N+1 `SELECT` Statement Count (single `/staff` page load with `SQLALCHEMY_ECHO=1`):**
  * **Before (Week 4 ORM loop):** 8 `SELECT` statements (for 4 active tickets)
  * **After (Week 6 3-table `JOIN`):** 4 `SELECT` statements (1 `JOIN` query for the queue + 1 for services + 2 per-service counts; zero per-user N+1 queries)
* **Row-Count Check:** `SELECT count(*) FROM tickets WHERE status IN ('waiting', 'called');` returned `4`, matching the `4` rows displayed on `/staff`.