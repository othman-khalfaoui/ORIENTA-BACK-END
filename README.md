# Orienta — Backend

Orienta is a career-orientation platform that helps students discover study specialties that match their interests. Users complete a RIASEC interest assessment, and the backend scores their profile across the six RIASEC dimensions and ranks specialties with a personalized recommendation engine based on cosine similarity. Gamified learning paths (XP, levels and badges) then guide users as they explore their recommended specialties. This repository contains the REST API built with Spring Boot.

## Screenshots

![Orienta landing page](https://raw.githubusercontent.com/othman-khalfaoui/ORIENTA-FRONT-END/main/docs/screenshots/landing.png)

More screenshots (dashboard, recommendations, specialties) are in the [frontend repository](https://github.com/othman-khalfaoui/ORIENTA-FRONT-END#screenshots).

## Tech stack

- **Java 21**
- **Spring Boot 4.1.0** (Spring Web MVC, Spring Data JPA, Spring Security, Bean Validation)
- **PostgreSQL** (via the PostgreSQL JDBC driver)
- **JWT authentication** with JJWT 0.13.0 (`jjwt-api`, `jjwt-impl`, `jjwt-jackson`)
- **OpenAPI / Swagger UI** with springdoc-openapi 3.1.0
- **Maven** (Maven Wrapper included)
- **Docker** (multi-stage build)

## Key features

- **Authentication & security** — registration and login with JWT access tokens, stateless Spring Security configuration, and role-based access (student / admin).
- **RIASEC assessment** — question sets, answer submission and scoring that builds the user's RIASEC profile.
- **Recommendation engine** — ranks specialties by cosine similarity between the user's RIASEC profile and each specialty's RIASEC weights, with per-dimension explanations of each match.
- **Specialties catalog** — browsable specialties with their RIASEC profiles.
- **Learning paths** — structured steps and resources attached to specialties, with per-user progress tracking.
- **Gamification** — XP, levels, daily streaks, badges and a leaderboard.
- **Onboarding & profile** — guided onboarding flow and user profile management.
- **Consistent API responses** — a common response envelope and centralized exception handling.

## Project structure

```text
src/main/java/com/orientaplus/orientabackend/
├── assessment/      RIASEC questions, sessions and scoring
├── auth/            Registration, login and current-user endpoints
├── config/          Application configuration (CORS, OpenAPI, data seeding)
├── exception/       Centralized error handling
├── gamification/    XP, levels, streaks, badges and leaderboard
├── learningpath/    Learning-path steps, resources and progress
├── onboarding/      Onboarding flow
├── profile/         User profile
├── recommendation/  Cosine-similarity recommendation engine
├── security/        JWT service, authentication filter and security config
└── specialty/       Specialties catalog
```

Each feature package follows the same layered structure: controller, service, repository, entity and DTOs.

## Getting started

### Prerequisites

- Java 21
- PostgreSQL (a local instance or a hosted database)
- Maven, or use the included Maven Wrapper (`./mvnw`)

### Configuration

Copy the example configuration and adjust it for your environment:

```bash
cp src/main/resources/application.properties.example src/main/resources/application.properties
```

The datasource and secrets can also be provided through environment variables:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | JDBC URL of the PostgreSQL database |
| `DATABASE_USERNAME` | Database username |
| `DATABASE_PASSWORD` | Database password |
| `JWT_SECRET` | Secret used to sign JWT tokens |
| `PORT` | Server port (defaults to `8081`) |

### Run locally

```bash
./mvnw spring-boot:run
```

The API is then available at `http://localhost:8081`.

### Run with Docker

```bash
docker build -t orienta-backend .
docker run -p 8081:8081 \
  -e DATABASE_URL=jdbc:postgresql://host.docker.internal:5432/orienta \
  -e DATABASE_USERNAME=your-username \
  -e DATABASE_PASSWORD=your-password \
  -e JWT_SECRET=your-secret \
  orienta-backend
```

The Docker image builds with Maven on Eclipse Temurin 21 and runs on a Temurin 21 JRE, exposing port `8081`.

## API documentation

With the application running, the interactive Swagger UI is available at:

- `http://localhost:8081/swagger-ui.html`

The OpenAPI specification is served at `http://localhost:8081/v3/api-docs`.

## Frontend

The web client for this API lives in the companion repository:
[ORIENTA-FRONT-END](https://github.com/othman-khalfaoui/ORIENTA-FRONT-END)

## Author

**Othman Khalfaoui** — Software Engineering student at EMSI Casablanca.

- GitHub: [@othman-khalfaoui](https://github.com/othman-khalfaoui)
- LinkedIn: [othman-khalfaoui](https://www.linkedin.com/in/othman-khalfaoui-6a196b278/)
