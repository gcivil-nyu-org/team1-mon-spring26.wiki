## High-Level Context Diagram

## User Personas
### Everyday User

In our program, users are residents, students, commuters, and visitors in New York City who want to quickly find essential public amenities such as restrooms, drinking water, public Wi-Fi, cooling spaces, and parking facilities.

Users can search for nearby amenities through a unified map interface and apply filters based on amenity type, availability, and reliability score. They can view detailed information about each location, including open hours, user ratings, and previous reviews.

Users can also create a pseudonymous account to rate amenities, leave reviews, upload photos, and track their past contributions. Through community feedback, users help improve the reliability and accuracy of the platform over time.

### Delivery Driver

Delivery drivers  are users who operate under strict time pressure and need to quickly locate reliable amenities during active routes. They often need bike racks, charging access, public Wi-Fi, and restrooms, and they prefer options that minimize detours and downtime.

Drivers use the map to search along their current location and apply filters for amenity type, availability, and reliability score. They rely heavily on up-to-date information (open hours, access restrictions, and recent ratings/reviews) to avoid wasted stops. They may also favorite dependable locations for repeat trips.

### Daily Commuter

Daily commuters are users who travel through New York City on a regular schedule, often during peak hours, and need quick access to essential amenities during their daily routes. They commonly look for restrooms, drinking water, public Wi-Fi, cooling spaces, and bike or scooter parking near transit hubs, offices, or frequently visited areas.

Commuters use the map to search near their current location or along familiar routes and apply filters for amenity type, availability, and reliability score. They depend on accurate, up-to-date information to avoid unnecessary detours and wasted time. Because they pass through the same areas repeatedly, they often favorite reliable amenities for future use.

## Epics
### Account Management

Users can register on our platform by providing an email and password. 
They can log in to access their profile and contributions, reset their password if forgotten, 
and manage their account information. 
Accounts are pseudonymous to protect user privacy while enabling rating and review functionality.

- As a user, I want to create an account by providing an email and password so that I can leave ratings and reviews.
- As a user, I want to log into my account using my email and password.
- As a user, I want to reset my account via email if I forget my password.
- As a user, I want to edit and update my account profile.
- As a user, I want my ratings, reviews, and photos to be linked to my profile.
- As a user, I want to view my contribution history (reviews, ratings, photos).
- As a user, I want to edit or delete my previous reviews.
- As a user, I want to view and manage the amenities saved in my account.
- As a user, I want to delete my account so that I can remove my profile and associated data from the platform.

### Search and Filtering
- As a user, I want to filter amenities by type (e.g., restroom, Wi-Fi, water), so that I only see amenities relevant to my needs.
- As a user, I want to filter amenities by availability (days and times), so that I can find options that are open right now.
- As a user, I want to filter amenities by rating (1–5), so that I can prioritize more reliable locations.
- As a user, I want to search for amenities by address or point of interest, so that I can explore amenities near a specific place.

### Map Interface

The map interface allows users to visually explore essential public amenities across New York City in a fast and intuitive way. It provides a map-centered experience where users can orient themselves, browse nearby amenities, and quickly assess which locations are available and reliable. The map displays multiple types of essential amenities in a single view, using category-specific icons to help users easily distinguish between restrooms, water fountains, public Wi-Fi, parking racks, and cooling spaces. Availability information and reliability scores are surfaced directly through the map so users can make informed decisions without unnecessary navigation.

- As a user, I want to see a map view with a default starting location, so that I can quickly orient myself.
- As a user, I want to pan and move the map from the current focus point, so that I can explore nearby areas.
- As a user, I want to view nearby essential amenities (water fountains, public Wi-Fi, parking racks, cooling spaces, restrooms) on a map, so that I can quickly find what I need.
- As a user, I want each amenity to show its availability (days/times open), so that I can avoid places that are closed.
- As a user, I want each amenity to show a reliability or rating score, so that I can prioritize better options.
- As a user, I want to see category-specific icons on the map, so that I can quickly identify the type of amenity.
