
```mermaid
graph TD
    %% Define Styles
    classDef user fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef system fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
    classDef decision fill:#fff9c4,stroke:#fbc02d,stroke-width:2px,shape:rhombus;
    classDef startend fill:#000,stroke:#000,stroke-width:2px,color:#fff;

    %% Start Node
    Start((Start)):::startend --> OpenApp

    subgraph "Everyday User"
        OpenApp[Open Application]:::user --> ViewMap
        ViewMap[View Default Map Location]:::user --> Dec1{Search or Browse?}:::decision
        
        Dec1 -- Search --> EnterAddr[Enter Address / POI]:::user
        Dec1 -- Browse --> PanZoom[Pan & Zoom Map]:::user
        
        EnterAddr --> ApplyFilters
        PanZoom --> ApplyFilters
        
        ApplyFilters[Apply Filters: Type, Availability, Reliability]:::user
    end

    subgraph "System"
        ApplyFilters --> QueryDB[Query Database]:::system
        QueryDB --> ShowIcons[Display Amenities with Icons]:::system
        ShowIcons --> ShowRatings[Show Availability & Ratings]:::system
    end

    subgraph "Everyday User (Interaction)"
        ShowRatings --> SelectAmenity[Select Specific Amenity]:::user
    end

    subgraph "System (Response)"
        SelectAmenity --> ShowDetails[Display Detailed View: Hours, Reviews, Photos]:::system
    end

    subgraph "User Decision"
        ShowDetails --> Dec2{Take Action?}:::decision
        
        Dec2 -- Navigate --> GetDir[Get Directions]:::user
        GetDir --> Stop((End)):::startend
        
        Dec2 -- Contribute --> Dec3{Is Logged In?}:::decision
    end

    subgraph "Account & Contribution"
        Dec3 -- No --> Login[Register / Login]:::user
        Dec3 -- Yes --> ForkContribute
        Login --> ForkContribute[Choose Contribution]:::user
        
        ForkContribute --> Rate[Rate Amenity 1-5]:::user
        ForkContribute --> Review[Write Review]:::user
        ForkContribute --> Photo[Upload Photo]:::user
        ForkContribute --> Fav[Save to Favorites]:::user
    end

    subgraph "System (Update)"
        Rate --> Validate[Validate Content & Update Reliability Score]:::system
        Review --> Validate
        Photo --> Validate
        Fav --> Validate
        
        Validate --> UpdateProfile[Update User Profile History]:::system
    end

    UpdateProfile --> Stop
```