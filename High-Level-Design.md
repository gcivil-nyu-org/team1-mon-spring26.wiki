This is the High Level Design, where UML diagrams live.

```mermaid
sequenceDiagram
    actor User
    participant UI as "Web App (Map View)"
    participant Geo as "Geolocation Service"
    participant API as "Backend API"
    participant DB as "Database"

    %% ----------------------------
    %% 1) Open map with default start location
    %% ----------------------------
    User->>UI: Open map page
    UI->>UI: Load default start location (e.g., NYC center)
    UI-->>User: Render map at default location

    opt If user allows location
        UI->>Geo: Request current location
        Geo-->>UI: Lat/Lng (current location)
        UI->>UI: Recenter map to current location
        UI-->>User: Show "You are here"
    end

    %% ----------------------------
    %% 2) Load nearby amenities in current viewport
    %% ----------------------------
    UI->>UI: Compute viewport bounds (bbox) + zoom level
    UI->>API: GET /amenities?bbox=...&types=water,wifi,parking,cooling,restroom
    API->>DB: Query amenities within bbox by types
    DB-->>API: Amenity rows (id, type, lat, lng, hours, rating, status fields)
    API-->>UI: JSON list of amenities

    UI->>UI: Map type->icon (category icons)
    UI->>UI: Compute availability(open/closed) using hours+current time
    UI->>UI: Prepare marker popup summary (hours + rating)
    UI-->>User: Render markers + category icons on map

    %% ----------------------------
    %% 3) Pan / move the map to explore nearby areas
    %% ----------------------------
    User->>UI: Pan / drag map
    UI->>UI: Update viewport bounds (new bbox)
    UI->>API: GET /amenities?bbox=new...&types=...
    API->>DB: Query amenities within new bbox
    DB-->>API: Amenity rows
    API-->>UI: JSON list
    UI->>UI: Update markers (add/remove based on viewport)
    UI-->>User: Show updated amenities for new area

    %% ----------------------------
    %% 4) Zoom in/out (optional, but common)
    %% ----------------------------
    opt User zooms in/out
        User->>UI: Zoom map
        UI->>UI: Update bbox + zoom level
        UI->>API: GET /amenities?bbox=...&types=...&zoom=...
        API->>DB: Query + (optional) limit/cluster based on zoom
        DB-->>API: Amenity rows
        API-->>UI: JSON list
        UI-->>User: Render updated markers (or clusters)
    end

    %% ----------------------------
    %% 5) View details for one amenity (hours + reliability score)
    %% ----------------------------
    User->>UI: Click an amenity marker
    UI->>API: GET /amenities/{id}
    API->>DB: Query amenity detail (hours, rating, metadata)
    DB-->>API: Detail record
    API-->>UI: JSON detail
    UI->>UI: Format detail panel (availability + rating + category)
    UI-->>User: Show amenity detail popup/panel
```
