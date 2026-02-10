# Sprint 3

## Table of Contents

1. [Development](#development)
   - [Due Date and Sorting](#due-date-and-sorting)
   - [Database Schema and ER Diagram](#database-schema-and-er-diagram)
2. [Technology Use](#technology-use)
   - [CI Integration](#ci-integration)
3. [Agile Process](#agile-process)
   - [User Story Format](#user-story-format)
   - [Meetings Documentation](#meetings-documentation)
   - [Developers Section in Wiki](#developers-section-in-wiki)
4. [Individual Contributions](#individual-contributions)

## Development

<details>
<summary>Click to expand</summary>

Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

### Due Date and Sorting

Issues:

* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/39+
  * Child tasks:
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/53+
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/52+
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/51+
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/50+
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/48+
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/47+
* https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/40+
  * Child tasks:
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/54+
    * https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/46+

#### Implementation Details - [MR!14](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/14)

##### Database Layer

- Added `due_date` (DATE) column to track task deadlines
- Added `modified_date` (DATETIME) column to track when notes are updated
- [database/scripts/setup.sql](database/scripts/setup.sql) - Schema with `due_date` and `modified_date`

##### Backend Layer

- **Note Entity:** Added `dueDate` (LocalDate) and `modifiedDate` (Instant) fields
  - [Note.java](backend/src/main/java/com/example/cis4900/spring/template/notes/models/Note.java#L24-L31)
- **Service Logic:** Auto-mark past-due notes as completed when fetching all notes
  - [NotesServiceImpl.java](backend/src/main/java/com/example/cis4900/spring/template/notes/NotesServiceImpl.java#L34-L49)

  ```java
  @Override
  public Iterable<Note> allNotes() {
    Iterable<Note> notes = notesDao.findAll();
    LocalDate today = LocalDate.now();
    for (Note n : notes) {
      if (n.getDueDate() != null && n.getDueDate().isBefore(today) 
          && (n.getCompleted() == null || !n.getCompleted())) {
        n.setCompleted(true);
        n.setStatus("done");
        n.setModifiedDate(Instant.now());
        notesDao.save(n);
      }
    }
    return notes;
  }
  ```
- **Unit Tests:** [NotesServiceImplTest.java](backend/src/test/java/com/example/cis4900/spring/template/notes/NotesServiceImplTest.java)

##### Frontend Layer

- **Type Definition:** Added `dueDate?: string` and `modifiedDate?: string` to Note interface
  - [src/types/Note.ts](frontend/src/types/Note.ts)
- **UI Components:** Display due date, allow add/edit with Save/Cancel buttons, show modified date
  - [NoteList.tsx](frontend/src/components/NoteList.tsx#L330-L360)
- **Sorting:** Sort by due date (ascending/descending) or created date, tasks without due dates go to bottom/top
  - [NoteList.tsx](frontend/src/components/NoteList.tsx#L245-L270)
- **Date Helpers:** Parse date-only strings (YYYY-MM-DD) and format for display
  - [NoteList.tsx](frontend/src/components/NoteList.tsx#L109-L122)
- **Styling:** CSS for edit/save/cancel buttons and date input
  - [NoteList.css](frontend/src/components/NoteList.css)
- **Unit Tests:** [src/**tests**/NoteList.test.tsx](frontend/src/__tests__/NoteList.test.tsx), [DateDisplay.test.tsx](frontend/src/__tests__/DateDisplay.test.tsx), [AddNote.test.tsx](frontend/src/__tests__/AddNote.test.tsx)

#### Test Cases

**Backend Tests:**

- `NotesServiceImplTest.java` - Tests for due date handling and auto-completion:
  - Verify notes with past due dates are automatically marked as completed
  - Verify `modifiedDate` is set when notes are updated
  - Test edge cases (today's date, future dates, null due dates)

**Frontend Tests:**

- `DateDisplay.test.tsx` - Tests for date formatting and display:
  - Verify due date displays in correct format (e.g., "Feb 10, 2026")
  - Test "No date" display for tasks without due dates
  - Verify date parsing handles YYYY-MM-DD format correctly
- `AddNote.test.tsx` - Tests for adding notes:
  - Verify new notes can be created with optional due dates
  - Test form submission with and without due date

The video below shows the functionality of adding a note and setting a due date for it as well.

![Screen Recording 2026-02-09 at 7.11.53 PM.mov](uploads/5d8f7b045d13cc00e0e4a755981812eb/Screen_Recording_2026-02-09_at_7.11.53_PM.mov)

The attached video shows the modify date and text feature. I can change the original date and the text for the note. If I change the date to a passed date, it automatically changes status to done.

![Screen Recording 2026-02-09 at 7.45.02 PM.mov](uploads/d60a4d6b83b6ec5f7cdb676b608b16c8/Screen_Recording_2026-02-09_at_7.45.02_PM.mov)

The attached video shows the sort by feature where user can sort it in ascending and descending order or can be filtered by created date.

![Screen Recording 2026-02-09 at 7.53.28 PM.mov](uploads/62ddaf040411e48eccb85fa983cf814e/Screen_Recording_2026-02-09_at_7.53.28_PM.mov)

The attached video below showcases our app's ability to display and sort by due dates.

![Screen Recording 2026-02-09 at 5.52.28 PM.mp4](uploads/dc67c6f73dff3ae280c3d23a97826c6d/Screen_Recording_2026-02-09_at_5.52.28_PM.mp4){width="900" height="430"}

### Database Schema and ER Diagram

#### Data Dictionary:

| Column | Type | Semantics | Constraints |
|--------|------|-----------|-------------|
| id | Integer | Unique identifier for each task | Primary Key, Auto-increment |
| text | String (VARCHAR 255) | Description of the task to be completed | Nullable |
| created_date | DateTime | Timestamp when the task was created | Default: current_timestamp |
| completed | Boolean | Whether the task has been marked complete | Default: false |
| status | String (VARCHAR 20) | Current progress status of the task | Default: "not started". Values: "not started", "in progress", "done" |
| due_date | Date | The date when the task is due | Nullable, format: YYYY-MM-DD |
| modified_date | DateTime | Timestamp when the task was last modified | Nullable |


#### ER Diagram:

```mermaid
erDiagram
    NOTE {
        int id PK
        varchar text
        date due_date
        varchar status
        datetime created_date
        boolean completed
        datetime modified_date
    }
```

Link to setup.sql: [database/scripts/setup.sql](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/blob/main/database/scripts/setup.sql)

#### Design Decisions:

1. **Single table design** - The application stores only TODO items, so one note table is sufficient without additional entities or relationships.
2. **Date types** - `created_date` and `modified_date` use DateTime to capture exact timestamps, while `due_date` uses Date since task deadlines typically only need day-level precision.
3. **Status as string vs boolean** - We have both a status field (with three states) and a completed boolean. The status field provides more granular tracking ("not started" → "in progress" → "done"), while completed offers quick boolean checks. Teams may choose to consolidate these in future iterations.
4. **Nullable due_date** - Tasks don't always have deadlines, so due_date allows NULL values.
5. **Modified tracking** - `modified_date` allows tracking when tasks are updated, useful for sorting by recent activity or syncing with external data sources.

</details>

---

## Technology Use

<details>
<summary>Click to expand</summary>

### CI Integration

- Link to relevant issue ticket: yatdl#49
- [CI pipeline configuration](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/blob/development/.gitlab-ci.yml?ref_type=heads)
- Link to the CI output showing test coverage during CI runs:
  - [Frontend](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/jobs/347599)

    ![Screenshot_2026-02-09_at_8.16.10_PM](uploads/f354fa717b64bb6ebf69a7144b8294f3/Screenshot_2026-02-09_at_8.16.10_PM.png){width="823" height="600"}
  - [Backend](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/jobs/347600)

    ![Screenshot_2026-02-09_at_8.16.37_PM](uploads/bafd6cdecb44984a065d58d0b5bea986/Screenshot_2026-02-09_at_8.16.37_PM.png){width="832" height="600"}
  - In the screenshot below we can see that all the tests have been passed and once you open the jobs we can see the test descriptions as well especially in case of front end. If any of these tests failed the merge would be blocked as well. ![image.png](uploads/a71114dad50bcc4d6f96fbcea7515fa0/image.png){width="900" height="502"}

</details>

---

## Agile Process

<details>
<summary>Click to expand</summary>

### User Story Format

- Below is the list of our 3 best written user stories from this sprint:

1. Display Due date for Tasks in todo list

- Definition of done :
  - Due date is displayed below the name of the task and next to Created date and modified date.
  - Due dates are displayed and formatted in YYYY-MM-DD format
  - Due date is sorted in the database.
  - Backend returns API responses for due date.
  - Unit tests pass for both frontend and backend.
- Acceptance Criteria :
  - Given a task has a due date, when i view the task list, I can clearly see due date next to our created or modified date below the task name.
  - Given if I view multiple tasks, each with a different due date, then I can clearly see every due date is different and displayed correctly.
- Assigned story point: 2
- Correct user story format:
  - As a user, I want to see the due date displayed for each task in the list, so that I can track deadlines in the todo list without looking at database.

2. Sort tasks by Due date

- Definition of done :
  - Features or controls for sorting is availabe in the UI above the list of tasks.
  - Sorting can be done by due date both in ascending order and descending order.
  - Sorting mantains task status and edit functionality.
  - Works well with all task status "Done", "In-Progress", "Not Started".
- Acceptance Criteria :
  - Given I select "Sort by due date in ascending order ", then tasks are shown in list where closest deadlines appears at top (first).
  - Given I select "Sort by due date in descending order ", then tasks are shown in list where closest deadlines appears at very bottom (last).
- Assigned story point: 3
- Correct user story format:
  - As a user, I want to sort the tasks by due date, so that I can arrange and organize a proper schedule for my tasks.

3. Modify due date and text

- Definition of done :
  - "Edit date" and "Edit text" buttons are available for each task.
  - Dates can be selected from calender interface.
  - Changes appear immediately and can be seen on todo list without refreshing.
  - Modifies date and text when save button is clicked .
  - Works well with all task status "Done", "In-Progress", "Not Started".
  - If a due date is changed to a past date, it automatically changes corresponding task status to done.
- Acceptance Criteria :
  - Given I click "Edit date" button on a task, I can select a new due date.
  - Given I press "Edit text" button on a task, I can modify task title/description.
  - Given I press "Save", the changed text and dates will be saved and displayed correctly.
  - Given I click "Cancel", it cancels the modification.
  - Given I change due date to past date, status for that particular task is set to "done".
- Assigned story point: 5
- Correct user story format:
  - As a user, I want to modify due dates and text for each task through UI, so that I can update the context of task and deadlines when plans change.

1. https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/39+
2. https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/40+
3. https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/4+
4. https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/2+

### Meetings Documentation

Summarize all meetings held during this sprint, including:

* Sprint retrospective with an improvement goal.
* Scrum meetings with blockers and resolutions noted.
* Backlog refinement meeting summary.

[Sprint 3 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2250)

#### Tuesday, February 3 @ 9-9:30 pm

* Reviewed Sprint 3 requirements and documentation.
* Tentatively assigned tasks:
  * Scrum retrospective & backlog refinement - Lucas
  * Adding user stories to issues board - Sophie
  * Data dictionary and ER diagram - Yingqi
  * Due date and sorting & unit tests for CI pipeline - Chehak and Iliyan
  * Developers section - Caitlin

#### Thursday, February 5 @ 1-1:45 pm

##### Sprint Retrospective

**What Went Well:**

Meetings:

- Clear view of tasks so everyone knew what was up
- Very efficient
- Good scheduling and time management
- Good that we have Tuesday breakdown meeting
- Everyone felt heard

Pipeline:

- Linters worked
- Frontend tests work
- Fair work distribution
- Because the pipeline auto runs linters, it was helpful to easily debug
- Easy for proper indentation and simple syntax errors

Unit Tests:

- Frontend unit tests worked well as expected
- Unit test development work split was fair

Documentation: Very well done, well thought out in terms of formatting.

**Improve:** Add specific due dates to issues!

Pipeline:

- Even if tests were failing, we could still merge
- Add backend tests to work
- Remote deploy automatically

User Stories: We could implement better UI.Unit Tests: Getting the backend tests implemented through pipelineMeeting: Ensuring we have consistent times for meetings

**Implementing:**

- Unit test written by the same developer as feature
- Break tasks down to smaller child tasks
- 9 pm Tuesday meetings:
  * Go over requirements
- 9 pm Monday meetings, semi-optional:
  - Make sure submission is good
  - This week we are doing backlog refinement
- In-lecture Thursday meetings, same time as now:
  - Sprint retrospective, then we'll go over the current sprint.
- **Follow branch guidelines** (remember prefixes, e.g., feature/\*. See [Code Standards](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards) page.)
- Keep doing videos for checking MRs.
- Code Review checklist for every MR.
- More detailed code reviews.
- Give personal feedback on every review.

#### Monday, February 9 @ 9-9:15 pm

##### Backlog Refinement & Submission Review

- Briefly reviewed items in backlog and fleshed out some existing user stories
- Updated tags and statuses to reflect current state
- Link to [Sprint 3 issues board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2250)

### Developers Section in Wiki

#### Scrum Meetings

- Here you can take a look at the sprint meetings our team has each week.
- 3 meetings: three each week aim to help the team efficiently and effectively complete each sprint.
- Please note that online meeting times may be adjusted if needed. Any changes will be shared in the team’s Discord channel.

| Meeting | Date | Location | Details |
|---------|------|----------|---------|
| Sprint submission | Mondays, 9pm | Online | Finalize sprint deliverables before submission |
| Discuss upcoming sprint | Tuesdays, 9pm | Online | Delegate tasks, update sprint board |
| Sprint | Thursdays, 1pm | In-person, MAC 149 | Team progress check-in, recalibrate any tasks if necessary |


#### Developer Docs:

- Below you can find links that redirect you to the appropriate team's documentation for conforming to the team's sprint expectations:

[Code Standards](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/mint/-/wikis/Code-Standards)

- The Code Standards section contains everything you need to contribute effectively to the team’s repository. It provides a well-organized overview of our coding conventions, Git practices (such as branching and merge requests), project build instructions, linter usage, and more. As a new developer, we strongly encourage you to review this section and refer back to it whenever needed.

[Code Review](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Review)

- The Code Review section provides guidance on how to effectively review a merge request. It includes a checklist to help ensure that the code aligns with the team’s coding standards. Its structure is designed to ensure that key aspects of the code—such as conventions, functionality, documentation, testing, security, and performance—are thoroughly evaluated. Our team values code that not only works, but also reflects a high standard of quality. Therefore, reviewing this checklist before you accept each MR is of utmost importance.

#### How to: User Story Points

- In order for our team to estimate the overall effort of user stories, it is important you know what user story points are and how to assign them.
- User story points are numerical, relative weights assigned to a user story based on an estimation on the amount of work, complexity, and time needed to complete the user story.
- There are many types of story point techniques, but our team uses the Fibonacci story point guide.
  - The Fibonacci numbers are: 1, 2, 3, 5, 8, 13, 21, ... (the sum of the previous two numbers)
  - This technique helps with assigning user stories weights that are not too close together (e.g. deciding whether a user story should be weighted at 6 or 7 story points is harder than deciding between 5 or 8 Fibonacci weights since there is a larger gap and forces the team to really analyze the user story.)

#### Guidelines:

- Here are some guidelines you can follow when assigning Fibonacci story points:
  - **Use completed user stories as practice:** Since these are already done, you already know the amount of effort it took to finish and therefore will give you some practice in gauging complexity for future story points.
  - **Ensure user stories are broken down and manageable:** Try not to overestimate when creating user stories before assigning story points to them so it can still be achievable for the sprint.
  - **Be clear with user story goals:** What absolutely needs to be achieved for the user story to be successfully implemented?
  - **Communicate with team members:** Ensure every team member agrees on the story point being assigned. If opinions differ, team members should try to converge.
  - **Adjust when necessary:** If the story point assigned seems like it doesn't reflect the work required to complete the user story anymore, recalibrate as a team on what story point best fits.
  - **Consider your team's velocity:** Considering this metric when assigning story points will help with overestimating user story goals.

</details>

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Sprint 3 - Database Schema and ER Diagram](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-3#database-schema-and-er-diagram) - Create Data Dictionary, Create ER Diagram with Mermaid, Write Design Decisions
  - [Added Database Schema and ER Diagram](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-3/diff?version_id=1a2f2b1189648fd4ff072c1abe926883dcee3077)
  - [Updated Data Dictionary and ER Diagram](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-3/diff?version_id=900879108e8a051d266552688c9a1ade3b378b4a)
  - [Updated Data Dictionary and ER Diagram](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-3/diff?version_id=6603732379bb31f0caeb0806db37543e578ef2c7)

**Git Activity:**

- [Commits by Yingqi](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/development?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [Sprint3](sprint-3) - Hosted and ran the sprint retrospective meeting. Adjusted the wiki as per the meetings notes. Organized and assigned tasks. Backlog management.

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- yatdl!16 - Display coverage in terminal for CI pipeline (Tech Task)

**Wiki Contributions:**

- [CI Integration](#ci-integration) - Added evidence and relevant links

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- Sprint 3 - Created the wiki page and issues board for this sprint. Added two user stories to the issues board with definitions of done and acceptance criteria. Added meeting notes from meeting on Tuesday. Added child tasks for implemented user stories. Added video of due date feature.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- [MR!14](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/14) - Added Sorting By Due Date and Display and Select Due Date For Notes Feature
- **Due Date and Sorting Feature (Backend):** Implemented `modifiedDate` field in Note entity, updated `NotesServiceImpl` to set modification timestamp on updates, and added auto-completion logic for past-due notes
  - [Note.java](backend/src/main/java/com/example/cis4900/spring/template/notes/models/Note.java) - Added `dueDate` and `modifiedDate` fields
  - [NotesServiceImpl.java](backend/src/main/java/com/example/cis4900/spring/template/notes/NotesServiceImpl.java) - Auto-mark past-due notes as completed
- **Backend Unit Tests:** Created comprehensive tests for due date functionality
  - [NotesServiceImplTest.java](backend/src/test/java/com/example/cis4900/spring/template/notes/NotesServiceImplTest.java) - Tests for auto-completion and timestamp handling

**Wiki Contributions:**

- [Development](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-3#development)
- Updated Sprint 3 documentation with Due Date and Sorting implementation details
- Added test case documentation to Sprint 3 wiki

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [Developers Section](#agile-process) - Wrote about team Saffron's scrum meeting schedule, code standards, code review techniques, and how to effectively craft Fibonacci user story points.

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

