# Design

This page documents the object-oriented design of the ICAV system, including UML class diagrams and sequence diagrams for the backend (Spring Boot) and frontend (Node.js/Express) components.

---

## Class Diagrams

Diagrams show public (+) methods only; private attributes are excluded for consistency across both diagrams.

### Backend class diagram — Spring Boot

[View codebase on main branch](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/tree/main/backend/src/main/java/ca/uoguelph/socs/cis3760/icav)
```mermaid
classDiagram
    class IcavApplication {
        +main(String[] args) void
        +health() String
    }
    class FacilityConditionController {
        +getFacilityCondition() ResponseEntity
        +getFacilityConditionStats() ResponseEntity
        +getFacilityScatterData() ResponseEntity
        +getFacilityHeatmapData() ResponseEntity
    }
    class FacilityConditionService {
        +getFacilityConditionByProvince() List
        +getFacilityConditionStats() List
        +getFacilityScatterData() List
        +getFacilityHeatmapData() List
    }
    class FacilityConditionRepository {
        <<interface>>
        +findAllByOrderByProvinceAsc() List
    }
    class FacilityConditionData {
        +FacilityConditionData()
        +FacilityConditionData(String, int, int, int, int)
        +getProvince() String
        +setProvince(String) void
        +getExcellent() int
        +setExcellent(int) void
        +getGood() int
        +setGood(int) void
        +getFair() int
        +setFair(int) void
        +getPoor() int
        +setPoor(int) void
    }
    class FacilityConditionStats {
        +FacilityConditionStats()
        +FacilityConditionStats(String, int, int, int, int, int, double, double, double, double)
        +getProvince() String
        +setProvince(String) void
        +getExcellent() int
        +setExcellent(int) void
        +getGood() int
        +setGood(int) void
        +getFair() int
        +setFair(int) void
        +getPoor() int
        +setPoor(int) void
        +getTotalFacilities() int
        +setTotalFacilities(int) void
        +getExcellentPercent() double
        +setExcellentPercent(double) void
        +getGoodPercent() double
        +setGoodPercent(double) void
        +getFairPercent() double
        +setFairPercent(double) void
        +getPoorPercent() double
        +setPoorPercent(double) void
    }
    class FacilityScatterData {
        +FacilityScatterData()
        +FacilityScatterData(String, double, double, int)
        +getProvince() String
        +setProvince(String) void
        +getAccessiblePercent() double
        +setAccessiblePercent(double) void
        +getPoorConditionPercent() double
        +setPoorConditionPercent(double) void
        +getTotalFacilities() int
        +setTotalFacilities(int) void
    }
    class FacilityHeatmapData {
        +FacilityHeatmapData()
        +FacilityHeatmapData(String, double, double, int)
        +getProvince() String
        +setProvince(String) void
        +getExcellentPercent() double
        +setExcellentPercent(double) void
        +getPoorPercent() double
        +setPoorPercent(double) void
        +getTotalFacilities() int
        +setTotalFacilities(int) void
    }
    class FacilityAccessibilityController {
        +getFacilityAccessibility() ResponseEntity
        +getFacilityAccessibilityStats() ResponseEntity
    }
    class FacilityAccessibilityService {
        +getFacilityAccessibilityByProvince() List
        +getFacilityAccessibilityStats() List
    }
    class FacilityAccessibilityRepository {
        <<interface>>
        +findAllByOrderByProvinceAsc() List
    }
    class FacilityAccessibilityData {
        +FacilityAccessibilityData()
        +FacilityAccessibilityData(String, int, int)
        +getProvince() String
        +setProvince(String) void
        +getAccessible() int
        +setAccessible(int) void
        +getNotAccessible() int
        +setNotAccessible(int) void
        +getTotal() int
        +getAccessiblePercent() double
    }
    class FacilityAccessibilityStats {
        +FacilityAccessibilityStats()
        +FacilityAccessibilityStats(String, int, int, int, double)
        +getProvince() String
        +setProvince(String) void
        +getAccessible() int
        +setAccessible(int) void
        +getNotAccessible() int
        +setNotAccessible(int) void
        +getTotalFacilities() int
        +setTotalFacilities(int) void
        +getAccessiblePercent() double
        +setAccessiblePercent(double) void
    }
    class JpaRepository {
        <<interface>>
    }
    JpaRepository <|.. FacilityConditionRepository
    JpaRepository <|.. FacilityAccessibilityRepository
    FacilityConditionController ..> FacilityConditionService
    FacilityAccessibilityController ..> FacilityAccessibilityService
    FacilityConditionService ..> FacilityConditionRepository
    FacilityConditionService ..> FacilityAccessibilityRepository
    FacilityAccessibilityService ..> FacilityAccessibilityRepository
    FacilityConditionRepository --> FacilityConditionData
    FacilityAccessibilityRepository --> FacilityAccessibilityData
    FacilityConditionService ..> FacilityConditionStats
    FacilityConditionService ..> FacilityScatterData
    FacilityConditionService ..> FacilityHeatmapData
    FacilityAccessibilityService ..> FacilityAccessibilityStats
```

### Frontend class diagram — Node.js/Express

[View codebase on main branch](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/tree/main/frontend)

The frontend is implemented as Node.js/Express modules rather than TypeScript classes. The diagram represents the module structure, with each module file as a class and its exported functions as methods.

`StackedBarChart` is a React component used for data visualization. The scatter plot and heatmap routes are implemented directly within `IcavServer` alongside the other routes.
```mermaid
classDiagram
classDiagram
    class IcavServer {
        <<module>>
        +proxyApiRequests(req, res) void
        +renderHome(req, res) void
        +renderConditionTable(req, res) void
        +renderConditionChart(req, res) void
        +renderConditionStats(req, res) void
        +renderScatterPlot(req, res) void
        +renderHeatmap(req, res) void
    }
    class StackedBarChart {
        <<module>>
        +StackedBarChart() ReactElement
        +getTotal(d) number
        +getMaxTotal(data) number
        +getScale(data, height) number
        +getSegments(d) Array
        +getBarHeights(d, scale) Array
    }
```

---

## Sequence Diagrams

### Backend sequence diagram — FacilityConditionService.java (scatter plot)

This sequence diagram showcases the getFacilityScatterData() method. It details the interactions within the backend, showing how the service layer fetches, merges, and calculates data from multiple database repositories. Code can be found [here](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/main/backend/src/main/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionService.java#L71)

```mermaid
sequenceDiagram
    autonumber
    actor Client as Express Proxy Server
    participant Controller as FacilityConditionController
    participant Service as FacilityConditionService
    participant CondRepo as FacilityConditionRepository
    participant AccRepo as FacilityAccessibilityRepository
    participant DB as Database

    Client->>Controller: GET /api/facilities/scatter
    Controller->>Service: getFacilityScatterData()
    
    Service->>CondRepo: findAllByOrderByProvinceAsc()
    CondRepo->>DB: Query condition records
    DB-->>CondRepo: Return ResultSet
    CondRepo-->>Service: List<FacilityConditionData>
    
    Service->>AccRepo: findAllByOrderByProvinceAsc()
    AccRepo->>DB: Query accessibility records
    DB-->>AccRepo: Return ResultSet
    AccRepo-->>Service: List<FacilityAccessibilityData>
    
    Note over Service: Map condition & accessibility data by province
    Note over Service: Filter for matching provinces
    Note over Service: Calculate poor% and accessible%
    Note over Service: Create FacilityScatterData DTOs
    
    Service-->>Controller: List<FacilityScatterData>
    Controller-->>Client: ResponseEntity.ok(data) (JSON Response)
```


### Frontend sequence diagram — StackedBarChart.js

This sequence diagram maps out the data-fetching lifecycle of the StackedBarChart React component, detailing its interactions with the Express proxy server and the Spring Boot backend. The code this diagram is made for can be found [here](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/main/frontend/components/StackedBarChart.js)

```mermaid
sequenceDiagram
    autonumber
    actor User as Browser / DOM
    participant React as StackedBarChart (React)
    participant Proxy as Express Server (server.js)
    participant Backend as Spring Boot (Backend)

    User->>React: Mounts Component
    React->>User: Renders Loading State (UI)
    React->>React: useEffect() triggers on mount
    
    React->>Proxy: GET /api/facilities/condition
    Note over Proxy: Proxy middleware intercepts request
    Proxy->>Backend: GET http://backend:8080/facilities/condition
    
    Backend-->>Proxy: Returns Facility Data (JSON)
    Note over Proxy: Copies headers & formats response
    Proxy-->>React: Forwards JSON Response
    
    React->>React: res.json()
    React->>React: setData(data) & setLoading(false)
    Note over React: State change triggers re-render
    
    React->>User: Renders final Table/Chart elements
```

