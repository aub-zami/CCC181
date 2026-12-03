# UniQueue — Week 6 Initial Presentation Plan (7 Minutes)

**Presenter:** Obrenah Z. Mendoza (`2024-1117`, CS3B)  
**App:** UniQueue — PE Uniform Queue Management System  
**Repository:** https://github.com/aub-zami/CCC181

## 7-Minute Run of Show

| Time | Part | What I will show |
| --- | --- | --- |
| 1 min | **Problem** | Long, disorganized lines during PE uniform sizing, payment, and claiming; student and staff personas; UniQueue MVP scope |
| 2 min | **User flow** | Join the queue on a phone-width browser screen, check live position on **My Place**, then switch to the Staff Dashboard to **Call next** and **Serve** |
| 1 min | **Data** | ERD overview, live `tickets` row in `psql`, and the **Reports** page (7-day summary, today by service, and persona report) |
| 2 min | **API** | Run the 20-request **UniQueue** Postman collection (39/39 assertions passing), then send one failing request (`422` invalid ticket or `409` disallowed status transition) |
| 1 min | **Code** | Walk through `call_next()` in `queries.py` explaining `with_for_update(skip_locked=True)` and why both the web dashboard and API reuse it |

## Failure Plan

- Start Docker Desktop, run `docker compose up -d`, verify `flask --app app run --debug` is running, and seed fresh demo data **10 minutes before** my turn.
- Keep `psql`, Chrome (phone-width + staff dashboard tabs), and Postman open and ready so there is no switching delay.
- Keep all backup screenshots (`dashboard.png`, `my-place.png`, `reports.png`, `api-success.png`, `api-error.png`, `postman-runner.png`) open in `docs/week6/screenshots/` in case the network, Docker, or Postman fails live.

## Prepared Answers to Likely Questions

- **Data — Why these tables and keys? What happens on delete?**  
  `users`, `services`, and `tickets` separate people, PE uniform counters, and queue entries so student info and service names are never duplicated. `tickets.user_id` and `tickets.service_id` are foreign keys with `ON DELETE RESTRICT`, so PostgreSQL refuses to delete a user or service that still has ticket history instead of leaving orphan rows.

- **Queries — Walk me through this join. Where is your index used?**  
  `WAITING_LIST` joins `tickets`, `users`, and `services` in one `SELECT` using bound parameters (`:service_id`) instead of hitting the database per row (fixing the N+1 problem). The partial composite index `ix_tickets_waiting` on `(service_id, created_at) WHERE status = 'waiting'` is used by PostgreSQL for the waiting line and position queries, replacing a full `Seq Scan` with an index scan.

- **Concurrency — What if two users do this at the same moment?**  
  If two staff members click **Call next** at the same time, `FOR UPDATE SKIP LOCKED` locks the oldest waiting ticket for the first transaction and makes the second transaction immediately skip it and claim the next ticket in line—so two staff never call the same student.

- **API design — Why this status code? Why PATCH and not PUT?**  
  `201 Created` (with a `Location` header) means a new resource was created; `204 No Content` confirms deletion with no body; `400` means malformed JSON or an unknown query parameter; `422` means valid JSON that failed field validation; `409` means the request conflicts with the ticket's current state (e.g., serving a `waiting` ticket). I used `PATCH` because we are partially updating only the `status` field (or selected service fields) rather than replacing the entire resource like `PUT`.

- **Validation — What stops bad data if someone skips your form?**  
  All validation and state-transition rules live on the server in `api.py` (`validate_ticket`, `NEXT` state machine) and in PostgreSQL constraints (`NOT NULL`, `UNIQUE`, foreign keys, `CHECK` constraints). Even if someone bypasses the HTML form and sends raw requests via Postman or curl, the server rejects invalid fields with `422` and illegal transitions with `409`.

- **Process — Show the issue, branch, and pull request for this feature.**  
  All Week 6 work is tracked under GitHub Issue `#6`, developed on branch `feature/week6-api` with checkpoint commits, reviewed and merged via a pull request into `main`, and tagged `week6`.