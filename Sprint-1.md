---
title: Sprint 1
---
# Sprint 1

## Table of Contents

1. [Development](#development)
   - [Bug Fix and User Stories](#bug-fix-and-user-stories)
     * [Bug fix: Refresh when a new item is added](#bug-fix-refresh-when-a-new-item-is-added)
     * [User story: Item Count](#user-story-item-count)
     * [User story: Current Date Display](#user-story-current-date-display)
     * [Tech task: Linters](#tech-task-linters)
   - [Team Activity](#team-activity)
2. [Technology Use](#technology-use)
   - [Containerization](#containerization)
   - [Repository and Version Control](#repository-and-version-control)
3. [Scrum Process](#scrum-process)
4. [Individual contributions](#individual-contributions)

---

## Development

<details>
<summary>Click to expand</summary>

Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

### Bug Fix and User Stories

- Provide a summary of completed bug fixes and user stories:
  - Links to issue tickets.
  - Evidence of testing (e.g., screenshots, logs).

#### Bug fix: Refresh when a new item is added

- [MR !6: Auto Refresh Fix](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/6)
- Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/3+ ![Screen_Recording_2026-01-26_at_5.42.21_PM](uploads/b83f1da274f26a86cb5da25c0c814d4e/Screen_Recording_2026-01-26_at_5.42.21_PM.mov)

**Problem:** When users added a new note, it didn't appear in the list without a manual page refresh.

**Solution:** Implemented a refresh trigger and interval of 1000ms:

1. **Component Remounting** - Added `refreshTrigger` state in `App.tsx` that increments when a note is added:

```tsx
const handleNoteAdded = useCallback(() => {
  setRefreshTrigger(prev => prev + 1);
}, []);
```

2. **Auto-Refresh** - Added 1-second auto-refresh interval in `NoteList.tsx`:

```tsx
useEffect(() => {
  const interval = setInterval(() => {
    fetchNotes();
  }, 1000);
  return () => clearInterval(interval);
}, []);
```

This ensures notes appear instantly after adding and stay synchronized across all interactions, as demonstrated in the video below.

##### Child issues:

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/9+
* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/8+

#### User story: Item Count

- [MR !1: Item-Count, EsLint](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/1)
- Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/5+

##### Child issues:

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/14+

**Requirement:** Display the total count of items and completion statistics to the user.

**Solution:** Added item count display and progress tracking in `NoteList.tsx`:

1. **Count Display** - Shows total items with a badge:

```tsx
<div className="note-stats">
  <span className="item-count">{notes.length} items</span>
</div>
```

2. **Progress Calculation** - Calculates completion percentage:

```tsx
const completedCount = notes.filter(note => note.completed).length;
const progressPercent = notes.length > 0 ? (completedCount / notes.length) * 100 : 0;
```

3. **Visual Progress Bar** - Displays completion progress with statistics:

```tsx
<div className="progress-container">
  <div className="progress-bar" style={{ width: `${progressPercent}%` }}></div>
  <div className="stats">{completedCount} completed / {notes.length - completedCount} remaining</div>
</div>
```

**Implementation Details:**

- Frontend displays item count dynamically by filtering the notes array
- Progress bar width updates in real-time as items are marked completed
- Statistics show both completed and remaining item counts
- Backend retrieves all notes with their completion status via the `/api/notes/all` endpoint
- Data persists to database, allowing users to track progress across sessions

**Testing:** Feature verified with multiple items, checking off items, updating counts, and progress bar instantly.

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/15+
* ![Screen_Recording_2026-01-26_at_5.14.09_PM](uploads/0b91daf0a18ee428fe52471437ff7e79/Screen_Recording_2026-01-26_at_5.14.09_PM.mov)

#### User story: Current Date Display

Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/1+

##### Child issues:

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/13+
* Evidence for Frontend Date Display ![Screenshot 2026-01-26 at 6.52.28 PM.png](uploads/1ca4c9158c8dfc907e99b5d718f27274/Screenshot_2026-01-26_at_6.52.28_PM.png){width="711" height="482"}
* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/12+
* Evidence for Backend Date Retrieval ![Backend_date_retrieval](uploads/e06fa6fbf77c1c48ef0c68e39758ee77/Backend_date_retrieval.mp4)

#### Tech task: Linters

Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/6+

* Added ESLint for the front end and CheckStyle for the back end.
* For further information on the linters, see Linters section in https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards#linters.

### Team Activity

- Include links to:
  - [Burndown Chart](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/cadences/165/iterations/2995)
  - The team’s **GitLab analytics dashboard:**
    * [Productivity dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron)
    * [Contribution dashboard](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics)
- Also see [Individual Contributions](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One#:~:text=Scrum%20Board-,Individual%20Contributions,-Yingqi%20Xu) further down this page.

</details>

---

## Technology Use

<details>
<summary>Click to expand</summary>

See [Development Tools](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Development-Tools) and [Languages and Libraries](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Languages-and-Libraries) for more information.

### Containerization

- [Docker Setup Instructions](Docker-Setup-Instructions)

#### Docker and Application Evidence Table

| **Team Member** | **Application Running** | **Docker Running** | **Not Running Yet** | **Plan to Resolve Issues** |
|-----------------|-------------------------|--------------------|---------------------|----------------------------|
| Caitlin Christopoulos | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |
| Chehak Chopra | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |
| Iliyan Momin | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |
| Lucas Scott | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |
| Kieran Norman | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |
| Sophie Hoogeveen | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |
| Yingqi Xu | \[X\] Yes / \[ \] No | \[X\] Yes / \[ \] No | \[ \] Yes / \[X\] No | N.A. |


### Repository and Version Control

- Link to [GitLab repository](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl).
- Include descriptions of branching strategies
  * `main` contains production-ready code.
  * `development` is the integration branch where pushes are changed once they're ready to go live.
  * `feature/*` is used to develop completely **new** features.
  * `bugfix/*` is used to fix an issue in an existing, **broken** feature.
  * `improvement/*` is used to add onto an existing, **functional** feature.
- For further information on branching strategies, see https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards.

</details>

---

## Scrum Process

<details>
<summary>Click to expand</summary>

### Sprint Planning

**Thursday, January 15**

* School closed due to snow; quick, informal meeting online.
* Decided on two user stories to implement:
  * [Current Date Display](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/1), assigned to Iliyan and Yingqi.
  * [Item Count](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/5), assigned to Chehak and Caitlin.
    * Blocked by [Check Items Off](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/16), assigned to Chehak.
* [Linters](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/6) to be added by Chehak and Sophie.
* [Refresh Bug](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/3) to be worked on by Kieran and Lucas.
* Work on tasks however time permits; wait for further information on the moved deadline.

**Thursday, January 22**

* [Refresh Bug](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/3), [Check Items Off](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/16), [Linters](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/6), [Item Count](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/5) completed by Chehak.
* [Current Date Display](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/1) is the only remaining coding task. Aim to finish it for Monday, January 26.
* Wiki documentation to be done for Monday as well by all members.
* Deployment to be completed by Kieran once [Current Date Display](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/1) is closed.
* Meet on **Monday, January 26 at 6 pm EST** to review submission requirements and finalize any remaining details.

**Monday, January 26**

* [Current Date Display](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/1) completed by Yingqi and closed, ready to deploy.
* Confirmed that deployment, completed by Kieran, was successful.
* Reminded team members to submit their peer evaluations and sprint reflections for tonight.
* Reviewed submission requirements.

### Scrum Board

- [Sprint One Issues Board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2143)
- Note: We are still using the board for Sprint Jan 13-19 even though the deadline has moved to Jan 26.

</details>

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- [MR !7: feat: Add current date display (Issue #1)](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/7) - Implemented frontend date display feature

**Wiki Contributions:**

- [Development Tools](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Development-Tools/history) - Created complete documentation for development environment setup
- [Languages and Libraries](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Languages-and-Libraries/history) - Fixed sidebar typo ("Langages" → "Languages")
- [Code Standards](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards/history) - Fixed Linters section, Static Analysis Tools section, Language-Specific Variations section, and Git Practices section
- [Communication and Conflict Resolution](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Communication-and-Conflict-Resolution/history) - Fixed final paragraph wording
- [Sprint One](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One/history) - Added Individual Contributions section

**Git Activity:**

- [Commits by Yingqi Xu](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- [MR !4: Backend Date Retrieval issue branch ](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/4)- Implemented Backend API endpoint to retrieve current date in Toronto timezone.

**Wiki Contributions:**

- [Overall wiki page](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One/diff?version_id=b7d0587f871d60514ca2796b3130794ae9609ce0) - Reviewed overall wiki page as a big picture, corrected few documentation errors throughout the page and ensured consistency in formatting and terminology.
- [Development](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One/diff?version_id=4bcc7df0d5a11ea156899e7f22e3b06b970a629e) - Added a screen recording evidence to support my Backend Date retrieval work.
- [Sprint One](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One/diff?version_id=c3ee8ee7b0552c8e6c4c2728d094070e6e5716b3) - Added Individual Contribution section

**Git Activity:** [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commit/a1070ff1fb40d403579136b13df2ec2f3b3e8f54)

---

### Lucas Scott

**Code Contributions:** N.A.

**Wiki Contributions:**

- [Docker Setup Instructions](Docker-Setup-Instructions)

**Git Activity:** [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Lucas%20Scott)

---

### Kieran Norman

**Code Contributions:**

- Deployed on SOCS server

**Wiki Contributions:**

- [Updated code standards page](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards/diffversion_id=97a3a474cd5c958afa390751e94d80ac1d1a28e3) - Filled out most sections, removed garbage
- [Added evidence for item refresh](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One/diff?version_id=ef72bb6ce3f5707b3d1d75dd3a9351bfb6ef9056) - Added screen recording to demonstrate page refresh
- [Individual contributions](Sprint-One) - Added this section

**Git Activity:** [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Kieran%20Norman)

---

### Sophie Hoogeveen

**Code Contributions:**

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/1+ - Approved and merged code written by Chehak.

**Wiki Contributions:**

- [Home](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/home) - Updated broken links, added team members' names, removed misleading product pitch lines.
- https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Communication-and-Conflict-Resolution - Replaced default values with team specific details.
- [Sprint One](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One) - Linked Scrum board, issue tickets, and activity dashboards; added meeting notes; updated Docker evidence table.
- https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards - Added branch naming conventions.

**Git Activity:**

* [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Sophie%20Hoogeveen)
* [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

* [yatdl@1ff39ebe](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commit/1ff39ebe0ec80ecc210a16efebc86d18e7f6b5f3) - Added ESLint and CheckStyle linters, implemented the ability to check off list items, and displayed the item count.
  * **ESLint**: Configured for React + TypeScript with 2-space indentation, single quotes, and trailing commas
  * **CheckStyle**: Set up for Java with 120-char line limit and comprehensive naming conventions
  * **Checkbox Feature**: Added toggle functionality in `NoteList.tsx` with real-time database updates
  * **Item Count**: Implemented count display badge and progress bar showing completed vs. remaining items
  * **Database Integration**: Connected the checkbox state to the backend completion flag persisted in MariaDB
* [yatdl@bc4c188f](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commit/bc4c188f22b0cc650f8b8d4538179a28ac46d7f2) - Added auto-refresh mechanism so that notes are updated and displayed properly without manual refresh.
  * **Auto-Refresh Logic**: Implemented 1-second interval polling in `NoteList.tsx` to fetch latest notes from backend
  * **Component Remounting**: Added `refreshTrigger` state in `App.tsx` to force NoteList re-render when new notes are added
  * **Real-Time Updates**: Ensures UI stays synchronized with database changes across all user interactions
  * **Instant Feedback**: Eliminated the need for manual page refresh when adding, completing, or modifying notes

**Wiki Contributions:**

- [Sprint One](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-One) - Documented detailed implementation details for item count display, and auto-refresh mechanism with code snippets and explanations

**Git Activity:** [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Chehak%20Chopra)

---

### Caitlin Christopoulos

**Code Contributions:**

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commit/c52c7d5d8d210accf13ac1b233a655cb3434a81f - Approved and merged code written by Yingqi.

**Wiki Contributions:**

Completed the Languages and Libraries section.

**Git Activity:** [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Caitlin%20Christopoulos)

</details>