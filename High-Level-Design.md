This is the High Level Design, where UML diagrams live.

## Navigate the Map & View Amenities

```mermaid
sequenceDiagram
    actor User
    participant UI as "Map View Page"
    participant Server as "Server-side Logic"
    participant DB as "Back-end Database"

    %% Open map page
    User->>UI: Open Map Page
    UI->>Server: Request default map data
    Server->>DB: Query nearby amenities
    DB-->>Server: Amenity list\n(id, name, category,\nlocation, hours, rating)
    Server-->>UI: Return amenity list
    UI-->>User: Display map with markers + icons

    %% Pan / Move map
    User->>UI: Pan / Move Map
    UI->>Server: Send updated map area
    Server->>DB: Query amenities in new area
    DB-->>Server: Amenity data
    Server-->>UI: Return updated data
    UI-->>User: Update map markers

    %% View amenity details
    User->>UI: Select Amenity
    UI->>Server: Request amenity details
    Server->>DB: Retrieve amenity info
    DB-->>Server: Hours + Rating + Category
    Server-->>UI: Return detail info
    UI-->>User: Display availability + reliability score
