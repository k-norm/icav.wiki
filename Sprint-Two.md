# Sprint 2

## Table of Contents

1. [Development](#development)
   - [User Stories Completed](#user-stories-completed)
     * [User story 1: Assign a status to a task](#user-story-1-display-task-status)
     * [User story 2: Filter tasks by status](#user-story-2-filter-tasks-by-status)
   - [Team Activity](#team-activity)
   - [Sprint-Specific Development Requirements](#sprint-specific-development-requirements)
2. [Technology Use](#technology-use)
3. [Scrum Process](#scrum-process)
4. [Individual Contributions](#individual-contributions)

## Development

<details>
<summary>Click to expand</summary>

Link for the deployed server: https://saffron-site.socs.uoguelph.ca/

### User Stories Completed

- List all the user stories that were completed during the sprint. Include:
  - Links to all issue tickets related to the user story. The tickets must indicate how the user story was completed.
  - Links to the deployment server showcasing the implemented user stories.
  - Notes or screenshots that demonstrate the functionality of each user story.

#### User story 1: Assign a status to a task - [MR!8](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/8)

Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/25+

**Summary:** Added a `status` field to tasks (backend + DB + frontend) with three allowed values: `not started`, `in progress`, `done`. Status is validated in the model, persisted in the database, and editable in the UI via a dropdown. Checking the completion checkbox sets status to `done`, and setting status to `done` marks the note completed (bidirectional sync).

**Acceptance criteria:**

- UI shows a status dropdown for each task with the three statuses.
- Status changes are persisted (DB column `status`) and returned by the API.
- Only the allowed values are accepted (model validation).
- Unit tests to validate model setter and API behavior: (see [Unit Testing](#unit-testing) section below).

**Representative snippets:**

_Backend model (excerpt from `Note.java`):_

```java
private String status = "not started"; // not started, in progress, done

public String getStatus() { return status; }

public void setStatus(String status) {
  if (status != null && (status.equals("not started") || status.equals("in progress") || status.equals("done"))) {
    this.status = status;
  } else {
    this.status = "not started";
  }
}
```

_Database migration (excerpt from `database/scripts/setup.sql`):_

```sql
status varchar(20) null default 'not started' comment 'Task status: not started, in progress, or done'
```

_Frontend type & service (excerptes):_

```ts
// frontend/src/types/Note.ts

status?: string; // 'not started' | 'in progress' | 'done'

// frontend/src/services/noteService.ts

export const updateNoteStatus = async (note: Note, newStatus: string): Promise<Note> => {
  const updatedNote = { ...note, status: newStatus };
  const response = await fetch('/api/update', {
    method: 'PUT', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(updatedNote)
  });
  if (!response.ok) throw new Error(`HTTP error! Status: ${response.status}`);
  return await response.json();
};
```

Attached video will demonstrate how we can assign status to a task. The menu box gives options of in progress, not started and done and also updates the item count accordingly.

![ScreenRecording_02-02-2026 11-06-36_1.mov](uploads/5a2f9738cac9e9324cd7f0c3837bf31f/ScreenRecording_02-02-2026_11-06-36_1.mov)

---

#### **User story 2: Filter tasks by status** - [MR!8](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/8)

Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/22+

**Summary:** Added a status filter UI (buttons) and filtering logic to `NoteList` so users can display only tasks that match a selected status (`not started`, `in progress`, `done`) or view all tasks.

**Acceptance criteria:**

- Filter buttons exist for `All`, `Not started`, `In progress`, and `Done`.
- Selecting a filter updates the list to show only matching tasks and does not modify task data.
- Filter state is local to the UI (no DB changes).
- Unit tests to validate filtering behavior in the UI: (see [Unit Testing](#unit-testing) section below).

**Representative snippets:**

_Frontend filter logic (excerpt from `NoteList.tsx`):_

```ts
const [statusFilter, setStatusFilter] = useState<string | null>(null);
const filteredNotes = statusFilter ? notes.filter(note => note.status === statusFilter) : notes;

// Filter buttons

<button onClick={() => setStatusFilter(null)}>All</button>
<button onClick={() => setStatusFilter('not started')}>Not started</button>
<button onClick={() => setStatusFilter('in progress')}>In progress</button>
<button onClick={() => setStatusFilter('done')}>Done</button>
```

---

### ![ScreenRecording_02-02-2026 11-19-19_1.mov](uploads/c3e02e54ae3c4451a80efc655ff84407/ScreenRecording_02-02-2026_11-19-19_1.mov)

### Team Activity

- [**Burndown chart**](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/cadences/165/iterations/2997) for this sprint.
- Provide a link to the **GitLab analytics dashboard**:
  - [Productivity metrics.](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/analytics/productivity_analytics?group_id=cis3760w26/saffron)
  - [Contribution metrics](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/contribution_analytics).

### Sprint-Specific Development Requirements

- For each user story:
  - Summarize how the acceptance criteria were met.
  - Explain how the unit tests validated the criteria.
  - Highlight any challenges encountered and how they were resolved.

</details>

## Technology Use

<details>
<summary>Click to expand</summary>

### Unit Testing

- Provide links to:
  - Unit test files (in the repo) for the frontend (TypeScript).
  - Unit test files (in the repo) for the backend (Spring Boot).
  - Documentation on how to run the unit tests.
  - A summary of how test doubles (e.g., stubs, mocks) were implemented and why.

#### **Frontend**

**Link:**

https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/tree/main/frontend/src/__tests__?ref_type=heads

**Run:**

```bash
cd frontend 
[ -f package-lock.json ] && npm ci || npm install
npm test --if-present --silent -- --passWithNoTests
```

**Summary:** The frontend unit tests use Jest and React Testing Library to simulate real user behaviour (e.g., clicking buttons, submitting forms, changing dropdowns). The `noteService` API module is mocked using `jest.mock()` so components can be tested independently of the backend. Stubs return predefined data to simulate successful and failed API calls, while mocks verify that functions such as `addNote`, `updateNoteStatus`, and `getAllNotes` are called correctly.

**Acceptance criteria:** (excerpts from `NoteList.test.tsx`)

* Validate the functionality of updating and displaying task statuses:

```typescript
it('updates note status and refetches notes', async () => {
  render(<NoteList />);
  await waitFor(() => screen.getByText('task 1'));

  const select = screen.getAllByRole('combobox')[0];
  fireEvent.change(select, { target: { value: 'done' } });

  expect(noteService.updateNoteStatus).toHaveBeenCalledWith(
    expect.objectContaining({ id: 1, status: 'done' }),
    'done',
  );

  await waitFor(() => {
    expect(noteService.getAllNotes).toHaveBeenCalledTimes(2);
  });
});
```

* Validate the functionality of filtering tasks based on status:

```typescript
it('filters notes by status', async () => {
  render(<NoteList />);
  await waitFor(() => screen.getByText('task 1'));

  const filterButton = screen.getByRole('button', { name: 'Done' });
  fireEvent.click(filterButton);

  expect(screen.queryByText('task 1')).not.toBeInTheDocument();
  expect(screen.getByText('task 2')).toBeInTheDocument();
});
```

**Coverage: \~**47%

![image.png](uploads/dd65c76ee4a541080d2d3b9a6c18dd45/image.png){width="900" height="305"}

#### **Backend**

**Link:**

https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/tree/main/backend/src/test/java/com/example/cis4900/spring/template?ref_type=heads

**Run:**

(without container)

```bash
cd backend
./gradlew test
```

(in container)

```bash
docker compose up --build -d backend
docker compose exec backend ./gradlew test
```

Also, Iliyan ran the test during development with `docker run --rm -v ${PWD}:/app -w /app eclipse-temurin:17 ./gradlew test`

**Coverage:**

- You can find the coverage report by going to into backend/build/reports/jacoco/test/html and viewing the index.html in your browser.
- Even though the coverage needed was only 30%, the backend was able to accomplish \~60% coverage (seen below).

![image.png](/groups/cis3760w26/saffron/-/wikis/uploads/4f88f947bc2a8f70bcf8ddf3d3e1429b/image.png){width="900" height="148"}

**Summary:**

The backend tests are implemented to test the Spring Boot code base.Test example: mocking and stubbing getting all notes when there are none in the database.

```bash
@Test
    public void testGetAllNotes_ReturnsEmptyList() throws Exception {
        // Arrange
        when(notesService.allNotes()).thenReturn(Arrays.asList());
        
        // Act & Assert
        mockMvc.perform(get("/api/notes/all"))
               .andExpect(status().isOk())
               .andExpect(jsonPath("$", hasSize(0)));
        
        verify(notesService).allNotes();
    }
```

**Implementation of Test Doubles**

- All unit tests use Mockito-based test doubles to isolate dependencies:
- Controller tests: The service layer is mocked (@MockBean NotesService)
- Service tests: The data access layer is mocked (@Mock NotesDao)
- Mock behaviour is explicitly defined for each test case. For example, service responses and DAO queries are stubbed to return controlled results.

### Continuous Integration

- Provide links to:
  - The CI pipeline configuration file. [.gitlab-ci.yml](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/blob/main/.gitlab-ci.yml?ref_type=heads) successfully ran the below tests:

    ![image.png](uploads/d5fa94b385105b7ee7592b223a61da58/image.png){width="900" height="543"}
  - Below screenshot shows successful front end tests ran in the pipeline:

    ![image.png](uploads/e50bc675d5c52ab99d7814ed10fd49eb/image.png){width="900" height="533"}
  - Below screenshot shows frontend-lint:

    ![image.png](uploads/5d50dfad57da68292b7287a3636b040d/image.png){width="900" height="565"}
  - Below screen recording shows the successful pipeline build in our main branch and all the tests have been passed too with their job logs.
  - ![Screen Recording 2026-02-02 at 11.17.15 PM.mp4](uploads/bddc3fea4adda18b619d0e4a23024bc5/Screen_Recording_2026-02-02_at_11.17.15_PM.mp4)
  - Evidence of pipeline passing on main attached below:
  - ![image.png](uploads/b8624424fcd97bbff28bbabfd9269549/image.png){width="872" height="590"}
  - [Pipeline runs showing successful executions](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/12):

    ![Screenshot_2026-02-02_at_8.45.15_PM](uploads/d9e47700df2a9f2e324b64ff70592851/Screenshot_2026-02-02_at_8.45.15_PM.png){width="900" height="393"}
  - [Link showing pipeline prevents merges if it fails](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/10/pipelines).

### Branching and Code Reviews

- Link to [**branches page**](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/branches) of our repository.
- Summarize your team’s branching strategy, ensuring it aligns with the naming conventions:
  * `feature/*` is used to develop completely **new** feature: [backend unit test](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/tree/feature/backend-unit-tests-fix?ref_type=heads), [frontend unit test](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/tree/feature/30-frontend-unit-tests?ref_type=heads)
  * `bugfix/*` is used to fix an issue in an existing, **broken** feature.
  * `improvement/*` is used to add onto an existing, **functional** feature.
- Provide a link to your [**merge requests page**](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests) and include evidence of at least 3 completed code reviews: yatdl!12, yatdl!9 yatdl!8

</details>

## Scrum Process

<details>
<summary>Click to expand</summary>

### Roles and Responsibilities

- List the roles assigned to team members for this sprint (Scrum Master, Product Owner Representative, Developers).

| Role | Team member |
|------|-------------|
| Scrum Master | Lucas |
| Product Owner Representative | Sophie |
| Developers | Chehak, Caitlin, Kieran, Yingqi, Iliyan |


### Sprint Board

- [Sprint 2 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2184).
- Issues must have clear descriptions, assignees, and due dates.

### Standup Meetings

- Provide the schedule for standup meetings:
  - Dates, times, and locations.
  - Notes about any blockers discussed during the meetings.

**Tuesday, January 27 @ 12-12:30 pm, Discord call**

- Reviewed Sprint 2 PDF on Moodle
- Assigned tentative team roles
- Assigned tasks to members:
  - Code Review documentation, assigned to Lucas
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/24+, assigned to Chehak
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/22+, assigned to Caitlin
  - https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/work_items/29+, assigned to Kieran
- Progress and updates to be assessed during Thursday's meeting

**Thursday, January 29 @ 1-2:20 pm, MAC 149**

* Both user stories completed by Chehak.
* Still need to complete CI/CD pipeline with:
  * Linters
  * Unit tests
  * Deployment

### Code Review Process

- Provide a link to your team’s code review process description or template.
  * [Code Review](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Review), created by Lucas. An in-depth and descriptive code review checklist that follows our [Code Standards](code-standards) page.

</details>

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Code Standards](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards):
  - [Updated Sections: Formatting - Typescript-Specific Formatting, Linters, Git Practices - CI Pipelines](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards/diff?version_id=b899280aaea488155f1d306c1745650f35bd7c66)
  - [Add New Section: Unit Testing, Updated Sections: Comments - Typescript-Specific Comments, Static Analysis Tools - Typescript-Specific Tools, Git Practices - Merge Requests](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards/diff?version_id=f4678e0a29716822e31ddac7a5ec2e1f80039d38)
  - [Updated Sections: Build Tools, Linters, Static Analysis Tools, Unit Testing](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Code-Standards/diff?version_id=12c38f8d86a990607468e03d622d4c1c3d90631f)
- [Required Domain Knowledge](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Required-Domain-Knowledge):
  - [Created Contents for Required Domain Knowledge Page](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Required-Domain-Knowledge/diff?version_id=6cf335b808a057420db7016f9dd5c3630cfc6c8c)
- [Languages and Libraries](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Languages-and-Libraries):
  - [Rewrite Languages and Libraries Page](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Languages-and-Libraries/diff?version_id=02a6f5a11b6904c1b3a2a29127b687f5cb403011)

**Git Activity:**

- [Commits by Yingqi Xu](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Yingqi%20Xu)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/yxu40/activity) for @yxu40

---

### Iliyan Momin

**Code Contributions:**

- [Feature/backend-unit-tests-fix](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/13) - Implemented comprehensive backend unit tests for Spring Boot application achieving 65% overall test coverage. Includes controller tests with @WebMvcTest and service layer tests with Mockito test doubles, covering all major API endpoints while maintaining independence from external containers.

**Wiki Contributions:**

- [Sprint 2](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-Two/diff?version_id=1832660272db148fdc06678cf1b67d1e8c3659e2) - Added Individual Contribution section

**Git Activity:**

- [Commits by Iliyan](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/development?author=Iliyan%20Momin)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/imomin/activity) for @imomin

---

### Lucas Scott

**Code Contributions:**

- N/A

**Wiki Contributions:**

- [Code Review](code-review) - Created an in-depth and descriptive code review checklist. This checklist follows our [Code Standards](code-standards) page. The code review page has numerous subsections so reviewers can easily search for specific requirements as per what they are assigned to review. There are also specific sections for both our Java and TypeScript requirements, as necessary. The topics included in our checklist are the following: Code Structure and Design, Code Conventions, Functionality, Documentation, Testing, Security, and Performance.

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- Deployed code to server

**Wiki Contributions:**

- [CI, Branching and Code Review](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-Two/diff?version_id=d9ab9406e3faa9e6161ba35dac2abebdf15a878e) - Added evidence

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- [MR!9](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/9) - Adds unit tests for frontend components `NoteList`, `AddNote`, and `DateDisplay`
  * **`NoteList`**: tests fetching, displaying, filtering notes, and updating completion/status.
  * **`AddNote`**: tests adding a note and handling API errors.
  * **`DateDisplay`**: tests loading state, successful date fetch, and error handling.

**Wiki Contributions:**

- https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-Two - Created Sprint Two page and Scrum board; populated the board with initial user stories and tech tasks.
- [Unit Testing](#unit-testing) - Updated section on frontend unit tests.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- [MR!8](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/8) - Added task assign by status and filter task by status
- Implemented the _task status_ feature end-to-end (added `status` to `Note.java`, DB `setup.sql`, model validation, and API persistence).
- Added frontend support: `Note` type, `updateNoteStatus` in `noteService.ts`, status dropdown + filters in `NoteList.tsx`, and styles in `NoteList.css`.
- Implemented checkbox status bidirectional sync and fixed related TypeScript and CSS issues.
- Updated CI configuration (`.gitlab-ci.yml`) and updated sprint documentation and reflection reports.

**Wiki Contributions:**

- [Developement](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/wikis/Sprint-Two) - Added User Stories for Issue 1 & 2
- [.gitlab-ci.yml](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/blob/main/.gitlab-ci.yml?ref_type=heads) created for CI lint and auto tests.

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- [MR !12 Code Review](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/merge_requests/12) - Conducted a code review of Iliyan's merge request for the backend tests.
- [Updated Dockerfile](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commit/0e7c034d3eb42095228dc77f8fb948a70130d15d) - Updated the Dockerfile so Gradle would work when running backend tests using docker compose.

**Wiki Contributions:**

- [Technology - Unit Testing - Backend](#unit-testing) - Documented and explained how backend tests for SpringBoot were implemented and can be run.

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

