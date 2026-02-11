```mermaid
C4Context
    title System Context Diagram for Amenity Tracking App

    %% Central System
    System(system, "Amenity Tracking System", "The core platform providing map interfaces, real-time reliability scores, chat, and reviews.")

    %% Left Side: Users
    Person(user, "User", "Residents, Students, Commuters, and Drivers.")

    %% Top Side: Management
    Person(admin, "Administrator", "Platform moderator.")
    Person(owner, "Amenity Owner", "Business owners or city entities.")

    %% Right Side: External Data/Maps
    System_Ext(mapApi, "Mapping API", "Map tiles, geocoding, and routing.")
    System_Ext(openData, "Open Data Portals", "Public amenity datasets.")

    %% Bottom Side: Auth
    System_Ext(auth, "Auth Provider", "Federated Identity (Google/Apple/Social).")

    %% Relationships and Positioning
    %% Force User to the Left
    Rel_L(user, system, "Views amenities, posts reviews,<br/>updates status, and saves routes")

    %% Management on Top/Right-leaning
    Rel(admin, system, "Moderates reviews and manages users<br/>")
    Rel(owner, system, "<br/><br/>Claims listings and updates details")

    %% External Services
    Rel_R(system, mapApi, "Fetches map tiles")
    Rel_R(system, openData, "Ingests datasets")
    Rel_D(system, auth, "Authenticates users via Social SSO")

    UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")