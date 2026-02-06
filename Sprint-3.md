---
title: Sprint 3
---


# Sprint 3

## Table of Contents

1. [Development](#development)
2. [Technology Use](#technology-use)
3. [Agile Process](#agile-process)
4. [Individual Contributions](#individual-contributions)

## Development

### Due Date and Sorting (15 points)

- List all user stories related to the due date and sorting requirement. Include:
  - Links to issue tickets for each user story.
  - Links to any relevant artifacts or code snippets
    - You can link directly to specific lines of code
  - Links to unit testing
- Highlight the decomposition of issues into tasks for each 'layer' of the application stack (e.g. frontend/backend/database/ingester)

Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/39+

Issue: https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/40+

### Database Schema and ER Diagram (10 points)

#### Data Dictionary:

| Column | Type | Semantics | Constraints |
|--------|------|-----------|-------------|
| id | Integer | Unique identifier for each task | Primary Key, Auto-increment |
| text | String (VARCHAR 255) | Description of the task to be completed | Nullable |
| created_date | DateTime | Timestamp when the task was created | Default: current_timestamp |
| completed | Boolean | Whether the task has been marked complete | Default: false |
| status | String (VARCHAR 20) | Current progress status of the task | Default: "not started". Values: "not started", "in progress", "done" |
| due_date | Date | The date when the task is due | Nullable, format: YYYY-MM-DD |

#### ER Diagram:

```mermaid
erDiagram
    NOTE {
        int id PK
        varchar text
        datetime created_date
        boolean completed
        varchar status
        date due_date
    }
```

Link to setup.sql: [database/scripts/setup.sql](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/blob/main/database/scripts/setup.sql)

#### Design Decisions:

1. **Single table design** - The application stores only TODO items, so one note table is sufficient without additional entities or relationships.
2. **Date types** - created_date uses DateTime to capture the exact creation timestamp, while due_date uses Date since task deadlines typically only need day-level precision.
3. **Status as string vs boolean** - We have both a status field (with three states) and a completed boolean. The status field provides more granular tracking ("not started" → "in progress" → "done"), while completed offers quick boolean checks. Teams may choose to consolidate these in future iterations.
4. **Nullable due_date** - Tasks don't always have deadlines, so due_date allows NULL values.

## Technology Use

### CI Integration (20)

- Link to relevant issue tickets and CI pipeline configuration.
- Include a link to the CI output showing test coverage during CI runs.
  - Frontend
  - Backend
  - Ingester

## Agile Process

### User Story Format (10 points)

- Provide links to your 3 best-written user stories from this sprint
- We will be looking for:
  - definitions of done
  - acceptance criteria
  - assigned story points
  - correct user story format
    - _As a , I want to , so that ._

1. https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/39+
2. https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/issues/40+

### Meetings Documentation (10 points)

Summarize all meetings held during this sprint, including:

* Sprint retrospective with an improvement goal.
* Scrum meetings with blockers and resolutions noted.
* Backlog refinement meeting summary.

[Sprint 3 Scrum board](https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2250)

**Tuesday, February 3 @ 9-9:30 pm**

* Reviewed Sprint 3 requirements and documentation.
* Tentatively assigned tasks:
  * Scrum retrospective & backlog refinement - Lucas
  * Adding user stories to issues board - Sophie
  * Data dictionary and ER diagram - Yingqi
  * Due date and sorting & unit tests for CI pipeline - Chehak and Iliyan
  * Developers section - Caitlin

**Sprint Retrospective Meeting, Thursday, February 5 @ 1-1:45 pm**

**Notes:**

**What went well:** 

Meetings: 
- Clear view of tasks so everyone knew what was up 
- Very efficient 
- Good scheduling and time management 
- Good that we have Tuesday breakdown meeting 
- Everyone felt heard 

Pipeline: 
- linters worked 
- Frontend tests work 
- Fair work distribution 
- Because the pipelin auto runs linters, it was helpful to easily debug 
- Easy for proper indentation and simple syntax errors like that (nice QOL) 


Unit Tests: 
- Frontend unit tests worked well as expected (4 of them) 
- Unit test development work split was fair 


Documentation: 
- Very well done, well thought out in terms of formatting 
 

**Improve:**
- Add specific due dates to issues 


Pipeline: 
- Even if tests were failing, we could still merge 
- Add backend tests to work 
- Remote deploy automatically (implement) (add to backlog) 

User stories: 
- Better UI 

Unit Tests: 
- Getting the backend tests implemented through pipeline 

Meeting: 
- Consistent times for meetings 
 

**Implementing:**

- unit test go with the developer for the code (for the PR) 
- break tasks down to smaller child tasks 
- 9pm Tuesday meetings 
    - Go over requirements 
- 9pm Monday meetings - semi optional 
    - Make sure submission is good 
    - This week we are doing backlog refinement 
- Same time Thursday meetings 
    - Sprint retrospective, then current sprint stuff 
- FOLLOW BRANCH GUIDELINES (feature/whatever -> see code standards page in wiki) 
- Tuesday 9pm meeting next week 
- Refer to code standards before naming stuff 
- Keep doing videos for checking MRs 
- Code Review Checklist for every MR 
- More detailed code review 
- Give personal feedback on every review 

### Developers Section in Wiki (10 points)

- Link to the Developers section in the wiki:
- Ensure that the section has all the information a new member of your team would need.
- Highlight updates made to the section during this sprint.

---

## Individual Contributions

<details>
<summary>Click to expand</summary>

### Yingqi Xu

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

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

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Lucas](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Lucas%20Scott)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/lscott16/activity) for @lscott16

---

### Kieran Norman

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Kieran](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Kieran%20Norman)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/normank/activity) for @normank

---

### Sophie Hoogeveen

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- Sprint 3 - Created the wiki page and issues board for this sprint. Added two user stories to the issues board with definitions of done and acceptance criteria. Added meeting notes from meeting on Tuesday.

**Git Activity:**

- [Commits by Sophie](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Sophie%20Hoogeveen)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/shoogeve/activity) for @shoogeve

---

### Chehak Chopra

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Chehak](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Chehak%20Chopra)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/choprac/activity) for @choprac

---

### Caitlin Christopoulos

**Code Contributions:**

- [MR](url) - Description

**Wiki Contributions:**

- [WikiPage](url) - Description

**Git Activity:**

- [Commits by Caitlin](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/yatdl/-/commits/main?author=Caitlin%20Christopoulos)
- [User Activity](https://gitlab.socs.uoguelph.ca/users/cchris08/activity) for @cchris08

</details>

