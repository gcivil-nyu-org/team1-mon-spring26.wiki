```mermaid
graph LR
    %% ---------------------------------------------------------
    %% LEFT SIDE: ACTORS (Stacked Vertically)
    %% ---------------------------------------------------------
    subgraph Users_Group [ ]
        direction TB
        User(<b>User</b><br/>Residents, Students, Commuters)
        Admin(<b>Administrator</b><br/>Moderator)
        Owner(<b>Amenity Owner</b><br/>Business/City Entity)
    end

    %% ---------------------------------------------------------
    %% RIGHT SIDE: SYSTEM & APIS
    %% ---------------------------------------------------------
    subgraph System_Context [ ]
        direction TB
        
        %% The System (Top Right)
        System((<b>NYC Essentials Now - Amenity Locator</b><br/>Core Platform))

        %% The APIs (Bottom Right - "2 on top, 1 on bottom")
        subgraph APIs [External Services]
            direction TB
            
            %% Row 1: Map and Data
            subgraph API_Row1 [ ]
                direction LR
                Map[<b>Mapping API</b><br/>Google/Mapbox]
                Data[<b>Open Data</b><br/>Public Datasets]
            end
            
            %% Row 2: Auth (Centered below)
            Auth[<b>Auth Provider</b><br/>Social Login]
        end
    end

    %% ---------------------------------------------------------
    %% RELATIONSHIPS
    %% ---------------------------------------------------------
    %% User -> System
    User <-->|Views Ratings / Updates Status, Chats| System
    Admin -->|Moderates Content| System
    Owner <-->|Claims Listings, Updates Availability| System

    %% System -> APIs
    System -->|Fetches Tiles| Map
    System -->|Ingests| Data
    System -->|Authenticates| Auth

    %% ---------------------------------------------------------
    %% STYLING (Mimicking C4 Colors)
    %% ---------------------------------------------------------
    classDef person fill:#08427b,stroke:#052e56,color:white;
    classDef system fill:#1168bd,stroke:#0b4884,color:white;
    classDef ext fill:#999999,stroke:#6b6b6b,color:white;
    classDef container fill:none,stroke:none;

    class User,Admin,Owner person;
    class System system;
    class Map,Data,Auth ext;
    class Users_Group,System_Context,APIs,API_Row1 container;