```mermaid
graph LR
    %% ---------------------------------------------------------
    %% LEFT SIDE: ACTORS (Ordered Top to Bottom)
    %% ---------------------------------------------------------
    Admin((<b>Admin</b>))
    User((<b>End User</b>))
    Owner((<b>Amenity<br/>Owner</b>))
    Data((<b>System</b>))

    %% ---------------------------------------------------------
    %% RIGHT SIDE: SYSTEM BOUNDARY
    %% ---------------------------------------------------------
    subgraph System [NYC Essentials Now System]
        direction TB

        %% --- ROW 1: ADMIN (Top) ---
        subgraph Admin_Layer [Admin Functions]
            direction TB
            UC_Mod([Moderate Content & Users])
        end

        %% --- ROW 2: MAP/USER DISCOVERY (User Only) ---
        subgraph Discovery [Map, Search & Filter]
            direction TB
            UC_Search([Search Map & POI])
            UC_Filter([Filter by Type/Reliability])
            UC_History([View History & Favorites])
        end

        %% --- ROW 3: SHARED ACTIONS (User + Owner) ---
        subgraph Shared [Account Management]
            direction TB
            UC_Create([Create Account])
            UC_Upload([Upload Photos])
            UC_Rate([Rate & Review])
        end

        %% --- ROW 4: OWNER MANAGEMENT (Owner Only) ---
        subgraph Management [Owner Management]
            direction TB
            UC_Update([Update Availability])
        end

        %% --- ROW 5: DATA INGESTION (Bottom) ---
        subgraph Data_Layer [Data Ingestion]
            direction TB
            UC_Ingest([Ingest Map & Amenity Data])
        end
    end

    %% ---------------------------------------------------------
    %% CONNECTIONS (Designed for Zero Crossings)
    %% ---------------------------------------------------------
    %% 1. Admin (Top)
    Admin --> UC_Mod

    %% 2. User (Connects to Discovery & Shared)
    User --> UC_Search
    User --> UC_Filter
    User --> UC_History
    User --> UC_Create
    User --> UC_Upload
    User --> UC_Rate

    %% 3. Owner (Connects to Shared & Management)
    Owner --> UC_Create
    Owner --> UC_Upload
    Owner --> UC_Update
    Owner --> UC_Rate

    %% 4. Data Sources (Bottom)
    Data --> UC_Ingest

    %% ---------------------------------------------------------
    %% STYLING
    %% ---------------------------------------------------------
    classDef actorStyle fill:#fff,stroke:#000,stroke-width:2px;
    classDef ucStyle fill:#fff,stroke:#000,stroke-width:1px,rx:5,ry:5;
    
    class Admin,User,Owner,Data actorStyle;
    class UC_Mod,UC_Search,UC_Filter,UC_History,UC_Create,UC_Upload,UC_Rate,UC_Update,UC_Ingest ucStyle;
```

## User Personas
### End User

In our program, users are residents, students, commuters, and visitors in New York City who want to quickly find essential public amenities such as restrooms, drinking water, public Wi-Fi, cooling spaces, and parking facilities.

Users can search for nearby amenities through a unified map interface and apply filters based on amenity type, availability, and reliability score. They can view detailed information about each location, including open hours, user ratings, and previous reviews.

Users can also create a pseudonymous account to rate amenities, leave reviews, upload photos, and track their past contributions. Through community feedback, users help improve the reliability and accuracy of the platform over time.

### Administrator

While we aim for the system to be self managed by Users and Amenity Owners, the administrator role may be initially required.  The administrator will remove content flagged as inappropriate, and ban users who abuse the platform or who harass other users.  Eventually we plan to move this functionality to the users at some point in the future, via a "report" or thumbs up/thumbs down for content moderation.

### Amenity Owner

While aiming to be self managed, initially the Administrator will need to approve Amenity Owner accounts.  Amenity owners will update amenity availability, post photos of the amenity, and provide high level descriptions for their amenity.  In the future, they will be able to respond to user reviews of the amenity via the reviews interface.

### System

The system needs to ingest amenity data and map information in order to be useful to our users.  The amenity data will provide information on available amenities, including their GPS coordinates.  The map data will add context to these coordinates, giving users the ability to locate the amenities in person.

### Resident / Walker

Residents and walkers are users who move around their neighborhood on foot for daily activities like errands, exercise, or walking their dog. They often need nearby restrooms, drinking water, cooling spaces, or public Wi-Fi within a short walking distance. Since they are walking, distance and easy access are very important.

They use the map to check places near their home or along their usual walking routes. They apply filters for amenity type, open hours, and reliability score. They rely on clear and up-to-date information to avoid wasting time. Because they visit the same areas often, they may favorite reliable places and leave ratings or short updates.

### Student

Students are users who rely on public spaces across New York City for studying, attending virtual classes, and completing coursework outside of home or campus. They often look for reliable public Wi-Fi, quiet or low-noise environments, available seating, and nearby essentials such as restrooms, water fountains, and temperature-controlled spaces.

Students use the map to search near their current location or around frequently visited areas such as campuses, libraries, and transit hubs. They value detailed, up-to-date information such as Wi-Fi quality, crowd levels, noise conditions, and reliability ratings to avoid wasting time relocating. Because their schedules and study locations vary, they often track useful places they’ve visited and look at recommendations or activity from other users with similar needs.

### Delivery Driver

Delivery drivers  are users who operate under strict time pressure and need to quickly locate reliable amenities during active routes. They often need bike racks, charging access, public Wi-Fi, and restrooms, and they prefer options that minimize detours and downtime.

Drivers use the map to search along their current location and apply filters for amenity type, availability, and reliability score. They rely heavily on up-to-date information (open hours, access restrictions, and recent ratings/reviews) to avoid wasted stops. They may also favorite dependable locations for repeat trips.

### Daily Commuter

Daily commuters are users who travel through New York City on a regular schedule, often during peak hours, and need quick access to essential amenities during their daily routes. They commonly look for restrooms, drinking water, public Wi-Fi, cooling spaces, and bike or scooter parking near transit hubs, offices, or frequently visited areas.

Commuters use the map to search near their current location or along familiar routes and apply filters for amenity type, availability, and reliability score. They depend on accurate, up-to-date information to avoid unnecessary detours and wasted time. Because they pass through the same areas repeatedly, they often favorite reliable amenities for future use.

## Epics
### Map Interface

The map interface allows users to visually explore essential public amenities across New York City in a fast and intuitive way. It provides a map-centered experience where users can orient themselves, browse nearby amenities, and quickly assess which locations are available and reliable. The map displays multiple types of essential amenities in a single view, using category-specific icons to help users easily distinguish between restrooms, water fountains, public Wi-Fi, parking racks, and cooling spaces. Availability information and reliability scores are surfaced directly through the map so users can make informed decisions without unnecessary navigation.

- As a user, I want to see a map view with a default starting location, so that I can quickly orient myself.
- As a user, I want to pan and move the map from the current focus point, so that I can explore nearby areas.
- As a user, I want to view nearby essential amenities (water fountains, public Wi-Fi, parking racks, cooling spaces, restrooms) on a map, so that I can quickly find what I need.
- As a user, I want each amenity to show its availability (days/times open), so that I can avoid places that are closed.
- As a user, I want each amenity to show a reliability or rating score, so that I can prioritize better options.
- As a user, I want to see category-specific icons on the map, so that I can quickly identify the type of amenity.

### Account and Owner Management

Users can register on our platform by providing an email and password. 
They can log in to access their profile and contributions, reset their password if forgotten, 
and manage their account information. 
Accounts are pseudonymous to protect user privacy while enabling rating and review functionality.
Owners can do the same, limited to entities that they own, with their profiles not being pseudonymous.
They can also update amenity availability and post photos of their amenity.

- As a user, I want to create an account by providing an email and password so that I can leave ratings and reviews.
- As a user, I want to log into my account using my email and password.
- As a user, I want to reset my account via email if I forget my password.
- As a user, I want to edit and update my account profile.
- As a user, I want my ratings, reviews, and photos to be linked to my profile.
- As a user, I want to view my contribution history (reviews, ratings, photos).
- As a user, I want to edit or delete my previous reviews.
- As a user, I want to view and manage the amenities saved in my account.
- As a user, I want to delete my account so that I can remove my profile and associated data from the platform.
- As an amenity owner, I want to post photos of my amenity so that people get a positive impression of it.
- As an amenity owner, I want to edit amenity summary information so that people see accurate and up to date information.
- As an amenity owner, I want to edit amenity availability so people are not disappointed for visiting the amenity when it's not available.

### Search and Filtering
- As a user, I want to filter amenities by type (e.g., restroom, Wi-Fi, water), so that I only see amenities relevant to my needs.
- As a user, I want to filter amenities by availability (days and times), so that I can find options that are open right now.
- As a user, I want to filter amenities by rating (1–5), so that I can prioritize more reliable locations.
- As a user, I want to search for amenities by address or point of interest, so that I can explore amenities near a specific place.

### User Profile

The User Profile allows individuals to personalize their experience and maintain a history of their interactions with amenities on the platform. Users can create and manage a pseudonymous profile that stores their preferred areas, personal needs, and activity history. This information helps the system surface more relevant amenities based on where users spend most of their time and what features matter to them.

Profiles also enable community discovery and learning. Users can view their past visits and identify reliable locations for future use, as well as explore other users’ profiles to discover highly rated or frequently used amenities in their area. By capturing preferences, location patterns, and usage history, the User Profile supports a more tailored and socially informed experience while maintaining user privacy.

- As a user, I want to create and update my profile information (e.g., preferred area, general needs, or usage preferences) so that the system can personalize my experience.
- As a user, I want to specify details such as my typical locations or needs so that I receive relevant amenity recommendations.
- As a user, I want to view a history of amenities I’ve visited so I can quickly return to places that worked well for me.
- As a user, I want to browse other users’ profiles so I can discover amenities they have found useful in my area.