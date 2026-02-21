```mermaid
graph LR
    %% Actor Definitions
    Admin["fa:fa-user Administrator"]
    User["fa:fa-user User"]
    Sys["fa:fa-gear System"]

    %% System Boundary
    subgraph Map_Application [NYC Essentials Now]
        direction TB
        E3(Manage Account/Profile)
        E1(Navigate the Map & View Amenities)
        E2(Search & Filter Amenities)
        E4(Chat & Communicate)
        E5(Rate & Review Amenities)
        E6(Add Amenities Data)
    end

    %% Relationships
    Admin --> E3
    
    User --> E3
    User --> E1
    User --> E2
    User --> E4
    User --> E5

    Sys --> E6

    %% Styling for consistency
    classDef actorStyle fill:#fff,stroke:#333,stroke-width:2px,font-weight:bold;
    class Admin,User,Sys actorStyle;
    
    style Map_Application fill:none,stroke:#333,stroke-width:2px;
```

## User Personas
### User

In our program, users are residents, students, commuters, and visitors in New York City who want to quickly find essential public amenities such as restrooms, drinking water, public Wi-Fi, cooling spaces, and parking facilities.

Users can search for nearby amenities through a unified map interface and apply filters based on amenity type, availability, and reliability score. They can view detailed information about each location, including open hours, user ratings, and previous reviews.

Users can also create a pseudonymous account to rate amenities, leave reviews, upload photos, and track their past contributions. Through community feedback, users help improve the reliability and accuracy of the platform over time.

Amenity owners are also users, who can only interact with amenity profiles where they own the amenity.  Amenity owners are optional.

### Administrator

While we aim for the system to be self managed by Users and Amenity Owners, the administrator role may be initially required.  The administrator will remove content flagged as inappropriate, and ban users who abuse the platform or who harass other users.  Eventually we plan to move this functionality to the users, via a "report" or thumbs up/thumbs down for content moderation.


### System

The system needs to ingest amenity data and map information in order to be useful to our users.  The amenity data will provide information on available amenities, including their GPS coordinates.  The map data will add context to these coordinates, giving users the ability to locate the amenities in person.  The map data is located outside the system so is not in the high level diagram.

## The below elaborates on different types of Users, to help determine needed features and data sets.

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
### Navigate the Map & View Amenities

The map interface allows users to visually explore essential public amenities across New York City in a fast and intuitive way. It provides a map-centered experience where users can orient themselves, browse nearby amenities, and quickly assess which locations are available and reliable. The map displays multiple types of essential amenities in a single view, using category-specific icons to help users easily distinguish between restrooms, water fountains, public Wi-Fi, parking racks, and cooling spaces. Availability information and reliability scores are surfaced directly through the map so users can make informed decisions without unnecessary navigation.

- As a user, I want to see a map view with a default starting location, so that I can quickly orient myself.
- As a user, I want to pan and move the map from the current focus point, so that I can explore nearby areas.
- As a user, I want to view nearby essential amenities (water fountains, public Wi-Fi, parking racks, cooling spaces, restrooms) on a map, so that I can quickly find what I need.
- As a user, I want each amenity to show its availability (days/times open), so that I can avoid places that are closed.
- As a user, I want each amenity to show a reliability or rating score, so that I can prioritize better options.
- As a user, I want to see category-specific icons on the map, so that I can quickly identify the type of amenity.

### Manage Account / Profile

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

### Search and Filter Amenities
- As a user, I want to filter amenities by type (e.g., restroom, Wi-Fi, water), so that I only see amenities relevant to my needs.
- As a user, I want to filter amenities by availability (days and times), so that I can find options that are open right now.
- As a user, I want to filter amenities by rating (1–5), so that I can prioritize more reliable locations.
- As a user, I want to search for amenities by address or point of interest, so that I can explore amenities near a specific place.

### Chat & Communicate
- As a user, I want to blog/interact with other users on amenity reviews, so that we can get missing information about the amenity.
- As a user, I want to chat with users who recently visited or are visiting the amenity, so I can make a decision on whether to visit.
- As a user, I want to chat with amenity owners if I have an issue accessing an amenity.


### Rate & Review Amenities
- As a user, I want to rate amenities I've visited so other users are more informed about the usability of the amenity.
- As a user, I want to review amenities so others can see detailed information or experiences using the amenity.
- As a user, I want to post photos of an amenity, so that others can see the current condition of the amenity.
- As a user, I want to view reviews of an amenity, so that I can better decide which to utilize.
- As a user, I want to see a rating/score for each amenity, so that I can choose one good enough for my needs.

### Add Amenities Data
- As a system, I want data on amenities so I can show users useful information about the amenities including their location.
- As a system, I want amenity data to be refreshed periodically so that users have up to date information including availability.
- As a system, I need to retrieve amenity information using APIs so that I can provide an interactive map experience to the user.
