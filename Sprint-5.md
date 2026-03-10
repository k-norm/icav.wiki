## Required Links

- [Sprint 5 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2345)
- Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/5+
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/6+
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/7+
- [Commits page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main)
- [Branches page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/branches)
- [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/cadences/165/iterations/3001)
- Provide a link to the GitLab [analytics dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/dashboards):
  * [Productivity metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron&merged_after=2026-01-31T00:00:00Z&merged_before=2026-03-02T23:59:59Z)
  * [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
- Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

---

# Information and Links for Sprint 5 requirements

## Development (60)

* See https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design for system design, architecture, and database design.

#### RESTful service definition (10)

| HTTP Verb | CRUD operation | Endpoint | Purpose of Endpoint | User Story Title and Link | Sprint Implemented |
|-----------|----------------|----------|---------------------|---------------------------|--------------------|
| GET | Read | /api/facilities/condition | GET endpoint to retrieve facility condition data by province | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/stats | GET endpoint to retrieve facility condition statistics with percentages | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |

### User Story (25)

Below screen recording shows the visual representation (stacked bar graph) of the facility condition statistics by province.

![Screen Recording 2026-03-09 at 8.26.02 PM.mp4](uploads/a271e63e0394621f14468fa562c6704f/Screen_Recording_2026-03-09_at_8.26.02_PM.mp4)

<details>
<summary>

### Implementation Details

</summary>

#### Bar Chart, Table, and Statistics Features

This section documents the implementation of the facility condition visualization features: stacked bar chart, data table, and statistics dashboard.

##### Database Schema and Data Model

**Facility Condition Data Table:**

```sql
CREATE TABLE facility_condition_data (
    id BIGINT AUTO_INCREMENT PRIMARY KEY,
    province VARCHAR(255) NOT NULL,
    excellent INT NOT NULL,
    good INT NOT NULL,
    fair INT NOT NULL,
    poor INT NOT NULL
);
```

**Sample Data:**

```sql
INSERT INTO facility_condition_data (province, excellent, good, fair, poor) VALUES
('Ontario', 850, 720, 480, 150),
('Quebec', 780, 650, 420, 130),
('British Columbia', 620, 550, 380, 120);
-- ... additional provinces
```

**Statistics View:**

```sql
CREATE VIEW facility_condition_stats AS
SELECT
    province,
    excellent,
    good,
    fair,
    poor,
    (excellent + good + fair + poor) as total_facilities,
    ROUND((excellent / (excellent + good + fair + poor)) * 100, 2) as excellent_percent,
    ROUND((good / (excellent + good + fair + poor)) * 100, 2) as good_percent,
    ROUND((fair / (excellent + good + fair + poor)) * 100, 2) as fair_percent,
    ROUND((poor / (excellent + good + fair + poor)) * 100, 2) as poor_percent
FROM facility_condition_data;
```

##### Backend Implementation

**JPA Entity:**

```java
@Entity
@Table(name = "facility_condition_data")
public class FacilityConditionData {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false)
    private String province;

    @Column(nullable = false)
    private int excellent;

    @Column(nullable = false)
    private int good;

    @Column(nullable = false)
    private int fair;

    @Column(nullable = false)
    private int poor;

    // Getters and setters...
}
```

**Repository Layer:**

```java
@Repository
public interface FacilityConditionRepository extends JpaRepository<FacilityConditionData, Long> {
    List<FacilityConditionData> findAllByOrderByProvinceAsc();
}
```

**Service Layer:**

```java
@Service
public class FacilityConditionService {

    @Autowired
    private FacilityConditionRepository repository;

    public List<FacilityConditionData> getFacilityConditionByProvince() {
        return repository.findAllByOrderByProvinceAsc();
    }

    public List<FacilityConditionStats> getFacilityConditionStats() {
        return repository.findAllByOrderByProvinceAsc().stream()
            .map(this::calculateStats)
            .collect(Collectors.toList());
    }

    private FacilityConditionStats calculateStats(FacilityConditionData data) {
        int total = data.getExcellent() + data.getGood() + data.getFair() + data.getPoor();
        return new FacilityConditionStats(
            data.getProvince(),
            data.getExcellent(), data.getGood(), data.getFair(), data.getPoor(),
            total,
            Math.round((data.getExcellent() * 100.0f) / total * 100) / 100.0f,
            Math.round((data.getGood() * 100.0f) / total * 100) / 100.0f,
            Math.round((data.getFair() * 100.0f) / total * 100) / 100.0f,
            Math.round((data.getPoor() * 100.0f) / total * 100) / 100.0f
        );
    }
}
```

**Controller Layer:**

```java
@RestController
@RequestMapping("/api/facilities")
public class FacilityConditionController {

    @Autowired
    private FacilityConditionService service;

    @GetMapping("/condition")
    public List<FacilityConditionData> getFacilityCondition() {
        return service.getFacilityConditionByProvince();
    }

    @GetMapping("/stats")
    public List<FacilityConditionStats> getFacilityConditionStats() {
        return service.getFacilityConditionStats();
    }
}
```

##### Frontend Implementation

**Bar Chart Visualization (SVG):**

```javascript
function renderChart(data) {
    const chartContainer = document.getElementById('chart');
    // SVG dimensions and setup...
    const margin = { top: 20, right: 20, bottom: 160, left: 60 };
    const width = chartContainer.clientWidth - margin.left - margin.right;
    const height = 500 - margin.top - margin.bottom;

    // Create SVG
    const svg = document.createElementNS('http://www.w3.org/2000/svg', 'svg');
    svg.setAttribute('width', chartContainer.clientWidth);
    svg.setAttribute('height', margin.top + height + margin.bottom);

    // Colors for stacked bars
    const colors = {
        excellent: '#8884d8',
        good: '#82ca9d',
        fair: '#ffc658',
        poor: '#ff8042'
    };

    // Render stacked bars for each province
    data.forEach((d, i) => {
        const x = i * barSpacing + (barSpacing - barWidth) / 2;
        let y = height;

        const segments = [
            { value: d.excellent, color: colors.excellent, label: 'Excellent' },
            { value: d.good, color: colors.good, label: 'Good' },
            { value: d.fair, color: colors.fair, label: 'Fair' },
            { value: d.poor, color: colors.poor, label: 'Poor' }
        ];

        segments.forEach(seg => {
            const segHeight = seg.value * scale;
            const rect = document.createElementNS('http://www.w3.org/2000/svg', 'rect');
            rect.setAttribute('x', x);
            rect.setAttribute('y', y - segHeight);
            rect.setAttribute('width', barWidth);
            rect.setAttribute('height', segHeight);
            rect.setAttribute('fill', seg.color);
            rect.setAttribute('stroke', 'white');
            rect.setAttribute('stroke-width', '1');
            g.appendChild(rect);
            y -= segHeight;
        });
    });
}
```

**Data Table Implementation:**

```javascript
function renderTable(data) {
    const container = document.getElementById('table-container');
    let html = '<table>';
    html += '<thead><tr>';
    html += '<th>Province</th><th>Excellent</th><th>Good</th><th>Fair</th><th>Poor</th><th>Total</th>';
    html += '</tr></thead><tbody>';

    data.forEach(d => {
        const total = d.excellent + d.good + d.fair + d.poor;
        html += '<tr>';
        html += '<td>' + d.province + '</td>';
        html += '<td>' + d.excellent.toLocaleString() + '</td>';
        html += '<td>' + d.good.toLocaleString() + '</td>';
        html += '<td>' + d.fair.toLocaleString() + '</td>';
        html += '<td>' + d.poor.toLocaleString() + '</td>';
        html += '<td><strong>' + total.toLocaleString() + '</strong></td>';
        html += '</tr>';
    });

    html += '</tbody></table>';
    container.innerHTML = html;
}
```

**Statistics Dashboard:**

```javascript
function renderStats(data) {
    const container = document.getElementById('stats-container');
    let html = '<table>';
    html += '<thead>';
    html += '<tr>';
    html += '<th class="province-cell">Province</th>';
    html += '<th>Excellent (Count)</th><th>Excellent (%)</th>';
    html += '<th>Good (Count)</th><th>Good (%)</th>';
    html += '<th>Fair (Count)</th><th>Fair (%)</th>';
    html += '<th>Poor (Count)</th><th>Poor (%)</th>';
    html += '<th>Total</th>';
    html += '</tr></thead><tbody>';

    data.forEach(d => {
        html += '<tr>';
        html += '<td class="province-cell">' + d.province + '</td>';
        html += '<td>' + d.excellent.toLocaleString() + '</td>';
        html += '<td>' + d.excellent_percent.toFixed(2) + '%</td>';
        // ... additional columns for good, fair, poor
        html += '<td><strong>' + d.total_facilities.toLocaleString() + '</strong></td>';
        html += '</tr>';
    });

    html += '</tbody></table>';
    container.innerHTML = html;
}
```

##### Key Features Implemented

1. **Stacked Bar Chart:**
   - SVG-based visualization with hover effects
   - Color-coded segments (Excellent: purple, Good: green, Fair: yellow, Poor: red)
   - Staggered province labels to prevent overlap
   - Interactive tooltips showing segment values
2. **Data Table:**
   - Clean HTML table with province-wise facility counts
   - Number formatting with commas for readability
   - Highlighted total column
   - Responsive design with alternating row colors
3. **Statistics Dashboard:**
   - Comprehensive table showing both counts and percentages
   - Overall summary section with national aggregates
   - Facility condition category definitions
   - Professional styling with proper spacing and typography

##### API Endpoints

- `GET /api/facilities/condition` - Raw facility condition data by province
- `GET /api/facilities/stats` - Processed statistics with percentage calculations

##### Frontend Routes

- `/chart/condition` - Interactive stacked bar chart
- `/table/condition` - Data table view
- `/stats/condition` - Statistics dashboard with percentages

##### Technologies Used

- **Backend:** Spring Boot 3.2.2, Spring Data JPA, MariaDB
- **Frontend:** Node.js/Express, JavaScript, SVG for charts
- **Database:** MariaDB 11 with initialization scripts
- **Containerization:** Docker Compose for development and deployment

</details>


<details>
<summary>

#### Unit Tests

</summary>

#### Frontend Tests

Frontend unit tests cover bar rendering logic, condition colour mapping, and API error handling. Tests are written in Jest using `@jest-environment node`.

**How to Run:**

```bash
cd frontend 
npm install
npm test
```

**To View Coverage**: `npm test -- --coverage --coverageReporters=text`

The current coverage is \~35.71%.

![Screenshot 2026-03-09 at 9.06.24 PM.png](uploads/18ed843228fa52dca904b388375562bc/Screenshot_2026-03-09_at_9.06.24_PM.png){width="643" height="284"}

#### Backend Tests

**How to Run:**

```bash
cd backend
gradle test
```

Find the full Jacoco report at: backend/build/reports/jacoco/test/html/index.html

**Purpose:**\
Test `FacilityConditionService` logic without connecting to a real database.

**Mocks Used:**

- `@Mock FacilityConditionRepository` – creates a fake repository to control test data.
- `@InjectMocks FacilityConditionService` – creates the real service but injects the mocked repository.

**Initialization:**

- `MockitoAnnotations.openMocks(this)` – activates mocks and performs injection.

**Test Setup:**

- Create sample test data:

  ```java
  FacilityConditionData data = new FacilityConditionData("Ontario", 100, 50, 30, 20);
  ```
- Define mock behavior:

  ```java
  when(facilityConditionRepository.findAllByOrderByProvinceAsc())
      .thenReturn(List.of(data));
  ```

**Coverage Notes:**

- Required minimum test coverage: **30%**
- Actual coverage achieved: **64%**
- Since the service is small, high coverage was achieved with minimal tests. ![Screenshot_2026-03-09_at_1.49.20_PM](uploads/e5e0bd2b01b0c67e4bde9fe6af95f1c1/Screenshot_2026-03-09_at_1.49.20_PM.png){width="900" height="198"}

#### **Pipeline**

Below screenshot is proof that our pipeline passes for both linters and tests. The merge will fail if any of the tests or linters fail.

Check this [link](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/pipelines/241401) and open tests to know more on code coverage and test suites.

![image.png](/groups/cis3760w26/saffron/-/wikis/uploads/f65fdc2220d3c3545e895bb707ada4b8/image.png){width="900" height="538"}![image.png](/groups/cis3760w26/saffron/-/wikis/uploads/87d53d3b6223a1e40b8ad1d8a3972e64/image.png){width="900" height="552"}

</details>

---

## Technology Use (10)

### Containers (5)

All containers (frontend, backend and database) are running.

![image.png](uploads/c675f9c6998381ae38fc6535700f835f/image.png){width="900" height="552"}

### Deployment (5)
[Deployment wiki page](/Deployment-Instructions)

---

## Scrum process (30)

### User story composition (25)

<details>
<summary>

cis3760w26/saffron/icav#3+

</summary>

 As a Parks and Recreation Manager, I want to view a stacked bar chart showing facility condition mix (Excellent, Good, Fair, Poor) by province or territory so that I can quickly compare infrastructure quality across regions.

#### Definition of Done

**1. Acceptance Criteria:**

* [ ] Chart displays the expected condition categories: Excellent, Good, Fair, Poor
* [ ] Data is grouped by province/territory.
* [ ] Uses the provided dataset(s) for the chart.

**2. Code Quality:**

* [ ] Code is reviewed and approved by one other team member.
* [ ] Code adheres to the project's coding standards and guidelines.
* [ ] Unit tests are written for all new code.
* [ ] No linting or static analysis errors.

**3. Testing:**

* [ ] All unit tests pass.
* [ ] Manual testing is performed and documented.

**4. Deployment:**

* [ ] The feature is merged to development, then to main. From there, it's deployed to the team server.

</details>

### Agile Meetings (5)

**Thursday, March 5 @ 1 - 2:20 pm**

**Sprint Retrospective**

What went well:

- Everything was assigned well
- Included additional user stories
- Planning was good and thorough
- Clear idea of what topic we wanted and everyone came prepared
- The user stories were detailed
- Wiki was updated very well and efficiently
- Consistent use of the wiki
- Got the user stories from the highest priority epic, so it is well structured

What could be improved:

- Could have started earlier, left it a little late (Thursday)
- Some of the work depends on others, so try to coordinate earlier. (Last week was a special case.)

New implementations:

- Tuesday 9 pm product backlog meeting and current sprint meeting.

**General Meeting**

![image](uploads/5e74c79aea2723e1f90e2c318fbcb6ec/image.png){width="718" height="572"}

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [System Design](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design) - Created System Design page with architecture diagram, ER diagram, data dictionary, and RESTful API table
- [Home](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Home) - Updated frontend stack description and added System Design link
- [Product Info](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Product-Info) - Updated tech stack description to reflect actual implementation
- [Docker Setup Instructions](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Docker-Setup-Instructions) - Updated frontend container description
- [Languages and Libraries](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Languages-and-Libraries) - Updated to reflect actual frontend stack and removed unused libraries
- [Development Tools](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Development-Tools) - Updated frontend tooling references

**Git Activity:**

- [Commits by Yingqi](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [RESTful service table: Row 1](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-5/diff?version_id=78df57c6edd0bce8d443c0d0225a07219a6dc441) and [RESTful service table: Row 2](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-5/diff?version_id=b5a9f48490a891b5d6aa6b4df63f9bd9e059e4a8)- Worked on the RESTful service description and filled out the required endpoints in the table format in RESTful service definition section. 

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**
- [MR 4](cis3760w26/saffron/icav!4) - Reviewed the merge request for submission
- [MR 5](cis3760w26/saffron/icav!5) - Reviewed MR for submission


**Wiki Contributions:**

- Added meeting notes on this page for the multiple meetings we had

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [Deployment Instructions](/Deployment-Instructions) - Wiki for how to deploy

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/5 - Wrote frontend unit tests for the StackedBarChart component.

**Wiki Contributions:**

- Created the initial Sprint 5 wiki page and issues board. Documented frontend unit test implementation.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- [Stacked Bar Chart Implementation](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) - Implemented interactive SVG-based stacked bar chart visualization showing facility condition data by province with color-coded segments (Excellent: purple, Good: green, Fair: yellow, Poor: red)
- [Data Table View](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) - Created clean HTML table displaying facility condition counts by province with proper number formatting and responsive design
- [Statistics Dashboard](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) - Built comprehensive statistics page with percentage calculations, facility condition category definitions, and overall summary aggregations
- [Database Integration](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) - Migrated from hardcoded data to MariaDB database with JPA entities, repository pattern, and service layer calculations
- [Deployment Configuration](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/7) - Created production-ready docker-compose file for deployment with proper MariaDB configuration and service dependencies

**Wiki Contributions:**

- [Implementation Details Documentation](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/wikis/Wiki) - Added comprehensive technical documentation covering database schema, backend implementation (JPA/Service/Controller), frontend visualizations, and API endpoints with code snippets
- [System Design Updates](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/wikis/Wiki) - Updated RESTful API table with new endpoints and implementation details

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/feature/stacked-bar-chart-and-stats?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- [!6 Backend Tests for Stacked Bar Chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/6) - Implemented backend unit tests that use mocks to fake the database. Also fixed the issue with the yml file not being able to parse the files.

**Wiki Contributions:**

- User story: Backend tests

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

