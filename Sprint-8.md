#### User Story (30)

- User story link: [User Story #1 - Comparison Visualization](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/1)
- ![Screen Recording 2026-03-30 at 8.23.00 PM-2.mov](uploads/b0f448f4c1da4eaa69faa10d4537be5e/Screen_Recording_2026-03-30_at_8.23.00_PM-2.mov)

##### What Was Added

This sprint added a new Comparison Graph feature that answers:

"If a province has a higher percentage of facilities in good condition, does it also have higher accessibility?"

The chart is available at:

- `/chart/comparison`

The visualization uses:

- X-axis: `good_condition_percent`
- Y-axis: `accessible_percent`
- Connected province points (ordered left to right by good-condition percent)
- A dashed linear trend line to show dependence
- Summary metrics: correlation, slope, and smallest condition-accessibility gap

##### Why This Design

The previous scatter chart showed accessibility versus poor condition, which is useful for broad distribution patterns. The new comparison graph was added to support a more direct positive-comparison interpretation by plotting:

- condition quality (`good_percent`)
- accessibility outcome (`accessible_percent`)

This makes it easier to discuss whether improvements in condition align with improvements in accessibility.

##### REST Endpoints Used (No New Backend Endpoint Required)

The feature joins two existing backend stats endpoints client-side:

- `GET /api/facilities/stats`
  - provides condition percentages including `good_percent`, plus `province` and `total_facilities`
- `GET /api/facilities/accessibility/stats`
  - provides `accessible_percent`, `province`, and facility totals

The join key is `province`.

##### Frontend Implementation Summary

The comparison route fetches both endpoint payloads in parallel, joins by province, computes metrics, and renders a custom SVG chart.

```javascript
Promise.all([
  fetch('/api/facilities/stats'),
  fetch('/api/facilities/accessibility/stats')
])
  .then(responses => Promise.all(responses.map(r => r.json())))
  .then(([conditionStats, accessibilityStats]) => {
    const comparisonData = buildComparisonData(conditionStats, accessibilityStats);
    renderComparison(comparisonData);
  });
```

The comparison data builder aligns records by province and sorts by condition quality:

```javascript
function buildComparisonData(conditionStats, accessibilityStats) {
  const accessibilityByProvince = new Map(
    accessibilityStats.map(item => [item.province, item])
  );

  return conditionStats
    .filter(item => accessibilityByProvince.has(item.province))
    .map(item => {
      const accessibility = accessibilityByProvince.get(item.province);
      return {
        province: item.province,
        good_percent: item.good_percent,
        accessible_percent: accessibility.accessible_percent,
        total_facilities: item.total_facilities || accessibility.total_facilities || 0,
        gap: Math.abs(accessibility.accessible_percent - item.good_percent)
      };
    })
    .sort((a, b) => a.good_percent - b.good_percent);
}
```

Linear dependence metrics are computed using least squares:

```javascript
const slope = ((n * sumXY) - (sumX * sumY)) / ((n * sumX2) - (sumX * sumX));
const intercept = (sumY - (slope * sumX)) / n;
const r = ((n * sumXY) - (sumX * sumY)) /
  Math.sqrt(((n * sumX2) - (sumX * sumX)) * ((n * sumY2) - (sumY * sumY)));
```

Interpretation:

- positive `slope` means accessibility tends to increase as good-condition share increases
- correlation `r` close to `1` indicates strong positive dependence
- correlation `r` close to `0` indicates weak/no linear dependence

##### Testing Added For This User Story

Frontend coverage:

- route tests for `/chart/comparison`
  - route responds `200`
  - page title/content rendered
  - both required API endpoints referenced
  - axis labels present
- unit tests for comparison helper logic
  - join correctness
  - sort correctness
  - metric calculations
  - correlation description behavior

Backend coverage:

- API contract test verifies payload fields required by the comparison chart:
  - `/api/facilities/stats` returns `province`, `good_percent`, `total_facilities`
  - `/api/facilities/accessibility/stats` returns `province`, `accessible_percent`, `total_facilities`

Example backend contract assertion:

```java
mockMvc.perform(get("/api/facilities/stats").accept(MediaType.APPLICATION_JSON))
    .andExpect(status().isOk())
    .andExpect(jsonPath("$[0].province").value("Ontario"))
    .andExpect(jsonPath("$[0].good_percent").value(35.0))
    .andExpect(jsonPath("$[0].total_facilities").value(200));
```

##### Updated Design Documents / Diagrams

- REST endpoint table update: add comparison data flow notes showing dual-endpoint join (`/stats` + `/accessibility/stats`) for one visualization.
- Visualization/data-flow diagram update:
  - Frontend route `/chart/comparison`
  - Parallel fetch of 2 stats endpoints
  - Client-side province join
  - Metric computation (correlation + trend)
  - SVG render pipeline (axes, points, line, trend)

This implementation intentionally avoids backend schema/API changes by reusing existing stats contracts and performing composition in the frontend, reducing release risk and preserving backward compatibility.

**UML update:**

UML updates were not needed for this user story because no new backend classes or relationships were added. The comparison feature makes use of existing endpoints and processes data on the frontend with helper functions. Since the backend design and data flow remain unchanged, the original UML diagram still accurately represents the system.

**Testing Evidence**

Pipeline passed -

![image.png](uploads/0a0a9da8f62e934e76ba3f9c82924c64/image.png){width="553" height="457"}

Backend Coverage achieved

![image.png](uploads/49506c9ff768ec375a080057fa388bad/image.png){width="461" height="82"}

Frontend Coverage

![image.png](uploads/21ff2aa8b0a7678d9a5e08eaee75c1cb/image.png){width="777" height="278"}

#### Code Smells and Refactoring (30)

1. Frontend: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/20
2. Backend: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/19 \
   \*Summaries are already addressed within the issues themselves

**Refactoring:**

* [Frontend css refactor](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/17/diffs) - This reduces excessive file length and improves separation, increasing maintainability.
* [Backend calculation refactor](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/18/diffs)

#### Technical Debt (20)

##### Issue 1: [Consolidate duplicate issues](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/17)

**Evidence of Completion:**\
During Sprint 7, duplicate child tasks related to frontend and backend unit testing (tasks #6 and #7) were identified and removed. A standalone issue with clearer requirements was converted into a child task and linked to its corresponding user story from Sprint 5.

Screenshot of duplicate tasks:

![Screenshot 2026-03-28 at 5.45.18 PM.png](uploads/ed29ae583fced6ebea7fc2a136f065c5/Screenshot_2026-03-28_at_5.45.18_PM.png){width="600" height="435"}

Updated user story: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3+

Consolidated child task: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/work_items/5+

**Analysis:**\
This reduced process-related technical debt by eliminating overlapping tasks and establishing a single source of truth. Previously, duplicate issues caused confusion and risk of redundant work. After consolidation, tasks are clearer and non-redundant which should improve team coordination.

---

##### Issue 2: [Write README](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/15)

**Evidence of Completion:**<span dir="">\
</span>The `README.md`<span dir=""> file was previously just a template with placeholder information; it has been updated with a brief project overview, our tech stack, the system architecture, setup instructions, and links to further wiki documentation.</span>

[Link to README.md](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/main/README.md?ref_type=heads)

**Analysis:**\
This reduced documentation deb**t** by providing a clear entry point for new developers. Previously, setup information was split across multiple wiki pages. The README centralizes information which should make onboarding easier.

### System Acceptance Testing (20)

- [SAT Plan](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Testing#sat-plan) — Testing wiki page, System Acceptance Testing section
- [SAT Run — March 30, 2026](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Testing/SAT-Run-March-30-2026) — 23 test cases executed; 20 passed, 2 passed with observations, 1 failed

## Required Links

* [Sprint 8 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2435)
* Provide links to at least three merge requests as proof of code reviews. Include explanation if you wish.
  * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/16
  * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/17
  * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/18
* [Commits page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main)
* [Branches page](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/branches)
* [Burndown chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/cadences/165/iterations/3001)
* Provide a link to the GitLab [analytics dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/dashboards):
  * [Productivity metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron&merged_after=2026-01-31T00:00:00Z&merged_before=2026-03-02T23:59:59Z)
  * [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
* Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

## Sprint Meeting Notes

#### Sprint Planning - Mar. 24, 9:00 pm

![image](uploads/aa1a36518084e942ec374dfe5613a2da/image.png){width="489" height="600"}

![image](uploads/32028877beabda7b76cc4f0ccc51f9b4/image.png){width="505" height="246"}

#### Sprint Backlog - Mar. 26, 1:00 pm

- Refined the code smell and technical debt tasks ([Sprint 8 Board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2435))

#### Sprint Retrospective - Mar. 24, 9:00 pm

![image](uploads/ab5c67ed791c5c0796a18cb24d7de67c/image.png){width="490" height="307"}

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**
- [Testing — System Acceptance Testing](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Testing#system-acceptance-testing) — Created the Testing wiki page; wrote the full SAT plan covering 5 test suites and 23 test cases for [User Story #3](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) (S05), [User Story #4](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/4) (S06), [User Story #12](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/12) (S07), and [User Story #1](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/1) (S08)
- [Testing — SAT Run March 30, 2026](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Testing/SAT-Run-March-30-2026) — Ran the full SAT manually on the deployed app; documented 23 test cases across 5 test suites; identified 1 failure and 2 observations
- [Testing — edit history](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Testing/history) — v1–v5 (Mar 27, Mar 30, 2026)
- [Testing/SAT-Run-March-30-2026 — edit history](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Testing/SAT-Run-March-30-2026/history) — v1, v2 (Mar 30, 2026)

**Git Activity:**

- [Commits by Yingqi](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [UML class diagram update](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-8/diff?version_id=fc91b42b3c7fdc42cb2315a16da26303ae2cdb37) - I reviewed comparison feature design and confirmed no new backend classes or relationships we used, so no UML updates were required.
- I also Verified that no new endpoints were added and that the comparison feature correctly reuses existing endpoints (/stats and /accessibility/stats). No update required to endpoints.

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**

- N/A

**Wiki Contributions:**

- Added the sprint planning notes to this current sprint

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- [Frontend refactor](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/17/diffs) - Refactored frontend to move inline css to separate file.
- [Backend refactor](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/merge_requests/18/diffs) - Refactored backend to add helper functions and reduce repeated code.

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- N/A

**Wiki Contributions:**

- Updated required links; reviewed and linked merge requests; updated technical debt section.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- Added the new Comparison Graph route (`/chart/comparison`) to compare Good Condition (%) vs Accessibility (%).
- Implemented client-side join logic using `/api/facilities/stats` + `/api/facilities/accessibility/stats` (joined by province).
- Added dependence metrics in the chart view: trend slope, correlation, and closest gap summary.
- Added frontend tests for comparison feature behavior:
  - route tests for `/chart/comparison`
  - unit tests for join/metrics helper logic
- Added backend API contract tests to verify response fields used by the comparison chart.

**Wiki Contributions:**

- Expanded the User Story section with comparison feature details, architecture rationale, and implementation notes.
- Added documentation snippets for data join flow and dependence calculation.
- Documented test coverage added for both frontend and backend for this user story.

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- N/A

**Wiki Contributions:**

- Code smells - Identified and created the respective issues for the frontend (https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/20) and backend code (https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/19) smells, including writing the required location and acceptance criteria for refactoring.

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

