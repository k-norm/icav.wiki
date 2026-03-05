---
title: Languages and Libraries
---

# Saffron Project Languages and Libraries

## Table of Contents

- [Languages](#languages)
- [Frameworks & Libraries](#frameworks--libraries)
- [Database](#database)
- [DevOps & Infrastructure](#devops--infrastructure)

---

## Languages

| Layer | Language | Purpose |
|-------|----------|---------|
| Backend | Java 17 | Server-side application logic |
| Frontend | JavaScript | Runtime language for UI and server logic |
| Frontend | HTML/CSS | Page structure and styling |
| Database | SQL | Database queries and schema |

---

## Frameworks & Libraries

### Backend

| Library | Version | Purpose | Documentation |
|---------|---------|---------|---------------|
| Spring Boot | 3.1.3 | REST API framework | [Spring Boot Docs](https://docs.spring.io/spring-boot/docs/current/reference/html/) |
| Spring Data JPA | (managed) | Database access layer | [Spring Data JPA Docs](https://docs.spring.io/spring-data/jpa/docs/current/reference/html/) |
| SpringDoc OpenAPI | 2.2.0 | API documentation (Swagger UI) | [SpringDoc Docs](https://springdoc.org/) |
| Gradle | (wrapper) | Build automation | [Gradle Docs](https://docs.gradle.org/) |
| JUnit 5 | 5.8.1 | Unit testing | [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/) |
| Mockito | 3.11.2 | Mocking framework | [Mockito Docs](https://site.mockito.org/) |
| Checkstyle | 10.3.4 | Code style enforcement | [Checkstyle Docs](https://checkstyle.sourceforge.io/) |
| JaCoCo | 0.8.11 | Code coverage reporting | [JaCoCo Docs](https://www.jacoco.org/jacoco/trunk/doc/) |

### Frontend

| Library | Version | Purpose | Documentation |
|---------|---------|---------|---------------|
| Express | 4.18.2 | Web server framework | [Express Docs](https://expressjs.com/) |
| ESLint | 8.44.0 | Code linting | [ESLint Docs](https://eslint.org/docs/latest/) |
| Jest | 29.6.1 | Unit testing | [Jest Docs](https://jestjs.io/) |
| Supertest | 6.3.3 | HTTP endpoint testing | [Supertest Docs](https://github.com/ladjs/supertest) |
| Nodemon | 2.0.22 | Dev server auto-restart | [Nodemon Docs](https://nodemon.io/) |

### Visualization Libraries

No visualization library is currently in use. Charts are rendered using plain SVG via the browser's built-in JavaScript SVG API. This section will be updated when a library is adopted.

---

## Database

| Technology | Purpose | Documentation |
|------------|---------|---------------|
| MariaDB | Relational database | [MariaDB Docs](https://mariadb.com/kb/en/documentation/) |
| MySQL Connector | 8.0.11 | JDBC driver | |

---

## DevOps & Infrastructure

| Technology | Purpose | Documentation |
|------------|---------|---------------|
| Docker | Containerization | [Docker Docs](https://docs.docker.com/) |
| Docker Compose | Multi-container orchestration | [Compose Docs](https://docs.docker.com/compose/) |
| SWAG | Reverse proxy (production) | [SWAG Docs](https://docs.linuxserver.io/general/swag/) |
| GitLab CI | Continuous integration | [GitLab CI Docs](https://docs.gitlab.com/ee/ci/) |