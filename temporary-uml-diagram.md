```mermaid
graph LR
    %% ---------------------------------------------------------
    %% THE SYSTEM BOUNDARY (The Box)
    %% ---------------------------------------------------------
    subgraph System_Boundary [NYC Essentials Now System]
        direction TB
        %% The Ovals (Use Cases) are made with ([ parentheses ])
        UC1([Search for Amenities])
        UC2([Update Availability])
        UC3([Moderate Content])
        UC4([Ingest Map Data])
        UC5([Ingest Amenity Info])
    end

    %% ---------------------------------------------------------
    %% THE ACTORS (Left Side)
    %% ---------------------------------------------------------
    %% Mermaid doesn't do stick figures well, so we use Icons or Text
    User((User))
    Owner((Amenity<br/>Owner))
    Admin((Admin))
    Map((Map Data<br/>Source))
    Data((Amenity<br/>Data Source))

    %% ---------------------------------------------------------
    %% THE CONNECTIONS
    %% ---------------------------------------------------------
    User --- UC1
    Owner --- UC2
    Admin --- UC3
    Map --- UC4
    Data --- UC5

    %% ---------------------------------------------------------
    %% STYLING (To make it look like UML)
    %% ---------------------------------------------------------
    %% White backgrounds, black lines
    classDef actorStyle fill:#fff,stroke:#000,stroke-width:2px;
    classDef ucStyle fill:#fff,stroke:#000,stroke-width:1px;
    
    class User,Owner,Admin,Map,Data actorStyle;
    class UC1,UC2,UC3,UC4,UC5 ucStyle;
```