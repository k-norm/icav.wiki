### Technical Debt Analysis:

##### Issue 1: Long function (Code Quality)

- **Category:** Code Quality
- **Location in project:**
  - Code: [FacilityConditionService.java](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/4bb4488889f6145df2e9f732ce8c81284f57daae/backend/src/main/java/ca/uoguelph/socs/cis3760/icav/service/FacilityConditionService.java)
  - Function: `getFacilityScatterData()`
- **Current behaviour / design (what it is now):**\
  The `getFacilityScatterData()` method retrieves facility condition and accessibility data from two repositories, converts both datasets into maps, filters matching provinces, calculates accessibility and condition percentages, and constructs `FacilityScatterData` objects. All of this logic is handled within a single method using stream operations and inline calculations.
- **Why this is technical debt:**\
  This issue matches the “long function” and lack of modularization examples from the Technical Debt document. The method violates the Single Responsibility Principle (SRP), as it performs multiple responsibilities including data retrieval, transformation, calculation, and object construction. Additionally, embedding complex logic within stream lambdas reduces readability and makes the code harder to test and maintain.
- **Impact if we leave it as-is:**\
  This increases maintenance difficulty and the likelihood of bugs. Future changes (e.g., modifying calculations or adding new data fields) will require editing a large, complex method, increasing the risk of errors. It also makes testing more difficult since logic cannot be easily isolated, slowing development and making debugging more time-consuming.
- **Proposed high-level remediation:**\
  Refactor the method into smaller, modular helper functions that each handle a single responsibility. For example, separate data retrieval, map creation, percentage calculations, and object construction into distinct methods. This would improve readability, reusability, and testability. Completion would be indicated by shorter, clearer methods and preserved functionality.
  - Related tech tasks: [icav#16)(https://gitlab.socs.uoguelph.ca/groups/cis3760w26/saffron/-/boards/2345?show=eyJpaWQiOiIxNiIsImZ1bGxfcGF0aCI6ImNpczM3NjB3MjYvc2FmZnJvbi9pY2F2IiwiaWQiOjM0ODEwfQ%3D%3D)

##### Issue 2: Duplicate issues on issue board (Team & Process Debt Category)

- **Category:** Team & Process Debt Category: Ambiguous tasks
- **Location in project:**
  - Process: Duplicate issues created for tests on issue board: [Unit Tests](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/5) issue and the linked children in the issue for the [Stacked Bar Chart](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/issues/3) user story.
- **Current behaviour / design (what it is now):**\
  The current process reflects two conflicting issues on our sprint 5 issue board that essentially references the same thing: unit tests. One issue is dedicated to unit tests, while additional overlapping tasks appear within a user story. This creates redundancy, where the same work is being tracked in more than one place without a clear single source of truth. The Unit Tests issue contains the information on unit testing provided during one of the first sprints. And since the following sprints, including sprint 5, required testing as well, while maintaining the same standards as a minimum grading expectation, the requirements were copied so the team could keep stay on top of what needed to be implemented and how. However, this was added in the wrong issue, and if you go to view the linked child issues (e.g. [backend tests](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/work_items/6)), you will see little to no documentation explaining how the tests should be implemented.
- **Why this is technical debt:**\
  This reflects process-related technical debt, specifically poor task organization and lack of clear issue tracking practices. In the technical debt doc, this can fall under ambiguous tasks. This indicates a breakdown in agile project management practices, where issues should be well-scoped, non-duplicative, and clearly linked. Without proper structure, the team loses traceability and clarity in its development process.
- **Impact if we leave it as-is:**\
  This creates confusion about task ownership and progress tracking. Team members may duplicate work, miss required testing, or update only one of the issues, leading to inconsistent project documentation. Over time, this can slow down development and raise the risk of incomplete or improperly tested features.
- **Proposed high-level remediation:**
  - Consolidating duplicate issues into one primary issue with properly linked sub-tasks
  - Defining clear guidelines for when to create standalone issues vs. sub-issues
  - Regularly reviewing and cleaning up the issue board during sprint meetings
  - Related tech tasks: **TO-DO**

##### Issue 3: Manual deployment to server

- **Category:** DevOps and CI/CD
- **Location in project:** [icav/.gitlab-ci.yml](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/3a936dc44d2b0a1d4ff97718199726ce391caa45/.gitlab-ci.yml)
- **Current behaviour / design (what it is now):** Currently the pipeline lints and tests code but does not deploy.
- **Why this is technical debt:** When first starting the project it seems easier to manually deploy and avoid spending time automating it. As the application complexity increases the deployments may also become more complex or take longer. It can also cause bottlenecks, reducing productivity. Automating this process would save time in the long run.
- **Impact if we leave it as-is:** Not automating deployments can cause bottlenecks as it may cause team members to have to wait to deploy and test code on the server. It also means there is no standardized way to deploy and rollback if there are errors. After every change someone has to manually deploy to the server and test it which takes time. Automating this would save time and make testing easier.
- **Proposed high-level remediation:** Add automated deployment to the pipeline
  - Related tech tasks: icav#14

##### Issue 4: No README

- **Category:** Documentation
- **Location in project:** [icav/README.md](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/3a936dc44d2b0a1d4ff97718199726ce391caa45/README.md)
- **Current behaviour / design (what it is now):** The default gitlab README. This contains no information about the project.
- **Why this is technical debt:** While it saves time to skip writing a README initially, as the projects grows and becomes more complex not having documentation lowers accessibility and reduces productivity.
- **Impact if we leave it as-is:** Without documentation it is unclear how to set up and use our app. The biggest issues with this are that there is no clear standard way to set up the project and that if any new member joins the team someone will have to explain the entire project to get them caught up. This can slow down development significantly.
- **Proposed high-level remediation:** Write a README
  - Related tech tasks: icav#15

##### Issue 5: Large and unstructured server.js 

Category: Code Quality

Location in project:[server.js](https://gitlab.socs.uoguelph.ca/cis3760w26/saffron/icav/-/blob/main/frontend/server.js?ref_type=heads)

Code: server.js

Current behaviour / design (what it is now):\
The `server.js` file currently contains multiple responsibilities including route definitions, middleware configuration, API handling, and possibly database connection logic all within a single file. The structure is relatively flat, with limited separation between concerns such as routing, business logic, and configuration.

Why this is technical debt:\
This issue reflects a lack of modularization and violates the Single Responsibility Principle (SRP), similar to the “long function” issue described earlier . A central server file handling multiple responsibilities becomes difficult to scale and maintain. As the application grows, adding more routes or features will further clutter the file, increasing complexity and reducing readability.

Impact if we leave it as-is:\
Leaving `server.js` unstructured will make future development slower and more error-prone. We may struggle to locate specific logic, increasing debugging time. It also limits scalability, as adding new features or endpoints will further increase file size and complexity. Testing individual components becomes harder since logic is not isolated.

Proposed high-level remediation:\
Refactor `server.js` into a modular architecture by separating concerns into different files and folders. For example:

* Move route definitions into separate route files (e.g., `/routes`)
* Extract business logic into controller or service layers
* Isolate middleware and configuration into dedicated modules

Completion would be indicated by a cleaner project structure, smaller files with single responsibilities, and improved readability and maintainability.