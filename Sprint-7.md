# Information and Links for Sprint 7 requirements

## Development (40)

#### User Story implementation (20)

![Screen Recording 2026-03-23 at 8.56.40 PM 4.mp4](uploads/65509586af144b6537f75dd991dbd071/Screen_Recording_2026-03-23_at_8.56.40_PM_4.mp4)

- **Chosen User Story:** [Heatmap issue](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)

#### UML class diagrams updated:

- Link to updated design diagrams: [Design — UML class diagrams (updated for heatmap)](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design)

#### Acceptance criteria

All the acceptance criteria has been implemented and are expressed as testable outcomes based on the persona's goal. Please check the link below to view the user story.

[Completed user story](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)

#### Heatmap User Story Full Implementation

- **User story**: Fix data binding and filtering in the Canada facility condition heatmap map so that:
  1. All provinces and territories are included correctly via their SVG map elements.
  2. Condition colour and filtering works for every data category (excellent/very-good/good/fair/poor).
  3. Text labels show on every province.

#### Backend impact

- No backend code changes were required for this user story; heatmap endpoint `/api/facilities/heatmap` already provides:
  - `province`, `excellent_percent`, `poor_percent`, `total_facilities` data.

#### Frontend changes in `frontend/server.js` (Heatmap route)

1. Data source capture and computed map
   - checkbox: `provincesData = {}` and `dataMap` to map `province` (full name) to records.
2. In SVG load sequence (after fetch `CanadaMap.svg`):
   - For each `g[id]` (province groups): set `data-province`.
   - For each `path` inside group: set same `data-province` as group for direct color/hover.
   - For any `use` elements found inside provinces: set matching `data-province` as well.
3. Province label Injection:
   - Pre-defined centers object for all provinces and territories.
   - For each `g[data-province]` with a known center:
     - Add `<title>` child with full province name.
     - Add `<text data-province='XX'>` at center with province abbreviation (e.g., `ON`).
     - Styling uses text fill/stroke for readability.
4. Appearance and hover style updates in `<style>`:
   - `path[data-province], use[data-province]` stroke and hover + scaling.
   - New rule `text[data-province]` (font-family, font-size 14, bold, white with dark stroke, `pointer-events: none`).
   - `.hidden` style covers both `path` and `use`.
5. Color assignment + hover tooltip logic on `path/use/text`:
   - Single loop:
     - for each element: `const code = element.getAttribute('data-province')` + `const item = dataMap[codeToName[code]]` fallback.
     - `provincesData[code] = item`.
     - For paths and uses: `element.style.fill = excellentToColor(item.excellent_percent)`.
     - For text: cursor pointer and code label remains static (no fill change) while retaining readability.
   - event listeners for `mouseover`, `mousemove`, `mouseout` populate tooltip with:
     - province, condition category, excellent, poor, total facilities.
6. `use` element extra sanity handling (still exists but with the same behaviour):
   - Query `document.querySelectorAll('use[data-province]')`
   - Reapply fill and tooltip events to each referenced symbol shape.
7. Filtering in `applyFilter(filterValue)`:
   - Query `document.querySelectorAll('path[data-province], use[data-province], text[data-province]')`.
   - For each element:
     - if no data or `filterValue === 'all'` =\> show and reset opacity.
     - else category check via `getConditionCategory(data.excellent_percent)`.
     - matching category =\> show with normal style.
     - non-matching =\> for shape elements add class `.hidden` and set `element.style.display = 'none'`, for text reduce opacity to `0.3`.
   - Explicit backup for PEI `use[data-province="PE"]` to ensure toggling mirrors the group state.
8. Utility functions added/maintained:
   - `getConditionCategory(excellentPercent)` maps percent to categories: `excellent`, `very-good`, `good`, `fair`, `poor`.
   - `excellentToColor(excellentPercent)` maps categories to hex colors.

#### RESTful service definition

- Link to the updated table describing the RESTful endpoints: [System Design — RESTful API (updated for heatmap)](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#restful-api)

| HTTP Verb | CRUD operation | Endpoint | Purpose of Endpoint | User Story Title and Link | Sprint Implemented |
|-----------|----------------|----------|---------------------|---------------------------|--------------------|
| GET | Read | /api/facilities/condition | GET endpoint to retrieve facility condition data by province | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/stats | GET endpoint to retrieve facility condition statistics with percentages | [Stacked bar chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) | Sprint 5 |
| GET | Read | /api/facilities/accessibility | GET endpoint to retrieve facility accessibility data by province | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/accessibility/stats | GET endpoint to retrieve facility accessibility statistics with percentages | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/scatter | GET endpoint to retrieve combined accessibility % vs poor condition % per province for scatter plot | [Scatter Plot](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) | Sprint 6 |
| GET | Read | /api/facilities/heatmap | GET endpoint to retrieve facility condition percentages by province for heatmap visualization | [Heatmap](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12) | Sprint 7 |

#### Detailed code snippets (exact pieces from final implementation)

- CSS for labels and hover:

```css
text[data-province] {
  font-family: 'Segoe UI', Roboto, Arial, sans-serif;
  font-size: 14px;
  font-weight: 700;
  text-anchor: middle;
  dominant-baseline: middle;
  fill: white;
  stroke: rgba(0,0,0,0.8);
  stroke-width: 1px;
  paint-order: stroke;
  pointer-events: none;
}

path[data-province], use[data-province] {
  stroke: #fff;
  stroke-width: 1.5;
  cursor: pointer;
  filter: drop-shadow(0 1px 2px rgba(0,0,0,0.1));
}

path[data-province]:hover, use[data-province]:hover {
  stroke-width: 2.5;
  stroke: #333;
  filter: drop-shadow(0 2px 4px rgba(0,0,0,0.2)) brightness(1.1);
  transform: scale(1.02);
}
```

- SVG mapping and `data-province` attachment:

```js
const allowedProvinces = ['BC','AB','SK','MB','ON','QC','NB','NS','PE','NL','YT','NT','NU'];
document.querySelectorAll('g[id]').forEach(group => {
  const provinceCode = group.id;
  if (allowedProvinces.includes(provinceCode)) {
    group.setAttribute('data-province', provinceCode);
    group.querySelectorAll('path').forEach(path => path.setAttribute('data-province', provinceCode));

    if (provinceCode === 'PE') {
      group.querySelectorAll('use').forEach(use => use.setAttribute('data-province', 'PE'));
    }
  }
});
```

- Label placement snippet:

```js
document.querySelectorAll('g[data-province]').forEach(group => {
  const code = group.getAttribute('data-province');
  const center = provinceCenters[code];
  if (center) {
    const titleEl = document.createElementNS('http://www.w3.org/2000/svg', 'title');
    titleEl.textContent = codeToName[code] || code;
    group.appendChild(titleEl);

    const text = document.createElementNS('http://www.w3.org/2000/svg', 'text');
    text.setAttribute('x', center[0]);
    text.setAttribute('y', center[1]);
    text.setAttribute('data-province', code);
    text.textContent = code;
    group.appendChild(text);
  }
});
```

- Filter code (full check):

```js
function applyFilter(filterValue) {
  document.querySelectorAll('path[data-province], use[data-province], text[data-province]').forEach(element => {
    const code = element.getAttribute('data-province');
    const data = provincesData[code];
    if (!data || filterValue === 'all') {
      if (element.tagName === 'path' || element.tagName === 'use') {
        element.classList.remove('hidden');
        element.style.display = '';
      } else {
        element.style.opacity = '1';
      }
    } else {
      const category = getConditionCategory(data.excellent_percent);
      if (category === filterValue) {
        if (element.tagName === 'path' || element.tagName === 'use') {
          element.classList.remove('hidden');
          element.style.display = '';
        } else {
          element.style.opacity = '1';
        }
      } else {
        if (element.tagName === 'path' || element.tagName === 'use') {
          element.classList.add('hidden');
          element.style.display = 'none';
        } else {
          element.style.opacity = '0.3';
        }
      }
    }
  });

  document.querySelectorAll('use[data-province="PE"]').forEach(element => {
    const peiCategory = getConditionCategory(provincesData['PE']?.excellent_percent || 0);
    element.style.display = (filterValue === 'all' || peiCategory === filterValue) ? '' : 'none';
  });
}
```

#### Result

- All provinces and territories are now included in heatmap data binding and filter rendering.
- Condition filtering and tooltips work correctly for each category.
- Province labels are present on map, visible over all fill colors, with `<title>` and hover semantics.
- No broken behavior introduced in other charts or endpoints.

#### Verification performed

- `node -c frontend/server.js` (syntax check) passed.
- Manual browser check for heatmap page: labels, tooltips, filtering by each category.

#### Testing Evidence

* All tests passed.
* To learn more about tests and suite coverage and linters [click here](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/pipelines/261383/builds).

![image.png](uploads/33953ef419805c6a3d48e93deccbd9d1/image.png){width="583" height="368"}

Total backend coverage is 77.82% as in the screenshot below.

![image.png](uploads/0290467b85e1eaa66047c2fa88b71731/image.png){width="535" height="339"}

![image.png](uploads/5a72b96a066f020ae65626782839a62d/image.png){width="409" height="108"}

Below is the coverage for front end tests.

![image.png](uploads/8c536e308c5666496b12e2b6d6fe5c9e/image.png){width="900" height="572"}

Below code snippet shows that the project uses mock test doubles through Mockito in service layer tests. Repository dependencies are mocked using `@Mock`, allowing isolated unit testing of logic without relying on actual database interactions. [Click here to see test file with mocks](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/main/backend/src/test/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionServiceTest.java?ref_type=heads) .

`@Mock private FacilityConditionRepository facilityConditionRepository;`

`@Mock private FacilityAccessibilityRepository facilityAccessibilityRepository;`

`@InjectMocks private FacilityConditionService facilityConditionService;`

#### Visualizations (20)

- Link to [**Visualizations** section](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#visualizations) of **System Design** wiki page

## Technology Use (55)

### Technical debt analysis (40)

10 marks for each issue.

- Link to https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Quality wiki page
- Brief note confirming that you have documented **four** technical debt issues from **four different categories**.

#### Structure of the Technical Debt entities in the Code Quality page

This page documents the most important technical debt currently present in our project. We have identified issues from four different categories in the _Technical Debt_ document and linked each issue to one or more tech tasks that will remediate it in a future sprint.

#### Summary

- **Categories covered this sprint:**
  - Code Quality
  - Team & Process Debt
  - DevOps and CI/CD
  - Documentation
- **Number of issues documented:** 4

### Tech Tasks (15)

Use the results from your **Code Quality** page to define tech tasks for future sprints.

_For this template, just provide the links + short notes below:_

- Link to your **Technical Debt** board (showing only tech tasks, e.g., filtered by a `tech-debt` label):
  - [x] Link: [Technical Debt board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2413)
  - [x] This board shows only technical debt tasks.
- Briefly explain how you prioritized the tech tasks on that board:
  - [x] 1-3 sentences on your priority rationale.

    Tech tasks were prioritized based on how easy they were to implement and their immediate impact on team workflow. Writing the README was ranked highest because it is quick to complete and immediately improves project clarity. The method refactor and issue cleanup were next as they improve maintainability and organization, while CI/CD automation was ranked lowest due to its higher setup effort and lower immediate necessity.
- Confirm coverage and linkage:
  - [x] At least **one tech task for each of the four analysed issues** on the Code Quality page.
  - [x] Each of those tasks **links back** to its corresponding issue on the Code Quality page (URL or clear reference)

## Scrum process (5)

**Roles**

* Scrum Master: Lucas
* Product Owner: Sophie
* Developers: Chehak, Yingqi, Kieran, Caitlin, Iliyan

### Sprint Meeting Notes

#### Sprint Planning Meeting - Mar. 19 @ 1:00pm

Chosen User Story: [Heatmap](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)

![image](uploads/537e1a11b322e9a07c00154675614836/image.png){width="458" height="599"} ![image](uploads/6676fda17499cfaf674a0be11936209d/image.png){width="468" height="423"}

#### Sprint Retrospective - Mar. 17 @ 9:00pm

**What went well**

- Everyone communicated
- Completed work on time
- Solid agreement over user story and how to implement
- Everyone did diagram tasks too and wiki tasks
- Due dates were followed, so we had lots of time to figure out pipeline and deployment
- MRs were done in a more timely fashion than last week
- Lots of time to help if needed as we were very on top of everything
- Broke down task very well and assigned clearly
- Tried to merge earlier which helped
- Good system

**What could be improved**

- Deployment was on Tuesday, but that was just because of server issues (wouldn’t pull properly; git commands were not working)
- Keep file we had for previous sprint, don't create a new one

**What will be implemented**

- Keep due dates latest Monday at noon so we have time to deploy

#### Sprint Backlog - Mar. 17 @ 9:00pm

- Created the [Heatmap issue](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)
- Created the [Pie-Chart issue](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/13)

#### User story composition (5)

- User story 1: [Pie-Chart issue](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/13)
- User story 2: [Heatmap issue](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)

## Required Links

* [Sprint 7 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2407)
* Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/13
  * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/14
  * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/15
* [Commits page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main)
* [Branches page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/branches)
* [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/cadences/165/iterations/3001)
* Provide a link to the GitLab [analytics dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/dashboards):
  * [Productivity metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron&merged_after=2026-01-31T00:00:00Z&merged_before=2026-03-02T23:59:59Z)
  * [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
* Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [System Design — Visualizations section](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#visualizations) — Created the full Visualizations section structure; wrote entries for [Canada-wide Heatmap](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#canada-wide-heatmap-facility-condition-intensity-by-province) ([Epic #5](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics/5), [Issue #12](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12)) and [Comparison Tool for Regional Data](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#comparison-tool-for-regional-data) ([Epic #3](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/epics/3), [Issue #1](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/1)); set up section structure for Lucas's two entries
- [System Design — edit history](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design/history) — v11 - v13, v20 (Mar 23, 2026)
- [Design — UML class diagrams](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design) — Updated backend and frontend class diagrams to reflect S07 heatmap implementation (added `FacilityHeatmapData` class, new endpoint + service method, `renderHeatmap` frontend route)
- [Design — edit history](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Design/history) — v15 - v17 (Mar 23, 2026)

**Git Activity:**

- [Commits by Yingqi](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Updated RESTful service definition table](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-7/diff?version_id=d4064546c1035cc2df4a847fa1cd377a61fbad03) - I Added new GET endpoint to the RESTful service definition table for the Heatmap which is feature in Sprint 7. Updated the table with endpoint paths, purpose of endpoint, title and link, and the sprint implemented.

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**

- N/A

**Wiki Contributions:**

- Sprint Meeting Notes - Provided the notes for the sprint meetings we had during this sprint. Detailed our planning sprint, our sprint backlog meeting, and our sprint retrospective.
- [System Design — Visualizations section](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#visualizations) - Created the entries for the [Stacked Bar Chart](/cis3760w26/saffron/icav/-/issues/4) and the [Scatter Plot](/cis3760w26/saffron/icav/-/issues/3)

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- [Code review](/cis3760w26/saffron/icav/-/merge_requests/13) - Code review for merge request
- Deployed code to server

**Wiki Contributions:**

- [Tech Debt issues 3 and 4](Code-Quality) - Found and documented two technical debt issues

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/15 - Updated province hover logic for the heatmap

**Wiki Contributions:**

- Created the Technical Debt issues board and populated it with a couple tasks based on the issues outlined on the Code Quality page; filled out the Tech Task section; updated Required Links section.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- Fully implemented heatmap bug fix in `frontend/server.js`:
  - `data-province` assignment to `g`, `path`, and `use`.
  - Universal `<use>` mapping and tooltip support for use-based province shapes.
  - Generalized hover event and tooltip for `path/use/text`.
  - Created province label injection with `title` + text for each province.
  - Added filter support for `path/use/text` and stable `applyFilter` logic.
  - Added color mapping by excellent percentage through `excellentToColor()` and `getConditionCategory()`.
  - Updated CSS to include `text[data-province]` styling and `path/use` hover.

---

- [!14](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/14) - Added Missing PEI Heatmap Coverage
- [!13](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/13) - Heatmap Feature and Backend Tests

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Code Quality](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Quality) - Created and wrote two of the technical debt issues (code quality and team & process debt) by analyzing the team's overall code quality so far.

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

