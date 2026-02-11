```mermaid
C4Context
    title System Context Diagram for Amenity Tracking App

    %% Center
    System(system, "Amenity Scout System", "Core platform for map-based amenity tracking and reliability scores.")

    %% Left Side (Stacked Vertically)
    Person(user, "User", "Residents, Students, Commuters, and Drivers.")
    Person(admin, "Administrator", "Platform moderator and user manager.")
    Person(owner, "Amenity Owner", "Business owners or city entities.")

    %% Right Side
    System_Ext(mapApi, "Mapping API", "Map tiles, geocoding, and routing.")
    System_Ext(openData, "Open Data Portals", "Public amenity datasets.")

    %% Bottom
    System_Ext(auth, "Auth Provider", "Social Login / Federated Identity (Google/Apple).")

    %% Relationships - Force all 3 to the Left
    Rel_L(user, system, "Views ratings, posts reviews, and updates status")
    
    %% Using <br/> to space out the stacked labels on the left
    Rel_L(admin, system, "<br/>Moderates content and manages accounts")
    Rel_L(owner, system, "<br/><br/><br/>Claims listings and updates official data")

    %% External Services to the Right/Bottom
    Rel_R(system, mapApi, "Fetches map tiles")
    Rel_R(system, openData, "Ingests datasets")
    Rel_D(system, auth, "Authenticates users via Social SSO")

    UpdateLayoutConfig($c4ShapeInRow="1", $c4BoundaryInRow="1")