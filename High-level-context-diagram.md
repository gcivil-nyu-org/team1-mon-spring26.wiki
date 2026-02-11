```mermaid
graph TD
    %% Styling
    classDef system fill:#2d3436,stroke:#fff,stroke-width:2px,color:#fff;
    classDef person fill:#0984e3,stroke:#fff,stroke-width:2px,color:#fff;
    classDef external fill:#b2bec3,stroke:#636e72,stroke-width:1px,stroke-dasharray: 5 5,color:#2d3436;

    %% Nodes
    User(("NYC Resident<br/>or Visitor")):::person
    
    subgraph "NYC Essentials Now System"
        App["NYC Essentials Now<br/>Mobile App & Backend"]:::system
    end

    subgraph "External Data Sources & APIs"
        MTA["MTA GTFS Realtime API<br/>(Subway & Bus Status)"]:::external
        OpenData["NYC Open Data / 311<br/>(Parking, Trash, Noise)"]:::external
        Weather["Weather API<br/>(Hyperlocal Forecasts)"]:::external
        Maps["Mapbox / Google Maps<br/>(Geocoding & Navigation)"]:::external
        Auth["Identity Provider<br/>(Auth0 / Google / Apple)"]:::external
    end

    %% Relationships
    User -- "Checks transit, ASP status,<br/>reports issues" --> App
    App -- "Sends Push Notifications<br/>(Delays, Emergencies)" --> User

    App -- "Fetches live train times<br/>& service alerts" --> MTA
    App -- "Fetches Alternate Side Parking<br/>& 311 Service Requests" --> OpenData
    App -- "Fetches precipitation<br/>& severe weather alerts" --> Weather
    App -- "Resolves user location<br/>& routes" --> Maps
    App -- "Authenticates user" --> Auth