```mermaid
C4Context
    title System Context Diagram for Amenity Tracking App

    %% Left Side: Actors
    Person(user, "User", "Residents, Students, Commuters, and Drivers.")
    Person(admin, "Administrator", "Platform moderator.")
    Person(owner, "Amenity Owner", "Business owners or city entities.")

    %% Right Side: The System
    System(system, "Amenity Scout System", "Core platform for map-based amenity tracking and reliability scores.")

    %% Right Side: External APIs
    System_Ext(mapApi, "Mapping API", "Map tiles and routing.")
    System_Ext(openData, "Open Data Portals", "Public amenity datasets.")
    System_Ext(auth, "Auth Provider", "Social Login (Google/Apple).")

    %% Relationships: User to System
    Rel_R(user, system, "Views ratings and updates status")
    Rel_R(admin, system, "<br/>Moderates content")
    Rel_R(owner, system, "<br/><br/><br/>Claims listings")

    %% Relationships: System to APIs
    %% Using Rel_D for the first two to keep them in a row directly under
    Rel_D(system, mapApi, "Fetches tiles")
    Rel_D(system, openData, "Ingests datasets")
    
    %% Using a specific relationship to pull Auth further down and right
    Rel_D(system, auth, "Authenticates via Social SSO")

    UpdateLayoutConfig($c4ShapeInRow="2", $c4BoundaryInRow="1")