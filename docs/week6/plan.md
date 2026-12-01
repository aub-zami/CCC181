# Week 6 Plan: Advanced Queries & REST API (UniQueue)

## 1a. Questions the App Must Answer

| Question | Who asks | Requirement | Kind of query |
| --- | --- | --- | --- |
| Who is waiting, with their student name, ID, and service? | Staff (Maria Claria) | FR-03 | JOIN of three tables (`tickets`, `users`, `services`) |
| What number am I in line, out of how many waiting for my service? | Student (Juane dela Craige) | FR-02 | Window function (`ROW_NUMBER` and `COUNT` over partition) |
| How many students joined, were served, marked no-show, or left each day? | Staff (Maria Claria) | FR-10 | Aggregate with `FILTER`, inside a CTE |
| Which PE uniform services had tickets today, including ones with zero tickets? | Staff (Maria Claria) | FR-10 | `LEFT JOIN` with `GROUP BY` |
| Which waiting students have been waiting longer than average? | Staff (Maria Claria) | FR-03 | Scalar subquery |
| What is the no-show and drop-off rate per uniform service (Sizing, Payment, Pickup)? | Staff (Maria Claria) | FR-10 | Custom persona report: `LEFT JOIN` + `GROUP BY` + `FILTER` |

---

## 1b. REST API Endpoints (`/api/v1`)

| Method and path | Purpose | Success | Errors | Requirement |
| --- | --- | --- | --- | --- |
| `GET /api/v1/services` | List active PE uniform services (Sizing, Payment, Pickup) | 200 | | FR-01 |
| `GET /api/v1/tickets?status=waiting` | List tickets, filtered by status/service and paged | 200 | 400 | FR-03 |
| `POST /api/v1/tickets` | Join the queue (requires `name`, `email`, `student_id`, `service_id`) | 201 | 400, 422 | FR-01, FR-06 |
| `GET /api/v1/tickets/{id}` | Get one ticket with its live queue position | 200 | 404 | FR-02 |
| `PATCH /api/v1/tickets/{id}` | Change ticket status (`called`, `served`, `no-show`, `left`, `waiting`) | 200 | 404, 409, 422 | FR-04, FR-05 |
| `DELETE /api/v1/tickets/{id}` | Remove a mistaken or test ticket | 204 | 404 | FR-03 |
| `POST /api/v1/services/{id}/call-next` | Safely call the oldest waiting ticket for a specific service | 200 | 404, 409 | FR-03 |
| `POST /api/v1/services` | Create a new PE uniform service counter option | 201 | 400, 409, 422 | FR-07 |
| `PATCH /api/v1/services/{id}` | Rename, change average minutes, or toggle active status of a service | 200 | 404, 409, 422 | FR-07 |