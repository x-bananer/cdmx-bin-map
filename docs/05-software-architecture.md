# Software Architecture

## 1. System Architecture

The application consists of a React frontend, a FastAPI backend and a PostgreSQL database. The frontend communicates with the backend through a REST API. The backend handles authentication, data storage, moderation and external API requests.

## 2. Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | React, TypeScript | Build the user interface |
| Build tool | Vite | Run and build the application |
| PWA | vite-plugin-pwa | Make the application installable |
| Localisation | i18next, react-i18next | Support Spanish and English |
| Backend | Python, FastAPI | Build the REST API |
| Validation | Pydantic | Validate input data |
| Database | PostgreSQL | Store application data |
| Geographic queries | PostGIS | Find nearby bins |
| Database driver | Psycopg 3 | Execute SQL queries |
| Authentication | Google OpenID Connect | Sign in with Google |
| Mapping | Leaflet | Display maps, markers and routes |
| Geographic data | OpenStreetMap, Overpass API | Import bin locations |
| Routing | OpenRouteService | Calculate walking routes and distances |
| Frontend testing | Vitest, React Testing Library | Test components and frontend logic |
| Backend testing | pytest | Test backend logic |
| Integration testing | Testcontainers | Test against a temporary database |
| E2E testing | Playwright | Test user scenarios in a browser |
| Performance testing | k6 | Measure API performance |
| CI/CD | GitHub Actions | Automate testing and deployment |
| Containerisation | Docker, Docker Compose | Run application services |
| Code quality | SonarQube Cloud | Check code quality and test coverage |
| Security | Aikido, CodeQL, Dependabot | Detect security issues |
| Hosting | To be determined | Host the application and database |

## 3. Database Design

The database contains three tables.

| Table | Stores |
|---|---|
| users | User accounts and roles |
| bins | Trash bin locations and details |
| submissions | New locations, suggested changes, reports and moderation decisions |

User contributions are published only after administrator approval. Administrator bin changes are written directly. Each submission is linked to its author and, after review, to the administrator who processed it.

See [Product Requirements](./03-product-requirements.md) for field definitions.

## 4. API Design

The backend provides the following REST API endpoints.

| Method | Endpoint | Purpose | Access |
|---|---|---|---|
| GET | /auth/google | Start Google sign-in | Public |
| GET | /auth/google/callback | Complete Google sign-in | Public |
| POST | /auth/logout | Sign out | User |
| GET | /auth/user | Get current user details | User |
| GET | /bins | Get Available and Unavailable bins, apply filters or find the nearest currently accessible Available bin by walking distance. Never return Hidden bins. | Public |
| GET | /bins/{id} | Get public bin details, including status and unavailability reason. Do not expose Hidden bins. | Public |
| GET | /routes | Get walking directions only if the selected bin is Available and currently accessible | Public |
| POST | /submissions | Submit a location, correction or report | User |
| GET | /admin/submissions | Get submissions of all statuses with location or author search, status and type filters, and pagination | Admin |
| GET | /admin/submissions/{id} | Get submission details | Admin |
| PATCH | /admin/submissions/{id} | Approve or reject a submission | Admin |
| GET | /admin/bins | Get all bins, including Hidden bins, with search, filters and pagination | Admin |
| GET | /admin/bins/{id} | Get bin details, including availability and source | Admin |
| POST | /admin/bins | Create a bin directly | Admin |
| PATCH | /admin/bins/{id} | Update bin details or availability directly | Admin |

Access levels:
- Public – available to everyone.
- User – available to signed-in users.
- Admin – available to administrators only.

## 5. External Services

| Service | Purpose |
|---|---|
| Google | Authenticate users |
| Overpass API | Import and update bin locations |
| OpenStreetMap tiles | Display the base map |
| OpenRouteService Matrix API | Compare walking distances |
| OpenRouteService Directions API | Calculate walking routes |

Imported locations are stored in PostgreSQL so the application can display them even when the Overpass API is unavailable.
