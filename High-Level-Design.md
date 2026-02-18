This is the High Level Design, where UML diagrams live.

```mermaid
sequenceDiagram
    actor User
    participant UI as "Web App (Map Page)"
    participant API as "Backend API"
    participant DB as "Database"

    User->>UI: Enter keywords & filters
    UI->>API: GET /amenities?type=water&radius=500
    API->>DB: Query amenities
    DB-->>API: rows
    API-->>UI: JSON list
    UI-->>User: Render results on map

    User->>UI: Click an amenity
    UI->>API: GET /amenities/{id}
    API->>DB: Query detail by id
    DB-->>API: detail row
    API-->>UI: JSON detail
    UI-->>User: Show detail panel
