# UniQueue REST API (`/api/v1`)

Base URL (local development): `http://127.0.0.1:5000`

All requests with a body expect `Content-Type: application/json`, and all responses return `application/json`. Timestamps use ISO 8601 format with timezone offsets.

## Error Format

Every API error (`400`, `404`, `405`, `409`, `422`, `500`) uses the same JSON structure. Validation errors (`422`) include an `errors` object keyed by field name:

```json
{
  "title": "Invalid ticket.",
  "status": 422,
  "errors": {
    "email": "Enter a valid email address.",
    "student_id": "Required, up to 20 characters."
  }
}
```

## Endpoints Overview

| Method and path | Purpose | Success | Errors | Requirement |
| --- | --- | --- | --- | --- |
| `GET /api/v1/services` | List active PE uniform services | 200 | 405 | FR-01 |
| `POST /api/v1/services` | Create a new service counter | 201 | 400, 409, 422 | FR-07 |
| `PATCH /api/v1/services/{id}` | Update a service's name, average wait, or active status | 200 | 404, 409, 422 | FR-07 |
| `GET /api/v1/tickets` | List tickets, filtered and paged | 200 | 400 | FR-03 |
| `POST /api/v1/tickets` | Join the queue | 201 | 400, 422 | FR-01, FR-06 |
| `GET /api/v1/tickets/{id}` | Get one ticket with its live queue position | 200 | 404 | FR-02 |
| `PATCH /api/v1/tickets/{id}` | Change ticket status (call, serve, no-show, leave) | 200 | 404, 409, 422 | FR-04, FR-05 |
| `DELETE /api/v1/tickets/{id}` | Remove a ticket | 204 | 404 | FR-06 |
| `POST /api/v1/services/{id}/call-next` | Safely call the oldest waiting ticket for a service | 200 | 404, 409 | FR-03 |

---

### `GET /api/v1/services`

List all active services ordered alphabetically by name.

**Parameters:** None

**200 OK**

```json
[
 {
        "active": true,
        "avg_minutes": 5,
        "id": 2,
        "name": "PE Uniform Claiming / Pickup"
    },
    {
        "active": true,
        "avg_minutes": 10,
        "id": 1,
        "name": "PE Uniform Sizing & Payment"
    },
    {
        "active": true,
        "avg_minutes": 5,
        "id": 3,
        "name": "Test Counter 1796265840"
    },
    {
        "active": true,
        "avg_minutes": 8,
        "id": 4,
        "name": "Test Counter 1796265859"
    }
]
```

**405 Method Not Allowed** (`DELETE /api/v1/services`)

```json
{
    "status": 405,
    "title": "Method Not Allowed"
}
```

---

### `POST /api/v1/services` 

Create a new service counter.

**Body**

```json
{
    "name": "Test Counter 1796266889",
    "avg_minutes": 5,
    "active": true
}
```

**201 Created** · `Location: /api/v1/services`

```json
{
    "active": true,
    "avg_minutes": 5,
    "id": 5,
    "name": "Test Counter 1796266889"
}
```

**422 Unprocessable**

```json
{
    "errors": {
        "avg_minutes": "Must be an integer between 1 and 240.",
        "name": "Required, up to 80 characters."
    },
    "status": 422,
    "title": "Invalid service."
}
```

---

### `PATCH /api/v1/services/{service_id}`

Update an existing service's `name`, `avg_minutes`, or `active` flag.

**Path Parameters**
- `service_id` (integer, required): ID of the service to update

**Body**

```json
{
    "avg_minutes": 8
}
```

**200 OK**

```json
{
    "active": true,
    "avg_minutes": 8,
    "id": 5,
    "name": "Test Counter 1796266889"
}
```

**404 Not Found** (`PATCH /api/v1/services/999999`)

```json
{
    "status": 404,
    "title": "Not Found"
}
```

---

### `GET /api/v1/tickets`

List tickets filtered by status and optional service, ordered by `created_at, id` with pagination.

**Query Parameters**
- `status` (optional, default `waiting`): `waiting`, `called`, `served`, `no-show`, or `left`
- `service_id` (optional, integer): filter tickets to one service
- `limit` (optional, integer, default `20`, range `1`–`100`)
- `offset` (optional, integer, default `0`, minimum `0`)

**200 OK** ''(`GET /api/v1/tickets?status=waiting&service_id=5`)''

```json
{
    "items": [
        {
            "called_at": null,
            "created_at": "2026-12-03T03:01:29.580370+00:00",
            "id": 4,
            "in_line": 1,
            "position": 1,
            "service": "Test Counter 1796266889",
            "service_id": 5,
            "status": "waiting"
        }
    ],
    "limit": 20,
    "offset": 0,
    "total": 1
}
```

**400 Bad Request** (`GET /api/v1/tickets?status=nope`)

```json
{
    "status": 400,
    "title": "Unknown status 'nope'."
}
```

---

### `POST /api/v1/tickets`

Join the queue for an active service. Creates a new user record if the email is not registered yet.

**Body**

```json
{
    "name": "Ana Cruz",
    "email": "ana.test@ustp.edu.ph",
    "student_id": "2024-00112",
    "service_id": 5
}
```

**201 Created** · `Location: /api/v1/tickets/4`

```json
{
    "called_at": null,
    "created_at": "2026-12-03T03:01:29.580370+00:00",
    "id": 4,
    "in_line": 1,
    "position": 1,
    "service": "Test Counter 1796266889",
    "service_id": 5,
    "status": "waiting"
}
```

**422 Unprocessable**

```json
{
    "errors": {
        "email": "Enter a valid email address.",
        "service_id": "No such service.",
        "student_id": "Required, up to 20 characters."
    },
    "status": 422,
    "title": "Invalid ticket."
}
```

---

### `GET /api/v1/tickets/{ticket_id}`

Get a single ticket with its current `position` and `in_line` count (`null` when no longer waiting).

**Path Parameters**
- `ticket_id` (integer, required): ID of the ticket

**200 OK** (`GET /api/v1/tickets/4`)

```json
{
    "called_at": null,
    "created_at": "2026-12-03T03:01:29.580370+00:00",
    "id": 4,
    "in_line": 1,
    "position": 1,
    "service": "Test Counter 1796266889",
    "service_id": 5,
    "status": "waiting"
}
```

**404 Not Found** (`GET /api/v1/tickets/999999`)

```json
{
    "status": 404,
    "title": "Not Found"
}
```

---

### `PATCH /api/v1/tickets/{ticket_id}`

Change a ticket's status following allowed transitions (`waiting` → `called` or `left`; `called` → `served`, `no-show`, or `waiting`).

**Path Parameters**
- `ticket_id` (integer, required): ID of the ticket

**Body**

```json
{ "status": "called" }
```

**200 OK**

```json
{
    "called_at": "2026-12-03T03:01:29.786159+00:00",
    "created_at": "2026-12-03T03:01:29.580370+00:00",
    "id": 4,
    "in_line": null,
    "position": null,
    "service": "Test Counter 1796266889",
    "service_id": 5,
    "status": "called"
}
```

**409 Conflict** (attempting `{"status": "served"}` while still `waiting`)

```json
{
    "status": 409,
    "title": "Cannot go from waiting to served."
}
```

---

### `DELETE /api/v1/tickets/{ticket_id}`

Remove a ticket from the queue.

**Path Parameters**
- `ticket_id` (integer, required): ID of the ticket

**204 No Content**

*(Empty response body)*

**404 Not Found** (`DELETE /api/v1/tickets/4` after deletion)

```json
{
    "status": 404,
    "title": "Not Found"
}
```

---

### `POST /api/v1/services/{service_id}/call-next`

Atomically lock and call the oldest waiting ticket for the specified service using `FOR UPDATE SKIP LOCKED`.

**Path Parameters**
- `service_id` (integer, required): ID of the service

**200 OK**

```json
{
    "called_at": "2026-12-03T03:01:29.957537+00:00",
    "created_at": "2026-12-03T03:01:29.911982+00:00",
    "id": 5,
    "in_line": null,
    "position": null,
    "service": "Test Counter 1796266889",
    "service_id": 5,
    "status": "called"
}
```

**409 Conflict** (no tickets waiting for this service)

```json
{
    "status": 409,
    "title": "No one is waiting for this service."
}
```