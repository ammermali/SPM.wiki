# InteractiveItinerary — API Entrypoints

Base route: `/api/itineraries`

## Authentication (Placeholder)
Write endpoints and `DRAFT` visibility require the `X-User-Role` request header:
- `X-User-Role: Editor` — allowed to create drafts, manage stops, publish itineraries, and view `DRAFT`s.
- `X-User-Role: Viewer` — public/tourist role; receives `403 Forbidden` on write endpoints and `404 Not Found` on `DRAFT`s.
- Missing header — receives `401 Unauthorized` on protected endpoints; can still read `PUBLISHED` itineraries.

## Error Format (`ApiErrorResponse`)
`400`, `403`, `404`, and `409` responses return:
```json
{
  "status": 400,
  "error": "ValidationError",
  "message": "One or more validation errors occurred.",
  "errors": { "Title": ["Title cannot exceed 200 characters."] }
}
```

---

## Endpoints Overview

| Method | Route | Auth | Description |
|---|---|---|---|
| `POST` | `/api/itineraries/create` | `Editor` | Create a new itinerary in `DRAFT` status |
| `GET` | `/api/itineraries/{id}` | Public (`PUBLISHED`) / `Editor` (`DRAFT`) | Get an itinerary and its ordered stop IDs |
| `PATCH` | `/api/itineraries/{id}/publish` | `Editor` | Publish a `DRAFT` itinerary (becomes immutable) |
| `GET` | `/api/itineraries/{id}/stops` | Public (`PUBLISHED`) / `Editor` (`DRAFT`) | List stops of an itinerary in route `Position` order |
| `GET` | `/api/itineraries/{id}/stops/{stopId}` | Public (`PUBLISHED`) / `Editor` (`DRAFT`) | Get a single stop belonging to an itinerary |
| `POST` | `/api/itineraries/{id}/stops` | `Editor` | Add a geolocated stop to a `DRAFT` itinerary |
| `PUT` | `/api/itineraries/{id}/stops/{stopId}` | `Editor` | Edit a stop on a `DRAFT` itinerary |
| `DELETE` | `/api/itineraries/{id}/stops/{stopId}` | `Editor` | Unlink a stop from a `DRAFT` itinerary |
| `PATCH` | `/api/itineraries/{id}/stops/reorder` | `Editor` | Reorder stops of a `DRAFT` itinerary |
| `GET` | `/api/itineraries/published` | Public *(Planned — Story 3)* | Browse/filter `PUBLISHED` itineraries by `theme` / `geographicArea` |

---

## Endpoint Contracts

### `POST /api/itineraries/create`
Creates a new itinerary in `DRAFT` status with a system-assigned incremental `id`.

- **Request (`CreateItineraryDTO`):**
  ```json
  {
    "title": "Hidden Rome",
    "description": "Backstreet churches and courtyards.",
    "theme": "Architecture",
    "geographicArea": "Rome, Italy"
  }
  ```
- **Responses:**
  - `201 Created` (`Location: /api/itineraries/{id}`, `ItineraryDTO`)
  - `400 Bad Request` (`ValidationError`)
  - `401 Unauthorized` / `403 Forbidden`

---

### `GET /api/itineraries/{id}`
Retrieves an itinerary by `id` with its `stops` sorted by `Position`. `DRAFT` itineraries return `404 Not Found` unless `X-User-Role: Editor` is provided.

- **Responses:**
  - `200 OK` (`ItineraryDTO`):
    ```json
    {
      "id": 1,
      "title": "Hidden Rome",
      "description": "Backstreet churches and courtyards.",
      "theme": "Architecture",
      "stops": [2, 1],
      "status": 1,
      "createdAt": "2026-12-02T17:00:00Z",
      "updatedAt": "2026-12-02T17:15:00Z",
      "publishedAt": "2026-12-02T17:15:00Z",
      "geographicArea": "Rome, Italy"
    }
    ```
  - `404 Not Found`

---

### `PATCH /api/itineraries/{id}/publish`
Validates preconditions (non-blank `title` and `theme`, at least `2` distinct stops) and transitions the itinerary from `DRAFT` to `PUBLISHED` (`publishedAt` set in UTC). Once `PUBLISHED`, all write endpoints return `409 Conflict`.

- **Responses:** `200 OK` (`ItineraryDTO`), `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `GET /api/itineraries/{id}/stops`
Returns the ordered list of `StopDTO`s for an itinerary (`DRAFT` hidden from non-`Editor` callers with `404`).

- **Responses:** `200 OK` (`StopDTO[]`), `404 Not Found`

---

### `GET /api/itineraries/{id}/stops/{stopId}`
Returns a single `StopDTO` belonging to the itinerary (`DRAFT` hidden from non-`Editor` callers with `404`).

- **Responses:** `200 OK` (`StopDTO`), `404 Not Found`

---

### `POST /api/itineraries/{id}/stops`
Creates and links a geolocated stop to a `DRAFT` itinerary. Rejects coordinates outside `[-90, 90]` / `[-180, 180]` and duplicate coordinates within the same itinerary.

- **Request (`StopRequestDTO`):**
  ```json
  {
    "name": "Trevi Fountain",
    "description": "Baroque fountain in central Rome.",
    "latitude": 41.9009,
    "longitude": 12.4833,
    "address": "Piazza di Trevi, Rome"
  }
  ```
- **Responses:** `201 Created` (`Location: /api/itineraries/{id}/stops/{stopId}`, `StopDTO`), `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `PUT /api/itineraries/{id}/stops/{stopId}`
Updates a stop on a `DRAFT` itinerary. If any `PUBLISHED` itinerary also links that stop, the original stop is preserved for `PUBLISHED` itineraries and an updated clone is linked to all `DRAFT` itineraries.

- **Request:** `StopRequestDTO`
- **Responses:** `200 OK` (`StopDTO`), `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `DELETE /api/itineraries/{id}/stops/{stopId}`
Unlinks a stop from a `DRAFT` itinerary and compacts remaining stop `Position` values.

- **Responses:** `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `PATCH /api/itineraries/{id}/stops/reorder`
Reorders all stops currently linked to a `DRAFT` itinerary.

- **Request (`ReorderStopsDTO`):**
  ```json
  {
    "stopIds": [2, 1]
  }
  ```
- **Responses:** `200 OK` (`StopDTO[]`), `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`
