# System Design

This page documents the system architecture, database design, and RESTful API for the ICAV application. It is updated each sprint as the design evolves.

## Table of Contents

- [Architecture](#architecture)
- [Database Design](#database-design)
- [RESTful API](#restful-api)

---

## Architecture

ICAV is a containerized, 3-tier web application orchestrated with Docker Compose. The system consists of three containers:

| Container | Technology | Port | Role |
|-----------|------------|------|------|
| Frontend | Node.js / Express | 3000 | Serves HTML pages and SVG visualizations; fetches data from the backend API |
| Backend | Spring Boot (Java 17) | 8080 | REST API layer; queries the database and returns JSON |
| Database | MariaDB 11 | 3306 | Stores facility condition data; seeded from Statistics Canada dataset at container startup |

Two Statistics Canada datasets are loaded into the database via an SQL initialization script (`database/init/01-init.sql`) when the database container first starts: Table 34-10-0180-01 (facility condition data) and Table 34-10-0191-01 (facility accessibility data). There is no live data ingestion at runtime.

### Architecture Diagram

> **Note:** GitLab's Mermaid renderer is currently on version 10.7 and does not support `architecture-beta` diagrams (requires v11+). The Mermaid code is provided below for reference, and a rendered screenshot is included beneath it. Rendered using [mermaid.live](https://mermaid.live).
```
architecture-beta
  group icav(cloud)[ICAV Docker Compose]

  service browser(internet)[User Browser]
  service frontend(server)[Frontend Node Express port 3000] in icav
  service backend(server)[Backend Spring Boot port 8080] in icav
  service db(database)[Database MariaDB port 3306] in icav

  browser:R --> L:frontend
  frontend:R --> L:backend
  backend:B --> T:db
```

_Rendered architecture diagram:_

![ICAV_Architecture_Diagram](uploads/1e9517a083c8906b23cd089d0885180c/ICAV_Architecture_Diagram.png){width=900 height=586}

---

## Database Design

### ER Diagram

The schema contains two tables. `FACILITY_CONDITION_DATA` stores physical condition ratings by province (Statistics Canada Table 34-10-0180-01). `FACILITY_ACCESSIBILITY_DATA` stores accessibility counts by province (Statistics Canada Table 34-10-0191-01).
```mermaid
erDiagram
FACILITY_CONDITION_DATA {
    int id PK
    varchar province
    int excellent
    int good
    int fair
    int poor
    timestamp created_at
}

FACILITY_ACCESSIBILITY_DATA {
    int id PK
    varchar province
    int accessible
    int not_accessible
    timestamp created_at
}
```

> Two database views are derived from these tables at query time. `facility_condition_stats` extends `FACILITY_CONDITION_DATA` with computed percentage columns. `facility_accessibility_stats` extends `FACILITY_ACCESSIBILITY_DATA` with computed percentage columns. Neither is a stored table and neither has a separate ER representation.

### Data Dictionary

**Table: `facility_condition_data`**

| Column | Type | Semantics | Constraints |
|--------|------|-----------|-------------|
| id | INT | Unique identifier for each province record | Primary Key, Auto-increment |
| province | VARCHAR(100) | Name of the Canadian province or territory | NOT NULL |
| excellent | INT | Count of facilities rated Excellent | DEFAULT 0 |
| good | INT | Count of facilities rated Good | DEFAULT 0 |
| fair | INT | Count of facilities rated Fair | DEFAULT 0 |
| poor | INT | Count of facilities rated Poor | DEFAULT 0 |
| created_at | TIMESTAMP | Timestamp when the record was inserted | DEFAULT current_timestamp |

**Derived view: `facility_condition_stats`**

This view extends `facility_condition_data` with the following computed columns. It is queried by the `/api/facilities/stats` endpoint.

| Column | Type | Semantics |
|--------|------|-----------|
| total_facilities | INT | Sum of excellent + good + fair + poor for the province |
| excellent_percent | DOUBLE | Percentage of facilities rated Excellent, rounded to 2 decimal places |
| good_percent | DOUBLE | Percentage of facilities rated Good, rounded to 2 decimal places |
| fair_percent | DOUBLE | Percentage of facilities rated Fair, rounded to 2 decimal places |
| poor_percent | DOUBLE | Percentage of facilities rated Poor, rounded to 2 decimal places |

**Table: `facility_accessibility_data`**

| Column | Type | Semantics | Constraints |
|--------|------|-----------|-------------|
| id | INT | Unique identifier for each province record | Primary Key, Auto-increment |
| province | VARCHAR(100) | Name of the Canadian province or territory | NOT NULL |
| accessible | INT | Count of facilities rated as accessible | DEFAULT 0 |
| not_accessible | INT | Count of facilities rated as not accessible | DEFAULT 0 |
| created_at | TIMESTAMP | Timestamp when the record was inserted | DEFAULT current_timestamp |

**Derived view: `facility_accessibility_stats`**

This view extends `facility_accessibility_data` with the following computed columns. It is queried by the `/api/facilities/accessibility/stats` endpoint.

| Column | Type | Semantics |
|--------|------|-----------|
| total_facilities | INT | Sum of accessible + not_accessible for the province |
| accessible_percent | DOUBLE | Percentage of facilities rated accessible, rounded to 2 decimal places |

---

## RESTful API

The backend exposes a REST API following CRUD principles. The base URL for all endpoints is `/api/facilities`. This table is updated each sprint as new endpoints are implemented.

| HTTP Verb | CRUD operation | Endpoint | Purpose of Endpoint | User Story Title and Link | Sprint Implemented |
|-----------|----------------|----------|---------------------|---------------------------|--------------------|
| GET | Read | /api/facilities/condition | GET endpoint to retrieve facility condition data by province | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/stats | GET endpoint to retrieve facility condition statistics with percentages | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/accessibility | GET endpoint to retrieve facility accessibility data by province | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/accessibility/stats | GET endpoint to retrieve facility accessibility statistics with percentages | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/scatter | GET endpoint to retrieve combined accessibility % vs poor condition % per province for scatter plot | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/heatmap | GET endpoint to retrieve facility condition percentages by province for heatmap visualization | [Heatmap](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12) | Sprint 7 |


---

## Visualizations

This section identifies visualizations in the ICAV application, divided into **Implemented** (currently deployed) and **Planned** (scheduled for future sprints).

---

### Implemented

#### Scatter Plot: Facility Accessibility vs. Poor Condition by Province

*[Epic: 1. Data Visualization](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics/2) — [Issue #4](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4)*


**Persona & decision:** This visualization is important for **Kimberly Black (manager of parks and recreation services)** because it helps them identify provinces with both low accessibility as well as deteriorating infrastructure. She can further use this visualization to easily explain her chosen allocations of funding in order to provide equity amongst the nation.

**Question answered:** This visualization helps the viewer answer: "Which provinces/territories have the greatest percentage of facilities that are classified as "poor", and what percentage of facilities are accessible?"

**Data & transformations:**

- **Data sources:** `facility_condition_data` (columns: `province`, `excellent`, `good`, `fair`, `poor`) and `facility_accessibility_data` (columns: `province`, `accessible`, `not_accessible`); endpoint: `GET /api/facilities/scatter`
- **Derived fields:** `poor_percent = poor / (excellent + good + fair + poor) * 100`; `accessible_percent = accessible / (accessible + not_accessible) * 100`; `total_facilities = excellent + good + fair + poor` (used to determine bubble volume)
- **Filters:** Intersection filter applied; strictly includes provinces that possess complete records in both the condition and accessibility tables.
- **Display:** 2D bubble scatter plot; X-axis represents `accessible_percent`, Y-axis represents `poor_percent`, and bubble size represents `total_facilities`; tooltip on hover displays exact province data.

---

#### Stacked Bar Chart: Facility Condition Breakdown by Province

*[Epic: 1. Data Visualization](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics/2) — [Issue #3](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3)*

**Persona & decision:** This visualization is important for **Kimberly Black (manager of parks and recreation services)** because it provides a side-by-side comparison amongst provinces and territories that detail the number of facilities that fall into either the excellent, good, fair, or poor categories

**Question answered:** This visualization helps the viewer answer: "What is the total volume of public facilities in each province/territory, and how are those totals broken down by condition?"

**Data & transformations:**
- **Data sources:** `facility_condition_data` (columns: `province`, `excellent`, `good`, `fair`, `poor`); endpoint: `GET /api/facilities/condition/stats` *(Update endpoint if your controller routing differs)*
- **Derived fields:** `total_facilities = excellent + good + fair + poor`; proportional percentages calculated for tooltips (`excellent_percent`, `good_percent`, `fair_percent`, `poor_percent`) rounded to two decimal places.
- **Filters:** None applied; all 13 provinces and territories are included and ordered alphabetically by default.
- **Display:** Side-by-side stacked bar chart per province and territory showing number of facilities on the y-axis. Each "stack" of the bar chart details one of the facility condition categories (Excellent, Good, Fair, Poor).
 

---

#### Canada-wide Heatmap: Facility Condition Intensity by Province

*[Epic: 4. Geospatial Mapping](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics/5) — [Issue #12](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)*

**Persona & decision:** This visualization is important for **Kimberly Black (manager of parks and recreation services)** because it provides an immediate geographic overview of facility condition quality across Canada, letting her spot regional patterns and outliers without reading a data table, and quickly prioritize which provinces need the most attention.

**Question answered:** This visualization helps the viewer answer: "Which provinces have the highest concentration of facilities in excellent condition, and which are falling furthest behind?"

**Data & transformations:**
- **Data sources:** `FACILITY_CONDITION_DATA` (columns: `province`, `excellent`, `good`, `fair`, `poor`); endpoint: `GET /api/facilities/heatmap`
- **Derived fields:** `excellent_percent = excellent / (excellent + good + fair + poor) × 100`; `poor_percent = poor / (excellent + good + fair + poor) × 100`; `total_facilities = excellent + good + fair + poor`; provinces categorized into 5 tiers: Excellent (≥42%), Very Good (40–41.9%), Good (38–39.9%), Fair (36–37.9%), Poor (<36%)
- **Filters:** User-selectable province filter via dropdown; all 13 provinces and territories shown by default; filtered-out provinces are greyed out rather than removed
- **Display:** SVG choropleth map of Canada; each province shaded on a colour gradient from dark green (highest `excellent_percent`) to orange (lowest); tooltip on hover shows province name, condition tier, `excellent_percent`, `poor_percent`, and `total_facilities`; colour legend included

---

### Planned

#### Comparison Tool for Regional Data

*[Epic: 2. Customization and Comparative Analysis](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics/3) — [Issue #1](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/1)*

**Persona & decision:** This visualization is important for **Kimberly Black (manager of parks and recreation services)** because it allows her to select two or more provinces and view their key accessibility and condition metrics side by side, enabling direct benchmarking to support evidence-based funding and planning decisions.

**Question answered:** This visualization helps the viewer answer: "How do the accessibility rates and facility condition profiles of two or more selected provinces compare to each other?"

**Data & transformations:**
- **Data sources:** `FACILITY_CONDITION_DATA` (columns: `province`, `excellent`, `good`, `fair`, `poor`) and `FACILITY_ACCESSIBILITY_DATA` (columns: `province`, `accessible`, `not_accessible`)
- **Derived fields:** Per selected province — `accessible_percent = accessible / (accessible + not_accessible) × 100`; `poor_percent = poor / total × 100`; `excellent_percent = excellent / total × 100`; `total_facilities = excellent + good + fair + poor`
- **Filters:** User selects a minimum of 2 provinces to compare; data updates dynamically on selection; provinces with missing data display a clear "no data" indicator rather than breaking the chart
- **Display:** Side-by-side grouped chart per selected province showing condition breakdown and accessibility metrics; multi-province selection UI with dynamic updates