# InteractiveItinerary — API Entrypoints

Base route: `/api/itineraries`

## Index
- [Authentication (Placeholder)](#authentication-placeholder)
- [Error Format (`ApiErrorResponse`)](#error-format-apierrorresponse)
- **Itineraries**
  - [`POST /api/itineraries/create`](#post-apiitinerariescreate)
  - [`GET /api/itineraries/published`](#get-apiitinerariespublished)
  - [`GET /api/itineraries/{id}`](#get-apiitinerariesid)
  - [`PATCH /api/itineraries/{id}/publish`](#patch-apiitinerariesidpublish)
- **Stops & Segments**
  - [`GET /api/itineraries/{id}/stops`](#get-apiitinerariesidstops)
  - [`GET /api/itineraries/{id}/stops/{stopId}`](#get-apiitinerariesidstopsstopid)
  - [`GET /api/itineraries/{id}/segments`](#get-apiitinerariesidsegments)
  - [`POST /api/itineraries/{id}/stops`](#post-apiitinerariesidstops)
  - [`PUT /api/itineraries/{id}/stops/{stopId}`](#put-apiitinerariesidstopsstopid)
  - [`DELETE /api/itineraries/{id}/stops/{stopId}`](#delete-apiitinerariesidstopsstopid)
  - [`PATCH /api/itineraries/{id}/stops/reorder`](#patch-apiitinerariesidstopsreorder)

---

## Authentication (Placeholder)
Write endpoints and `DRAFT` visibility require the `X-User-Role` header (and optional `X-User-Id` header, defaulting to `1`):
- `X-User-Role: Editor` — allowed to create drafts, manage stops, publish, and view their own `DRAFT`s. Accessing/mutating another editor's `DRAFT` returns `403 Forbidden` (writes) or `404 Not Found` (`GET` on `DRAFT`).
- `X-User-Role: Viewer` — public/tourist role; receives `403 Forbidden` on write endpoints and `404 Not Found` on `DRAFT`s.
- Missing header — receives `401 Unauthorized` on protected endpoints; can still read `PUBLISHED` itineraries (`GET /api/itineraries/published`, `GET /api/itineraries/{id}`, etc.).

## Error Format (`ApiErrorResponse`)
`400`, `403`, `404`, and `409` responses return:
```json
{
  "status": 400,
  "error": "ValidationError",
  "message": "One or more validation errors occurred.",
  "errors": { "Title": ["Title is required."] }
}
```

---

## Endpoint Contracts

### `POST /api/itineraries/create`
Creates a new itinerary in `DRAFT` status (`ParticipationStatus.CLOSED`) assigned to the calling editor (`editorId`) with a system-assigned incremental `id`. All four fields (`title`, `description`, `theme`, `geographicArea`) are required and non-blank.

- **Auth:** `Editor` (`X-User-Role: Editor`, optional `X-User-Id`)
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

### `GET /api/itineraries/published`
Returns a paginated list of `PUBLISHED` itineraries with ordered `stops` and `segments`, optionally filtered by `theme` and/or `geographicArea`. `DRAFT` itineraries are never returned.

- **Auth:** Public (`[AllowAnonymous]`)
- **Query Parameters (optional):**
  - `theme` — case-insensitive match (e.g., `Architecture`)
  - `geographicArea` — case-insensitive match (e.g., `Rome`)
  - `page` — 1-based page number (default `1`, must be `>= 1`)
  - `pageSize` — items per page (default `20`, must be `1..100`)
- **Responses:**
  - `200 OK` (`ItineraryDTO[]`)
  - `400 Bad Request` (`ValidationError` if `page` or `pageSize` is out of range)

---

### `GET /api/itineraries/{id}`
Retrieves an itinerary by `id` with its ordered `stops` and calculated `segments`.

- **Auth:** Public for `PUBLISHED` itineraries; owning `Editor` required for `DRAFT` itineraries (`404 Not Found` otherwise).
- **Responses:**
  - `200 OK` (`ItineraryDTO`):
    ```json
    {
      "id": 1,
      "editorId": 1,
      "title": "Hidden Rome",
      "description": "Backstreet churches and courtyards.",
      "theme": "Architecture",
      "stops": [2, 1],
      "segments": [],
      "status": 1,
      "participationStatus": 0,
      "createdAt": "2026-12-02T17:00:00Z",
      "updatedAt": "2026-12-02T17:15:00Z",
      "publishedAt": "2026-12-02T17:15:00Z",
      "geographicArea": "Rome, Italy"
    }
    ```
  - `404 Not Found`

---

### `PATCH /api/itineraries/{id}/publish`
Validates all preconditions (non-blank `title`, `theme`, `description`, at least `2` distinct stops) and transitions the itinerary from `DRAFT` to `PUBLISHED` (`publishedAt` set in UTC). Once `PUBLISHED`, all write endpoints return `409 Conflict`.

- **Auth:** Owning `Editor` (`X-User-Role: Editor`)
- **Responses:** `200 OK` (`ItineraryDTO`), `400 Bad Request` (`errors["publish"]` lists all unmet preconditions), `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `GET /api/itineraries/{id}/stops`
Lists all stops of an itinerary in route `Position` order.

- **Auth:** Public for `PUBLISHED` itineraries; owning `Editor` required for `DRAFT` itineraries (`404 Not Found` otherwise).
- **Responses:** `200 OK` (`StopDTO[]`), `404 Not Found`

---

### `GET /api/itineraries/{id}/stops/{stopId}`
Retrieves a single `StopDTO` belonging to the itinerary.

- **Auth:** Public for `PUBLISHED` itineraries; owning `Editor` required for `DRAFT` itineraries (`404 Not Found` otherwise).
- **Responses:** `200 OK` (`StopDTO`), `404 Not Found`

---

### `GET /api/itineraries/{id}/segments`
Lists the calculated route segments (OSRM `foot` profile with Haversine fallback) connecting consecutive stops in `SequenceIndex` order.

- **Auth:** Public for `PUBLISHED` itineraries; owning `Editor` required for `DRAFT` itineraries (`404 Not Found` otherwise).
- **Responses:** `200 OK` (`SegmentDTO[]`), `404 Not Found`

---

### `POST /api/itineraries/{id}/stops`
Creates and links a geolocated stop to a `DRAFT` itinerary and recalculates segments. Rejects coordinates outside `[-90, 90]` / `[-180, 180]` and duplicate coordinates within the same itinerary.

- **Auth:** Owning `Editor` (`X-User-Role: Editor`)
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
Updates a stop on a `DRAFT` itinerary and recalculates segments. If any `PUBLISHED` itinerary also links that stop, the original stop is preserved for `PUBLISHED` itineraries and an updated clone is linked to all `DRAFT` itineraries.

- **Auth:** Owning `Editor` (`X-User-Role: Editor`)
- **Request:** `StopRequestDTO`
- **Responses:** `200 OK` (`StopDTO`), `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `DELETE /api/itineraries/{id}/stops/{stopId}`
Unlinks a stop from a `DRAFT` itinerary, compacts remaining `Position` values, and recalculates segments.

- **Auth:** Owning `Editor` (`X-User-Role: Editor`)
- **Responses:** `204 No Content`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`

---

### `PATCH /api/itineraries/{id}/stops/reorder`
Reorders all stops currently linked to a `DRAFT` itinerary and recalculates segments.

- **Auth:** Owning `Editor` (`X-User-Role: Editor`)
- **Request (`ReorderStopsDTO`):**
  ```json
  {
    "stopIds": [2, 1]
  }
  ```
- **Responses:** `200 OK` (`StopDTO[]`), `400 Bad Request`, `401 Unauthorized`, `403 Forbidden`, `404 Not Found`, `409 Conflict`
