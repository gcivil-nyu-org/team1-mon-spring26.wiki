```mermaid
C4Context
title High-Level System Context Diagram for Amenity Tracking App

%% Defines the Actors (People)
Person(user, "User", "Consolidated role: Residents, Students, Commuters, & Drivers. They consume data and crowdsource status updates.")
Person(owner, "Amenity Owner", "Business or entity responsible for a specific amenity location.")
Person(admin, "Administrator", "Manages platform integrity, user accounts, and moderation.")

%% Defines External Systems
System_Ext(mapApi, "Mapping & Routing Service", "External provider (e.g., Google Maps, Mapbox) for map visualization, geocoding, and directions.")
System_Ext(authApi, "Authentication Provider", "External service (e.g., Auth0, Firebase) for secure sign-up and login.")
System_Ext(openData, "Public Data Portals", "External city/government APIs used to seed base data for public amenities (e.g., park restrooms).")

%% Defines the Core System
System(theApp, "Amenity Scout App", "The core platform allowing users to locate, filter, review, and check the real-time reliability of amenities.")

%% Relationships (User to System)
Rel(user, theApp, "Searches maps, views reliability scores, saves routes, posts reviews, and updates real-time status.")
Rel(theApp, user, "Delivers filtered map views, routing options, and amenity details.")

%% Relationships (Other Actors to System)
Rel(owner, theApp, "Claims listings, updates official hours/details, responds to feedback.")
Rel(admin, theApp, "Moderates user content/reviews, manages users, configures system parameters.")

%% Relationships (System to External)
Rel(theApp, mapApi, "Requests map tiles, coordinates, and multi-stop routing data.")
Rel(theApp, authApi, "Delegates credential validation and session management.")
Rel(theApp, openData, "Ingests base datasets to populate initial amenity locations.")

%% Adjust layout to match reference style better
UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")