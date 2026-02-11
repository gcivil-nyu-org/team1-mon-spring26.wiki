```mermaid
C4Context
    title System Context Diagram for Amenity Tracking App

    %% Left Side: Actors (Stacked Vertically)
    Person(user, "User", "Residents, Students, Commuters, and Drivers.")
    Person(admin, "Administrator", "Platform moderator and user manager.")
    Person(owner, "Amenity Owner", "Business owners or city entities.")

    %% Right Side: The System
    System(system, "Amenity Scout System", "Core platform for map-based amenity tracking and reliability scores.")

    %% Right Side / Below: APIs (2 on top, 1 below)
    System_Ext(mapApi, "Mapping API", "Map tiles and routing.")
    System_Ext(openData, "Open Data Portals", "Public amenity datasets.")
    System_Ext(auth, "Auth Provider", "Social Login (Google/Apple).")

    %% Relationships: Actors to System
    Rel_R(user, system, "Views ratings and updates status")
    Rel_R(admin, system, "<br/>Moderates content")
    Rel_R(owner, system, "<br/><br/><br/>Claims listings")

    %% Relationships: System to APIs (The 2 on top)
    Rel_D(system, mapApi, "Fetches tiles")
    Rel_D(system, openData, "Ingests datasets")

    %% Relationship: System to Auth (The 1 on the bottom)
    %% Linking from the Mapping API down to Auth helps force the stack
    Rel_D(mapApi, auth, "Authenticates via Social SSO")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")