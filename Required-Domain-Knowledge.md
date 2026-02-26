# Required Domain Knowledge

This page provides background knowledge resources for the technologies and concepts used in the Saffron project.

## Table of Contents

- [Agile & Scrum](#agile--scrum)
- [Containerization & Docker](#containerization--docker)
- [Version Control & Git](#version-control--git)
- [Testing](#testing)
- [Continuous Integration](#continuous-integration)
- [Code Quality](#code-quality)
- [Data Visualization](#data-visualization)
- [Infrastructure & Accessibility Data](#infrastructure--accessibility-data)

---

## Agile & Scrum

[Agile Software Development](https://moodle.socs.uoguelph.ca) - Iterative development methodology emphasizing collaboration and flexibility

[Scrum](https://moodle.socs.uoguelph.ca) - Framework for managing work with sprints, standups, and retrospectives

[Sprint Planning](https://moodle.socs.uoguelph.ca) - Meeting to define sprint goals and select backlog items

**Key Concepts:**

- Product Backlog: Prioritized list of features and tasks
- Sprint Backlog: Items selected for the current sprint
- Daily Standup: Brief daily sync meeting
- Sprint Review: Demo of completed work
- Sprint Retrospective: Team reflection on process improvements

---

## Containerization & Docker

[Containerization Concepts](https://moodle.socs.uoguelph.ca) - Packaging applications with their dependencies

[Docker](https://docs.docker.com/) - Platform for building and running containers

[Docker Compose](https://docs.docker.com/compose/) - Tool for defining multi-container applications

**Key Concepts:**

- Images: Blueprints for containers
- Containers: Running instances of images
- Volumes: Persistent data storage
- Networks: Container communication

---

## Version Control & Git

[Git Basics](https://git-scm.com/doc) - Distributed version control system

[GitLab](https://gitlab.socs.uoguelph.ca/) - Platform for repository hosting, CI/CD, and collaboration

**Key Concepts:**

- Branching: Creating separate development lines
- Merge Requests: Code review and integration process
- Issue-Based Branching: Linking branches to issues

---

## Testing

[Unit Testing](https://moodle.socs.uoguelph.ca) - Testing individual components in isolation

[Test Doubles](https://moodle.socs.uoguelph.ca) - Mocks, stubs, spies for isolating dependencies

[Testing Frameworks](https://moodle.socs.uoguelph.ca) - JUnit (Java), Jest (TypeScript)

**Key Concepts:**

- Arrange-Act-Assert (AAA) pattern
- Code coverage
- Test isolation

---

## Continuous Integration

[CI/CD Pipelines](https://moodle.socs.uoguelph.ca) - Automated build, test, and deployment

[GitLab CI](https://docs.gitlab.com/ee/ci/) - Pipeline configuration with `.gitlab-ci.yml`

**Key Concepts:**

- Stages: build, lint, test
- Jobs: Individual pipeline tasks
- Artifacts: Build outputs

---

## Code Quality

[Coding Standards](https://moodle.socs.uoguelph.ca) - Consistent formatting and naming conventions

[Static Analysis](https://moodle.socs.uoguelph.ca) - Automated code inspection (ESLint, Checkstyle)

[Code Review](https://moodle.socs.uoguelph.ca) - Peer review of merge requests

**Key Concepts:**

- Linters: Enforce style rules
- Code smells: Indicators of potential problems
- Refactoring: Improving code structure

**External Resources**

- [Scrum Guide](https://scrumguides.org/)
- [Docker Documentation](https://docs.docker.com/)
- [Git Documentation](https://git-scm.com/doc)
- [Spring Boot Reference](https://docs.spring.io/spring-boot/docs/current/reference/html/)
- [React Documentation](https://react.dev/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)

---

## Data Visualization

A visualization is not a raw data table — it should help a specific viewer understand the relationship between a small number of data columns (typically 2–4). Visualizations are always designed for a target persona, not a general audience. Selecting the right subset of data and the right chart type for that persona is part of the task.

**Chart Types Used in This Project**

| Chart Type | Best For |
|------------|----------|
| Stacked Bar | Comparing composition across categories (e.g. condition mix by province) |
| Scatter / Bubble | Showing relationships between two continuous variables; bubble size encodes a third |
| Heatmap | Showing intensity across a two-dimensional grid of categories |
| Line (Dual Axes) | Comparing two differently-scaled metrics over a shared dimension |
| Radar | Comparing multiple metrics across a small set of entities |

**Key Concepts**

- A visualization selects only the data needed to answer a specific question — not all available columns
- Encoding: using position, colour, and size to represent data values
- Persona-driven design: the chart type and data subset are chosen for a specific user, not every possible viewer

**Frontend Libraries (React/TypeScript)**

- [ECharts (echarts-for-react)](https://echarts.apache.org/en/index.html) - Supports bar, scatter, heatmap, radar, line, bubble
- [Vega-Lite (react-vega)](https://vega.github.io/vega-lite/) - Declarative grammar for charts
- [Chart.js (react-chartjs-2)](https://www.chartjs.org/) - Lightweight option for bar and line charts
- [Leaflet](https://leafletjs.com/) - Interactive maps (if geographic overlays are needed)

**Further Reading**

- [Information is Beautiful](https://informationisbeautiful.net/) - Examples of effective data visualization

---

## Infrastructure & Accessibility Data

This project uses two Statistics Canada datasets that must be joined on a common region dimension to produce meaningful visualizations.

**Dataset 1 — Physical Condition of Public Facilities (34-10-0180-01)**

Inventory distribution of publicly owned culture, recreation, and sport facilities by physical condition rating.

- Condition categories: Excellent, Good, Fair, Poor
- Granularity: Province/territory
- Source: [Statistics Canada 34-10-0180-01](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=3410018001)

**Dataset 2 — Accessibility of Public Facilities (34-10-0191-01)**

Percentage of publicly owned culture, recreation, and sport facilities that allow accessibility, broken down by urban/rural classification and population size.

- Key metric: % of facilities that are accessible
- Granularity: Province/territory, urban/rural
- Source: [Statistics Canada 34-10-0191-01](https://www150.statcan.gc.ca/t1/tbl1/en/tv.action?pid=3410019101)

**Key Domain Concepts**

- **Physical condition rating**: A categorical assessment (Excellent/Good/Fair/Poor) of a facility's structural and operational state
- **Accessibility**: Whether a facility meets accessibility standards (e.g. wheelchair access, barrier-free design)
- **Urban/rural classification**: Statistics Canada classifies regions by population density; accessibility rates often differ significantly between urban and rural areas
- **Equity lens**: The combination of condition and accessibility data allows analysis of which regions have facilities that are both in poor condition and less accessible — highlighting areas where investment would have the greatest equity impact