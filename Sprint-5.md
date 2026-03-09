## Required Links

- [Sprint 5 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2345)
- Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  - [Merge Request 4](!4) Used code checklist to review MR. Did not have unit tests, but after conversing with team I accepted since tests were being made. If tests fail will unaccept.
  - [Merge Request 5](!5) Used code checklist. This merge appends test cases to Merge Request 4
  - three
- [Commits page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main)
- [Branches page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/branches)
- [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/cadences/165/iterations/3001)
- Provide a link to the GitLab [**analytics dashboard**](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/dashboards):
  * [Productivity metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron&merged_after=2026-01-31T00:00:00Z&merged_before=2026-03-02T23:59:59Z)
  * [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
- Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

# Information and Links for Sprint 5 requirements

## Development (60)

### System Design (35)

#### Architecture (15)

#### Database Design (10)

#### RESTful service definition (10)

| HTTP Verb | CRUD operation | Endpoint | Purpose of Endpoint | User Story Title and Link | Sprint Implemented |
|-----------|----------------|----------|---------------------|---------------------------|--------------------|
| GET | Read | /api/facilities/condition | GET endpoint to retrieve facility condition data by province | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/stats | GET endpoint to retrieve facility condition statistics with percentages | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |

### User Story (25)

<details>
<summary>Unit Tests</summary>

#### Frontend Tests


#### Backend Tests

**How to Run:**
```bash
cd backend
gradle test
```
Find the full Jacoco report at: backend/build/reports/jacoco/test/html/index.html

**Purpose:**  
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
   - Since the service is small, high coverage was achieved with minimal tests.
![Screenshot_2026-03-09_at_1.49.20_PM](uploads/e5e0bd2b01b0c67e4bde9fe6af95f1c1/Screenshot_2026-03-09_at_1.49.20_PM.png){width=900 height=198}
</details>

## Technology Use (10)

### Containers (5)

### Deployment (5)

## Scrum process (30)

### User story composition (25)

### Agile Meetings (5)

**MAR 5**

**Sprint Retrospective**

What went well: 

- Everything was assigned good 
- additional user stories 
- Planning was good 
- Clear idea of what topic and everyone came prepared 
- detailed user stories 
- Wiki was updated very well and efficiently 
- Consistent with the wiki 
- got the user stories from the highest priority epic so it is well structured 
 

What could be improved: 

- Could have started earlier, left a little late (Thursday) 
- Some of the work depends on others, so try to coordinate earlier (last week it was a special case) 


New implementations: 

- Tuesday 9pm product backlog meeting and current sprint meeting

**General Meeting**

![image](uploads/5e74c79aea2723e1f90e2c318fbcb6ec/image.png){width=718 height=572} 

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

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Chehak%20Chopra)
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