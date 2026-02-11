```mermaid
C4Context
    title System Context Diagram for Amenity Tracking App

    %% Left Side: Actors (Stacked Vertically)
    Person(user, "User", "Residents, Students, Commuters, and Drivers.")
    Person(admin, "Administrator", "Platform moderator and user manager.")
    Person(owner, "Amenity Owner", "Business owners or city entities.")

    %% Right Side: The System
    System(system, "Amenity Scout System", "Core platform for map-based amenity tracking and reliability scores.")

    %% Bottom Side: External APIs (Below the System)
    System_Ext(mapApi, "Mapping API", "Map tiles, geocoding, and routing.")
    System_Ext(openData, "Open Data Portals", "Public amenity datasets.")
    System_Ext(auth, "Auth Provider", "Social Login (Google/Apple).")

    %% Relationships: User to System (Moving Right)
    Rel_R(user, system, "Views ratings and updates status")
    Rel_R(admin, system, "<br/>Moderates content and manages accounts")
    Rel_R(owner, system, "<br/><br/><br/>Claims listings and updates official data")

    %% Relationships: System to APIs (Moving Down)
    Rel_D(system, mapApi, "Fetches map tiles")
    Rel_D(system, openData, "Ingests datasets")
    Rel_D(system, auth, "Authenticates via Social SSO")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")