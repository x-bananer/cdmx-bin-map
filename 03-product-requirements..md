# Product Requirements

## 1. MVP Scope

The first version of the application will help pedestrians find nearby trash bins, check their availability and contribute information about them.

It will cover the four tourist areas listed in the [Problem Statement](./01-product-discovery/01-problem-statement.md) and support Spanish and English.

Anyone can browse the map. Users must sign in to add locations, suggest changes or report problems.

## 2. Functional Requirements

### 2.1. Authentication and Authorisation

| ID | Requirement |
|---|---|
| FR-01 | Allow users to sign in with Google. |
| FR-02 | Create a user account on the first sign-in. |
| FR-03 | Allow users to sign out. |
| FR-04 | Allow guests to browse the map, search for bins and use filters. |
| FR-05 | Restrict contributions to signed-in users. |

### 2.2. Map and Geolocation

| ID | Requirement |
|---|---|
| FR-06 | Display trash bins on an interactive map. |
| FR-07 | Allow users to zoom and move around the map. |
| FR-08 | Show the user's current location on the map with their permission. |
| FR-09 | Allow users to browse the map without sharing their location. |
| FR-10 | Display a walking route to the selected bin on the map. |
| FR-11 | Show the walking distance and estimated walking time. |
| FR-11 | Find the nearest bin matching the selected filters. |

### 2.3. Location Details

| ID | Requirement |
|---|---|
| FR-12 | When a user selects a bin on the map, show its location type, accepted waste types and access conditions. For indoor bins, also show opening hours and whether the location is currently open. |

### 2.4. Filters

| ID | Requirement |
|---|---|
| FR-15 | Filter bins by location type, waste type, access conditions and availability. |
| FR-16 | Allow users to combine and reset filters. |

### 2.5. Community Contributions

| ID | Requirement |
|---|---|
| FR-17 | Allow signed-in users to add a bin by selecting its location on the map. |
| FR-18 | Allow users to specify the location type, waste type, access conditions and opening hours for indoor locations. |
| FR-19 | Allow users to suggest changes to existing locations. |
| FR-20 | Allow users to report missing, damaged or overflowing bins. |
| FR-21 | Check for duplicate locations before adding a new bin. |
| FR-22 | Record the author, date and time of each contribution. |

### 2.6. Data Management

| ID | Requirement |
|---|---|
| FR-23 | Import trash bin locations from OpenStreetMap. |
| FR-24 | Periodically update imported data while preserving user contributions. |
| FR-25 | Record the source and last update date of each location. |

### 2.7. Languages

| ID | Requirement |
|---|---|
| FR-26 | Allow users to switch between Spanish and English. |
| FR-27 | Remember the selected language. |

## 3. Non-Functional Requirements

| ID | Category | Requirement |
|---|---|---|
| NFR-01 | Performance | Load the initial map within 3 seconds. |
| NFR-02 | Performance | Update filtered results within 1 second. |
| NFR-03 | Accessibility | Meet WCAG 2.2 Level AA requirements. |
| NFR-04 | Compatibility | Support modern mobile and desktop browsers. |
| NFR-05 | Responsiveness | Adapt the interface to different screen sizes. |
| NFR-06 | Privacy | Do not store users' location history. |
| NFR-07 | Security | Use HTTPS for all communication. |
| NFR-08 | Security | Validate user input on the server. |
| NFR-09 | Security | Check user permissions on the server before accepting contributions. |
| NFR-10 | Reliability | Keep existing data available when external data sources are unavailable. |
| NFR-11 | Maintainability | Cover core functionality with automated tests. |
| NFR-12 | Licensing | Comply with the [OpenStreetMap licence](https://www.openstreetmap.org/copyright). |

## 4. Data Requirements

### 4.1. Trash Bins

Each bin must have a unique identifier and the following attributes.

| Field | Description | Required |
|---|---|---|
| Latitude | Geographic latitude | Yes |
| Longitude | Geographic longitude | Yes |
| Location type | Public bin, café, restaurant, shop or other | Yes |
| Waste type | General waste, dog waste or recycling | Yes |
| Access | Public, customers only or unknown | Yes |
| Data source | OpenStreetMap or user contribution | Yes |
| Opening hours | Hours when the bin is accessible | Indoor locations only |
| Author ID | User who added the bin | User contributions only |
| Last updated | Date of the latest change | Yes |

See [Data Source Research](./01-product-discovery/02-data-source-research.md) for details about data collection.

### 4.2. User Accounts

Each user account must contain the following information.

| Field | Description | Required |
|---|---|---|
| User ID | Unique internal identifier | Yes |
| Google ID | Unique identifier provided by Google | Yes |
| Name | User's display name from Google | No |
| Email | Email address associated with the Google account | Yes |
| Created at | Date and time of account creation | Yes |

## 5. Out of Scope

The following features may be considered for future releases.

- Email and password registration.
- Additional sign-in providers.
- Public user profiles.
- Business accounts.
- Location verification.
- Photos and descriptions.
- Comments and discussions.
- Offline maps.
- Turn-by-turn navigation.
- Real-time bin capacity monitoring.
- Additional languages.
- Coverage outside the four selected tourist areas.