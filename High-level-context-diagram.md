```mermaid
C4Context
    title High Level System Context Diagram for NYC Essentials Now

    Person(user, "User", "Residents, Students, Commuters, and Drivers. Uses the app to find, filter, and update amenity status.")
    Person(admin, "Administrator", "Platform moderator. Manages amenities, content moderation, and system configuration.<BR>")
    Person(owner, "Amenity Owner", "Business owners or city entities. Manages official data and claims listings.<BR><BR>")

    System(system, "Amenity Tracking System", "The core platform providing map interfaces, real-time reliability scores, chat, and reviews.")

    System_Ext(mapApi, "Mapping API", "External service (e.g., Google Maps/Mapbox) for map tiles, geocoding, and routing.")
    System_Ext(auth, "Auth Provider", "Internal and/or External identity service (e.g., Social Login/Oauth2/OIDC) for secure authentication.")
    System_Ext(openData, "Open Data Portals", "External sources (e.g., NYC OpenData) providing initial amenity locations.")

    Rel(user, system, "Views amenities, posts reviews, updates status, and saves routes")
    Rel(admin, system, "Moderates reviews, manages amenities, and oversees data integrity")
    Rel(owner, system, "Claims listings and updates official hours/details")

    Rel_R(system, mapApi, "Fetches map tiles and calculates routes")
    Rel_D(system, auth, "Authenticates users and manages sessions")
    Rel_L(system, openData, "Ingests public amenity datasets")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")