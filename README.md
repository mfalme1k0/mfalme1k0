<h1 align="center">Fidel Shikokoti</h1>
<h3 align="center">Software Engineer · Backend Systems · AI Product Engineering</h3>

<p align="center">
  <a href="https://github.com/mfalme1k0"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-mfalme1k0-181717?style=flat-square&logo=github&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/shikokoti-ikoha"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-shikokoti--ikoha-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>
</p>

<p align="center">
  <a href="#selected-work">Selected Work</a> ·
  <a href="#project-highlights">Highlights</a> ·
  <a href="#technical-skills">Skills</a> ·
  <a href="#engineering-approach">Approach</a> ·
  <a href="#open-to-opportunities">Opportunities</a> ·
  <a href="#contribution-activity">Activity</a>
</p>

I build software around real-world problems, with a focus on backend engineering, system design, and reliable data-driven applications.

My work spans Java backend systems, offline-first applications, Android development, and product engineering. I enjoy understanding the problem before choosing the technology, making deliberate architectural decisions, and building systems that remain dependable under real-world constraints.

I'm currently expanding my work into AI product engineering while deepening my understanding of distributed systems and software architecture.

---

## Selected Work

| Project | What it is | Stack | Status |
| ------- | ---------- | ----- | ------ |
| [**Matibabu**](https://github.com/mfalme1k0/matibabu) | Offline-first electronic medical records for low-connectivity health centres | Java, Spring Boot, SQLite, PostgreSQL | Core clinical workflow implemented |
| [**Marquee**](https://github.com/mfalme1k0/marquee) | Shared film-screening catalogue API built without a web framework | Java 21, SQLite, Gson | Complete |
| [**Multi-user Rental Tracker**](https://github.com/mfalme1k0/multi-user-rental-tracker) | Multi-user rental library CLI built by a team of three | Java 21, SQLite, ArchUnit, Docker | Complete |
| [**Ratibu**](https://github.com/mfalme1k0/Ratibu) | Android appointment-booking application | Kotlin, Jetpack Compose, Firebase | Released through v1.0.30 |
| [**Ratibu 2.0**](https://github.com/mfalme1k0/Ratibu2.0) | Offline-first business management backend | Java 21, Spring Boot, PostgreSQL | Early implementation |

---

## Project Highlights

### [Matibabu](https://github.com/mfalme1k0/matibabu) — Offline-First EMR

`Java` `Spring Boot` `Spring Security` `JPA/Hibernate` `MapStruct` `Flyway` `SQLite` `PostgreSQL`

An electronic medical record system designed for healthcare facilities that cannot depend on continuous internet access.

- Clinical workflows covering patients, encounters, vitals, observations, diagnoses, and treatments.
- Clean Architecture and domain-driven design principles.
- Enforced encounter lifecycle: `ACTIVE → DISCHARGED / CANCELLED`.
- SQLite for local operation and PostgreSQL for server deployment.
- Facility and department modelling to support facility-level organisation and reporting.
- Architectural Decision Records documenting significant design choices.

My contributions include facility and department modelling, patient bean refactors, repository adapter cleanup, starter medicine data, CORS configuration, and initial PWA frontend design.

The core clinical workflow is implemented. Frontend development is ongoing, with remote synchronization and DHIS2 integration planned.

### [Marquee](https://github.com/mfalme1k0/marquee) — Film Screening Catalogue API

`Java 21` `SQLite` `JDBC` `Gson` `JUnit 5` `Maven`

A shared film-screening catalogue exposed through an HTTP and JSON API. Multiple users can work with the same catalogue through a single database.

- Built using Java's built-in HTTP server, without a web framework.
- SQLite persistence through JDBC, without an ORM.
- CRUD operations for films, genres, and screenings.
- Search, filtering, and pagination.
- Server-managed IDs and timestamps, with input validation.
- Structured logging to stderr, an append-only file, and a database event table.
- Credential redaction, log sanitisation, and concurrency handling.
- Unit, database integration, logger, and HTTP integration tests.

The architecture follows:

```text
Handler → Service → Repository → SQLite
```

The project reports 100% line and branch coverage.

**Role:** Project lead, working with two other developers.

### [Multi-user Rental Tracker](https://github.com/mfalme1k0/multi-user-rental-tracker) — Shared Rental Library

`Java 21` `SQLite` `Maven` `ArchUnit` `JUnit 5` `Docker`

A command-line application where users register, list items, browse listings, rent items, and confirm returns.

- Five-layer architecture enforced through ArchUnit tests.
- Business rules enforced in services and database constraints.
- Item lifecycle state machine: `AVAILABLE`, `RENTED`, `UNLISTED`.
- Ownership checks, foreign keys, check constraints, and partial unique indexes.
- Password hashing, centralised validation, and structured logging.
- Dockerised with persistent database storage.
- 100% line coverage and 99.7% branch coverage.

Built collaboratively by a team of three, with reviewed pull requests and CI protections.

### [Ratibu](https://github.com/mfalme1k0/Ratibu) — Android Appointment Booking

`Kotlin` `Jetpack Compose` `Firebase` `WorkManager`

A solo Android application connecting customers with service providers.

Features include authentication, provider discovery, appointment booking and management, in-app chat, notifications, and reminders.

Developed through multiple iterations and versioned releases, reaching v1.0.30.

### [Ratibu 2.0](https://github.com/mfalme1k0/Ratibu2.0) — Offline-First Business Management

`Java 21` `Spring Boot` `PostgreSQL` `Flyway` `Spring Security`

A backend system for small businesses covering shops, workers, clients, bookings, payments, expenses, and cash reconciliation.

I started with domain modelling and architecture decisions, documenting aggregates, membership and authorisation, financial rules, and synchronisation design through ADRs.

- **Implemented:** Business, Shop, and Account vertical slices, including domain logic, persistence, application services, REST APIs, and tests.
- **Designed but not yet implemented:** Remaining aggregates, JWT authentication, and the synchronisation engine.

---

## Technical Skills

| Area | Technologies and Practices |
| ---- | -------------------------- |
| **Backend** | Java, Spring Boot, Spring Security, Spring Data JPA, Hibernate, MapStruct, REST API design |
| **Data** | PostgreSQL, SQLite, SQL, JDBC, Flyway |
| **Testing** | JUnit 5, ArchUnit, JaCoCo, integration testing, real database testing |
| **Architecture** | Domain-driven design, Clean Architecture, ADRs, offline-first systems |
| **DevOps & Tools** | Git, GitHub Actions, Maven, Docker |
| **Frontend & Mobile** | Kotlin, Jetpack Compose, TypeScript, Next.js, Firebase, Express |

---

## Engineering Approach

I care about putting responsibilities in the right place:

- Business rules belong in the domain.
- Application services coordinate behaviour.
- Persistence layers enforce data integrity.
- Architectural decisions should be documented and revisited when necessary.
- Tests should verify actual behaviour, including interactions with real databases.

I value collaborative development, code reviews, clear technical communication, and understanding why a system is designed a particular way.

---

## Currently Exploring

- AI product engineering
- Offline-first synchronisation and conflict resolution
- Distributed systems
- System design and software architecture

---

## Open to Opportunities

I'm interested in contributing to production software, particularly backend engineering, Java and Spring Boot development, and AI-enabled products.

I value teams where I can take responsibility, contribute meaningfully, learn from experienced engineers, and grow through building real systems.

**Let's connect:** [LinkedIn](https://www.linkedin.com/in/shikokoti-ikoha) · [GitHub](https://github.com/mfalme1k0)

---

## Contribution Activity

<p align="center">
  <a href="https://github.com/mfalme1k0">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mfalme1k0/mfalme1k0/output/pacman-contribution-graph-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mfalme1k0/mfalme1k0/output/pacman-contribution-graph.svg">
      <img alt="Pac-Man eating my contribution graph" src="https://raw.githubusercontent.com/mfalme1k0/mfalme1k0/output/pacman-contribution-graph.svg">
    </picture>
  </a>
</p>
