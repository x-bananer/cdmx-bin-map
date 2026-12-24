# Development Roadmap

## 1. Lifecycle

| Stage | Activities |
|---|---|
| Product Discovery | Problem identification, target audience identification, data source research and competitor analysis |
| Product Vision | Product definition, value proposition, objectives and success metrics |
| Requirements Engineering | Functional and non-functional requirements, user stories, MVP scope, product backlog and prioritisation |
| Feasibility Study | Technical, economic and operational feasibility, geographic coverage and data quality assessment |
| Product Design | User flows, wireframes, visual design and usability evaluation |
| Software Architecture | Technology selection, system architecture, database design and API design |
| Project Planning | Deliverables, timeline, resources, risks and quality criteria |
| Development & DevOps | Incremental implementation, data synchronisation, localisation, CI/CD, testing, security, containerisation and documentation |
| Release & Maintenance | Deployment, monitoring, feedback collection, maintenance and further development |

## 2. Preliminary Schedule

Each sprint lasts 3–5 working days. The exact duration will be determined during project planning.

| Sprint | Activities |
|---|---|
| 1 | Product discovery, product vision, requirements, MVP scope, product backlog and feasibility study |
| 2 | Product design, technology selection, software architecture, database and API design, project planning |
| 3 | Development environment, CI/CD, database setup, OpenStreetMap data import and unit testing |
| 4 | Interactive map, geolocation, nearby available-bin search, location details, availability filters and integration testing |
| 5 | User contributions, moderation, administrative bin management, availability restoration, localisation, accessibility and E2E testing |
| 6 | Performance and security testing, optimisation, documentation and release |

## 3. Technology Candidates

The selected MVP stack is detailed in [Software Architecture](./05-software-architecture.md). Hosting remains to be determined.

| Category | Technologies |
|---|---|
| Web | React, TypeScript, Vite |
| Cross-platform | Progressive Web App with vite-plugin-pwa |
| Backend | Python, FastAPI, Pydantic, Psycopg 3 |
| Database | PostgreSQL, PostGIS |
| Mapping | Leaflet |
| Geospatial data | OpenStreetMap |
| Data retrieval | Overpass API |
| Routing | OpenRouteService |
| Authentication | Google OpenID Connect |
| Localisation | i18next, react-i18next |
| CI/CD | GitHub Actions |
| Containerisation | Docker, Docker Compose |
| Unit testing | Vitest, React Testing Library, pytest |
| Integration testing | Testcontainers |
| E2E testing | Playwright |
| Performance testing | k6 |
| Code quality | SonarQube Cloud |
| Security | Aikido, CodeQL, Dependabot |
| Hosting | To be determined |
| Project management | GitHub Projects |
