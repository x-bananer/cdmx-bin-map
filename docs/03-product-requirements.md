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
| FR-27 | Assign the User role to every new account. |
| FR-28 | Allow an authorised operator to grant the Admin role to an existing account through a server-side CLI command. |

### 2.2. Map and Geolocation

| ID | Requirement |
|---|---|
| FR-06 | Display trash bins on an interactive map. |
| FR-07 | Allow users to zoom and move around the map. |
| FR-08 | Show the user's current location on the map with their permission. |
| FR-09 | Allow users to browse the map without sharing their location. |
| FR-10 | Display a walking route to the selected bin on the map. |
| FR-11 | Show the walking distance and estimated walking time. |
| FR-12 | Find the nearest bin matching the selected filters. |

### 2.3. Location Details

| ID | Requirement |
|---|---|
| FR-13 | When a user selects a bin on the map, show its location type, accepted waste types and access conditions. For indoor bins, also show opening hours and whether the location is currently open. |

### 2.4. Filters

| ID | Requirement |
|---|---|
| FR-14 | Filter bins by location type, waste type, access conditions and availability. |
| FR-15 | Allow users to combine and reset filters. |

### 2.5. Community Contributions

| ID | Requirement |
|---|---|
| FR-16 | Allow signed-in users to add a bin by selecting its location on the map. |
| FR-17 | Allow users to specify the location type, waste type, access conditions and opening hours for indoor locations. |
| FR-18 | Allow users to suggest changes to existing locations. |
| FR-19 | Allow users to report missing, damaged or overflowing bins. |
| FR-20 | Check for duplicate locations before adding a new bin. |
| FR-21 | Record the author, date and time of each contribution. |

### 2.6. Data Management

| ID | Requirement |
|---|---|
| FR-22 | Import trash bin locations from OpenStreetMap. |
| FR-23 | Periodically update imported data while preserving user contributions. |
| FR-24 | Record the source and last update date of each location. |

### 2.7. Languages

| ID | Requirement |
|---|---|
| FR-25 | Allow users to switch between Spanish and English. |
| FR-26 | Remember the selected language. |

### 2.8. Moderation

| ID | Requirement |
|---|---|
| FR-29 | Submit all new locations, suggested changes and reports for manual review. |
| FR-30 | Assign Pending status to every new submission. |
| FR-31 | Allow administrators to view pending submissions, their authors and submission dates. |
| FR-32 | Allow administrators to approve or reject submissions. |
| FR-33 | Update the submission status to Approved or Rejected after review. |
| FR-34 | Apply changes to the public map only after approval. |
| FR-35 | Hide missing bins and mark damaged or overflowing bins as temporarily unavailable after approval. |
| FR-36 | Restrict moderation features to administrators. |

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
| Role | User or Admin | Yes |
| Created at | Date and time of account creation | Yes |

### 4.3. Submissions

Each submission must contain the following information.

| Field | Description | Required |
|---|---|---|
| Submission ID | Unique identifier | Yes |
| Type | New location, suggested change or report | Yes |
| Author ID | User who submitted the information | Yes |
| Status | Pending, Approved or Rejected | Yes |
| Created at | Date and time of submission | Yes |
| Reviewed by | Administrator who reviewed the submission | After review |
| Reviewed at | Date and time of review | After review |

## 5. Out of Scope

The following features may be considered for future releases.

- Email and password registration.
- Additional sign-in providers.
- Public user profiles.
- Business accounts.
- Community-based moderation.
- Location verification.
- Photos and descriptions.
- Comments and discussions.
- Offline maps.
- Turn-by-turn navigation.
- Real-time bin capacity monitoring.
- Additional languages.
- Coverage outside the four selected tourist areas.
