# Information and Links for Sprint 7 requirements

## Development (40)

#### User Story implementation (20)

15 marks for implementation, 5 marks for updated design documents

- **Chosen User Story:** [Heatmap issue](/cis3760w26/saffron/icav/-/issues/12)
- link to the updated table describing the RESTful endpoints
- link to updated design diagrams.

### Heatmap Fix Implementation Summary

- Updated `frontend/server.js` Heatmap endpoint to fix PEI and Newfoundland/Labrador display issues.
- Stopped relying only on `path[data-province]`; added support for `use[data-province]` and `text[data-province]` in data binding, hover, and filtering.
- Added province labels for each `g[data-province]` group with auto position coordinates and `title` tooltip.
- Updated CSS for `text[data-province]` and heatmap hover to ensure labels are readable and consistent with the map look.
- Added `applyFilter` support for all three SVG element types and preserve old behavior for "All" and category-specific filter states.

#### Code snippets

- map label style:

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
```

- filter logic target update:

```js
querySelectorAll('path[data-province], use[data-province], text[data-province]')
```

- PEI explicit use support:

```js
group.querySelectorAll('use').forEach(use => use.setAttribute('data-province','PE'));
```

#### Result

- PEI is now shown with correct condition color and tooltip details.
- NL St. John portion and all other provinces are properly filtered (good/excellent/fair/poor) without extra provinces staying visible.

#### Verification

- `node -c frontend/server.js` passes syntax check.
- Manual browser check of heatmap filters and hover tooltips.

#### Visualizations (20)

- Link to [**Visualizations** section](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design#visualizations) of **System Design** wiki page

## Technology Use (55)

### Technical debt analysis (40)

10 marks for each issue

- link to https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Quality wiki page
- Brief note confirming that you have documented **four** technical debt issues from **four different categories**.

#### Structure of the Technical Debt entities in the Code Quality page

This page documents the most important technical debt currently present in our project. We have identified issues from four different categories in the _Technical Debt_ document and linked each issue to one or more tech tasks that will remediate it in a future sprint.

#### Summary

- **Categories covered this sprint:**
  - Code Quality
  - Team & Process Debt
  - (Category 3)
  - (Category 4)
- **Number of issues documented:** 4 (plus any additional issues we chose to note)

#### Issue 1: [Short title](Code%20Quality)

- **Category:** Code Quality
- **Location in project:**
  - `frontend/src/...` (component / function / class names)
- **Current behaviour / design:**\
  _Brief description in your own words._
- **Why this is technical debt:**\
  _Reference one or more examples from the Code Quality category in the Technical Debt document and, where appropriate, SOLID/OO principles or design diagrams._
- **Impact if we leave it as-is:**\
  _E.g., harder to add new features, increased risk of bugs, more duplication, confusing code reviews, etc._
- **Proposed remediation (high-level):**\
  _Describe the change (refactor, re-design, improved tests, etc.) and when we would consider it “done”._
- **Related tech tasks:**
  - `#123` - Refactor X into smaller components
  - `#124` - Add tests for Y edge cases

#### Issue 2: [Short title](Team%20&%20Process%20Debt)

_Use the same structure as Issue 1, but refer to boards, issues, merge requests, etc._

#### Issue 3: [Short title](Category%203)

_Same structure._

#### Issue 4: [Short title](Category%204)

_Same structure._

#### Additional issues (optional, not graded)

_Use this section if you want to list more technical debt that you may turn into tech tasks later. These do not have to be fully written up._

### TechTasks 15

Use the results from your **Code Quality** page to define tech tasks for future sprints.

_For this template, just provide the links + short notes below:_

- Link to your **Technical Debt** board (showing only tech tasks, e.g., filtered by a `tech-debt` label):
  - [ ] Link: https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2413
  - [ ] This board shows only technical debt tasks.
- Briefly explain how you prioritized the tech tasks on that board:
  - [ ] 1-3 sentences on your priority rationale.
- Confirm coverage and linkage:
  - [ ] At least **one tech task for each of the four analysed issues** on the Code Quality page.
  - [ ] Each of those tasks **links back** to its corresponding issue on the Code Quality page (URL or clear reference)

## Scrum process (5)

**Roles**

* Scrum Master: Lucas
* Product Owner: Sophie
* Developers: Chehak, Yingqi, Kieran, Caitlin, Iliyan

### Sprint Meeting Notes

#### Sprint Planning Meeting - Mar 19 @ 1:00pm

Chosen User Story: [Heatmap](/cis3760w26/saffron/icav/-/issues/12)

![image](uploads/537e1a11b322e9a07c00154675614836/image.png){width="458" height="599"} ![image](uploads/6676fda17499cfaf674a0be11936209d/image.png){width="468" height="423"}

#### Sprint Retrospective Notes - Mar 17 @ 9:00pm

**What went well**

- everyone communicated
- completed work on time
- Solid agreement over user story and how to implement
- Everyone did diagram tasks too and wiki tasks
- Due dates were followed, so we had lots of time to figure out pipeline and deployment
- MRs were done in a more timely fashion than last week
- Lots of time to help if needed as we were very on top of everything
- Broke down task very well and assigned clearly
- Tried to merge earlier which helped
- Good system going

**What could be improved**

- Deployment lowkey was on Tuesday, but that was just because of some weird things on the server (wouldn’t realistically pull; git commands were not working)
- Keep file we had for previous sprint, not new one

**What will be implemented**

- Keep due dates latest monday at noon so we have time to deploy

### Sprint Backlog - Mar 17 @ 9:00pm

- Created the [Heatmap issue](/cis3760w26/saffron/icav/-/issues/12)
- Created the [Pie-Chart issue](/cis3760w26/saffron/icav/-/issues/13)

#### User story composition (5)

- [Pie-Chart issue](/cis3760w26/saffron/icav/-/issues/13)
- [Heatmap issue](/cis3760w26/saffron/icav/-/issues/12)

## Required Links

* [Sprint 7 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2407)
* Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  * one
  * two
  * three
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
- [System Design — edit history](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/System-Design/history) — v11 - v13 (Mar 23, 2026)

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

- Fixed Heatmap rendering for PEI `use`-based SVG shapes and NL labels in `frontend/server.js`.
- Updated filter semantics to include `path`, `use`, and `text` elements under `applyFilter`.
- Added province labels, tooltips, and hover styling for all provinces.
- Documented the Heatmap fix in the top section of this wiki (implementation summary and code snippets).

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

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

