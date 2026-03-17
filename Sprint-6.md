# Information and Links for Sprint 6 requirements

## User Story (40)

<details>
<summary>Click to expand</summary>

![Screen Recording 2026-03-16 at 8.10.42 PM.mp4](uploads/fe844021e9e9f6d0a05db80a5d7c6938/Screen_Recording_2026-03-16_at_8.10.42_PM.mp4)

## Scatter Plot User Story

Issue link: cis3760w26/saffron/icav#4

### What we implemented

- Added `facility_accessibility_data` table + `facility_accessibility_stats` view in `database/init/01-init.sql`.
- Added new DTO (output model) `FacilityScatterData`.
- Added new API endpoint in `FacilityConditionController`:
  - `GET /api/facilities/scatter`
- Added service method in `FacilityConditionService` that joins condition + accessibility by province and calculates:
  - `accessiblePercent` = accessible / (accessible + not_accessible) \* 100
  - `poorConditionPercent` = poor / (excellent + good + fair + poor) \* 100
  - `totalFacilities` (using condition total)

### Backend sample code

`backend/src/main/java/ca/uoguelph/socs/cis3760/icav/controller/FacilityConditionController.java`

```java
@GetMapping("/scatter")
public ResponseEntity<List<FacilityScatterData>> getFacilityScatterData() {
    List<FacilityScatterData> data = facilityConditionService.getFacilityScatterData();
    return ResponseEntity.ok(data);
}
```

`backend/src/main/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionService.java`

```java
public List<FacilityScatterData> getFacilityScatterData() {
    List<FacilityConditionData> conditionData = facilityConditionRepository.findAllByOrderByProvinceAsc();
    List<FacilityAccessibilityData> accessibilityData = facilityAccessibilityRepository.findAllByOrderByProvinceAsc();

    Map<String, FacilityConditionData> conditionMap = conditionData.stream()
        .collect(Collectors.toMap(FacilityConditionData::getProvince, d -> d));
    Map<String, FacilityAccessibilityData> accessibilityMap = accessibilityData.stream()
        .collect(Collectors.toMap(FacilityAccessibilityData::getProvince, d -> d));

    return conditionMap.keySet().stream()
        .filter(accessibilityMap::containsKey)
        .map(province -> {
            FacilityConditionData c = conditionMap.get(province);
            FacilityAccessibilityData a = accessibilityMap.get(province);
            int totalCondition = c.getExcellent() + c.getGood() + c.getFair() + c.getPoor();
            int totalAccessibility = a.getAccessible() + a.getNotAccessible();
            return new FacilityScatterData(
                province,
                Math.round((a.getAccessible() / (double) totalAccessibility) * 10000) / 100.0,
                Math.round((c.getPoor() / (double) totalCondition) * 10000) / 100.0,
                totalCondition
            );
        })
        .collect(Collectors.toList());
}
```

### Frontend

`frontend/server.js` (scatter chart route) fetches from:

- `/saffron/api/facilities/scatter` (frontend proxy base path when deployed)

It renders a bubble chart with SVG logic and scales adjusted with padding to keep points in bounds.

#### RESTful service definition

| HTTP Verb | CRUD operation | Endpoint | Purpose of Endpoint | User Story Title and Link | Sprint Implemented |
|-----------|----------------|----------|---------------------|---------------------------|--------------------|
| GET | Read | /api/facilities/condition | GET endpoint to retrieve facility condition data by province | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/stats | GET endpoint to retrieve facility condition statistics with percentages | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/accessibility | GET endpoint to retrieve facility accessibility data by province | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/accessibility/stats | GET endpoint to retrieve facility accessibility statistics with percentages | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/scatter | GET endpoint to retrieve combined accessibility % vs poor condition % per province for scatter plot | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |


#### Backend Tests

**How to Run:**

```bash
cd backend
./gradlew test
```

Find the full Jacoco report at: backend/build/reports/jacoco/test/html/index.html

**Coverage Notes:**

- Required minimum test coverage: **40%**
- Actual coverage achieved: **71%**

**Jacoco html report:** ![Screenshot_2026-03-16_at_6.42.52_PM](uploads/b1a5bbcb9855aa8ac1ba87e05966e143/Screenshot_2026-03-16_at_6.42.52_PM.png){width="900" height="164"}

**CI output:** ![Screenshot_2026-03-16_at_6.51.12_PM](uploads/6aa9eba3a8f2547eb1821a31fa944eba/Screenshot_2026-03-16_at_6.51.12_PM.png){width="900" height="460"}

#### Frontend Tests

**How to Run:**

```bash
cd frontend
npm install
npm test
```

**Coverage**: \~92.64%

![image.png](uploads/cd73f63dfe564a171e9c3c54b132d3c5/image.png){width="900" height="380"}

</details>

## Technology Use (30)

<details>
<summary>Click to expand</summary>

### UML Class Diagrams(18)

* Class diagrams for the backend (Spring Boot) and frontend (Node.js/Express) are documented on the [Design](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design) wiki page.

### UML Sequence Diagrams(12)

* Sequence diagrams for the most complex methods in the frontend and backend are documented on the [Design](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design) wiki page.

</details>

## Scrum process (30)

<details>
<summary>Click to expand</summary>

### Agile Meetings (10)

**Roles**

* Scrum Master: Lucas
* Product Owner: Sophie
* Developers: Chehak, Yingqi, Kieran, Caitlin, Iliyan

**Stand Up / Meeting Notes - Thurs., Mar. 12 @ 1:00 pm**

Chosen User Story: [Scatter Plot](/cis3760w26/saffron/icav/-/issues/4)

![image](uploads/851810e8c119058340a40d03dc91c91e/image.png){width="654" height="399"}

![image](uploads/13406f809f9dafb96487b15b9f31289f/image.png){width="657" height="410"}

Notes:

- Everything due 12 pm Monday so deployment can be fixed
- Keep commenting within the GitLab

**Sprint Retrospective - Tues., Mar. 10 @ 9 pm**

What went well:

- Everyone was present
- Distributed work perfectly
- Everyone helped when needed; good communication
- Documented wiki very well
- Everyone did their part on time and by the due date set
- User story was vertical slice and relationship was clearly documented in wiki

What could be improved:

- Finishing earlier so we don't have to last minute deploy (technical portion)
- Staying on top of merge requests (do them faster)

New implementations:

- Add stubs to the pipeline so the pipeline won't fail
- Make sure to adhere to deadlines, and finish earlier
- Everyone participating in the merge requests so they are accepted faster

**Backlog Refinement - Tues., Mar. 10 @ 9:30 pm**

- Broke chosen user story into 4 components: RESTful task, deployment, implementation, and unit testing.
- Went through remaining user stories and reviewed the purpose and complexity of the user stories
- Created acceptance criteria for remaining user stories to ensure smooth transition for next weeks sprint

</details>

## Required Links

- [Sprint 6 Issues Board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2367)
- Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/12
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/11
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/10
- [Commits page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main)
- [Branches page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/branches)
- [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/cadences/165/iterations/3001)
- Provide a link to the GitLab [analytics dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/dashboards):
  * [Productivity metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron&merged_after=2026-01-31T00:00:00Z&merged_before=2026-03-02T23:59:59Z)
  * [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
- Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Design](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design) - Created the Design wiki page; wrote UML class diagrams for the backend (Spring Boot) and frontend (Node.js/Express) using Mermaid `classDiagram`; updated backend diagram to reflect Chehak's scatter plot implementation
- [System Design](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design) - Updated ER Diagram and Data Dictionary to include `facility_accessibility_data` table and `facility_accessibility_stats` view; updated architecture description to reference both Statistics Canada datasets

**Git Activity:**

- [Commits by Yingqi](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Updated RESTful service definition table](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-6/diff?version_id=b3482b9faa96b855c83cdf77d743e48ae0d092ef) -  I Added new GET endpoints to the RESTful service definition table for the Scatter Plot which is feature in Sprint 6. Updated the table with endpoint paths, purpose of endpoint, title and link, and the sprint implemented.

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [Design](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design) - Added two sequence diagrams, one detailing the most complex frontend method and the other the most complex backend method.
- [Meeting Notes](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-6?edit=true) - As the SCRUM master, I added all the meeting notes to the Sprint 6 document.

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- [Displaying test coverage](icav!9) - Added test coverage and displayed in pipeline
- Deployed code to server

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/12 - Wrote frontend tests for the scatter plot, and updated frontend tests for the bar chart for better coverage.

**Wiki Contributions:**

-  Added required links and documentation on the frontend tests.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- Added endpoint `/api/facilities/scatter` and service logic in `FacilityConditionService` to merge condition + accessibility data for scatter chart.
- Implemented `FacilityScatterData` DTO and tests in `FacilityConditionServiceTest` for scatter data calculations.
- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- [MR 12](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/12) - Reviewed and accepted merge request for the frontend tests

**Wiki Contributions:**

- Backend tests - Completed the write up about how to run the backend tests and the coverage achieved.

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

