## Required Links

- [Sprint 4 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2301)
- Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  - one
  - two
  - three
- [Commits page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main)
- [Branches page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/branches)
- [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/cadences/165/iterations/3001)
- Provide a link to the GitLab [**analytics dashboard**](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/dashboards):
  - [Productivity metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron&merged_after=2026-01-31T00:00:00Z&merged_before=2026-03-02T23:59:59Z)
  - [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
- Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

## Development (40 points)

**Project Description and Pitch (5 points)**

- See the [Product Info](/Product-Info) page for the full persona, product description, and project pitch.

**Epics (15 points)**

1. [Data Visualization](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics?sort=health_status_desc&state=opened&first_page_size=20&show=eyJpaWQiOiIyIiwiZnVsbF9wYXRoIjoiY2lzMzc2MHcyNi9zYWZmcm9uIiwiaWQiOjMzODY0fQ%3D%3D)

Provide structured visual representations of facility condition and accessibility data to deliver a clear, high-level overview of infrastructure trends. This epic focuses on transforming the Statistics Canada datasets into intuitive charts and graphs that highlight overall patterns, proportions, and disparities across provinces and territories.

2. [Customization and Comparative Analysis](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics?sort=health_status_desc&state=opened&first_page_size=20&show=eyJpaWQiOiIzIiwiZnVsbF9wYXRoIjoiY2lzMzc2MHcyNi9zYWZmcm9uIiwiaWQiOjMzODY1fQ%3D%3D)

Enable users to filter, compare, and dynamically adjust how data is displayed across regions and metrics. This epic supports deeper analytical exploration by allowing users to isolate specific areas of interest and benchmark regions against one another to inform funding and planning decisions.

3. [Styling and Export Tools](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics?sort=health_status_desc&state=opened&first_page_size=20&show=eyJpaWQiOiI0IiwiZnVsbF9wYXRoIjoiY2lzMzc2MHcyNi9zYWZmcm9uIiwiaWQiOjMzODY2fQ%3D%3D)

Allow users to modify visual presentation elements (font, colour scheme, etc.) and export charts in professional formats (.png, .pdf, etc.) suitable for reporting. This epic supports communication needs by enabling cosmetic adjustments and downloadable outputs that can be shared with stakeholders or incorporated into executive presentations.

4. [Geospatial Mapping](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics?sort=health_status_desc&state=opened&first_page_size=20&show=eyJpaWQiOiI1IiwiZnVsbF9wYXRoIjoiY2lzMzc2MHcyNi9zYWZmcm9uIiwiaWQiOjMzODY3fQ%3D%3D)

Present facility condition and accessibility data through an interactive geographic map to reveal spatial trends and regional disparities. This epic enhances insight by allowing users to view infrastructure data in a geographic context, strengthening equity-based planning and decision-making.

**User Stories (20 points)**

- The following user stories were based on the parent epic, Data Visualization, as our team feels this epic directly aims to solve Kimberly's pain point.
- Criteria descriptions, story points (weights), and the remaining requirements per the sprint 4 doc are all provided within their respective user story issue on the issue board.

1. [Stacked Bar Chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3)
2. [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4)

## Technology Use (30 points)

**Placeholder App Deployment (15 points)**

- We scaffolded a multi-container application using Docker Compose.
  The stack includes:
  - `frontend` – Node/Express placeholder serving a splash page with the
    product pitch on port **3000**.
  - `backend` – Spring Boot service exposing a `/health` endpoint on port
    **8080**.
  - `db` – MariaDB 11 container seeded via `database/init/01-init.sql`.

  Each component has its own `Dockerfile` and minimal code to satisfy the
  deployment requirement.  Running `docker compose build` followed by
  `docker compose up` brings the entire app online.

  Example startup snippet from `frontend/server.js`:
  ```js
  const express = require('express');
  const app = express();
  app.get('/', (req,res)=> res.send('<h1>ICAV Project</h1>'));
  app.listen(3000);
  ```

**Project Infrastructure (15 points)**
- Created a new GitLab repository (`icav`) under the `cis3760w26/saffron`
  subgroup and pushed the initial scaffold from the local workspace.
- Configured GitLab CI with a top‑level `.gitlab-ci.yml` that defines `lint`
  and `test` stages for both the frontend and backend containers.  This
  ensures quality checks run on every branch.
- Enforced branch naming conventions, merge request approvals, and custom
  issue/MR templates via GitLab settings (documentation added to `README.md`).
- Defined two project milestones (mid-semester and end-of-semester) to track
  progress and enable burndown charts.
- Maintained group-wide documentation (wiki pages) consistent with earlier
  sprints; updated content to reflect the ICAV tech stack and process.

## Agile Process (30 points)

**Conflict Resolution Strategy (10 points)**

. **Wiki Completion (15 points)**

**Sprint Meetings (5 points)**

**Meeting Feb 26**

During this meeting, our team decided on a project (project 3) as well as divided the work.

Notes:

Persona creation (Lucas) Due Friday 4pm:

- Representing ideal consumer of our project
- need to create a pitch that outlines problem, target users, and scope to investors

Product description

Epics (Sophie)

- 3 epics – maybe one person does a singular epic
- prioritize these (product owner responsibility)
- make relevant to the project

User Stories (Caitlin)

- Break down HIGHEST PRIORITY epic into actionable user stories w criteria of finished
- Highest two user stories must have story points assigned to them

Technology (Chehak repository setup, Keiran Deployment)

- Create a placeholder app using Docker Compose, including splash page with the pitch developed earlier (Chehak)
- Create the pipeline as well with both linters and unit testing for all code containers but not the database (kieran)
- Define two milestones for project (mid and end of semester) (Sophie)
- Ensure that branch naming convention is set up on gitlaband enforced through gitlab templates (kieran)

Agile Process (Lucas)

- Make a conflict resolution strategy (sophie is tiebreaker)
- Wiki completion (Yingqi)

sprint meeting notes, MUST HAVE BACKLOG REFINEMENT MEETING (Monday 6pm)

**Backlog Refinement Meeting, Mar 2**

- determined the most important user stories to work on in the coming weeks
- discussed the story point assignment
- made sure the user stories were robust and easy to understand

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Communication and Conflict Resolution](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Communication-and-Conflict-Resolution) — Rewrote conflict resolution section with full technical and non-technical dispute strategy
- [Required Domain Knowledge](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Required-Domain-Knowledge) — Added Data Visualization and Infrastructure & Accessibility Data sections
- [Home](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/home) — Replaced YATDL content with ICAV project description, Updated product pitch with link to Product Info page
- [Languages and Libraries](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Languages-and-Libraries) — Added visualization libraries section; updated CI status
- [Docker Setup Instructions](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Docker-Setup-Instructions) — Updated repo URL and project overview for ICAV
- [Development Tools](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Development-Tools) — Updated volume name and repo references for ICAV
- [Product Info](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Product-Info) — Created product info page with persona, product description, and project pitch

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

- [Product Info](product-info) - Created the persona, the pitch, and the product description (Yingqi compiled it to the wiki). Led every meeting as the Scrum Master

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

### My Contributions

**Code Contributions:**

- Initialized the repository structure, including `frontend/`, `backend/`, and top‑level configuration files (`docker-compose.yml`, `.gitlab-ci.yml`, `.gitignore`). Example snippet from the backend Dockerfile:

```dockerfile
FROM gradle:7.6.4-jdk17 AS build
WORKDIR /home/gradle/project
COPY . .
RUN gradle build -x test --no-daemon

FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /home/gradle/project/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

- Created and configured the placeholder Express server in `frontend/server.js`:

```js
app.get('/', (req, res) => {
  res.send('<h1>ICAV Project</h1><p>Placeholder splash page</p>');
});
```

- Added database initialization logic under `database/init/01-init.sql` and wired it into `docker-compose.yml`:

```yaml
volumes:
  - db_data:/var/lib/mysql
  - ./database/init:/docker-entrypoint-initdb.d
```

- Set up CI pipeline with lint/test jobs for both containers:

```yaml
stages:
  - lint
  - test
lint_frontend:
  image: node:18
  script:
    - cd frontend
    - npm install
    - npm run lint
```

- Resolved Mac/ARM64 build failure by switching the runtime base image from `eclipse-temurin:17-jre-alpine` to `eclipse-temurin:17-jre`.

**Wiki Contributions:**

- Updated this `Wiki.md` file to document setup steps, required links, and the full list of deliverables.
- Added description of Docker and CI scaffolding in README and wiki pages.

**Git Activity:**

- [Commits by me](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Your%20Name)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yourusername/activity) for @yourusername

---

### Chehak Chopra

**Code Contributions:**

- Initialized the repository scaffold with frontend, backend, database,
  Docker Compose configuration, and CI pipeline.
- Developed placeholder services:
  - `frontend/server.js` express app for splash page
  - Spring Boot `IcavApplication` with `/health` endpoint
- Wrote and mounted MariaDB init script (`database/init/01-init.sql`).
- Configured Dockerfiles for both containers and fixed Mac/ARM64 image issue.
- Committed all initial code and pushed to GitLab.

- [Commit](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commit/1a0587da9033a4a91ed34906829808cb77a25cea) - Add database folder with init scripts and fix backend Dockerfile for Mac/ARM64 compatibility


**Wiki Contributions:**
- Added technology use explanations and setup instructions to this wiki page.
- Documented GitLab settings, branch rules, templates, and CI details in
  `README.md` and wiki.

- [Technology Use](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-4) - Initial Repository Setup and Placeholder App Deployement

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Development - User Stories](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-4): Created User Stories #3 and #4 (Stacked Bar Chart, Scatter Plot), defined acceptance criteria and story points, and linked stories to Data Visualization epic.

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

