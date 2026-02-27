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
| Frontend | TypeScript | Type-safe JavaScript for UI logic |
| Frontend | JavaScript | Runtime language (compiled from TypeScript) |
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
| React | 17.0.2 | UI component library | [React Docs](https://react.dev/) |
| TypeScript | 4.3.2 | Type-safe JavaScript | [TypeScript Docs](https://www.typescriptlang.org/docs/) |
| React Scripts | 5.0.1 | Build tooling (Create React App) | [CRA Docs](https://create-react-app.dev/) |
| ESLint | 8.48.0 | Code linting | [ESLint Docs](https://eslint.org/docs/latest/) |
| Prettier | 3.0.3 | Code formatting | [Prettier Docs](https://prettier.io/docs/en/) |

### Visualization Libraries

> _Specific libraries will be confirmed once the placeholder app is committed. The following are the planned candidates based on project requirements._

| Library | Purpose | Documentation |
|---------|---------|---------------|
| ECharts (echarts-for-react) | Bar, scatter, heatmap, radar, bubble charts | [ECharts Docs](https://echarts.apache.org/en/index.html) |
| Chart.js (react-chartjs-2) | Lightweight bar and line charts | [Chart.js Docs](https://www.chartjs.org/docs/latest/) |
| Leaflet | Interactive maps (if geographic overlays required) | [Leaflet Docs](https://leafletjs.com/) |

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